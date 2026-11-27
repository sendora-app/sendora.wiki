How to build Sendora from source with SQLCipher 4.20.0, run it locally, use the offline tool `sendora-db`, migrate an old plaintext database and run the test suites.

For container deployments you do not need any of this: see [Docker Deployment](Docker-Deployment) and [Kubernetes Deployment](Kubernetes-Deployment).

**Contents**

1. [Requirements](#requirements)
2. [SQLCipher 4.20.0](#sqlcipher-4200)
3. [Get the source](#get-the-source)
4. [Build the frontend and the backend](#build-the-frontend-and-the-backend)
5. [Create the database key](#create-the-database-key)
6. [First start](#first-start)
7. [Running locally](#running-locally)
8. [Frontend development with hot reload](#frontend-development-with-hot-reload)
9. [The offline tool sendora-db](#the-offline-tool-sendora-db)
10. [Migrating a plaintext database to SQLCipher](#migrating-a-plaintext-database-to-sqlcipher)
11. [Tests and verification](#tests-and-verification)
12. [Troubleshooting](#troubleshooting)

---

## Requirements

| Requirement | Version / detail |
|---|---|
| Go | **1.27.4 or newer**: `go.mod` declares `go 1.26.0` with `toolchain go1.27.4` (the release fixes GO-2026-6859), so with the default `GOTOOLCHAIN=auto` an older Go switches to that toolchain; the Docker builder uses Go 1.27.4 |
| Node.js and npm | **Node.js 26**, the Docker and CI build baseline; use the same version locally for consistency |
| C compiler and `pkg-config` | needed for CGO |
| SQLCipher | **exactly 4.20.0**, development headers and library, findable through `pkg-config sqlcipher` ([details](#sqlcipher-4200)) |
| CGO | `CGO_ENABLED=1` is required |
| `openssl` (optional) | to generate the database key; `sendora-db keygen` works too |
| Browser | a supported current browser; large browser-verified downloads additionally need a secure context (HTTPS or `localhost`) and File System Access API support |

For public registration, password reset and other email, configure a working SMTP server. Public deployments and remote OAuth callbacks need a canonical HTTPS application URL and an HTTPS reverse proxy: the Sendora executable serves plain HTTP and does not provision TLS certificates.

---

## SQLCipher 4.20.0

Sendora stores its database encrypted with SQLCipher and accepts **only SQLCipher 4.20.0** (based on SQLite 3.54.1):

- `go.mod` replaces `github.com/mattn/go-sqlite3` with the checked-in fork in [`third_party/go-sqlite3`](https://github.com/sendora-app/sendora/tree/main/third_party/go-sqlite3). That directory must remain available.
- The fork links **exclusively** against the library named by `pkg-config sqlcipher` (`#cgo pkg-config: sqlcipher`), disables the bundled plain SQLite and installs the key before any other database statement. Its `sqlite3.h` must come from SQLCipher.
- Stock SQLite and the build tag `-tags libsqlite3` are **not supported**; the fork rejects that tag.
- At start, and whenever a database is opened, Sendora checks `PRAGMA cipher_version` and **fails closed** on any other engine (`required SQLCipher 4.20.0 engine unavailable`).

Details of the fork: [`third_party/go-sqlite3/SENDORA_PATCH.md`](https://github.com/sendora-app/sendora/blob/main/third_party/go-sqlite3/SENDORA_PATCH.md).

Check what your system provides:

```sh
pkg-config --modversion sqlcipher   # must print 4.20.0
pkg-config --cflags --libs sqlcipher
```

There are three ways to get it.

### Option A: a package manager

Use your platform's package if it provides **exactly 4.20.0**. If `sqlcipher.pc` is not in the default search path, set `PKG_CONFIG_PATH` to its directory. On macOS with Homebrew, for example:

```sh
brew install sqlcipher
export PKG_CONFIG_PATH="$(brew --prefix sqlcipher)/lib/pkgconfig"
pkg-config --modversion sqlcipher
```

If the version is not 4.20.0, use option B or C.

### Option B: build SQLCipher from source (Linux)

These are the steps the [`Dockerfile`](https://github.com/sendora-app/sendora/blob/main/Dockerfile) uses (Debian/Ubuntu package names). The library gets its own names (`libsqlcipher`, header directory `include/sqlcipher`, `sqlcipher.pc`) so it can never be mixed up with a system SQLite.

```sh
sudo apt-get install -y build-essential ca-certificates curl libssl-dev pkg-config tcl

mkdir -p /tmp/sqlcipher-download /tmp/sqlcipher-source /tmp/sqlcipher-build
curl -fL --retry 3 https://github.com/sqlcipher/sqlcipher/archive/refs/tags/v4.20.0.tar.gz \
  -o /tmp/sqlcipher-download/source.tar.gz
printf '%s  %s\n' '38705f51b61ac0636a5fd064f9a77fafabc7227b2aa2513f1b14c8bb1102affc' \
  /tmp/sqlcipher-download/source.tar.gz | sha256sum -c -
tar -xzf /tmp/sqlcipher-download/source.tar.gz --strip-components=1 -C /tmp/sqlcipher-source

cd /tmp/sqlcipher-build
SQLCIPHER_CFLAGS="-O2 -DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2 -DSQLITE_THREADSAFE=1 -DSQLITE_EXTRA_INIT=sqlcipher_extra_init -DSQLITE_EXTRA_SHUTDOWN=sqlcipher_extra_shutdown"
/tmp/sqlcipher-source/configure --disable-tcl --with-tempstore=yes \
  CFLAGS="$SQLCIPHER_CFLAGS" LDFLAGS="-lcrypto"
make -j"$(nproc)" sqlite3.c shell.c
cc $SQLCIPHER_CFLAGS -fPIC -shared -Wl,-soname,libsqlcipher.so.0 \
  -o libsqlcipher.so.0 sqlite3.c -lcrypto -lm -ldl -lpthread

sudo install -d /usr/local/lib/pkgconfig /usr/local/include/sqlcipher
sudo install -m 0755 libsqlcipher.so.0 /usr/local/lib/
sudo ln -s libsqlcipher.so.0 /usr/local/lib/libsqlcipher.so
sudo install -m 0644 sqlite3.h sqlite3ext.h /usr/local/include/sqlcipher/
printf '%s\n' 'prefix=/usr/local' 'libdir=${prefix}/lib' 'includedir=${prefix}/include/sqlcipher' \
  'Name: SQLCipher' 'Description: SQLCipher encrypted database engine' 'Version: 4.20.0' \
  'Libs: -L${libdir} -lsqlcipher' 'Libs.private: -lcrypto -lm -ldl -lpthread' \
  'Cflags: -I${includedir}' | sudo tee /usr/local/lib/pkgconfig/sqlcipher.pc >/dev/null
sudo ldconfig

# Optional: the sqlcipher shell, and a version check
sudo cc $SQLCIPHER_CFLAGS -I. -o /usr/local/bin/sqlcipher shell.c \
  -L/usr/local/lib -lsqlcipher -lcrypto -lm -ldl -lpthread
sqlcipher :memory: 'PRAGMA cipher_version;'    # expect 4.20.0 ...
```

The SHA-256 check pins the exact source archive; do not skip it.

### Option C: build inside the Dockerfile's SQLCipher stage

The `sqlcipher` stage of the Dockerfile is a complete Go 1.27.4 + SQLCipher 4.20.0 toolchain. CI runs its tests in it, and you can build with it too:

```sh
docker build --target sqlcipher -t sendora-sqlcipher .
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/src -w /src \
  -e CGO_ENABLED=1 -e HOME=/tmp -e GOCACHE=/tmp/gocache -e GOMODCACHE=/tmp/gomod -e GOFLAGS=-buildvcs=false \
  sendora-sqlcipher sh -c 'go build -trimpath -o sendora . && ln -sf sendora sendora-db'
```

Build the frontend first (next section). The resulting binaries link against `libsqlcipher.so.0` in `/usr/local/lib`, so they run in that container or on a Debian 13 (trixie)-compatible system with the same library installed (option B). The [Docker image](Docker-Deployment#the-image) is the ready-made result of this route.

---

## Get the source

```sh
git clone https://github.com/sendora-app/sendora.git
cd sendora
```

---

## Build the frontend and the backend

The frontend must be built **before** compiling or running the root Go package: `main.go` embeds `web/dist` at compile time, and the build fails without it.

```sh
export CGO_ENABLED=1
# export PKG_CONFIG_PATH=...   # if sqlcipher.pc is not in the default search path

npm --prefix web ci
npm --prefix web run build          # creates web/dist

go build -trimpath -o sendora .
ln -sf sendora sendora-db          # optional: the offline tool is also "./sendora db"
```

- There is **one binary**: the offline tool is part of `sendora` and runs as `sendora db <command>`, or as `sendora-db <command>` when started through a link of that name (the image installs `/usr/local/bin/sendora-db` → `/sendora`). `sendora` and `sendora-db` in the repository root are git-ignored, as are `web/dist/` and `web/node_modules/`.
- To embed a version number (shown in the footer to signed-in users and to administrators under Statistics; otherwise `dev`), add `-ldflags "-X main.version=0.3.0"`. The release image uses `-ldflags "-s -w -X main.version=${VERSION} -X main.revision=${REVISION} -X main.sourceURL=${SOURCE_URL}"`.
- Every page shows "Powered by Sendora" with a **Source code** link to the source of the running version (by default the release tag in `https://github.com/sendora-app/sendora`). A fork or modified build must point it at its own source with `-X main.sourceURL=...` or `SENDORA_SOURCE_URL` at run time, as the AGPL-3.0-or-later license requires ([configuration](https://github.com/sendora-app/sendora/blob/main/docs/configuration.md)).
- Frontend changes require a new frontend build **and** recompiling the executable, because the files are embedded.
- The Go executable is dynamically linked against SQLCipher; it is not a static binary.

---

## Create the database key

Sendora needs an external **32-byte key** that encrypts the database (SQLCipher) and wraps the keys of the per-column encryption and of the stored share files ([Encryption](Encryption)). Create it **once**, outside the repository and outside the data folder:

```sh
mkdir -p "$HOME/.config/sendora"
chmod 700 "$HOME/.config/sendora"
# Run keygen only once; it refuses to replace an existing file.
./sendora-db keygen -key-file "$HOME/.config/sendora/database.key"
```

or, with OpenSSL:

```sh
(umask 077; set -C; openssl rand 32 > "$HOME/.config/sendora/database.key")
```

- The key is exactly **32 random raw bytes**: not hex, not base64, not a password, no newline.
- Back it up to protected off-host storage **now**. Losing it makes the database, all its backups and the encrypted share files unrecoverable. Never regenerate it for an existing database.
- At start the key file must be a regular file **without group-write or world permissions**, owned by **root or the user running Sendora**. `keygen` creates it with mode 0600.

---

## First start

```sh
export SENDORA_DB_KEY_FILE="$HOME/.config/sendora/database.key"
# New database only; keep first-run setup private.
SENDORA_DB_INITIALIZE=true ./sendora
```

This starts the default **single-tenant** flavour. `SENDORA_FLAVOUR=multi` selects multi-tenant mode ([Multi-tenant](Multi-Tenant)); the Cluster flavour needs PostgreSQL and Kubernetes ([Choosing a flavour](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md)). A new database gets its own control log and column-encryption keys at the first start, and both are verified at every start.

1. The terminal shows a line `first-run setup code: XXXX-XXXX-XXXX (enter it on the setup page; it changes on every restart until setup is done)`.
2. Open http://127.0.0.1:8080, enter that code and create the administrator account (local passwords must be 8–72 bytes).
3. Stop the server and restart without initialization:

   ```sh
   SENDORA_DB_INITIALIZE=false ./sendora
   ```

Rules:

- `SENDORA_DB_INITIALIZE=true` only permits creating a **new** encrypted database. Without it a missing database stops start-up (`database missing; explicit initialization required`). It never converts, overwrites or imports an existing database.
- For an existing encrypted installation, reuse its key and keep initialization `false`.
- An existing plaintext database is refused (`plaintext database requires offline SQLCipher migration`); see [Migrating a plaintext database](#migrating-a-plaintext-database-to-sqlcipher).
- Instead of the generated setup code you may set `SENDORA_SETUP_CODE` (at least 16 characters, not one repeated character or a sequential run; otherwise it is ignored and a generated code is used, with a log line).
- Every `go run` example below also requires the exported key path and the SQLCipher/CGO setup. None of them bypasses the key or initialization checks.

---

## Running locally

Alternatively, after building the frontend:

```sh
go run .
```

| Variable | Default outside containers | Note |
|---|---|---|
| `HOST` | `127.0.0.1` | The container image uses `0.0.0.0` |
| `PORT` | `8080` | |
| `DATA_DIR` | `./data` | **Relative to the working directory** of the process |
| `APP_URL` | (empty) | Falls back to the `application_url` admin setting, then to the request's own address |

All settings and variables: [Configuration](Configuration).

### The data directory

- `./data` is resolved against the current working directory. Run from a consistent directory: changing it can select a new, empty database and break relative paths.
- For a new installation, an explicit absolute `DATA_DIR` avoids depending on the working directory.
- Do not change an existing installation's path convention without a migration plan.

### Another port

```sh
HOST=127.0.0.1 PORT=9090 go run .
```

This still uses the same default `./data`. **Never run it at the same time as another process using that directory**: different ports do not make shared storage safe. Sendora is single-instance per data directory.

---

## Frontend development with hot reload

First build `web/dist` once (the backend embeds it), then run in two terminals from the project root:

```sh
# Terminal 1: align origin checks with the Vite browser origin.
APP_URL=http://localhost:5173 go run .

# Terminal 2
npm --prefix web run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Browse to **http://localhost:5173**.

- `web/vite.config.js` proxies `/api` to `http://localhost:8080`. If the backend uses another port (for example 9090), change the proxy target explicitly; setting `PORT` alone does not update it.
- Match `APP_URL` to the actual browser origin, since unsafe cross-origin requests are rejected.
- Do not expose Vite or the development HTTP server directly to the internet.

More on the development workflow: [Development Setup](Development-Setup) and [Frontend Architecture](Frontend-Architecture).

---

## The offline tool sendora-db

`sendora-db` ([`internal/dbcli`](https://github.com/sendora-app/sendora/blob/main/internal/dbcli/main.go), part of the `sendora` binary: `sendora db <command>`, or `sendora-db <command>` through a link) performs explicit **offline** operations on a database file. It never replaces a live database, swaps files or restarts anything.

- Build it with the same SQLCipher/CGO environment as the server (see above). The Docker image also contains it as `/usr/local/bin/sendora-db`, for use in an isolated one-off container ([Docker](Docker-Deployment#offline-maintenance-with-sendora-db), [Kubernetes](Kubernetes-Deployment#offline-maintenance-with-sendora-db)).
- **Stop Sendora before using it** on application storage. Do not run it against a database that a running server uses.
- Output files must **not exist yet**; the tool refuses to overwrite and creates them with mode 0600.

### Usage

```text
sendora-db keygen|shamir-split|shamir-combine|kek-generate|tenant-unlock|migrate|backup|upgrade-encryption|rotate-key|retire-key|files-reencrypt|snapshot-plaintext|verify|verify-files|audit-verify|mfa-reset|tenant-import|storage-migrate|platform-admin-reset|cluster-check [flags]
```

| Flag | Meaning | Default |
|---|---|---|
| `-source` | database file to read (`sendora.db` in the data directory) | none |
| `-destination` | new output file; must not exist | none |
| `-key-file` | the external 32-byte key file | value of `SENDORA_DB_KEY_FILE` |
| `-plaintext` | for `verify` only: the source is a legacy unencrypted database | `false` |
| `-user` | for `mfa-reset`: the username | none |
| `-data-dir` | the data directory that holds `shares/` (`verify-files`, `upgrade-encryption`, `rotate-key`, `retire-key`, `files-reencrypt`, `storage-migrate`); the installation's `DATA_DIR` for `tenant-import`, `platform-admin-reset` and `upgrade-encryption -platform` | directory of `-source` |
| `-json` | for `verify-files` (JSON Lines) and `audit-verify` (one JSON object) | `false` |
| `-names` | for `verify-files`: also print share and file names (sensitive) | `false` |
| `-all` | for `verify-files`: list every row, not only problems | `false` |
| `-progress` | for `verify-files`: progress on stderr | only when stderr is a terminal |
| `-dry-run` | for `storage-migrate`: only print the target and the number of files | `false` |
| `-tenant` | multi-tenant: operate on this tenant's database; the key is derived from `-key-file` (the master key) | none |
| `-legacy-root` | multi-tenant: the tenant was imported from a single-tenant installation, its files and audit chain use the old key (with `-source-key-file` for a tenant copied with `-from`) | `false` |
| `-platform` | for `upgrade-encryption`: convert the platform database of the multi-tenant installation in `-data-dir` | `false` |
| `-purpose` | for `rotate-key` and `retire-key`: `data`, `files`, `index`, `secrets` or `audit-enc` | none (`files` for `files-reencrypt`) |
| `-version` | for `retire-key`: the decrypt-only key version to retire | none |
| `-slug`, `-name` | for `tenant-import`: subdomain and display name of the new tenant | none, the subdomain |
| `-source-key-file` | for `tenant-import`: key of the single-tenant database when it differs from `-key-file` | none |
| `-from` | for `tenant-import`: copy the single-tenant `DATA_DIR` at this path (another host; only read) | none |
| `-custom-domain` | for `tenant-import`: the old host name, added as a verified custom domain | none |
| `-abort` | for `tenant-import`: undo an unfinished conversion | `false` |
| `-mfa`, `-password` | for `platform-admin-reset`: remove the authenticator, set a temporary password | `false` |

`shamir-split`, `shamir-combine`, `kek-generate`, `tenant-unlock` and `cluster-check` have their own flags (see the commands below). Flags come after the command. Positional arguments are rejected (`unexpected arguments`). On error the tool prints the message to standard error and exits with status 1.

The key file is checked exactly as by the server: a regular file without group-write or world permissions, owned by root or by the user running the tool, 32 bytes. A key mounted `root:10001` with mode 0440 for the container is therefore only readable as root or UID 10001 (use `sudo` on the host).

### Commands

| Command | Needs | What it does | Prints |
|---|---|---|---|
| `keygen` | `-key-file` | Creates a new 32-byte random key file (mode 0600). Refuses to overwrite an existing file. Use a path outside the data volume and the source tree. | `Key created. Keep a separate protected recovery copy; losing the key makes the database unrecoverable.` |
| `backup` | `-source`, `-destination`, key | Checks the encrypted source (cipher and SQLite integrity), writes a consistent **encrypted** copy with the **same key** (`sqlcipher_export`) and verifies that schema and contents match and that the copy is encrypted. | `Encrypted backup verified. Preserve the external key separately.` |
| `verify` | `-source`, key (or `-plaintext`) | Runs cipher integrity (encrypted only), SQLite integrity and foreign-key checks, then prints row counts as JSON. | e.g. `{"files":12,"shares":4,"upload_sessions":0,"users":3}` |
| `upgrade-encryption` | `-source`, key, optional `-data-dir`, `-tenant`, `-legacy-root`; or `-platform -data-dir` | Converts a **0.2 database** to per-column encryption in place: first writes a verified safety copy `<database>.pre-column-encryption-<timestamp>`, then creates the control log and keys and encrypts the plaintext values. With `-platform`: the platform database of a multi-tenant installation. A failed conversion leaves the database unchanged. | the number of values encrypted and the path of the safety copy |
| `rotate-key` | `-source`, `-data-dir`, key, `-purpose` | Creates the next version of a key and runs the re-encryption to completion (safety copy first). Offline counterpart of Admin → Keys. The `audit-mac` key cannot be rotated. | progress and a summary |
| `retire-key` | `-source`, `-data-dir`, key, `-purpose`, `-version` | Retires a decrypt-only key version that nothing uses any more. | a summary |
| `files-reencrypt` | `-source`, `-data-dir`, key | Rewrites stored files that are not under the active `files` key, including files written by 0.2. Back up the data directory first. | progress and a summary |
| `shamir-split` | `-key-file`, optional `-threshold` (3), `-shares` (5) | Prints Shamir shares of a 32-byte key file for offline custody. | the shares |
| `shamir-combine` | `-destination`, `-shares a,b,c` | Rebuilds a key file from enough shares. | |
| `kek-generate`, `tenant-unlock`, `cluster-check` | | Cluster flavour only: generate a tenant-managed key, present it to the controllers after a restart, and test a CloudNativePG cluster against the prerequisites. See [ENCRYPTION.md](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md#offline-commands) and the [Cluster quickstart](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md). | |
| `snapshot-plaintext` | `-source`, `-destination` | Makes a verified standalone copy of a **legacy plaintext** database (integrity check, content digest before and after). No key needed. Used as rollback point before migration. | `Verified standalone plaintext rollback snapshot created; protect it as sensitive data.` |
| `migrate` | `-source`, `-destination`, key | Exports a **plaintext** database into a new **encrypted** database with the key, verifying schema and content equivalence, integrity and encryption. The source is unchanged. | `Encrypted export verified. Source unchanged; no replacement or restart performed.` |
| `verify-files` | `-source`, key | Checks every stored share file against its database row: header, size, file ID, every chunk tag and the SHA-256; lists files on disk without a row. Reads only. Statuses: `ok`, `plain-legacy`, `legacy-key` (written by 0.2, waiting for `files-reencrypt`), `bad-header`, `size-mismatch`, `id-mismatch`, `tag-fail@chunkN`, `sha-mismatch`, `missing`. Exit status 1 on any problem or orphan. | only problems and a summary line (row IDs and path hashes, no names unless `-names`) |
| `audit-verify` | `-source`, key | Verifies the whole tamper-evident audit chain offline. Exit status 1 on a break. | `Audit chain verified: N records, last seq N, checkpoint seq N.` or `Audit chain BROKEN at seq N (reason).` |
| `mfa-reset` | `-source`, `-user`, key | For the named (non-guest) user, case-insensitive: removes all TOTP authenticators, recovery codes and passkeys/security keys, signs out all sessions (refresh tokens), and clears login failures and lockout. Writes to the database. Not audited. | `All multi-factor factors and sessions of the user were removed. Stop the application before running this offline step.` |
| `storage-migrate` | `-source`, key, optional `-data-dir`, `-dry-run` | Copies every file that is not in the configured storage location to it, verifies each copy completely, switches the record and deletes the source. The target is the storage configuration in the database, overridden by the `SENDORA_STORAGE_*` variables. Audited (actor `sendora-db`). See [Storage backends](Storage-Backends#migration). | progress and a summary; exit status 1 when a file failed |
| `tenant-import` | `-data-dir`, `-key-file`, `-slug`, optional `-name`, `-source-key-file`, `-from`, `-custom-domain`, `-abort` | Converts a single-tenant data directory into a tenant of a multi-tenant installation, or copies one from another host with `-from`. Verified, resumable, abortable, audited. See [Multi-tenant](Multi-Tenant#tenant-import). | the steps and the new tenant ID |
| `platform-admin-reset` | `-data-dir`, `-key-file`, `-user`, `-mfa` and/or `-password` | Multi-tenant: removes a platform administrator's authenticator and/or sets a temporary password (printed once), unlocks the account and ends its sessions. Audited as `platform_admin_offline_reset`. | the temporary password, when requested |

Other error messages: `source is required`, `destination is required`, `user is required`, `key-file is required; use a path outside the data volume and source tree`, `unknown command`, plus the key file errors listed under [Troubleshooting](#troubleshooting).

### Examples

Offline verified backup and check (Sendora stopped):

```sh
sendora-db backup \
  -source /srv/sendora/data/sendora.db \
  -destination /srv/sendora-recovery/pre-upgrade.db \
  -key-file /run/secrets/sendora/database.key
sendora-db verify \
  -source /srv/sendora-recovery/pre-upgrade.db \
  -key-file /run/secrets/sendora/database.key
```

Protect the recovery directory and keep the key separately. A database backup does **not** contain shared files, upload parts or branding images; see [Upgrades and Backups](Upgrades-and-Backups) for full backups.

Recover a locked-out administrator when no other administrator can reset their MFA (Sendora stopped):

```sh
sendora-db mfa-reset -source /srv/sendora/data/sendora.db \
  -key-file /run/secrets/sendora/database.key -user admin
```

Administrators can request an MFA reset for other users in the web interface (Users → reset MFA; the user confirms through an emailed link); the tool is for when that is impossible, for example without a verified address.

Convert a 0.2 database and its stored files after a full backup (Sendora stopped; [upgrade notes](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md#upgrading-from-02-to-03)):

```sh
sendora-db upgrade-encryption -source /srv/sendora/data/sendora.db \
  -data-dir /srv/sendora/data -key-file /run/secrets/sendora/database.key
sendora-db files-reencrypt -source /srv/sendora/data/sendora.db \
  -data-dir /srv/sendora/data -key-file /run/secrets/sendora/database.key
```

For multi-tenant, first `upgrade-encryption -platform -data-dir <DATA_DIR>`, then per tenant both commands with `-source <DATA_DIR>/tenants/<id>/sendora.db -data-dir <DATA_DIR>/tenants/<id> -tenant <id>`, all with the master key.

Check stored files and the audit log of a stopped instance:

```sh
sendora-db verify-files -source /srv/sendora/data/sendora.db \
  -key-file /run/secrets/sendora/database.key
sendora-db audit-verify -source /srv/sendora/data/sendora.db \
  -key-file /run/secrets/sendora/database.key
```

---

## Migrating a plaintext database to SQLCipher

Older Sendora versions stored the database unencrypted. Start-up rejects an existing plaintext database, a wrong or missing key, and unreadable databases **without converting or replacing them**. `SENDORA_DB_INITIALIZE=true` is **not** a migration option. Migrate offline:

1. **Stop** the source service, disable automatic restarts and confirm every process using its database has exited.
   Keep an **untouched full offline backup** of the entire data directory, including any `-wal`/`-shm` files, shared files and deployment secrets. Work on an offline copy, never on the only original.
2. Create the new external key if needed (see [Create the database key](#create-the-database-key)) and back it up separately. Export only its **path** as `SENDORA_DB_KEY_FILE`. Keep the source database and choose output paths that do not exist.
3. Create a verified plaintext rollback snapshot, then a separate encrypted export, and verify both. The paths refer to your isolated offline work directory:

   ```sh
   export SENDORA_DB_KEY_FILE="$HOME/.config/sendora/database.key"
   sendora-db snapshot-plaintext \
     -source /srv/sendora-offline/sendora.db \
     -destination /srv/sendora-offline/rollback-plaintext.db
   sendora-db migrate \
     -source /srv/sendora-offline/rollback-plaintext.db \
     -destination /srv/sendora-offline/encrypted-export.db
   sendora-db verify -plaintext -source /srv/sendora-offline/rollback-plaintext.db
   sendora-db verify -source /srv/sendora-offline/encrypted-export.db
   ```

   The tool uses SQLCipher's keyed export, verifies schema and content equivalence, checks database and cipher integrity and refuses to overwrite files. It is **export-only**: it does not replace the source, swap database files or restart the application. The plaintext rollback snapshot is sensitive data; protect it and the original full backup.
4. Perform the cutover manually, still offline:
   - Use the verified encrypted export as the destination `sendora.db`, together with the matching file storage, owned by the service user (UID 10001 in containers).
   - **Never pair the exported database with old `-wal`/`-shm` files**; remove those from the destination.
   - Keep the original database and its sidecar files for rollback rather than overwriting your only copy.
   - Shared files are found under `DATA_DIR/shares/<share id>/` by the base name recorded for each file, so keep every share folder intact when you move storage.
5. Start **exactly one** destination instance with the new key and `SENDORA_DB_INITIALIZE=false`. Test accounts, metadata, old single-file and ZIP downloads, settings and encrypted backup recovery before retiring the source.

Keep the protected plaintext rollback, the full backup and the separate key backup until your retention policy deliberately retires them. Old plaintext database backups in `backups/` are not encrypted or removed by the migration; protect and retire them deliberately once verified recovery copies exist.

---

## Tests and verification

After setting up SQLCipher 4.20.0 and `PKG_CONFIG_PATH` as described above, run from the project root:

```sh
export CGO_ENABLED=1
npm --prefix web ci
npm --prefix web run build
go vet ./...
go test -race ./... -cover -timeout 40m   # the app package takes 10-20 minutes with -race
node --test web/src/*.test.mjs
```

- There is no `npm test` script; the JavaScript tests use Node's built-in test runner directly.
- Go tests use temporary data directories, never a running instance's `./data`.
- `-race` requires a platform and toolchain that support Go's race detector (including its native compiler requirements).
- Do **not** run the Go tests as root: some tests rely on file permissions being enforced.
- Without a local SQLCipher, run the Go checks inside the Dockerfile's SQLCipher stage exactly as CI does:

  ```sh
  docker build --target sqlcipher -t sendora-sqlcipher .
  docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/src -w /src \
    -e CGO_ENABLED=1 -e HOME=/tmp -e GOCACHE=/tmp/gocache -e GOMODCACHE=/tmp/gomod -e GOFLAGS=-buildvcs=false \
    sendora-sqlcipher sh -c 'go vet ./... && go test -race -count=1 -timeout 40m ./...'
  ```

### What the tests cover

**Go tests**: authentication and permissions, resumable uploads, share lifecycle, editing and download limits, share password policy, preview headers and Range handling, open upload links (including concurrency), the tamper-evident audit log (chain, tampering, retention, exports, forwarding), the route access matrix, step-up, sessions, password screening and rotation, GDPR export and erasure, external-only login protections, invitations, settings, branding and themes, database backups, imports and migrations, email flows, localisation and queue behaviour, security regressions, simulated Entra/OIDC checks, MFA, upload tampering, file format v2 and its test vectors, ZIP digests and bounded snapshot behaviour, column encryption, blind indexes and key rotation, flavour selection, and a conformance suite that runs the same repository contract tests against the database adapters.

**JavaScript tests** (`web/src/*.test.mjs`): SHA-256 vectors and cancellation, verified-download behaviour with browser API mocks, exact GB conversion and display (quota), the share password policy helper, the built-in QR encoder (structure, Reed–Solomon checks and capacity), plus database import, i18n and UI language, idle logout, MFA, theme bundles and upload selection helpers. The QR encoder was additionally decoded with Apple's Vision framework during development; that check is not part of the automated suite.

### Limits

These are automated implementation checks, not a penetration test or a complete browser end-to-end suite. A frontend build is not proof of real-browser behaviour. Test supported browsers, large-file transfers, reverse-proxy settings, SMTP delivery, real Entra/provider sign-in, permissions and disaster recovery in your own deployment. The presence of these commands implies no test results. More: [Testing](Testing) and [CI and Releases](CI-and-Releases).

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Build error about `web/dist` / `pattern all:web/dist: no matching files found` | Build the frontend first: `npm --prefix web run build` |
| `Package sqlcipher was not found in the pkg-config search path` | SQLCipher not installed or `PKG_CONFIG_PATH` not set |
| `cgo: C compiler ... not found` or a pure-Go build | Install a C compiler and set `CGO_ENABLED=1` |
| Build refused with `-tags libsqlite3` | Not supported; build without that tag |
| `required SQLCipher 4.20.0 engine unavailable` | The linked or loaded library is not SQLCipher 4.20.0 (check `pkg-config --modversion sqlcipher` and which `libsqlcipher` the runtime linker finds) |
| `SENDORA_DB_KEY_FILE is required` | Export the key path |
| `database key file cannot be opened` | Wrong path, or the file is not readable by your user |
| `database key must be a restricted regular file` | The key has group-write or world permissions: `chmod 600` |
| `database key file owner is not trusted` | The key is owned neither by root nor by your user |
| `database key file must contain exactly 32 raw bytes` | Hex/base64 text or a trailing newline; create it with `sendora-db keygen` or `openssl rand 32` |
| `database missing; explicit initialization required` | New data directory (or a different working directory than before). For a new installation start once with `SENDORA_DB_INITIALIZE=true`. |
| `database cannot be read with supplied key` | Wrong key for this database |
| `plaintext database requires offline SQLCipher migration` | See [Migrating a plaintext database](#migrating-a-plaintext-database-to-sqlcipher) |
| `the database holds plaintext in columns that must be encrypted ...; run: sendora-db upgrade-encryption` | A 0.2 database: convert it with `sendora-db upgrade-encryption` ([example](#examples)) |
| `JWT_SECRET must be at least 32 characters` / `JWT_SECRET is too predictable` | Unset `JWT_SECRET` (a secret is then generated) or use a long random value (`openssl rand -hex 32`) |
| Setup page asks for a code | The `first-run setup code` line in the server output |
| Sign-in fails with Vite | `APP_URL` does not match `http://localhost:5173` |

More: [Troubleshooting](Troubleshooting).

---

**See also:** [Docker Deployment](Docker-Deployment) · [Kubernetes Deployment](Kubernetes-Deployment) · [Configuration](Configuration) · [Development Setup](Development-Setup) · [Upgrades and Backups](Upgrades-and-Backups)
