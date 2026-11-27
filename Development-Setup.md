How to set up a working development environment for Sendora: toolchain, first build, a throwaway local instance and the Vite dev server.

See also: [Code-Layout](Code-Layout), [Frontend-Architecture](Frontend-Architecture), [Testing](Testing), [Installation-From-Source](Installation-From-Source).

## Prerequisites

| Tool | Version | Where it is defined |
|---|---|---|
| Go | 1.27 (at least 1.27.4: `toolchain go1.27.4`; language version `go 1.26.0`) | [`go.mod`](https://github.com/sendora-app/sendora/blob/main/go.mod), `golang:1.27-trixie` in the [`Dockerfile`](https://github.com/sendora-app/sendora/blob/main/Dockerfile) |
| Node.js | 26 | `node:26-alpine` in the `Dockerfile`, `node-version: 26` in [`ci.yml`](https://github.com/sendora-app/sendora/blob/main/.github/workflows/ci.yml) |
| SQLCipher | exactly **4.20.0** (official release, SQLite 3.54.1) | `sqlcipher` stage of the `Dockerfile` |
| C compiler + `pkg-config` | any recent | needed for CGO |

Why the exact SQLCipher version matters:

- `go.mod` replaces `github.com/mattn/go-sqlite3` with the in-repo fork `third_party/go-sqlite3`. Its file [`sqlcipher_link.go`](https://github.com/sendora-app/sendora/blob/main/third_party/go-sqlite3/sqlcipher_link.go) links through `#cgo pkg-config: sqlcipher`, so a `sqlcipher.pc` must be on the `pkg-config` search path (`PKG_CONFIG_PATH`).
- `OpenCipherDB` in [`internal/adapters/sqlite/cipher.go`](https://github.com/sendora-app/sendora/blob/main/internal/adapters/sqlite/cipher.go) (called by `openCipherDB` in `internal/store/cipher.go`) runs `PRAGMA cipher_version` and refuses to open anything that does not start with `4.20.0 ` ("required SQLCipher 4.20.0 engine unavailable"). This also applies to the test suite.
- Stock SQLite and `-tags libsqlite3` are not supported ([Installation: From source](Installation-From-Source)).
- `CGO_ENABLED=1` is required for every `go build`, `go run`, `go vet` and `go test`.

If you cannot install SQLCipher 4.20.0 locally, use the Dockerfile's `sqlcipher` stage as a toolchain image, exactly like CI does (see [CI-and-Releases](CI-and-Releases)):

```sh
docker build --target sqlcipher -t sendora-sqlcipher .
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/src -w /src \
  -e CGO_ENABLED=1 -e HOME=/tmp -e GOCACHE=/tmp/gocache -e GOMODCACHE=/tmp/gomod -e GOFLAGS=-buildvcs=false \
  sendora-sqlcipher go build -trimpath -o sendora .
```

On macOS with Homebrew, `PKG_CONFIG_PATH="$(brew --prefix sqlcipher)/lib/pkgconfig"` is the hint given in [Installation: From source](Installation-From-Source); check that the installed formula really is 4.20.0.

## Build the frontend first

[`main.go`](https://github.com/sendora-app/sendora/blob/main/main.go) embeds the built frontend:

```go
//go:embed all:web/dist
var distFS embed.FS
```

`web/dist` is in `.gitignore`, so on a fresh clone the root package does **not compile** (and `go vet ./...` fails) until the frontend has been built once:

```sh
export CGO_ENABLED=1
npm --prefix web ci
npm --prefix web run build          # writes web/dist (vite.config.js: outDir 'dist')
go build -trimpath -o sendora .
ln -sf sendora sendora-db          # the offline tool is part of the binary ("./sendora db")
```

The build also emits `web/dist/i18n-keys/keys.json` and `server-messages.json` (plugin `sendora-i18n-keys` in [`web/vite.config.js`](https://github.com/sendora-app/sendora/blob/main/web/vite.config.js)); the server reads these at runtime to validate imported translations (see [Internationalisation](Internationalisation)). Every frontend change that should end up in the binary needs a new `npm run build` **and** a new `go build`.

Locally built binaries report version `dev` (`var version = "dev"` in `main.go`); release images set it with `-ldflags "-X main.version=..."`.

## Run a throwaway local instance

The production opener needs an external 32-byte key file and an explicit "initialise" switch. For development, create a disposable key and data directory outside the source tree:

```sh
mkdir -p /tmp/sendora-dev && chmod 700 /tmp/sendora-dev
./sendora-db keygen -key-file /tmp/sendora-dev/database.key   # refuses to overwrite (O_EXCL)

export SENDORA_DB_KEY_FILE=/tmp/sendora-dev/database.key
export DATA_DIR=/tmp/sendora-dev/data
SENDORA_DB_INITIALIZE=true ./sendora     # first start only
```

What the code enforces:

| Rule | Code |
|---|---|
| `SENDORA_DB_KEY_FILE` is required; the file must be a regular file, not group-writable or world-accessible (`perm & 0027 == 0`), owned by root or the current user, exactly 32 raw bytes | `ReadDatabaseKey`, `internal/store/cipher.go` |
| A missing database is only created with `SENDORA_DB_INITIALIZE=true`; an existing plaintext SQLite file is refused ("requires offline SQLCipher migration") | `OpenEncrypted`, `internal/store/cipher.go` |
| A new database gets its column keys and control log on the first start; a database created by 0.2 is refused until `sendora-db upgrade-encryption` converted it | `internal/store/columns.go` |
| `keygen` needs `-key-file` and creates it with mode 0600 | `internal/dbcli/main.go` |

On the first start (no users in the database) the server logs:

```
first-run setup code: XXXX-XXXX-XXXX (enter it on the setup page; it changes on every restart until setup is done)
```

Without `SENDORA_FLAVOUR`, `SENDORA_MULTI_TENANT` or a stored conversion the process runs the single-tenant flavour. Open http://127.0.0.1:8080, enter the code on `/setup` and create the administrator. The code is generated by `newSetupCode` in [`internal/app/server.go`](https://github.com/sendora-app/sendora/blob/main/internal/app/server.go); set `SENDORA_SETUP_CODE` (at least 16 characters, not a repeated or sequential pattern, upper-cased) to get a fixed code in scripted environments. After setup, restart with `SENDORA_DB_INITIALIZE=false` (or unset).

To start over, stop the server and delete the data directory (and the key). Never point a development instance at a production data directory.

## Vite dev server (hot reload)

[`web/vite.config.js`](https://github.com/sendora-app/sendora/blob/main/web/vite.config.js) proxies API calls:

```js
server: { proxy: { '/api': 'http://localhost:8080' } },
```

Two terminals (see also [Installation: From source](Installation-From-Source)):

```sh
# Terminal 1: backend (web/dist must exist once so main.go compiles)
APP_URL=http://localhost:5173 go run .

# Terminal 2: frontend
npm --prefix web run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Browse http://localhost:5173. Notes:

- `APP_URL` must match the browser origin, because unsafe cross-origin requests are rejected by the security middleware. Loopback aliases count as one origin: with `APP_URL=http://localhost:8080`, also `http://127.0.0.1:8080` and `http://[::1]:8080` work (same scheme and port; `sameOrigin` in `internal/app/security.go`). Passkeys still need the exact host, because WebAuthn binds to the hostname.
- The proxy target is hard-coded to port 8080. If you run the backend with `PORT=9090`, change the proxy too.
- The dev server serves `web/index.html` and `web/public/*`; production uses the embedded build through `spa()` in `internal/app/server.go`, which adds the CSP header. The dev server does **not** send that CSP, so test CSP-sensitive changes against a real build (see [Frontend-Architecture](Frontend-Architecture#csp-constraints)).

## Useful environment variables for development

Read directly with `os.Getenv` (all others are settings, see [Configuration-Loader](Configuration-Loader)):

| Variable | Default | Read in | Use in development |
|---|---|---|---|
| `DATA_DIR` | `./data` | `main.go` | Point at a throwaway directory |
| `HOST` / `PORT` | `127.0.0.1` / `8080` | `main.go` | Second instance on another port (never on the same data dir) |
| `SENDORA_DB_KEY_FILE` | required | `main.go`, `internal/dbcli` | Path of the throwaway key |
| `SENDORA_DB_INITIALIZE` | `false` | `main.go` | `true` only on the first start |
| `SENDORA_SETUP_CODE` | random | `internal/app/server.go` | Fixed setup code (16+ chars) |
| `APP_URL` | empty | `internal/app/server.go` | Origin for links and origin checks; `http://localhost:5173` with Vite |
| `JWT_SECRET` | generated, stored in DB | `main.go`, `internal/app/config.go` (`JWTSecretFromEnv`) | Leave unset; if set it must be 32+ chars with at least 8 distinct ones |
| `SENDORA_FLAVOUR` | unset (detected; single-tenant on a fresh directory) | `main.go` → `internal/flavour` | `multi` to develop the multi-tenant flavour on a separate data directory (base domain: see [Multi-tenant](Multi-Tenant)) |
| `SENDORA_SOURCE_URL` | link to the release tag or commit | `main.go` | Footer "Source code" link of a fork |
| `SENDORA_DISABLE_IP_BANS` | unset | `internal/app/ipban.go` | `true` stops address blocking while you test failed sign-ins |
| `SENDORA_FORCE_LOCAL_LOGIN` | unset | `main.go` | Recovery switch if you disabled local login |
| `SENDORA_TRUSTED_PROXIES` | empty | `main.go` | Only when testing behind a reverse proxy |
| `SENDORA_<SETTING>` / `..._FILE` | — | `internal/app/config.go` | Any admin setting, e.g. `SENDORA_SMTP_HOST`; the value becomes read-only in the UI |

## Editor tips

- `gopls` needs the same environment as the build: `CGO_ENABLED=1` and a `PKG_CONFIG_PATH` that finds `sqlcipher.pc`, otherwise `third_party/go-sqlite3` and everything that imports `internal/store` show type errors.
- Build `web/dist` once so the `//go:embed` pattern in `main.go` resolves.
- `.vscode/` and `.idea/` are git-ignored; keep editor settings local.
- The frontend has no linter, formatter or TypeScript configuration ([`web/package.json`](https://github.com/sendora-app/sendora/blob/main/web/package.json) has only `dev` and `build` scripts). Follow the existing compact style.
- After adding a `t('…')` string run `node web/scripts/i18n-keys.mjs` (see [Internationalisation](Internationalisation)).

## The single-connection database rule

The SQLite adapter sets `db.SetMaxOpenConns(1)` and `SetMaxIdleConns(1)` (`internal/adapters/sqlite/cipher.go`). There is exactly one database connection per database. Core code reaches it only through repositories (`s.St.Repos()`); SQL outside `internal/adapters` fails `go test ./internal/lint/nosql`. Consequences:

- **Never call a repository on `s.St.Repos()` while a transaction from `s.St.Repos().Begin` is open** on the same goroutine. The second call waits for the only connection, which the transaction holds: the request hangs forever (a deadlock, not an error).
- Inside a transaction use the transaction's repositories (`tx.Users()...`), not `s.St.Repos()` or helpers such as `s.St.Setting(...)`.
- Inside an adapter, read all rows and `rows.Close()` before the method returns.
- Do not run two processes (for example `go run .` twice, or a server plus `sendora-db`) on the same data directory.

A real example: the token refresh handler reads the idle setting *before* it opens its transaction (`idleMinutes := s.idleLogoutMinutes() // read before the transaction takes the only connection` in `internal/app/auth.go`).

`CONTRIBUTING.md` states the rule as "Never open the database while another query or transaction is open". See [Data-Model-and-Migrations](Data-Model-and-Migrations) and [Testing](Testing#common-pitfalls).

## PostgreSQL adapter tests (optional)

The Cluster flavour itself needs Kubernetes and CloudNativePG ([`docs/cluster/QUICKSTART.md`](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md)). For changes to the database layer it is enough to run the conformance suite against a PostgreSQL server with a role that may create schemas in the database: every test gets its own scratch schema.

```sh
SENDORA_TEST_PG_DSN='postgres://user:password@127.0.0.1:5432/sendora_test?sslmode=disable' \
  go test ./internal/conformance/...
```

Without `SENDORA_TEST_PG_DSN` the suite runs against SQLite only, as in CI.
