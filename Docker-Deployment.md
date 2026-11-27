Running Sendora with Docker and Docker Compose in depth: the image, the ready-made Compose files, Linux ownership, HTTPS reverse proxies (Caddy and nginx), settings, upgrades and backups.

> [!IMPORTANT]
> Run **exactly one Sendora container per data directory**. Multiple live instances, shared SQLite mounts and replica scaling are not supported: startup recovery and background jobs assume exclusive use, and upload and integrity locks are process-local. Several replicas are only possible with the **Cluster** flavour (PostgreSQL on Kubernetes, preview), not with Docker.

**Contents**

1. [Ways to run Sendora with Docker](#ways-to-run-sendora-with-docker)
2. [The image](#the-image)
3. [Database key and data folder](#database-key-and-data-folder)
4. [Linux bind-mount ownership](#linux-bind-mount-ownership)
5. [Docker Compose with the published image](#docker-compose-with-the-published-image)
6. [Public server with automatic HTTPS (Caddy override)](#public-server-with-automatic-https-caddy-override)
7. [Settings](#settings)
8. [Running behind an HTTPS reverse proxy](#running-behind-an-https-reverse-proxy)
9. [Compose file that builds from source](#compose-file-that-builds-from-source)
10. [Single docker run](#single-docker-run)
11. [Upgrades](#upgrades)
12. [Backups](#backups)
13. [Offline maintenance with sendora-db](#offline-maintenance-with-sendora-db)
14. [Troubleshooting](#troubleshooting)

---

## Ways to run Sendora with Docker

| Option | Files | For |
|---|---|---|
| Compose with the **published image** (recommended) | [`deploy/compose/`](https://github.com/sendora-app/sendora/tree/main/deploy/compose) | A lasting setup on a server, optionally with automatic HTTPS. Nothing is built locally. |
| Compose that **builds from source** | [`docker-compose.yml`](https://github.com/sendora-app/sendora/blob/main/docker-compose.yml) in the repository root | Building the image yourself from a clone |
| A single `docker run` | none | Trying Sendora on your own machine; see also [Installation-Docker](Installation-Docker) |

For Kubernetes see [Kubernetes Deployment](Kubernetes-Deployment).

One image runs all three flavours ([Choosing a flavour](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md)). With Docker you run one of the two Community flavours: **single-tenant** (the default, everything on this page) or **multi-tenant** (`SENDORA_FLAVOUR=multi`, see [Multi-tenant](Multi-Tenant)). The **Cluster** flavour (`SENDORA_FLAVOUR=cluster`, preview) needs Kubernetes and PostgreSQL and is not run with Docker or Compose. Without `SENDORA_FLAVOUR` the mode is detected from the data directory.

---

## The image

The image is built by the multi-stage [`Dockerfile`](https://github.com/sendora-app/sendora/blob/main/Dockerfile) and published as `ghcr.io/sendora-app/sendora:<version>` for `linux/amd64` and `linux/arm64` (see [Releases and images](Kubernetes-Deployment#releases-and-images)).

### Build stages

| Stage | Base | What it does |
|---|---|---|
| `web` | `node:26-alpine` (pinned by digest, always built on the build platform) | `npm ci` and `npm run build` of the Vue frontend (`web/dist`) |
| `sqlcipher` | `golang:1.27-trixie` (Go 1.27.4, pinned by digest) | Downloads **official SQLCipher 4.20.0 source** from `https://github.com/sqlcipher/sqlcipher/archive/refs/tags/v4.20.0.tar.gz`, checks SHA-256 `38705f51b61ac0636a5fd064f9a77fafabc7227b2aa2513f1b14c8bb1102affc`, builds it with OpenSSL as `libsqlcipher.so.0` with its own header directory and `sqlcipher.pc`, builds the `sqlcipher` command-line shell (used only during the build), and checks `PRAGMA cipher_version` is `4.20.0` |
| `build` | the `sqlcipher` stage | Compiles with CGO: `/sendora`, with the build arguments `VERSION` (default `0.3.0-dev`; release images set the release), `REVISION` and `SOURCE_URL` passed as `-X main.version`, `main.revision` and `main.sourceURL`. Then checks with `ldd` that it links `libsqlcipher.so.0` and no system `libsqlite3`. There is one binary: the runtime image installs `/usr/local/bin/sendora-db` and `/sendora-db` as links to `/sendora`, so `sendora-db <command>` works |
| runtime | `debian:trixie-slim` (pinned by digest) | The final image, below |

Base images are pinned by digest (the tag stays for readability); Dependabot proposes updates. The build and the runtime use Debian 13 "trixie": Debian 12 "bookworm" left regular security support in July 2026.

The SQLCipher library gets its own names (library, header directory, pkg-config name) so it can never be mixed up with a system SQLite. The application also checks the engine version every time it opens a database and refuses any other engine.

### What the runtime image contains

| Item | Details |
|---|---|
| Base | Debian 13 "trixie" slim |
| Packages | `ca-certificates`, `tzdata` (time zones), `libssl3t64` (OpenSSL 3). No `wget` or `curl`: the health check is built into Sendora |
| Privileges | No setuid or setgid programs (removed and checked at build time) |
| SQLCipher | `/usr/local/lib/libsqlcipher.so*` only; the `sqlcipher` shell is not in the runtime image. Sendora checks the engine version at every start and logs it |
| Sendora | `/sendora` (entry point). The Go executable is dynamically linked, **not static**. |
| Offline tool | `/usr/local/bin/sendora-db`, a link to `/sendora` (see [Installation from Source](Installation-From-Source#the-offline-tool-sendora-db)) |
| User | `app`, **UID/GID 10001**; the container runs as `10001:10001` |
| Data | `/data`, owned by `app`, declared as a `VOLUME` |
| Licences | `/usr/share/licenses/sendora/` (`LICENSE`, `NOTICE`, `LICENSE-ADDITIONAL-TERMS.md`, `TRADEMARKS.md`), `/usr/share/licenses/sqlcipher/LICENSE.md` |
| Port | `EXPOSE 8080` |
| Labels | OCI labels `org.opencontainers.image.title`, `description`, `source`, `url`, `licenses` (`AGPL-3.0-or-later`), `version` and `revision` |

Environment defaults set in the image:

| Variable | Value | Note |
|---|---|---|
| `DATA_DIR` | `/data` | |
| `PORT` | `8080` | |
| `HOST` | `0.0.0.0` | Outside the image the default is `127.0.0.1` |
| `SENDORA_DB_INITIALIZE` | `false` | Set `true` only for the very first start |

### Health check

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 CMD ["/sendora", "healthcheck"]
```

- `sendora healthcheck` requests `http://127.0.0.1:$PORT/api/health` with a 2-second timeout and exits non-zero on failure. The start period covers a first start or an integrity check of a large database.

- `/api/health` answers `{"status":"ok"}`. It reports **process health only**: not storage state, SMTP readiness or the HTTPS route. It shows no version number (the running version is shown in the footer to signed-in users and to administrators under Statistics).
- The check follows the container's `PORT`. If you change it, also change the published port and the proxy upstream. Changing only the **host** side of a port mapping needs none of that.
- `GET /api/health/ready` (no authentication) is the readiness check: `200` or `503` with checks for `database`, `audit_log`, `disk` (256 MiB free), `backup` (newest backup at most 48 hours old while backups are on) and `audit_chain`. See [Configuration](Configuration) for details and for the optional Prometheus metrics at `GET /api/metrics` (off unless `SENDORA_METRICS_TOKEN_FILE` names a token file).

### Building the image yourself

```sh
docker build --build-arg VERSION=0.3.0 --build-arg REVISION=$(git rev-parse HEAD) -t registry.example.com/sendora:0.3.0 .
```

Building needs network access for the base images, npm packages, Go modules and the SQLCipher source. The footer's **Source code** link points at the release tag `v${VERSION}`; a fork or modified build must point it at its own source with `--build-arg SOURCE_URL=...` (or `SENDORA_SOURCE_URL` at run time), as the AGPL requires ([configuration](https://github.com/sendora-app/sendora/blob/main/docs/configuration.md)).

---

## Database key and data folder

Sendora encrypts its database with an external key (SQLCipher), and the keys for per-column encryption and for the stored share files are wrapped by a key derived from it ([Encryption](Encryption)). In multi-tenant mode it is the master key from which every tenant's keys are derived. Create it **once** and back it up immediately (password manager or other protected off-site storage):

```sh
(umask 077; set -C; openssl rand 32 > database.key)
mkdir -p data
```

On Windows this does not work: see [Installation: Docker](Installation-Docker#windows-powershell).

- It must be exactly **32 random raw bytes**: not hex, base64, a password, or text with a newline. The command refuses to overwrite an existing file.
- Losing it makes the database, **all backups** and the encrypted share files unreadable. Never regenerate it for an existing database.
- Keep it outside the data folder and outside any Git repository. `.env`, `sendora.env`, `database.key`, `*.key` and `data/` are git-ignored in `deploy/compose/`.

At start, Sendora refuses the key file unless it is a regular file **without group-write or world permissions**, owned by **root or the container user (UID 10001)**, and exactly 32 bytes long.

---

## Linux bind-mount ownership

On **Linux**, bind mounts keep the host's ownership and modes. The container runs as UID/GID 10001 and must:

- **own** the data folder (Sendora changes it and its subfolders to mode 0700 and the database files to 0600 at every start, which requires ownership);
- **read** the key file, which must be owned by root or UID 10001.

```sh
sudo chown 10001:10001 data && sudo chmod 700 data
sudo chown root:10001 database.key && sudo chmod 0440 database.key
```

| Key file ownership | Mode | Accepted |
|---|---|---|
| `root:10001` | `0440` | yes (recommended above) |
| `10001:*` | `0400` or `0600` | yes |
| your own user (for example UID 1000) | any | **no**: "database key file owner is not trusted", even if readable |
| anything | group-writable or world-readable | **no**: "database key must be a restricted regular file" |

Notes:

- Compose's `secrets:` with `file:` mounts the host file directly. Compose's `uid`, `gid` and `mode` options **cannot remap** ownership of local-file secrets, so provision the host file correctly first.
- Restored data must be owned by UID 10001 too: `sudo chown -R 10001:10001 data`.
- Do **not** solve permission errors by making anything world-writable or by running the container as root.
- **Docker Desktop on macOS** maps file ownership itself, so the `chown` steps are usually not needed. Its file-sharing behaviour differs per version: if the container refuses the key, check the effective owner and mode inside the container, and arrange root or UID 10001 ownership; never relax permissions to world-readable.
- **Docker Desktop on Windows** shows files from a Windows folder to the container with the permissions `rwxrwxrwx`, and Sendora refuses such a key (`database key must be a restricted regular file`). Keep the key and the data in Docker volumes instead, as in [Installation: Docker](Installation-Docker#windows-powershell).

---

## Docker Compose with the published image

The folder [`deploy/compose/`](https://github.com/sendora-app/sendora/tree/main/deploy/compose) runs the published image `ghcr.io/sendora-app/sendora`. Nothing is built locally.

### Files

| File | Purpose |
|---|---|
| [`docker-compose.yml`](https://github.com/sendora-app/sendora/blob/main/deploy/compose/docker-compose.yml) | Sendora, reachable on this machine (default `http://localhost:8080`) |
| [`docker-compose.https.yml`](https://github.com/sendora-app/sendora/blob/main/deploy/compose/docker-compose.https.yml) | Optional override: Caddy in front with automatic HTTPS (Let's Encrypt) for a public server |
| [`Caddyfile`](https://github.com/sendora-app/sendora/blob/main/deploy/compose/Caddyfile) | Caddy configuration used by the HTTPS override |
| [`.env.example`](https://github.com/sendora-app/sendora/blob/main/deploy/compose/.env.example) | Compose variables: image version, port, domain, data and key location |
| [`sendora.env.example`](https://github.com/sendora-app/sendora/blob/main/deploy/compose/sendora.env.example) | Optional application settings (`SENDORA_<SETTING>`), read-only in the admin screen |

`.env`, `sendora.env`, `database.key` and `data/` are git-ignored: they hold your own configuration, secrets and data.

### Compose variables (`.env`)

| Variable | Default in `.env.example` | Meaning |
|---|---|---|
| `SENDORA_VERSION` | a release tag; set it to `0.3.0` | Image tag, a release without the `v`. **Required**; pin it, do not use `latest`. |
| `SENDORA_BIND` | `127.0.0.1` | Host address the port is published on |
| `SENDORA_PORT` | `8080` | Host port |
| `APP_URL` | `http://localhost:8080` | Public address (links, callbacks, origin checks, secure cookies) |
| `SENDORA_DOMAIN` | (commented) | Public DNS name, for the HTTPS override |
| `SENDORA_DATA_DIR` | `./data` | Host folder mounted at `/data` |
| `SENDORA_DB_KEY_HOST_FILE` | `./database.key` | Host key file, mounted as `/run/secrets/sendora_db_key` |
| `SENDORA_DB_INITIALIZE` | `false` | `true` only for the very first start |
| `TZ` | `Europe/Amsterdam` in the example (`UTC` if unset) | Time zone |

### What the service does

- Image `ghcr.io/sendora-app/sendora:${SENDORA_VERSION}`; `restart: unless-stopped`.
- Publishes `${SENDORA_BIND}:${SENDORA_PORT}` to container port 8080, so by default only **this machine** can reach it.
- Sets `APP_URL`, `SENDORA_DB_KEY_FILE=/run/secrets/sendora_db_key`, `SENDORA_DB_INITIALIZE` and `TZ`.
- Loads `sendora.env` if it exists (`required: false`).
- Mounts `${SENDORA_DATA_DIR}` at `/data` and the key as a Compose secret.
- Hardening: `read_only: true` root filesystem, a 1 GB `tmpfs` at `/tmp`, `no-new-privileges:true`, all capabilities dropped (`cap_drop: ALL`).
- Resource limits: `mem_limit: 1g`, `cpus: 2`, `pids_limit: 200`. Raise `mem_limit` for very large database imports or many parallel transfers.
- The image's built-in health check (`sendora healthcheck`) is used; no `healthcheck:` block is needed.

### First start

1. Copy the folder to the server and create your configuration:

   ```sh
   cp .env.example .env
   cp sendora.env.example sendora.env   # optional
   ```

   Set `SENDORA_VERSION` in `.env` to a released version (see the releases on GitHub). Pin it rather than using `latest`.

2. Create the database key and data folder ([above](#database-key-and-data-folder)) and, on **Linux**, set the [ownership](#linux-bind-mount-ownership):

   ```sh
   (umask 077; set -C; openssl rand 32 > database.key)
   mkdir -p data
   sudo chown 10001:10001 data && sudo chmod 700 data
   sudo chown root:10001 database.key && sudo chmod 0440 database.key
   ```

3. Start with database creation allowed and read the one-time setup code:

   ```sh
   SENDORA_DB_INITIALIZE=true docker compose up -d
   docker compose logs sendora | grep "setup code"
   ```

   The variable on the command line wins over the value in `.env`. The log line reads `first-run setup code: XXXX-XXXX-XXXX`; the code changes on every restart until setup is done. You can set your own with `SENDORA_SETUP_CODE` (at least 16 characters, not one repeated character or a sequential run) in `sendora.env`.

4. Open `APP_URL` (default http://localhost:8080), enter the code and create the administrator account. Do this before anyone else can reach the service.

5. Restart **without** the initialization switch. From now on `docker compose up -d` is enough:

   ```sh
   docker compose up -d --force-recreate
   ```

`SENDORA_DB_INITIALIZE=true` only permits creating a **new** encrypted database. It never converts, overwrites or imports an existing one; a missing key or database makes the container stop with an error.

---

## Public server with automatic HTTPS (Caddy override)

1. Point a DNS name (for example `files.example.com`) to the server.
2. Open ports **80** and **443** (TCP, and UDP 443 for HTTP/3).
3. Set `SENDORA_DOMAIN=files.example.com` in `.env`.
4. Start with both files:

   ```sh
   docker compose -f docker-compose.yml -f docker-compose.https.yml up -d
   ```

   Use the same `-f` flags for every later `docker compose` command (`logs`, `pull`, `stop`, ...).

What the override does:

| Change | Effect |
|---|---|
| `ports: !reset []` on Sendora | Sendora is no longer published on a host port; only Caddy can reach it |
| `APP_URL: https://${SENDORA_DOMAIN}` | Overrides `APP_URL` from `.env` |
| `SENDORA_TRUSTED_PROXIES: 172.31.250.0/24` | Believes `X-Forwarded-For`/`-Proto` only from the internal network, so rate limits and address blocking see real visitor addresses |
| `caddy:2.11.9` service, pinned by digest | Publishes 80, 443 and 443/udp; stores certificates in the `caddy_data` and `caddy_config` volumes. Hardened like Sendora: read-only root filesystem, 64 MB `/tmp` tmpfs, `no-new-privileges`, all capabilities dropped except `NET_BIND_SERVICE`, `mem_limit: 512m`, `cpus: 1`, `pids_limit: 200`. Update tag and digest together |
| Network `internal`, subnet `172.31.250.0/24` | Fixed subnet so the trusted-proxy range is predictable; change both together if it clashes with your network |

The [`Caddyfile`](https://github.com/sendora-app/sendora/blob/main/deploy/compose/Caddyfile):

```caddy
# Caddy obtains and renews the certificate for SENDORA_DOMAIN automatically.
{$SENDORA_DOMAIN} {
	encode zstd gzip
	# Uploads arrive in 8 MB chunks; the database import (Admin -> Backups) sends
	# the whole backup in one request of up to 4 GiB.
	@import path /api/backups/import
	@other not path /api/backups/import
	request_body @other {
		max_size 100MB
	}
	request_body @import {
		max_size 4GB
	}
	# Long downloads must not time out.
	reverse_proxy sendora:8080 {
		transport http {
			read_timeout 10m
			write_timeout 0
		}
	}
}
```

Caddy redirects HTTP to HTTPS and sets `X-Forwarded-For` and `X-Forwarded-Proto` by itself. `encode` compresses text responses such as the web interface and JSON; downloads are sent as `application/octet-stream`, which Caddy's default `encode` does not compress, so download sizes and checksums stay intact.

---

## Settings

Every admin setting can be set in `sendora.env` as `SENDORA_<SETTING>`, including SMTP and login providers such as Microsoft Entra ID. The full list is on [Configuration](Configuration). The example file:

```sh
SENDORA_ALLOW_SELF_REGISTRATION=false
SENDORA_IDLE_LOGOUT_MINUTES=60

# Outgoing mail
# SENDORA_SMTP_HOST=smtp.example.com
# SENDORA_SMTP_PORT=587
# SENDORA_SMTP_TLS=starttls
# SENDORA_SMTP_USER=sendora@example.com
# SENDORA_SMTP_PASSWORD=change-this-or-use-a-file
# SENDORA_SMTP_FROM=Sendora <sendora@example.com>
# SENDORA_SMTP_REPLY_TO=support@example.com

# Microsoft Entra ID sign-in (callback: <APP_URL>/api/auth/oidc/config-entra/callback)
# SENDORA_PROVIDER_ENTRA_TYPE=entra
# SENDORA_PROVIDER_ENTRA_NAME=Company login
# SENDORA_PROVIDER_ENTRA_TENANT_ID=00000000-0000-0000-0000-000000000000
# SENDORA_PROVIDER_ENTRA_CLIENT_ID=00000000-0000-0000-0000-000000000000
# SENDORA_PROVIDER_ENTRA_CLIENT_SECRET=change-this
# SENDORA_PROVIDER_ENTRA_ALLOW_REGISTRATION=true
```

Leave the file empty (or do not create it) to manage everything in the web interface.

- Values set there **win at every start** and are **read-only** in Admin → Settings.
- An invalid value **stops the container** with a message naming the variable (`docker compose logs sendora`).
- Apply changes with `docker compose up -d --force-recreate`.
- Removing a variable makes the setting editable again, keeping its last value.

### Secrets as files

Passwords and client secrets in `sendora.env` are plain text on the server; protect the file with `chmod 600 sendora.env`. To keep them out of the environment, mount a file and use the `_FILE` form instead. For example, in a `docker-compose.override.yml` next to `docker-compose.yml`:

```yaml
services:
  sendora:
    environment:
      SENDORA_SMTP_PASSWORD_FILE: /run/secrets/smtp_password
    secrets:
      - sendora_db_key
      - smtp_password

secrets:
  smtp_password:
    file: ./smtp_password
```

- Compose loads `docker-compose.override.yml` automatically when you use no `-f` flags; with the HTTPS override add `-f docker-compose.override.yml` as well.
- On Linux the file must be readable by UID 10001, for example `sudo chown root:10001 smtp_password && sudo chmod 0440 smtp_password`.
- Sendora **refuses to start** when `JWT_SECRET_FILE`, the SMTP password file or a provider client-secret file is group-writable, accessible to others or owned by another user than root or the Sendora user (the rule of the database key file). A secret given as a plain environment variable works but is logged as a warning (never the value).
- Trailing line breaks are removed; the file may be at most 64 KiB. A `_FILE` variable pointing to a missing file stops the container.

---

## Running behind an HTTPS reverse proxy

Sendora serves plain HTTP and does not obtain certificates. For any access beyond your own machine, put an HTTPS reverse proxy in front. The [Caddy override](#public-server-with-automatic-https-caddy-override) does all of this for you; for your own proxy:

1. Provision storage and the key as described above.
2. Set `APP_URL` to the public origin, for example `APP_URL=https://files.example.com` (in `.env`; the root `docker-compose.yml` has a commented example).
3. Start the service and finish administrator setup while access is restricted.
4. Configure the proxy to forward the public origin to the backend:
   - **Proxy on the same host**: keep the loopback port mapping (`127.0.0.1:8080`) and use `http://127.0.0.1:8080` as upstream.
   - **Proxy in another container**: it cannot reach the service through its own `127.0.0.1`. Put both on a private Docker network and use the service name as upstream (`http://sendora:8080`), as the Caddy override does.
5. Set [`SENDORA_TRUSTED_PROXIES`](#trusted-proxies).
6. Configure SMTP and login providers, then test real delivery, sign-in, file transfer and restore procedures.

Keep the backend unreachable except through the trusted proxy.

### Proxy requirements

| Requirement | Why |
|---|---|
| Allow all methods the application uses, including **`PATCH`** | Upload chunks use `PATCH` |
| Request body limit of at least **64 MiB** (100 MB recommended) | Browsers send 8 MiB chunks; the API permits up to 64 MiB per chunk |
| A larger body limit (up to 4 GiB) for `/api/backups/import`, if you use the database import | The import in Admin → Backups sends the whole backup in one request |
| Long read timeouts (10 minutes) and no write timeout for responses | Download preparation (ZIP, verified snapshots) can be slow, and large transfers take long |
| Request buffering off | Chunks stream to Sendora instead of being spooled by the proxy |
| No transformation or compression of download responses | Downloads must keep their exact size and checksum |
| Forward `Host`, `X-Forwarded-For` and `X-Forwarded-Proto` | Client addresses for rate limits; HTTPS detection for secure cookies and HSTS |
| Redirect HTTP to HTTPS | |

Sendora aborts a download when the client stops reading for 60 seconds. When Sendora sees HTTPS (directly or via a trusted proxy's `X-Forwarded-Proto: https`) it sends `Strict-Transport-Security: max-age=15552000`.

### Caddy

On the host, as a standalone Caddy (the Compose override shows the container variant):

```caddy
files.example.com {
	request_body {
		max_size 100MB
	}
	reverse_proxy 127.0.0.1:8080 {
		transport http {
			read_timeout 10m
			write_timeout 0
		}
	}
}
```

### nginx

```nginx
server {
    listen 80;
    server_name files.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name files.example.com;

    ssl_certificate     /etc/ssl/files.example.com/fullchain.pem;
    ssl_certificate_key /etc/ssl/files.example.com/privkey.pem;

    # Upload chunks are 8 MiB (API maximum 64 MiB).
    client_max_body_size 100m;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Stream uploads and downloads instead of buffering them.
        proxy_request_buffering off;
        proxy_buffering off;

        # Download preparation and long transfers.
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;

        # Never compress or transform downloads.
        gzip off;
    }
}
```

### Trusted proxies

`SENDORA_TRUSTED_PROXIES` lists the proxies whose `X-Forwarded-For` and `X-Forwarded-Proto` headers Sendora believes:

- A comma- or space-separated list of IP addresses and CIDR ranges. An invalid entry stops the container (`invalid trusted proxy "..."`).
- Only when the **TCP peer** is in the list are the headers used; Sendora then takes the right-most address in `X-Forwarded-For` that is not itself a trusted proxy. Everything to its left is client-controlled and ignored.
- An empty list (the default) trusts nothing.
- **Without it** behind a proxy, every visitor appears to come from the proxy. Rate limits and automatic address blocking then treat all users as one, so one attacker could block everybody.

Which address to trust depends on how the proxy reaches the container:

| Setup | Address Sendora sees as peer |
|---|---|
| Proxy container on a Compose network (as in the Caddy override) | the proxy container's address: trust the network's subnet, which the override pins to `172.31.250.0/24` |
| Proxy on the host, port published on `127.0.0.1` | usually the gateway address of the Compose network (Docker's port proxy connects from there), not `127.0.0.1`. Pin the network subnet as the override does and trust that gateway address. |

Check the result: with `audit_log_ip` switched on, your own actions should show your real address in the [audit log](Audit-Log), not the proxy's.

### Changing the port

If you change the container `PORT`, also adjust the published port and the proxy upstream (the built-in health check follows `PORT`). To use another host port, only change the host side (`SENDORA_PORT`).

---

## Compose file that builds from source

The repository root contains a [`docker-compose.yml`](https://github.com/sendora-app/sendora/blob/main/docker-compose.yml) that builds the image from the [`Dockerfile`](https://github.com/sendora-app/sendora/blob/main/Dockerfile). Differences from `deploy/compose/`:

| | Root `docker-compose.yml` | `deploy/compose/docker-compose.yml` |
|---|---|---|
| Image | `build: .` | published `ghcr.io/sendora-app/sendora:${SENDORA_VERSION}` |
| Port | `127.0.0.1:8080:8080` (fixed) | `${SENDORA_BIND}:${SENDORA_PORT}` |
| Data | `./sendora-data` → `/data` | `${SENDORA_DATA_DIR:-./data}` → `/data` |
| Key | `${SENDORA_DB_KEY_HOST_FILE:-${HOME}/.config/sendora/database.key}` | `${SENDORA_DB_KEY_HOST_FILE:-./database.key}` |
| `APP_URL` | commented example `https://files.example.com` | `${APP_URL:-http://localhost:8080}` |
| `TZ` | `UTC` | `${TZ:-UTC}` |
| Settings file | none (add `SENDORA_<SETTING>` under `environment:`) | `sendora.env` |
| Hardening flags | read-only root, tmpfs, `no-new-privileges`, `cap_drop: ALL`, resource limits | the same |

It also shows the optional `JWT_SECRET` (at least 32 random characters; otherwise a secret is generated and stored in the database).

First start from a clone:

```sh
mkdir -p "$HOME/.config/sendora"
chmod 700 "$HOME/.config/sendora"
(umask 077; set -C; openssl rand 32 > "$HOME/.config/sendora/database.key")
# Linux only:
mkdir -p sendora-data
sudo chown 10001:10001 sendora-data && sudo chmod 700 sendora-data
sudo chown root:10001 "$HOME/.config/sendora/database.key"
sudo chmod 0440 "$HOME/.config/sendora/database.key"

SENDORA_DB_INITIALIZE=true docker compose up -d --build
docker compose logs -f sendora           # look for "first-run setup code"
# after setup:
SENDORA_DB_INITIALIZE=false docker compose up -d --force-recreate
```

Later starts: `docker compose up -d`. Stop without deleting the bind-mounted data: `docker compose down`.

The local default data folder `./data` (used by `go run`) and Compose's `./sendora-data` are **different stores**. Starting Compose does not import local accounts or shares; see [Upgrades and Backups](Upgrades-and-Backups) before moving data.

---

## Single docker run

```sh
docker run -d --name sendora -p 127.0.0.1:8080:8080 \
  -v "$PWD/data:/data" \
  -v "$PWD/database.key:/run/secrets/database.key:ro" \
  -e SENDORA_DB_KEY_FILE=/run/secrets/database.key \
  -e SENDORA_DB_INITIALIZE=true \
  -e APP_URL=http://localhost:8080 \
  ghcr.io/sendora-app/sendora:0.3.0
docker logs sendora | grep "setup code"
```

After setup, recreate the container **without** `SENDORA_DB_INITIALIZE=true` and with `--restart unless-stopped`. Add settings with `-e SENDORA_<SETTING>=value`. The same [ownership rules](#linux-bind-mount-ownership) apply. Step-by-step: [Installation-Docker](Installation-Docker).

---

## Upgrades

1. Read the [changelog](https://github.com/sendora-app/sendora/blob/main/CHANGELOG.md) and make a [backup](#backups).
2. Change `SENDORA_VERSION` in `.env`, then:

   ```sh
   docker compose pull && docker compose up -d
   ```

   (From source: `git pull` and `docker compose up -d --build`.)
3. Check `docker compose logs sendora`.

Database migrations run at start and only add tables or columns. Going back to an older version is not supported: restore the backup made before the upgrade instead. More: [Upgrades and Backups](Upgrades-and-Backups).

### Upgrading from 0.2 to 0.3

0.3 encrypts stored values per column and stores share files under the installation's own `files` key. A 0.2 installation needs two **offline** conversions before it works again ([upgrade notes](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md#upgrading-from-02-to-03)):

- A 0.2 database is **refused at start** ("run: sendora-db upgrade-encryption") until `sendora-db upgrade-encryption` has converted it. The tool first writes a safety copy next to the database (`sendora.db.pre-column-encryption-<timestamp>`).
- Share files written by 0.2 are **refused (HTTP 503)** until the files-reencrypt job has rewritten them: `sendora-db files-reencrypt` offline, or `POST /api/admin/keys/reencrypt-files` as an administrator. `verify-files` reports such files as `legacy-key`.
- The audit chain written by 0.2 is not converted: after the upgrade its verification reports a break from the first record. The records stay readable. Start a new database if an unbroken chain matters.

Without `SENDORA_FLAVOUR`, 0.3 starts in the same mode 0.2 used. Single-tenant with the Compose files, after a full backup of `data` and the key:

```sh
# .env: SENDORA_VERSION=0.3.0
docker compose pull
docker compose stop sendora
docker compose run --rm --no-deps --entrypoint sendora-db sendora \
  upgrade-encryption -source /data/sendora.db -data-dir /data
docker compose run --rm --no-deps --entrypoint sendora-db sendora \
  files-reencrypt -source /data/sendora.db -data-dir /data
docker compose up -d
```

`SENDORA_DB_KEY_FILE` is set in the service, so `-key-file` can be omitted. **Multi-tenant**: convert the platform database once with `upgrade-encryption -platform -data-dir /data`, then every tenant (the directories in `/data/tenants`) with `upgrade-encryption -source /data/tenants/<id>/sendora.db -data-dir /data/tenants/<id> -tenant <id>`, and run `files-reencrypt` per tenant with the same `-source`, `-data-dir` and `-tenant`. A tenant imported from a single-tenant installation may need `-legacy-root` (see the upgrade notes). Check the installation, then delete the safety copies. Backups made before the upgrade are 0.2 databases and need the same conversion after a restore.

---

## Backups

Admin → Backups makes encrypted **database** backups (in `data/backups/`), but they do not contain the shared files, upload parts or branding images. For a complete backup stop the container and copy the whole `data` folder, and keep the database key separately:

```sh
docker compose stop
sudo tar -czpf sendora-backup-$(date +%F).tar.gz data
docker compose start
```

- Stop first: copying a live database can miss changes still in `sendora.db-wal`.
- Use `sudo` and `-p` on Linux so the archive can read the UID 10001 files and keeps their ownership.
- Store backups outside the server, protected; they contain unencrypted shared files.
- Restore into a folder owned by UID 10001, with the **same key**, and start with `SENDORA_DB_INITIALIZE=false`.
- In multi-tenant mode the folder holds `platform.db` and `tenants/` (one database and file store per tenant); back up the whole folder the same way.

More: [Upgrades and Backups](Upgrades-and-Backups).

---

## Offline maintenance with sendora-db

The image includes `sendora-db` for verified offline backups, verification, the 0.2 → 0.3 conversion, key rotation, plaintext migration and MFA resets ([all commands](Installation-From-Source#the-offline-tool-sendora-db)). Run it only while Sendora is stopped, in a one-off container using the same volume and key:

```sh
docker compose stop sendora
mkdir -p recovery && sudo chown 10001:10001 recovery
docker compose run --rm --no-deps -v "$PWD/recovery:/recovery" --entrypoint sendora-db sendora \
  backup -source /data/sendora.db -destination /recovery/pre-upgrade.db
docker compose run --rm --no-deps -v "$PWD/recovery:/recovery" --entrypoint sendora-db sendora \
  verify -source /recovery/pre-upgrade.db
docker compose start sendora
```

`SENDORA_DB_KEY_FILE` is already set in the service, so `-key-file` can be omitted. A locked-out administrator is recovered with `... sendora mfa-reset -source /data/sendora.db -user admin`.

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `set SENDORA_VERSION in .env` | `.env` is missing or has no `SENDORA_VERSION` |
| `set SENDORA_DOMAIN in .env` | HTTPS override used without `SENDORA_DOMAIN` |
| `chmod /data: operation not permitted` or other permission errors on `/data` | The data folder is not owned by UID 10001 ([Linux bind-mount ownership](#linux-bind-mount-ownership)) |
| `database key file owner is not trusted` | Key owned by your own user; `chown root:10001` (mode 0440) or `chown 10001` (mode 0400) |
| `database key must be a restricted regular file` | Key is group-writable or world-readable, or not a regular file (for example a missing file that Docker created as a directory) |
| `database key file must contain exactly 32 raw bytes` | Key is hex/base64 text or has a newline; generate it with `openssl rand 32`. In Windows PowerShell 5.1 the `>` redirect re-encodes the output (32 bytes became 72), so create the key inside Docker as in [Installation: Docker](Installation-Docker#windows-powershell) |
| `database missing; explicit initialization required` | New, empty data folder: start once with `SENDORA_DB_INITIALIZE=true`. If you expected data, check `SENDORA_DATA_DIR`. |
| `database cannot be read with supplied key` | Wrong key for this database |
| `plaintext database requires offline SQLCipher migration` | Old unencrypted database; see [Installation from Source](Installation-From-Source#migrating-a-plaintext-database-to-sqlcipher) |
| `the database holds plaintext in columns that must be encrypted ...; run: sendora-db upgrade-encryption` | A 0.2 database started with 0.3; see [Upgrading from 0.2 to 0.3](#upgrading-from-02-to-03) |
| Downloads of older shares answer HTTP 503 after the upgrade to 0.3 | Files written by 0.2 still wait for `sendora-db files-reencrypt` or Admin → Keys |
| Audit chain broken from the first record after the upgrade to 0.3 | Expected for a chain written by 0.2; see [Upgrading from 0.2 to 0.3](#upgrading-from-02-to-03) |
| Start stops with a message about `SENDORA_FLAVOUR` | Contradictory or unknown value, for example `SENDORA_FLAVOUR=single` with `SENDORA_MULTI_TENANT=true` |
| `configuration: SENDORA_...: ...` | Invalid value in `sendora.env`, or a `_FILE` points to a missing file |
| Setup page asks for a code | `docker compose logs sendora \| grep "setup code"` |
| Sign-in fails or links use the wrong host | `APP_URL` does not match the address in the browser |
| Everyone gets blocked or rate limited together | `SENDORA_TRUSTED_PROXIES` missing or wrong behind a proxy |
| Uploads fail with HTTP 413 | Proxy body limit below the chunk size |
| Large downloads break off | Proxy timeouts too short, or buffering/compression enabled |
| Container `unhealthy` | `docker inspect --format '{{json .State.Health}}' <container>` shows the output of `sendora healthcheck`; check the logs for a start-up error |
| `... is writable by the group or accessible to others` / owned by another user (a `*_FILE` secret) | The rule of the key file applies to every secret file: `chown root:10001` with mode 0440, or `chown 10001` with mode 0400 |
| Caddy cannot get a certificate | DNS does not point to the server, or ports 80/443 are closed |

More: [Troubleshooting](Troubleshooting).

---

**See also:** [Kubernetes Deployment](Kubernetes-Deployment) · [Installation from Source](Installation-From-Source) · [Configuration](Configuration) · [Upgrades and Backups](Upgrades-and-Backups) · [Security Notes](Security-Notes) · [Hardening Guide](Hardening-Guide)
