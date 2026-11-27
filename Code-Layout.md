A map of the backend packages and the files that matter, one line each.

See also: [Architecture](Architecture) · [How to extend](How-To-Extend)

Repository: https://github.com/sendora-app/sendora — module `github.com/sendora-app/sendora` (`go.mod`). License: `AGPL-3.0-or-later` with the additional terms in `LICENSE-ADDITIONAL-TERMS.md` (see `NOTICE`).

Since 0.3.0 all SQL lives in `internal/adapters/sqlite` and `internal/adapters/postgres`, behind the interfaces in `internal/ports`; core code (`internal/app`, `internal/store`, `internal/platform`, `internal/dbcli`) calls repositories. The recipe is [`docs/cluster/REPOSITORY-PATTERN.md`](https://github.com/sendora-app/sendora/blob/main/docs/cluster/REPOSITORY-PATTERN.md).

## Top level

| Path | What |
|---|---|
| [`main.go`](https://github.com/sendora-app/sendora/blob/main/main.go) | Entry point: database tool and health check dispatch, flavour selection (`flavour.FromEnv`), secret file checks, footer source link, then the single-tenant start (key file, store, `app.New`, jobs, HTTP server, graceful shutdown, import re-exec hand-off). Embeds `web/dist`. |
| `healthcheck.go` | `sendora healthcheck` subcommand used by the container `HEALTHCHECK`. |
| [`main_multitenant.go`](https://github.com/sendora-app/sendora/blob/main/main_multitenant.go) | `runMultiTenant`: opens `platform.db`, applies platform settings from the environment, builds the `app.TenantHost` that routes by host to the tenant servers and the console. Chosen by `app.ResolveMode` (`SENDORA_FLAVOUR` / `SENDORA_MULTI_TENANT` > `sendora-mode.json` > single-tenant); a scheduled conversion (`app.ConvertPending`) runs first. |
| [`main_cluster.go`](https://github.com/sendora-app/sendora/blob/main/main_cluster.go) | `runCluster` (`SENDORA_FLAVOUR=cluster`, preview): PostgreSQL through PgBouncer, key material from the master key (controller) or the key endpoint (web, `internal/keyclient`), `runClusterWeb` for `SENDORA_ROLE=web`, the `controller` type for `SENDORA_ROLE=controller` (Kubernetes Lease, key endpoint, tenant provisioning and drops, every background job while leading). |
| `restart.go` | `restartProcess` for *Restart now*: after the orderly stop, `exec` of the same executable, arguments and environment, or exit code 75 (`SENDORA_RESTART_MODE=exit`). |
| `main.go` → `db` | `sendora db <command>` and a start as `sendora-db` (argv[0]) hand over to `internal/dbcli`. |
| `main_test.go`, `main_cluster_test.go` | Tests for the entry points. |
| `web/` | Vue 3 + Vite frontend; `web/dist` is embedded. Translation files in `web/src/i18n/`. |
| `docs/` | Quick starts, the settings table, `CHOOSING-A-FLAVOUR.md`, `CAPABILITIES.md` (generated), `ENCRYPTION.md`, `helm.md`, `cluster/` (Cluster quick start, repository pattern, tenant key restore, example NetworkPolicies), `THREAT-MODEL.md`, `FILE-FORMAT.md` (with `docs/tools/verify_vectors.py`) and `docs/compliance/`. |
| `deploy/` | Docker Compose, Kubernetes manifests, separate NetworkPolicy manifests and the Helm chart `deploy/helm/sendora`. |
| `Dockerfile` | Builds SQLCipher 4.20.0, the frontend (Node 26) and the Go binary (Go 1.27) on Debian 13 "trixie"; base images pinned by digest. |
| `custom-translations/` | Example UI language files for import. |

## `internal/app` — HTTP server and business logic

Package `app`: one `Server` type (`server.go`) with handler methods spread over files by topic. Database access goes through `s.St.Repos()` (the ports), never through SQL.

| File | What lives there |
|---|---|
| `server.go` | `Server` struct, `New`/`newServer`, `Router` (all routes), `spa`, JSON helpers `jout`/`jerr`/`decode`, `ctxUser`, `bootstrap`, `lockStripe`, `emailBaseURL`. |
| `security.go` | `security` middleware, `routeClass` (rate-limit classes), `allowRequest`/`allowN` buckets, `sameOrigin`, `secureCookies`, `credentialVersion`, `canonicalEmail`. |
| `clientip.go` | Trusted proxies, `clientIP`, `requestHTTPS`. |
| `ipban.go` | Address blocking after repeated failures (`noteIPFailure`, `ipBlocked`), `ipBanKey` (/64 for IPv6), admin list/delete. |
| `tokens.go` | HKDF subkeys per token purpose (`Server.key`), bcrypt cost 12 and transparent rehash, `ValidateJWTSecret`, setup-code checks. |
| `startup_check.go` | `CheckSecretFiles`, `WarnPlainSecrets`, startup warnings (`warnSecurityConfig`), one-time `X-Forwarded-For` warning. |
| `coredump_linux.go`, `coredump_other.go` | `DisableCoreDumps`. |
| `hardening.go` | `markAuthFailure`, per-key failure throttles (share unlock, step-up). |
| `oidc_client.go` | HTTP client for provider requests: own pool, 5 s timeout, 3 redirects, refuses loopback/link-local/metadata addresses, no proxy. |
| `auth.go` | `User`, access/refresh tokens, `auth` and `admin` middleware, setup, login, refresh, logout, password reset, registration, email verification, profile, admin user CRUD. |
| `auth_policy.go` | `quotaChoice`, `recentSignIn`, `dummyHash`, `rejectLogin`, `onceUnlock`, `unlockLogin`. |
| `account_policy.go` | Account password policy settings and `requireAccountPassword`. |
| `password_check.go` | Password screening: embedded common-password list (`data/common-passwords.txt.gz`, generated by `data/gen_common_passwords.go`), personal parts, trivial patterns, optional Have I Been Pwned range check. |
| `password_rotation.go` | `account_password_max_age_days` and `account_password_history`: expiry, forced change, reuse check, `warnExpiringPasswords`. |
| `account_security.go` | Admin actions on other accounts without a takeover: reset link by mail, email change notice, two-step MFA reset (`mfaReset`, `mfaResetConfirm`). |
| `notify_security.go` | Security notification mails (password, factors, recovery codes, new sign-in fingerprint). |
| `sessions.go` | Session list and revocation (refresh-token families, `sid` claim), `sessionStillValid`, `provider_session_max_hours`. |
| `stepup.go` | Step-up re-authentication (`stepUp` middleware, `POST /api/auth/step-up`), `admin_stepup_minutes`, `admin_idle_logout_minutes`, validation of the account-security settings. |
| `admin_allowlist.go` | `admin_ip_allowlist` and the `adminNetwork` middleware. |
| `deactivate.go` | Disable/enable accounts; created-by, role and email change bookkeeping. |
| `gdpr.go` | Personal data export (`exportMyData`), self-service deletion and administrator erasure (pseudonymisation). |
| `terms.go` | `privacy_url`, `terms_url`, terms acceptance per version. |
| `access_review.go` | Access-review report and CSV/JSONL export. |
| `local_login.go` | `local_login_enabled`, `SENDORA_FORCE_LOCAL_LOGIN`, lock-out guards for external-only admins. |
| `idle.go` | `idle_logout_minutes` and `idleExpired`. |
| `names.go` | `validUsername`, path and text validation (`validateNewPath`, `validateText`, `hasFormatRune`). |
| `pathguard.go` | `localJoin`: joins a name below a root only when it stays inside it. |
| `mfa.go` | MFA policy (`off`, `optional`, `admins`, `privileged`, `all`), `mfa_reminder_days`, TOTP and recovery-code login and enrolment, `mfaToken`, `mfaFactorsChanged`. |
| `totp.go` | RFC 6238 TOTP (`totpMatch`, `totpURI`). |
| `mfa_webauthn.go` | WebAuthn HTTP wiring: login and registration ceremonies, rename/remove keys. |
| `wa_ceremony.go` | WebAuthn ceremonies as sealed tokens: the state travels AES-256-GCM-encrypted in `challenge_id`; `waCeremonies` remembers spent IDs (shared through the rate limiter in the Cluster flavour). |
| `providers.go` | Sign-in providers CRUD, OAuth/OIDC start and callback, `resolveExternalUser` (account linking). |
| `entra.go` | Microsoft Entra tenant/issuer normalisation and claim checks (`oidcIdentity`). |
| `registration_domains.go`, `registration_available.go` | Allowed email domains for self-registration; whether registration is offered. |
| `welcome.go` | Welcome mail with a one-time "choose your password" link. |
| `idempotency.go` | `idempotent` middleware: `Idempotency-Key` claim, encrypted stored response, replay (`Sendora-Idempotency: replayed`), 409/422, `Sendora-Outcome: unknown` (503) when a commit outcome is unknown. |
| `uploads.go` | Resumable upload API: create, status, PATCH chunk, complete, abort; `uploadDir`, path validation. |
| `share_files.go` | Append files to an existing share (`completeAppend`), list/delete single files, `shareTotalProblem`. |
| `share_ids.go` | Readable share IDs (`generateShareID`) and `claimShareDir`. |
| `shares.go` | Share model, public read/unlock/download/preview, owner actions (expire, extend, edit, delete), `removeShareIf`. |
| `share_policy.go` | Share password policy; `parseStrictBool`, `parseStrictInt`. |
| `integrity.go` | Verified download snapshots (`prepareDownload`), ZIP creation, SHA-256 checks, download slots. |
| `transfer_deadlines.go` | Idle deadlines and minimum transfer speed for uploads and downloads. |
| `preview_log.go` | Throttle for preview entries in the audit log. |
| `download_log.go` | `download_started` at most once per share every 5 minutes, first request only. |
| `diskspace_unix.go`, `diskspace_other.go` | Free space check for verified downloads and readiness. |
| `reverse.go` | Upload invitations ("reverse shares"): create, list, revoke, accept (guest sessions). |
| `mail.go` | SMTP sending, template validation/rendering, download-mail outbox worker, template API. |
| `mailguard.go` | Mail limits (`takeMail`), `queueMail` worker pool, download-mail throttle. |
| `mail_languages.go` | Email languages API, `templateKey`. |
| `mail_bundle.go` | Export/import of all email templates as one JSON bundle. |
| `ui_languages.go` | Runtime UI translations (import/export JSON, public dictionaries). |
| `config.go` | `SENDORA_*` environment / `_FILE` configuration loader and managed providers. |
| `settings_validation.go` | `validateGeneralSetting`, `boolSettings`, `intSettings`. |
| `admin.go` | Settings API and `normalizeSetting`, branding, backgrounds, themes, stats (counts only), backups. |
| `branding_background.go` | Built-in background setting. |
| `audit.go` | Tamper-evident audit log: `auditWrite`/`logEvent`, `auditMiddleware` (`api_mutation`, `access_denied`), `critical` (writes an `attempted` record first, 503 if it cannot), retention purge, `auditor` middleware and the auditor allowlist. See [Audit log](Audit-Log). |
| `audit_api.go` | `/api/audit` and `/api/logs` list, search, status and CSV/JSONL export with chain hashes. |
| `audit_forward.go` | Off-host forwarding to stdout, syslog (RFC 5424, TCP/TLS) and an HTTPS webhook; chain-head heartbeat. |
| `ops.go` | `GET /api/health/ready` and Prometheus metrics (`GET /api/metrics`). |
| `capabilities.go` | `GET /api/capabilities` (public): flavour, version and the feature matrix from `internal/capabilities`. |
| `source.go` | The footer's "Source code" link (AGPL-3.0 section 13): `ResolveSourceURL`, `SetSourceURL`; `SENDORA_SOURCE_URL` or the `SOURCE_URL` build argument for forks. |
| `db_import.go` | Database import (prepare, apply, maintenance mode, swap and re-exec). |
| `jobs.go` | `RunJobs`, `GracefulStop`, `maintain`, `autoBackup`, `pruneBackups`. |
| `keys_admin.go` | Admin → Keys: key status, rotate, retire, re-encrypt legacy files (`/api/admin/keys...`) and the key-job worker `RunKeyJobs` (runs where the control log may be written). |
| `kek_admin.go` | Tenant-supplied KEK (Cluster flavour): status, upload, replace, release (`/api/admin/kek...`). |
| `kek_unlock.go` | A locked tenant (tenant-managed KEK not presented): `POST /api/unlock` and the 423 page (`TenantHost`). |
| `storage.go` | Object storage: where new share files go, upload to the backend after encryption, Admin → Storage API (settings, *Test connection*, locations, pending deletions), the migration job, the deletion queue worker, remote backup copies. |
| `cluster.go` | Cluster flavour runtime (`ClusterRuntime`): shared request budgets, share-unlock and IP-ban counters, `stripe` locks, settings/routing invalidation, work signals, `jobFence`. Without a cluster every path falls back to the in-process behaviour. |
| `mt_host.go` | `TenantHost`: routing by host (`X-Forwarded-Host` only from trusted proxies), lazy open and idle close of tenant servers (LRU), primary-domain redirects, maintenance of idle tenants, tenant creation, suspension and deletion. |
| `mt_tenant.go` | A tenant's `Server`: `NewTenantServer`, storage readiness (`StorageReady`, `StorageKind`), tenant limits (`SetTenantLimits`), platform default mail server (`smtpSetting`), counts for the console, `RunTenantMaintenance`. |
| `mt_console.go` | The platform console API on `admin.<base domain>`: setup code, sign-in with TOTP, sessions, step-up, tenants, domains, storage decisions and limits, network targets, platform settings, administrators, platform audit log, restart. |
| `mt_keys.go` | Platform console → Key management: per-tenant key overview and operator-forced rotation (`SENDORA_KEY_OPS_PER_HOUR`). |
| `mt_convert.go` | Admin → Multi-tenant (conversion wizard): validation, `multitenant-pending.json`, `ConvertPending` at start-up with backup and rollback, `ResolveMode`, base domain host/port helpers, `RestartMode`. |
| `*_test.go` | Tests; `app_test.go` has the test environment (`newEnv`), `route_access_test.go` the access policy of every route. |

## Database layer: `internal/ports` and `internal/adapters`

| Path | What |
|---|---|
| [`internal/ports`](https://github.com/sendora-app/sendora/blob/main/internal/ports/store.go) | Interfaces and plain data types only: `ports.Store` (one repository per domain, `Begin` → `Tx`, `ReadSnapshot`), `ports.PlatformStore`, key sources, `Coordinator`, `Lock`, `RateLimiter`. No SQL, no adapter imports. |
| `internal/adapters/sqlite` | Community flavours: SQLCipher open and keying (`cipher.go`, one connection), base schema and seed (`schema.go`), the `Migrate*` steps, exports and snapshots (`backup.go`), import inspection, column encryption (`encrypt.go`, `encryptedColumns`) and the repositories (one file per domain). |
| `internal/adapters/postgres` | Cluster flavour: pgx through `database/sql`, versioned migrations (`schema.go`), tenant databases and roles (`provision.go`), coordination on the platform database (`coord.go`: NOTIFY plus version polling, lease rows, rate-limit counters), `cluster-check` (`clustercheck.go`), and the same repositories as the SQLite adapter. |
| `internal/adapters/inproc` | In-process `Coordinator`, `Lock` and `RateLimiter` of the Community flavours. |
| `internal/adapters/k8s` | Kubernetes Lease leader election and TokenReview client (standard library only). |
| `internal/adapters/keysource` | File-based key source: wraps and unwraps data keys with a KEK. |
| `internal/conformance` | Contract tests for every port method, run against SQLite always and PostgreSQL when `SENDORA_TEST_PG_DSN` is set. |
| `internal/lint/nosql` | `TestNoSQLOutsideAdapters`: fails on any SQL call or SQL literal outside `internal/adapters` (and `third_party`). |

## `internal/store` — database

`internal/store` opens a database and sequences its migrations; the statements themselves are in `internal/adapters/sqlite` (the `migrateXxx` methods delegate to `sqlite.MigrateXxx`). A `Store` on PostgreSQL (`OpenRemote`, Cluster) has no `DB` and only offers `Repos()`.

| File | What |
|---|---|
| `store.go` | `Store`, `Repos()`, `openStoreRoot`, `runSchemaMigrations` and `runSettingsMigrations` (order!), `defaults` settings, built-in themes, `seed`, `Setting*`/`SetSetting`. |
| `cipher.go` | `openCipherDB`, `ReadDatabaseKey`, `OpenEncrypted`, integrity checks, `ExportDatabase` / `ExportEncryptedBackup` (encrypted backup/migration). |
| `columns.go` | Column encryption: control log and keyring per database, verified at every open; `ErrLegacyColumns` (a 0.2 database needs `sendora-db upgrade-encryption`), `UpgradeColumnEncryption`, `ColumnKeyring`. |
| `migration.go` | `SnapshotPlaintext` (legacy plaintext rollback copy), `VerifyDatabase`. |
| `import.go` | `ImportDatabase`, `PrepareImported` — sanitising an uploaded database (`clearImportedSecrets`, `externalTables`). |
| `import_swap.go` | `SwapImportedDatabase`, `OpenEncryptedRecovering` (marker-based recovery). |
| `sharepath.go` | `ValidLongID`, `ShareDir`, `SharePath` — path containment for share files. |
| `policy.go` | Quotas: `MigratePolicy`, `ResolveQuota`, `StorageUsageTx`, `UserStorageUsage`. |
| `audit.go` | Audit chain: `AuditAppend` (MAC under the database's `audit-mac` key), `AuditVerify`/`AuditVerifyIncremental`, `AuditPurge`, `CarryAuditLog` (keeps this instance's log on import), offline `VerifyAuditDatabase`. |
| `filekey.go` | `NewFileKey`, `FileMaster` (share files under the database's `files` key), `KeyFingerprint`, `CipherVersion`, `EncryptionStatus`. |
| `files_rekey.go` | `RekeyFiles`, `RewriteFiles`: rewrite stored files after a files-key rotation or from the legacy key. |
| `storage.go` | `migrateStorage`, `EnsureLocation`, `Backends` (opened backend per location), queued remote deletions. |
| `storage_migrate.go` | `MigrateFiles`: copy, verify and switch files between storage locations. |
| `tenant.go` | Multi-tenant key hierarchy: `DeriveKey`, `PlatformDBKey`, `TenantDBKey` (HKDF-SHA256 labels `sendora/v1/platform-db` and `sendora/v1/tenant-db/<id>`), `OpenTenant`, `RekeyDatabaseFile` (for `tenant-import`), `TenantStorageUsage`. |
| `tenantkek.go` | Tenant-supplied KEK: `ParseTenantKEK`, fingerprint, wrap references. |
| `platform.go`, `remote.go` | `OpenPlatform` (platform database on SQLite); `OpenRemote` (a store on PostgreSQL). |
| `verify_files.go` | `VerifyFiles` / `VerifyFilesStream` for `sendora-db verify-files`. |
| `download_ip.go` | `BlankDownloadIPs`: `downloads.ip` only while `audit_log_ip` is on. |
| `mfa.go` | `migrateMFA` and offline `ResetUserMFA`. |
| `integrity.go`, `sessions.go`, `idle.go`, `accounts.go`, `account_security.go`, `password_policy.go`, `reverse_open.go`, `share_append.go`, `username_case.go`, `ipban.go`, `pending_registration.go`, `managed_providers.go`, `replyto.go`, `idempotency.go`, `lookup_indexes.go` | Additive migration steps, each delegating to the SQLite adapter. |
| `mail_defaults.go` | `MailEvents`, `OptionalMailEvents`, `MailLanguages`, default texts per language, `migrateMailLocalization`. |
| `mail_account_defaults.go`, `mail_security_defaults.go`, `mail_password_defaults.go` | Default texts of the security notifications, administrator-action mails (reset link, MFA reset confirmation, email changed) and the password expiry reminder. |
| `mail_languages.go` | `migrateMailLanguages`, `ValidMailCode`, `ValidMailLanguage`. |
| `ui_languages.go` | UI translations accessors. |

## Keys and encryption

| Package | What |
|---|---|
| `internal/keyring` | A database's keys: versioned data keys wrapped by the KEK, the authenticated control log of every key event, KEK hand-over (`handover.go`), carrying keys between databases (`carry.go`). Works on the ports only. |
| `internal/controllog` | Canonical encoding, hash chain and MAC of control-log events. |
| `internal/colenc` | Column value format (AES-256-GCM bound to table, column and row), blind indexes (`Normalise`, `BlindIndex`) and Shamir secret sharing (`shamir.go`). |
| `internal/keyops` | Online key rotation: new version, re-encryption in compare-and-swap batches, blind-index rebuild, retirement. |
| `internal/masterkey` | Cluster: `SENDORA_DB_KEY_FILE` as one key or a directory of `master-<n>` versions. |
| `internal/keyserver` | Cluster controller's key endpoint (TLS 1.3, TokenReview), tenant-supplied KEK handling (`kek.go`, `kek_http.go`), master key rotation (`master.go`). |
| `internal/keyclient` | Cluster web replicas' client of the key endpoint with a TTL cache; KEK calls fan out to every controller replica (`kek.go`). |
| `internal/barrier` | Claim-commit barrier: a worker acts on a row (mail, webhook) only after its claim committed cleanly. |

## Flavours and capabilities

| Package | What |
|---|---|
| `internal/flavour` | `FromEnv`: `SENDORA_FLAVOUR` (`single`, `multi`, `cluster`), `SENDORA_ROLE` (`web`, `controller`) and the `SENDORA_MULTI_TENANT` alias, with consistency checks; `ClusterFromEnv` reads the `SENDORA_PG_*`, `SENDORA_LEASE_*` and `SENDORA_KEY_*` variables (`cluster.go`). |
| `internal/capabilities` | Feature registry: what each feature needs and each flavour provides; `go generate ./internal/capabilities` writes [`docs/CAPABILITIES.md`](https://github.com/sendora-app/sendora/blob/main/docs/CAPABILITIES.md) (`gen/main.go`). |

## `internal/filecrypt` — share file encryption

`filecrypt.go`: chunked AES-256-GCM writer and reader for stored share files (format v2 with a 16-byte file ID in the 53-byte header; v1 files from 0.1.2–0.1.4 stay readable). Since 0.3.0 the file keys derive from the database's own `files` data key. Specification: [`docs/FILE-FORMAT.md`](https://github.com/sendora-app/sendora/blob/main/docs/FILE-FORMAT.md); test vectors in `testdata/vectors.json`, checked independently by `docs/tools/verify_vectors.py`; fuzz and property tests in `property_test.go`. See [Encryption](Encryption).

## `internal/webauthnlite` — WebAuthn verifier

Dependency-free relying-party verifier (standard library only), used as a second factor.

| File | What |
|---|---|
| `errors.go` | Package doc and typed errors (`ErrBadChallenge`, `ErrCounterRegression`, ...). |
| `rp.go` | `RPFromAppURL` (RP ID and origin from the application URL), `NewChallenge`. |
| `options.go` | Browser option structs (`CreationOptions`, `RequestOptions`), base64url helpers. |
| `verify.go` | `VerifyRegistration`, `VerifyAssertion`, client data and authenticator data checks; attestation `none` and `packed` (trust chain not evaluated). |
| `cbor.go`, `cose.go` | Minimal CBOR decoder; COSE keys ES256, EdDSA, RS256. |
| `virtual/` | Software authenticator **for tests only**, with its own CBOR encoder. |

## `internal/storage` — object storage backends (0.2.0)

| File | What |
|---|---|
| `storage.go` | Package doc, the `Backend` interface (`Put`, `Open` with `ReadAt` for ranges, `Stat`, `Delete`, `List`), `NewFileKey` (`files/<32 hex>`), `Probe` (connection test), `DeletePrefix`. |
| `config.go` | `Config` per backend, validation (names, regions, prefixes, `http://` only for private hosts), `ValidateTenantManaged` (explicit credentials only), `WithPrefix` (tenant prefix on the platform bucket), `Identity`, `Describe`, `Public` (no secrets). |
| `settings.go` | The `storage_*` settings of Admin → Storage, secrets, `NormalizeSetting`, `SecretRetypeNeeded` (endpoint/account/access-key change needs the secret again), `FromSettings`. |
| `local.go`, `s3.go`, `azure.go`, `gcs.go` | The backends: local directory; AWS SDK v2 (multipart, aborted on failure); `azblob` block blobs; GCS JSON API with `golang.org/x/oauth2/google`. |
| `create.go` | `CreateBucket` (tests and emulators). |
| `storagetest/` | Conformance suite and in-memory backend for tests. |

## `internal/platform` — multi-tenant platform data (0.2.0)

Used by the multi-tenant and Cluster flavours; the statements are in the adapters (`ports.PlatformStore`).

| File | What |
|---|---|
| `platform.go` | Platform data (tenants, domains, tenant storage, administrators, sessions), `Open`, tenants and routing cache, `NewTenantID`, `ValidSlug`, `NormalizeDomain`. |
| `admins.go` | Platform administrators: create, first administrator, passwords, TOTP, lockout, sessions. |
| `settings.go` | Platform settings with `SENDORA_*` overrides, `MFARequired`, ranges. |
| `storage.go` | Storage offers (`none`, `platform`, `local`), own storage allowed, `TenantPrefix`, `Resolve` (which backend a tenant uses), `NewTenantOffer`, `CheckOffer`. |
| `masterkeys.go` | Master key version per tenant and the platform-wide bookkeeping of master key rotation. |
| `import.go` | `ImportSingleTenant`: the offline conversion and the `-from` copy, journal, verification, abort. |

## `internal/netguard` — SSRF guard (0.2.0)

`netguard.go`: `Blocked` (loopback, private, link-local, CGNAT, metadata, multicast and other special ranges, also inside IPv4-mapped, NAT64 and 6to4 addresses), `CheckHost` (internal names such as `localhost`, `.local`, `.internal`, `.svc`), and `Dialer`/`Control`, which check the resolved address at connect time. Used for targets a tenant administrator configures (SMTP, OIDC, audit forwarding, storage endpoints).

## `internal/dbcli` — offline tool

[`internal/dbcli/main.go`](https://github.com/sendora-app/sendora/blob/main/internal/dbcli/main.go) (part of the `sendora` binary as `sendora db`, and `sendora-db` through a link): `keygen`, `migrate`, `backup`, `upgrade-encryption` (`platform_upgrade.go` for `-platform`), `rotate-key`, `retire-key`, `files-reencrypt` (`rotatekey.go`), `snapshot-plaintext`, `verify`, `verify-files`, `audit-verify`, `mfa-reset`, `storage-migrate` (`storage.go`), `tenant-import` (`tenant.go`), `platform-admin-reset` (`platform_admin.go`), `shamir-split`, `shamir-combine` (`shamir.go`), `kek-generate`, `tenant-unlock` (`kek.go`) and `cluster-check` (`clustercheck.go`). Run the offline commands with the application stopped. Details in [Data model and migrations](Data-Model-and-Migrations#the-offline-tool-sendora-db).

## `third_party/go-sqlite3` — SQLCipher driver fork

Fork of `mattn/go-sqlite3` v1.14.53 wired in by `replace` in `go.mod`. Read `SENDORA_PATCH.md` before touching it.

| File | What |
|---|---|
| `SENDORA_PATCH.md` | What was changed and how to rebase. |
| `sqlcipher_link.go` | `#cgo pkg-config: sqlcipher`; bundled amalgamation disabled. |
| `sqlcipher_forbid_system.go` | Compile error with the `libsqlite3` build tag. |
| `sqlite3.go` | `SQLiteDriver.CipherKey`; key installed with `sqlite3_key` on open. |
| `upgrade/` | Upstream upgrade helper scripts. |
