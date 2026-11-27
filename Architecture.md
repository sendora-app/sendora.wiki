The big picture: one Go binary serves the API and the embedded Vue app and runs its own background jobs. Since 0.3.0 it runs as one of three flavours, chosen with `SENDORA_FLAVOUR`: **single** (one SQLCipher database plus a data directory), **multi** (the same process serves many tenants, each with its own database and server instance) and **cluster** (preview: web and controller replicas on Kubernetes with PostgreSQL). Share files can live in an object store in every flavour.

See also: [Code layout](Code-Layout) · [Request flow](Request-Flow) · [Data model and migrations](Data-Model-and-Migrations) · [`docs/CHOOSING-A-FLAVOUR.md`](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md)

## One binary

| Piece | Where | Notes |
|---|---|---|
| Entry point | [`main.go`](https://github.com/sendora-app/sendora/blob/main/main.go) → `main` | Selects the flavour, then starts single-tenant (`main.go`), multi-tenant (`runMultiTenant`, `main_multitenant.go`) or Cluster (`runCluster`, `main_cluster.go`). |
| Flavour | [`internal/flavour`](https://github.com/sendora-app/sendora/blob/main/internal/flavour/flavour.go) → `FromEnv` | `SENDORA_FLAVOUR=single\|multi\|cluster`; `SENDORA_ROLE=web\|controller` for Cluster; `SENDORA_MULTI_TENANT=true` stays an alias of `multi`. Unknown or contradictory values stop the start. Without `SENDORA_FLAVOUR` the mode stored by a conversion (`sendora-mode.json`) or single-tenant applies. |
| Frontend | `//go:embed all:web/dist` in `main.go` | The Vite build (`web/dist`) is compiled into the binary; `fs.Sub(distFS, "web/dist")` is passed to `app.New` / `app.NewTenantHost`. Build the frontend **before** `go build`. |
| SPA fallback | [`internal/app/server.go`](https://github.com/sendora-app/sendora/blob/main/internal/app/server.go) → `spa` | Any non-`/api/` path serves a file from the embed or `index.html`, with the SPA Content-Security-Policy (`spaCSP`). Unknown `/api/...` paths answer JSON 404. |
| Router | `internal/app/server.go` → `Router` | [chi v5](https://github.com/go-chi/chi). All API routes are under `/api`. |
| Version | `main.go` → `var version = "dev"` (plus `revision`, `sourceURL`) | Set at build time with `-ldflags "-X main.version=… -X main.revision=… -X main.sourceURL=…"`. The footer's "Source code" link (AGPL-3.0 section 13) is fixed at start by `configureSourceURL` (`SENDORA_SOURCE_URL` wins). |
| Offline tool | `main.go` → `internal/dbcli` | `sendora db <command>`, or the binary started as `sendora-db` (a link in the image), runs the offline tool; there is no second binary. |
| Health check | `healthcheck.go` | `sendora healthcheck` (the only argument) asks `http://127.0.0.1:$PORT/api/health` with a 2-second timeout and exits 0 or 1; the container `HEALTHCHECK` uses it. |

Startup order in `main` (single-tenant flavour):

1. `sendora db …` / `sendora-db …` → offline tool; `sendora healthcheck` → probe and exit (nothing else runs).
2. `flavour.FromEnv` — an invalid flavour or role stops the start before anything else is checked.
3. `app.DisableCoreDumps` (Linux: `RLIMIT_CORE=0` and non-dumpable, `coredump_linux.go`).
4. `app.CheckSecretFiles` — every `*_FILE` secret (`JWT_SECRET_FILE`, SMTP password, provider client secrets, audit webhook and metrics tokens) must be owned by root or the process user and have no group-write or world access, otherwise `log.Fatal`; `WarnPlainSecrets` logs (never the value) each secret given as a plain variable (`startup_check.go`).
5. `configureSourceURL`; with `SENDORA_FLAVOUR=cluster` the process continues in `runCluster`.
6. `app.ResolveMode` decides between single- and multi-tenant. `JWT_SECRET` (or `JWT_SECRET_FILE`), if set, must be ≥ 32 characters with at least 8 distinct ones (`ValidateJWTSecret`, `tokens.go`), otherwise `log.Fatal` (multi-tenant mode ignores it).
7. `store.ReadDatabaseKey(SENDORA_DB_KEY_FILE)` — exactly 32 raw bytes, restricted file permissions ([`internal/store/cipher.go`](https://github.com/sendora-app/sendora/blob/main/internal/store/cipher.go)). A scheduled conversion runs now (`app.ConvertPending`); multi-tenant continues in `runMultiTenant`. A data directory with a `platform.db` is refused as single-tenant.
8. `store.OpenEncryptedRecovering(DATA_DIR, key, SENDORA_DB_INITIALIZE=="true", ...)` — opens the DB, finishes or rolls back an interrupted database import, runs the schema and migrations and verifies the database's control log and column keys; a database created by 0.2 is refused until `sendora-db upgrade-encryption` has converted it ([`internal/store/import_swap.go`](https://github.com/sendora-app/sendora/blob/main/internal/store/import_swap.go), `columns.go`). `main` then wipes its copy of the key and logs `file encryption active fp=<key fingerprint> format=2 sqlcipher=<version>`.
9. `app.New` — signing secret, configuration from the environment (`applyConfig`), object storage (`initStorage`), IP bans, first-run setup code, release of reserved download notifications, crash leftovers cleanup (`internal/app/server.go` → `newServer`).
10. Trusted proxies, `SENDORA_FORCE_LOCAL_LOGIN`, `RunJobs` (writes `system_start` to the audit log and starts a full chain verification in the background), then `ListenAndServe` on `HOST:PORT` (default `127.0.0.1:8080`, `MaxHeaderBytes` 64 KiB).

Stop: on SIGINT/SIGTERM `GracefulStop` cancels the jobs, shuts the HTTP server down (requests in flight get up to 10 seconds), waits for the maintenance loop, writes `system_stop` synchronously, sends a final chain head to the audit forwarders and only then closes the store. A confirmed database import uses the same stop before it carries the audit log over and re-execs.

## Diagram

```
                 browser (Vue SPA)                      SMTP server     OIDC / GitHub
                        |                                    ^                ^
          HTTPS (reverse proxy, optional)                    |                |
                        v                                    |                |
+------------------------------------------------------------------------------------+
| sendora process (single flavour)                                                   |
|                                                                                    |
|  net/http.Server --> chi Router                                                    |
|                       |  Recoverer -> security -> maintenanceMode -> audit         |
|                       |  /api/... (idempotent, auth/auditor/admin)   spa() rest    |
|                       v                                                            |
|       +-------------- app.Server ----------------+    background goroutines:       |
|       | JWT secret, rate limits, IP bans,        |    - RunJobs: maintain() /10min |
|       | lock stripes, mail queue, audit forwarder|      + daily backup             |
|       +------------------------------------------+    - RunDownloadMail worker     |
|                      |  s.St.Repos() (ports)          - RunKeyJobs worker          |
|                      v                                - 4 mail queue workers       |
|       internal/adapters/sqlite (ONE connection)       - audit forwarding sinks     |
+------------------------|-----------------------------------------|-----------------+
                         v                                         v
            DATA_DIR/sendora.db (SQLCipher 4.20.0)   DATA_DIR/shares, uploads, backups, ...
                                                     or object store: S3 / Azure / GCS
                                                     (ciphertext only, files/<32 hex>)
```

In the multi-tenant flavour a `TenantHost` sits in front: it routes each request by host to one `app.Server` per tenant (each with its own `store.Store` on `tenants/<id>/sendora.db`) or to the platform console (`platform.db`); unknown hosts get a plain 404.

In the Cluster flavour (`main_cluster.go`, preview) the same `TenantHost` runs in every **web** replica (`SENDORA_ROLE=web`), with each tenant's store on its own PostgreSQL database reached through PgBouncer (`store.OpenRemote`, `internal/adapters/postgres`). Web replicas hold no master key and run no jobs: they fetch derived keys from the controllers' key endpoint (`internal/keyclient`, TLS 1.3, ServiceAccount token checked with TokenReview). **Controller** replicas (`SENDORA_ROLE=controller`) hold the master key, serve that key endpoint (`SENDORA_KEY_ADDR`), and campaign for a Kubernetes Lease (`internal/adapters/k8s`); the leader migrates the platform database, provisions and drops tenant databases, and runs every background job. Coordination between replicas (cache invalidation, work signals, shared rate-limit counters, locks) goes through the platform database (`internal/adapters/postgres/coord.go`). See [`docs/cluster/QUICKSTART.md`](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md).

## Database: SQLCipher with ONE pooled connection

Since 0.3.0 core code never sees SQL: handlers call repositories through `s.St.Repos()` (interfaces in [`internal/ports`](https://github.com/sendora-app/sendora/blob/main/internal/ports/store.go)), and every statement lives in `internal/adapters/sqlite` (Community flavours) or `internal/adapters/postgres` (Cluster). `go test ./internal/lint/nosql` fails on SQL anywhere else. Recipe: [`docs/cluster/REPOSITORY-PATTERN.md`](https://github.com/sendora-app/sendora/blob/main/docs/cluster/REPOSITORY-PATTERN.md).

The Community flavours use SQLCipher:

* Driver: a narrow fork of `mattn/go-sqlite3` in [`third_party/go-sqlite3`](https://github.com/sendora-app/sendora/blob/main/third_party/go-sqlite3/SENDORA_PATCH.md), linked only against the system SQLCipher 4.20.0 via `pkg-config` (`sqlcipher_link.go`). The `libsqlite3` build tag is rejected at compile time (`sqlcipher_forbid_system.go`). The driver installs the key with `sqlite3_key` before any PRAGMA (`sqlite3.go`, `CipherKey`).
* Opener: [`internal/adapters/sqlite/cipher.go`](https://github.com/sendora-app/sendora/blob/main/internal/adapters/sqlite/cipher.go) sets `db.SetMaxOpenConns(1)` and `SetMaxIdleConns(1)`, DSN options `_busy_timeout=5000`, `_foreign_keys=on`, `_txlock=immediate`, and refuses to open unless `PRAGMA cipher_version` starts with `4.20.0 ` (`internal/store/cipher.go` → `openCipherDB` calls it).
* `internal/adapters/sqlite/schema.go` → `InitSchema` sets `foreign_keys=ON`, `journal_mode=WAL`, `busy_timeout=5000`, `temp_store=MEMORY`. These are per-connection PRAGMAs; with a single connection they apply everywhere.
* On top of the file encryption, every stored value of the listed columns (user names, e-mail addresses, share names, file names, settings, audit details, ...) is encrypted per row with the database's own versioned keys; equality lookups use blind indexes. See [Encryption](Encryption) and [`docs/ENCRYPTION.md`](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md).

The Cluster flavour's PostgreSQL adapter uses a connection pool, versioned transactional migrations, and explicit advisory and row locks where SQLite's single writer serialised implicitly.

### The single-connection rule

> **Never call a repository on `s.St.Repos()` (or a helper that does) while a transaction (`ports.Tx` from `s.St.Repos().Begin`) is open on the same goroutine.**

Why it deadlocks on SQLite: `Begin` holds the only connection until `Commit`/`Rollback` (the `ports.Store` contract says so). A second call through `s.St.Repos()` asks the pool for a connection, none is free, and `database/sql` waits — for a connection that the waiting goroutine itself holds. No timeout applies (SQLite's `busy_timeout` works at file-lock level, not in Go's pool), so the request hangs forever and every other request queues behind it. Code must work on both adapters, so the rule applies in every flavour.

Repositories read their result sets completely and close them before returning, so open `*sql.Rows` are an adapter concern now. What counts as "a repository call" is still easy to miss. These helpers all use the database:

| Helper | File |
|---|---|
| `Store.Setting`, `SettingBool`, `SettingInt`, `SetSetting`, `ValidMailLanguage`, `ValidUILanguage`, `UserStorageUsage` | `internal/store/*.go` |
| `userByID`, `fillMFA`, `userHasFactor`, `mfaGate`, `idleLogoutMinutes`, `secureCookies`, `emailBaseURL`, `baseURL`, `localLoginEnabled`, `usernameOf` | `internal/app/*.go` |
| `logEvent`, `auditWrite` (synchronous audit append; reads `audit_log_ip`) | `internal/app/audit.go` |

Patterns the code uses to obey the rule:

* Read settings **before** `Begin` — `internal/app/auth.go` → `refresh` reads `idleLogoutMinutes()` and `providerSessionMaxHours()` first ("Read before the transaction takes the only connection").
* Inside a transaction use the repositories of the `Tx` — `tx.Users().LockForUpload(...)` and `s.St.StorageUsageTx(tx, owner)` in `internal/app/uploads.go` → `createUpload`.
* Do slow or DB-using preparation outside the Tx — `claimShareDir` runs before the completion transaction (`internal/app/share_ids.go`).
* Call `fillMFA`, `logEvent`, `clearRefreshCookie` only after `Commit`.

Because there is only one connection, keep transactions short and never do disk or network work while holding one. `removeShareIf` (`internal/app/shares.go`) renames the share folder to `.deleting-*` inside the Tx (fast) and deletes it after the commit.

`_txlock=immediate` makes every SQLite `Begin` a `BEGIN IMMEDIATE` (write lock up front). Handlers that must "take the write lock, then re-check" call a lock method first (`tx.Shares().Lock`, `tx.Users().LockForUpload`, `tx.Uploads().LockForCompletion`); the SQLite adapter implements them with a no-op write such as `UPDATE shares SET id=id WHERE id=?`, the PostgreSQL adapter with an advisory lock plus `SELECT ... FOR UPDATE`.

## Sessions: short-lived access tokens, rotating refresh tokens

| Token | Lifetime | Storage | Code |
|---|---|---|---|
| Access token (JWT HS256, `purpose=access`, session ID `sid`) | 15 min | Browser memory, `Authorization: Bearer` | `internal/app/auth.go` → `accessTokenAt` |
| Refresh token (64 hex chars) | rotated on every refresh; session capped at 30 days (`sessionMaxAge`) | `HttpOnly` cookie `refresh`, path `/api/auth`, `SameSite=Lax`; SHA-256 hash in `refresh_tokens` | `issueSessionSince`, `refresh` |
| MFA token (JWT, `purpose=mfa`) | 5 min, single use | Response body between the two login steps | `internal/app/mfa.go` → `mfaToken` |
| Share unlock token (JWT, `purpose=share`) | 2 h | `X-Share-Token` header or `?token=` | `internal/app/shares.go` → `shareToken` |

Each request checks `revoked_access_tokens` (filled by logout), that the token's session (`sid`, a refresh-token family) still exists and the account is not disabled (`sessionStillValid`, `sessions.go`), and compares the `credential` claim with `credentialVersion(user)` — an HMAC over ID, password hash, email, `must_change_password` and the MFA epoch (`internal/app/security.go`). Changing any of those invalidates all access tokens at once. Details: [Authentication internals](Authentication-Internals).

The stored secret is `JWT_SECRET` or, if unset, a random value stored as setting `jwt_secret` (group `secret`) — `internal/app/server.go` → `newServer`; a tenant always uses its own stored secret. It is never used directly: each token kind and the credential version sign with their own HKDF-SHA256 subkey (`Server.key(purpose)` in `tokens.go`: `access`, `mfa`, `share-unlock`, `credential-version`, `share-password-version`), so a token minted for one purpose can never verify as another. WebAuthn ceremonies (`webauthn-ceremony`, `wa_ceremony.go`) and idempotency keys (`idempotency.go`) derive their own keys from the same secret.

## Background work

| Worker | Started by | What |
|---|---|---|
| Maintenance | `RunJobs` (`internal/app/jobs.go`) | `maintain()` once at start, then every 10 minutes; daily encrypted backup and pruning when `backups_enabled`; audit retention purge; expired idempotency keys. |
| Audit chain check | `RunJobs` | One full verification of the audit chain in the background at start (in chunks); status requests then verify only new records. |
| Download notification outbox | `RunDownloadMail` (`internal/app/mail.go`) | One worker, wakes every second or on `downloadMailWake`; persistent queue in `download_mail_outbox`; a mail is sent only after its claim committed (`internal/barrier`). |
| Key jobs | `RunKeyJobs` (`internal/app/keys_admin.go`) | Rotations, retirements and file re-encryption requested in Admin → Keys or by the operator, one at a time, in small batches; wakes on request or every minute; continues a job a restart interrupted. |
| Mail queue | `queueMail` (`internal/app/mailguard.go`) | 4 goroutines reading a 256-slot channel; full queue drops the message with a log line. |
| Storage deletion queue | `storage.go` | Deletes queued remote objects (`storage_pending_deletes`) right after a change and at every maintenance run; failures retried with a growing delay (10 minutes up to 6 hours). |
| Storage migration | `storage.go` | One background job at a time from Admin → Storage: copy, verify, switch, delete the source after 15 minutes; progress in `storage_migrations`. |
| Remote backup copy | `jobs.go` / `storage.go` | With `backup_remote_enabled`, uploads each automatic backup to `<prefix>backups/` and prunes remote copies beyond `backup_keep`. |
| Tenant maintenance (multi-tenant, Cluster) | `mt_host.go` | Every open tenant runs the workers above; every `tenant_maintenance_hours` idle tenants are opened briefly so their jobs run and counts are recorded; idle tenants are closed after `tenant_idle_minutes`. |
| Audit forwarding | `audit_forward.go` | One goroutine per configured destination (stdout, syslog, webhook), 10,000-record queue each, retry with backoff, chain-head heartbeat every 5 minutes. Never blocks a request. |

In the Cluster flavour only the controller leader runs these jobs (`ClusterRuntime.RunJobs`); web replicas serve requests and send work signals (`download_mail`, `key_job`, `provision`, `drop`) to the controller. Per-tenant job fences stop a former leader from applying job effects.

The audit log itself is written **synchronously** in the request (`auditWrite` → `store.AuditAppend`), not by a background writer. See [Audit log](Audit-Log).

All SMTP sending (queue workers, outbox, synchronous sends) shares `mailSlots` (8 concurrent). See [Mail and background jobs](Mail-and-Background-Jobs).

## Where state lives

Single-tenant: everything persistent is in `DATA_DIR` (default `./data`, `/data` in Docker). `openStoreRoot` creates the directories with mode `0700` and the database with `0600` (`internal/store/store.go`).

```
DATA_DIR/
  sendora.db            SQLCipher database (+ -wal, -shm)
  sendora.db.pre-import previous database during/after an import swap (removed at next good start)
  sendora.db.pre-column-encryption-<time>  safety copy left by sendora-db upgrade-encryption (remove once checked)
  import-pending          marker while an import swap is in progress
  .verified-download-*    temporary download snapshots (removed after serving and at startup)
  shares/<long_id>/       one folder per share; files stored as "<idx>_<name>" (encrypted, file format v2)
  shares/.deleting-*      share folders moved aside for deletion (removed at startup)
  uploads/<session id>/   resumable upload staging: "<idx>.part"
  backups/                sendora-encrypted-*.db, sendora-preimport-*.db, sendora-plain-*.db (test fixtures),
                          .pending-* (backup in progress), .import-* (import upload/prepare temp)
  branding/               logo.<ext>, favicon.<ext>
  backgrounds/            uploaded login backgrounds (random hex names)
  multitenant-pending.json  a conversion scheduled in Admin → Multi-tenant (0600; until the next start)
```

With an object store new share files go to `<prefix>files/<32 hex>` in the bucket instead of `shares/<long_id>/` (the empty share directory is still created: it keeps link IDs unique); every `files` row names its location (`storage_id`, `object_key`). Upload staging, download snapshots, branding, the database and local backups stay in `DATA_DIR`. See [Storage backends](Storage-Backends).

In multi-tenant mode `DATA_DIR` looks different:

```
DATA_DIR/
  platform.db             platform database (tenants, domains, storage decisions, administrators, platform audit log)
  sendora-mode.json       mode and base domain stored by the conversion or the console
  tenants/<tenant id>/    one directory per tenant with exactly the single-tenant layout above
  tenant-import.json      journal of a running tenant-import
  pre-tenant-import-<time>/  originals kept after a conversion (remove once checked)
```

Each tenant is served by its own `app.Server` with its own store, opened on the first request and closed when idle; `app.TenantHost` routes by host and serves the console on `admin.<base domain>`. See [Multi-tenant](Multi-Tenant).

In the Cluster flavour the platform database and one database per tenant live in PostgreSQL (CloudNativePG); `DATA_DIR` holds only files, on a volume every web and controller replica mounts (RWX), and a Community database there is refused.

In memory only in the Community flavours (lost on restart, deliberately): rate-limit buckets, failed-attempt counters before a ban, used MFA token IDs, spent WebAuthn ceremony IDs, download-mail throttle, step-up confirmations, the audit forwarding queues and the incremental audit verification position. Persistent bans are in `ip_bans`. In the Cluster flavour console and sign-in budgets, IP-ban strikes, login lockouts, settings and routing invalidation, download limits, `mfa_token` single use, step-up grants and WebAuthn ceremonies are shared through PostgreSQL.

The database key is **never** in `DATA_DIR`: it comes from `SENDORA_DB_KEY_FILE`. Losing it makes the database, its backups and the encrypted share files unrecoverable. In the Cluster flavour only controller pods mount it (one file, or a directory of `master-<n>` versions); it is refused for `SENDORA_ROLE=web`.

## Single instance

The Community flavours assume one process per data directory (also in multi-tenant mode, where one process serves all tenants): in-memory rate limits and locks, a single SQLite writer, and startup cleanup of `.verified-download-*` and `.deleting-*` (`newServer`) would all break with two replicas on the same volume. Several replicas need the Cluster flavour, which moves that state into PostgreSQL and the jobs onto one elected controller.
