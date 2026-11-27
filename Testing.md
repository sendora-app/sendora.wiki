How Sendora is tested: the Go test suite, the Node tests for the frontend helpers, how to write a new API test, and the manual checks before a release.

See also: [Development-Setup](Development-Setup), [CI-and-Releases](CI-and-Releases), [How-To-Extend](How-To-Extend).

## Commands

```sh
node --test web/src/*.test.mjs            # frontend logic and translations, < 1 s
go vet ./...
go test -race -count=1 -timeout 40m ./... # the app package takes several minutes
```

CI additionally runs `npm --prefix web audit --omit=dev --audit-level=high`, `govulncheck ./...` (v1.10.0), the storage backends against emulators and an image smoke test ([CI and releases](CI-and-Releases)). These are the commands CI runs (see [`.github/workflows/ci.yml`](https://github.com/sendora-app/sendora/blob/main/.github/workflows/ci.yml)) and the ones in [`CONTRIBUTING.md`](https://github.com/sendora-app/sendora/blob/main/CONTRIBUTING.md). Requirements for the Go tests:

- `CGO_ENABLED=1` and SQLCipher **4.20.0** via `pkg-config`: every store, including the test stores, is opened through `openCipherDB`, which refuses other engines. Without a local SQLCipher use the toolchain container shown in [Development-Setup](Development-Setup#prerequisites).
- `web/dist` must exist (built once), otherwise the root package with `//go:embed all:web/dist` does not compile and `./...` fails.
- `./...` also runs the tests of the vendored driver fork in `third_party/go-sqlite3`.

There is no `npm test` script; Node's built-in runner is used directly.

### CI jobs (`ci.yml`)

| Job | What it runs |
|---|---|
| `web` | `npm --prefix web ci`, `npm audit`, the Node tests, `npm --prefix web run build`; uploads `web/dist` for the other jobs |
| `go` | builds the `sqlcipher` stage of the `Dockerfile` (SQLCipher 4.20.0 and Go) and runs `govulncheck`, `go vet ./...` and `go test -race -count=1 -timeout 40m ./...` inside it, as a non-root user |
| `storage` | starts MinIO, Azurite and fake-gcs-server, sets the `SENDORA_TEST_S3_*`, `SENDORA_TEST_AZURE_*` and `SENDORA_TEST_GCS_*` variables and runs `go test -run 'Emulator\|AzureBlob\|ObjectStorage\|StorageMigrate\|Conformance'` on `./internal/storage/...`, `./internal/app/` and `./internal/dbcli/` |
| `image` | `docker build`, then a smoke test: the image starts read-only with all capabilities dropped, answers `sendora healthcheck` and logs `sqlcipher=4.20.0` |

CodeQL (`codeql.yml`, Go and JavaScript) runs separately on pushes to `main`, pull requests and weekly; a Trivy scan of the latest released image (`image-scan.yml`) runs weekly. The release workflow calls `ci.yml` for the tag before it builds an image.

### PostgreSQL tests

The PostgreSQL adapter and the conformance suite against PostgreSQL run only when `SENDORA_TEST_PG_DSN` points at a PostgreSQL server; otherwise those tests skip (CI does not set it). Each test gets its own scratch schema (`postgres.OpenScratch`):

```sh
SENDORA_TEST_PG_DSN=... go test ./internal/conformance/... ./internal/adapters/postgres/...
```


## Go test packages

| Package | What is tested |
|---|---|
| `internal/app` (≈ 90 test files) | HTTP API end to end through `httptest`: auth, MFA/WebAuthn, shares, uploads, quotas, mail, imports, settings, hardening; audit log, tampering and forwarding (`audit_test.go`, `tamper_audit_test.go`, `audit_ops_test.go`), step-up, sessions, password screening and rotation, GDPR, terms, admin allowlist; idempotency keys (`idempotency_test.go`), key rotation and the Admin → Keys API (`keys_admin_test.go`, `key_refresh_test.go`), tenant-supplied KEK and unlock (`kek_admin_test.go`, `kek_unlock_test.go`), capabilities per flavour (`capabilities_test.go`, `capabilities_flavour_test.go`), shared MFA single use in the Cluster flavour (`cluster_mfa_test.go`), file and column encryption end to end (`encryption_e2e_test.go`, `file_encryption_test.go`). `route_access_test.go` lists **every route** of the real router with its intended access policy and calls each as every principal (anonymous, user, guest, auditor, admin); a route without an entry fails the test. |
| `internal/store` | schema, migrations, SQLCipher open/verify, column encryption and its upgrade (`columns_test.go`, `audit_enc_test.go`), the `files` DEK and re-encryption (`files_dek_test.go`), import sanitising, mail defaults, UI languages, audit chain and purge, password policy migration, `verify_files` |
| `internal/conformance` | the repository contracts of `internal/ports`, run against SQLite always and against PostgreSQL when `SENDORA_TEST_PG_DSN` is set (`TestStoreConformance`); `TestEveryPortMethodHasConformanceCoverage` fails when a port method has no contract test |
| `internal/adapters/sqlite`, `internal/adapters/postgres` | adapter specifics: settings sealing; for PostgreSQL placeholder rebinding, error classification, tenant database names and roles, tenant isolation and suspension, sealed seed values (the `TestLive...` tests need `SENDORA_TEST_PG_DSN`) |
| `internal/lint/nosql` | `TestNoSQLOutsideAdapters`: fails on any SQL call or SQL literal outside `internal/adapters` (test files and `third_party` are not scanned) |
| `internal/keyring`, `internal/colenc`, `internal/controllog` | keyring and control log (key creation, rotation resumed after a crash at every write, KEK hand-over), column sealing, blind indexes, Shamir sharing |
| `internal/keyserver`, `internal/keyclient`, `internal/masterkey`, `internal/adapters/k8s`, `internal/adapters/keysource` | Cluster key endpoint and client, versioned master key, Kubernetes Lease and TokenReview, key sources |
| `internal/flavour`, `internal/capabilities` | flavour and role selection, the capability matrix (`docs/CAPABILITIES.md` is generated from it) |
| `internal/filecrypt` | file format v1/v2, test vectors (`testdata/vectors.json`, also checked by `docs/tools/verify_vectors.py`), fuzz and property tests of the reader |
| `internal/webauthnlite` | CBOR/COSE parsing, WebAuthn verification |
| `internal/storage` | storage backends against a shared conformance suite (`storagetest`, in-memory backend), configuration validation, per-tenant prefixes; `emulator_test.go` runs the S3, Azure and GCS backends against MinIO, Azurite and fake-gcs-server when `SENDORA_TEST_S3_*`, `SENDORA_TEST_AZURE_*` or `SENDORA_TEST_GCS_*` are set (skipped otherwise) |
| `internal/platform` | platform database, tenants, administrators, settings, platform storage, `tenant-import` (move and `-from` copy, resume, abort) |
| `internal/netguard` | SSRF guard: refused address ranges (also IPv4-mapped, NAT64, 6to4), internal names, the dialer check after DNS resolution |
| `internal/app` multi-tenant tests (`mt_test.go`, `mt_storage_test.go`, `mt_convert_test.go`, `mt_basedomain_test.go`, `storage_e2e_test.go`) | tenant isolation (tokens, cookies, links and files of one tenant are refused in another), routing, console privacy (`TestMTNewTenantWithoutStorageAndConsolePrivacy`), storage offers and limits, the conversion wizard with rollback, base domain and port, uploads and downloads through a remote backend |
| `internal/dbcli` | offline tool commands (`sendora db`), including `storage-migrate`, `platform-admin-reset`, `upgrade-encryption`, `rotate-key`, `kek-generate` and the Shamir commands |
| root (`main_test.go`, `main_cluster_test.go`, `restart_test.go`, `healthcheck_test.go`) | `env()` defaults, e.g. the safe default bind host `127.0.0.1`; a Cluster web replica refuses the master key file; the self-restart; `sendora healthcheck` |

## The API test harness (`internal/app/app_test.go`)

[`app_test.go`](https://github.com/sendora-app/sendora/blob/main/internal/app/app_test.go) provides the shared helpers.

### `newEnv(t)`

```go
func newEnv(t *testing.T) *env {
	t.Setenv("SENDORA_DISABLE_IP_BANS", "true")
	st, err := store.Open(t.TempDir())
	...
	legacyTestDefaults(t, st)
	s := New(st, fstest.MapFS{"index.html": {Data: []byte("<html>spa</html>")}}, "test")
	s.RunDownloadMail(ctx)
	s.rateWindow = time.Hour
	s.passwordScreenOff = true
	ts := httptest.NewServer(s.Router())
	...
}
```

| Detail | Why |
|---|---|
| `store.Open(t.TempDir())` | A fresh **unencrypted** SQLCipher database per test (nil key), so there is no column encryption and stored values are plain. Encrypted scenarios use `newEncEnv` (`db_import_test.go`) or `newEncryptedEnv` (`encryption_e2e_test.go`), both through `store.OpenEncrypted` with a fixed test key. |
| `legacyTestDefaults` | Sets the policies that fixtures assume (password minimum 8, `mfa_policy=off`, no password maximum age or history). |
| `s.passwordScreenOff = true` | Fixtures use simple passwords; the screening has its own tests (`password_check_test.go`). |
| `fstest.MapFS` with only `index.html` | The real frontend is not embedded. Endpoints that read `i18n-keys/*.json` need their own `MapFS` (see `ui_languages_test.go`). |
| `SENDORA_DISABLE_IP_BANS=true` | Many tests produce failed sign-ins; address blocking (`ipBansEnabled()` in `ipban.go`) would block `127.0.0.1` and break later requests. Tests of blocking itself set it back to `""` with `t.Setenv` (`ipban_test.go`, `bugfix_test.go`). |
| `s.rateWindow = time.Hour` | Rate limits normally use a one-minute window (`security.go`). Failed sign-ins are deliberately slow, so on a slow CI machine a budget could reset in the middle of a test and the expected `429` never arrives. |
| `s.RunDownloadMail(ctx)` | Starts the download-notification worker; cancelled by `t.Cleanup`. |
| `init()` sets `setupCodeLog` to a no-op | Otherwise every test prints its own throwaway setup code. |
| `TestMain` (`testmain_test.go`) lowers the bcrypt cost | Hundreds of tests hash passwords; at cost 12 the suite would outgrow the CI limit under `-race`. `TestPasswordHashesUseCostTwelveAndUpgrade` checks the production cost. |

Because `t.Setenv` is used, tests that call `newEnv` cannot use `t.Parallel()`.

### Helpers

| Helper | Does |
|---|---|
| `e.do(method, path, token, body, hdr...)` | Sends a request. `body` may be `nil`, `[]byte`, `io.Reader` or anything JSON-encodable; `Content-Type: application/json` is set only for `map[string]any`. `hdr` is name/value pairs. Returns `resp{Code, Body, Hdr}`. |
| `e.want(r, code, what)` | Fails with status and body when the code differs. |
| `r.J()`, `r.S(key)` | Decode the JSON body / one field as string. |
| `e.setup()` | `POST /api/setup` with `e.s.setupCode`; returns the admin access token. |
| `e.mkUser(adminTok, name, isAdmin)` | Creates a user (password `password123`) and returns its token. |
| `e.share(tok, files, opts)` | Creates an upload, sends each file in one chunk, completes it; returns the complete response. |
| `newSMTP(t)`, `e.useSMTP(sink)`, `sink.wait(t, text)` | In-process fake SMTP server on `127.0.0.1:0`; `wait` decodes quoted-printable and polls for a message containing `text`. |
| `liftDownloadMailThrottle(t)` (`hardening_helpers_test.go`) | Sets the download-mail minimum interval to 0 for the test. |
| Others | `e.setSettings`, `e.errMsg` (`account_policy_test.go`), `e.login`, `e.enrollTOTP` (`mfa_test.go`), `e.mkProvider`, `e.wantErr` (`local_login_test.go`), WebAuthn helpers with a virtual authenticator (`newWAEnv` in `mfa_webauthn_test.go`), the multi-tenant harness `newMTEnv` (`mt_test.go`). |

Test data uses `example.com` / `x.io` style addresses; keep it that way (no real hosts or personal data).

### Setup code

On a store without users, `New()` generates `s.setupCode` (or uses `SENDORA_SETUP_CODE` if it has at least 16 characters and is not a repeated or sequential pattern). Tests read it directly from `e.s.setupCode`; a test of the setup flow can call `POST /api/setup` with a wrong code and expect `403`.

## Writing a new API test

1. Put it in the file of the feature (or a new `<feature>_test.go`) in package `app`.
2. Use the harness, check status codes **and** the effect:

```go
func TestShareRenameRequiresOwner(t *testing.T) {
	e := newEnv(t)
	admin := e.setup()
	alice := e.mkUser(admin, "alice", false)
	bob := e.mkUser(admin, "bob", false)

	sh := e.share(alice, map[string]string{"a.txt": "hello"}, nil)
	e.want(sh, 201, "complete")
	id := sh.S("id")

	e.want(e.do("PUT", "/api/shares/"+id, bob, map[string]any{"name": "x"}), 404, "other user")
	e.want(e.do("PUT", "/api/shares/"+id, "", map[string]any{"name": "x"}), 401, "anonymous")
	r := e.do("PUT", "/api/shares/"+id, alice, map[string]any{"name": "Holiday"})
	e.want(r, 200, "owner")

	var name string
	e.s.St.DB.QueryRow(`SELECT name FROM shares WHERE id=?`, id).Scan(&name)
	if name != "Holiday" {
		t.Fatalf("name not stored: %q", name)
	}
}
```

The raw query works because `newEnv` stores values in plain text; on an encrypted env the column holds ciphertext, so read through the repository layer (`e.s.St.Repos()`) instead. This mirrors `TestEditShareOwnership` in `internal/app/share_edit_test.go` (`PUT /api/shares/{id}` → `editShare`; a foreign share answers `404`, not `403`, so its existence is not revealed). For a new endpoint, look up the route in `Router()` in `internal/app/server.go` and assert the handler's real codes.

Checklist for a new endpoint:

- anonymous → 401, normal user on an admin endpoint → 403, other user's object → the handler's "not found/forbidden" answer;
- invalid input → 400 with the exact message (and add that message to `server-messages.json`, see [Internationalisation](Internationalisation#in-a-go-error-message));
- the database state after the call, not only the response;
- the audit record the feature writes (action, category, outcome), without secrets, link IDs or share names;
- a row for the new route in `routeTable` (`route_access_test.go`), otherwise `TestRouteAccessTableIsComplete` fails;
- new SQL only in `internal/adapters/sqlite` and `internal/adapters/postgres` behind a port method with a contract test in `internal/conformance` ([repository pattern](https://github.com/sendora-app/sendora/blob/main/docs/cluster/REPOSITORY-PATTERN.md)); `TestNoSQLOutsideAdapters` and `TestEveryPortMethodHasConformanceCoverage` fail otherwise.

Direct `e.s.St.DB` queries in tests are fine, but read them **between** requests: the handler and the test share the single connection.

## Node tests (`web/src/*.test.mjs`)

Plain `node:test` + `node:assert/strict`, no browser, no Vue. They import only framework-free modules; browser APIs are mocked where needed (e.g. `download.test.mjs`).

| File | Covers |
|---|---|
| `checksum.test.mjs` | SHA-256 test vectors, cancellation |
| `download.test.mjs` | verified download with mocked `fetch`/File System Access API |
| `upload-selection.test.mjs` | hidden/temporary file filtering for folder uploads |
| `idle.test.mjs` | inactivity monitor with a fake clock and storage, cross-tab activity, busy transfers |
| `i18n.test.mjs` | `keys.json` up to date, Dutch complete, placeholders, custom-translations examples |
| `ui-language.test.mjs` | lookup order, import parsing and limits |
| `qr.test.mjs` | QR structure, Reed–Solomon, capacity |
| `mfa.test.mjs`, `quota.test.mjs`, `sharepolicy.test.mjs`, `password-check.test.mjs`, `dbimport.test.mjs`, `theme-bundle.test.mjs` | the corresponding helpers |
| `idempotency.test.mjs` | `Idempotency-Key` on mutating requests, retries on an unknown commit outcome or a running duplicate |
| `keys.test.mjs`, `operator-keys.test.mjs` | Admin → Keys (tenant key format and strength, button states, job progress); the platform console's Key management tab |
| `capabilities.test.mjs`, `platform-console.test.mjs`, `base-domain.test.mjs` | feature availability from `GET /api/capabilities`; platform console helpers; base domain host and port |
| `attribution.test.mjs` | "Powered by Sendora" and the source link in every footer, not configurable |
| `audit-view.test.mjs`, `access-review.test.mjs` | audit log filters, paging and export parameters; access-review formatting |
| `stepup.test.mjs`, `mfa-prompt.test.mjs`, `password-expiry.test.mjs` | step-up retry, two-step reminder timing, password expiry banner |
| `focus-trap.test.mjs`, `nav.test.mjs`, `contrast.test.mjs`, `theme-draft.test.mjs`, `content-disposition.test.mjs`, `folder-tree.test.mjs`, `dynamic-messages.test.mjs` | dialog focus, the post-login redirect target (`safeNext`), theme contrast ratios and drafts, download file names, upload folder tree, translated dynamic messages |

To test new frontend logic, move it into a `.mjs` module without Vue imports (use `tr`/`terr` from `i18n/mark.mjs`, not `i18n/index.js`, which imports Vue and JSON) and add a `<name>.test.mjs`. The glob picks it up automatically, in CI too.

## Tests skipped as root

`TestImportApplyWithoutLocalPasswordAndBackupFailure` (`internal/app/db_import_test.go`) makes a directory unwritable to force a backup failure. Root ignores directory permissions, so the test calls `t.Skip` when `os.Geteuid() == 0`. CI therefore runs the Go tests with `--user "$(id -u):$(id -g)"` so the test really runs. If you run tests in a container as root, this test is silently skipped.

Other skips depend on the SQLCipher build (`fts5`, generated columns in `internal/store/import_hardening_test.go`) or the share layout (`transfer_hardening_test.go`).

## Manual and black-box checks before a release

The automated suite has no browser end-to-end tests. [Installation: From source](Installation-From-Source) lists what must be checked by hand. Before tagging a release:

- **Built image, not `go run`**: build the Docker image (or pull the release image) and run the quick starts in `docs/` against it: one-command Docker, `deploy/compose/`, `deploy/kubernetes-minimal.yaml`, the Helm chart `deploy/helm/sendora`.
- **Upgrade from the previous release**: `sendora-db upgrade-encryption` on a copy of a 0.2 database, then the files re-encryption (`sendora-db files-reencrypt` or Admin → Keys), and `sendora-db verify-files` afterwards.
- **Keys**: rotate and retire a key in Admin → Keys; in a multi-tenant installation a forced rotation from the platform console.
- **First run**: key generation, `SENDORA_DB_INITIALIZE=true`, setup code from the log, restart with `false`.
- **Browsers**: upload a large file (several GB) and a folder; cancel and resume; verified download in a Chromium browser (streams to disk) and in Firefox/Safari (128 MiB in-memory limit, then the unverified fallback).
- **Share page**: password, expiry, download limit, QR code, preview.
- **Behind a reverse proxy with HTTPS**: `APP_URL`, `SENDORA_TRUSTED_PROXIES`, upload body limits and timeouts.
- **SMTP**: test mail and at least one real notification.
- **Login providers**: a real OIDC/Entra sign-in if the release touches authentication.
- **MFA**: TOTP and a recovery code; passkeys on real hardware if available.
- **Backup and restore**: encrypted backup, `sendora-db verify`, `sendora-db verify-files`, `sendora-db audit-verify`, database import on a second instance.
- **Audit log**: sign in as administrator and as auditor, export CSV and JSONL, check the chain status; one forwarding destination if the release touches forwarding.
- **Image**: `cosign verify` and `gh attestation verify` against the published digest ([CI and releases](CI-and-Releases)).
- **Language switch**: Dutch complete, a runtime-imported language from `custom-translations/`.
- **CSP**: open the browser console on every main page of the built app; no CSP violations.

## Common pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| Test or request hangs until the 40-minute timeout | Second database call while `rows` or a transaction holds the only connection (`SetMaxOpenConns(1)`, `internal/store/cipher.go`) | Close rows before the next call; use `tx` inside transactions; read settings before `Begin()` (see `refresh` in `internal/app/auth.go`) |
| Rate-limit test gets no `429` on CI | One-minute window reset during slow sign-ins | Use `newEnv` (sets `rateWindow`) or set `s.rateWindow` yourself |
| Later requests in a test return `403`/blocked | Address blocking triggered | Keep `SENDORA_DISABLE_IP_BANS=true` unless you test blocking |
| Flaky timing assertions | Deliberate delays (equal login timing, failed-login slowdown), background workers | Assert on state, poll with a bound (like `smtpSink.wait`), avoid `time.Sleep`-based expectations |
| `required SQLCipher 4.20.0 engine unavailable` | Wrong or system SQLite linked | Fix `PKG_CONFIG_PATH` or use the toolchain container |
| `pattern all:web/dist: no matching files found` | Frontend not built | `npm --prefix web run build` |
| `keys.json matches the keys…` fails | New `t('…')` without running the extractor | `node web/scripts/i18n-keys.mjs` |
| `nl: every key is translated` fails | New key or new static server message without Dutch text | Add it to `web/src/i18n/nl.json` |
| A test passes locally as root but fails on CI (or the reverse) | Permission-based tests | Run as a normal user |
