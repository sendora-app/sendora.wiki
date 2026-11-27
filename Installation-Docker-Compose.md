Ready-made Compose files in [`deploy/compose/`](https://github.com/sendora-app/sendora/tree/main/deploy/compose): Sendora on its own, or with Caddy in front for automatic HTTPS (Let's Encrypt).

| File | Purpose |
|---|---|
| `docker-compose.yml` | Sendora on `127.0.0.1:8080` |
| `docker-compose.https.yml` | Override: Caddy with automatic certificates on ports 80/443 |
| `Caddyfile` | Caddy configuration for the override |
| `.env.example` | Image version, port, domain, data and key location |
| `sendora.env.example` | Optional application settings (`SENDORA_<SETTING>`), read-only in the admin screen |

The files run the single-tenant flavour, the default. Multi-tenant mode (`SENDORA_FLAVOUR=multi`) also needs wildcard DNS and TLS for `*.<base domain>`, which the Caddy override does not set up; see [Multi-tenant](Multi-Tenant). The Cluster flavour runs on Kubernetes only ([Choosing a flavour](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md)).

Both Compose files run with a read-only root filesystem, all capabilities dropped, `no-new-privileges` and resource limits (Sendora 1 GB memory, 2 CPUs; Caddy 512 MB, 1 CPU, only `NET_BIND_SERVICE`). Caddy is pinned by digest.

## Steps

```sh
git clone https://github.com/sendora-app/sendora.git
cd sendora/deploy/compose
cp .env.example .env                   # set SENDORA_VERSION=0.3.0, APP_URL
cp sendora.env.example sendora.env     # optional settings
(umask 077; set -C; openssl rand 32 > database.key)   # back it up!
mkdir -p data
# Linux only:
sudo chown 10001:10001 data && sudo chmod 700 data
sudo chown root:10001 database.key && sudo chmod 0440 database.key

SENDORA_DB_INITIALIZE=true docker compose up -d
docker compose logs sendora | grep "setup code"
```

Docker Desktop on macOS handles ownership itself. **On Windows** a key in a normal (Windows) folder is refused: Docker Desktop shows it to the container with the permissions `rwxrwxrwx`, and Sendora rejects a key that other users could read (`database key must be a restricted regular file`). The `openssl` line does not work there either. These Compose files have not been tested on Windows; the tested way to run Sendora on Windows is the [single container with Docker volumes](Installation-Docker#windows-powershell).

Open `APP_URL`, enter the setup code, create the administrator, then restart normally:

```sh
docker compose up -d --force-recreate
```

## Public server with HTTPS

Point a DNS name to the server, open ports 80 and 443, set `SENDORA_DOMAIN=files.example.com` in `.env` and start with both files:

```sh
docker compose -f docker-compose.yml -f docker-compose.https.yml up -d
```

The override sets `APP_URL=https://<domain>` and `SENDORA_TRUSTED_PROXIES` to Caddy's internal network, so rate limits and address blocking see real visitor addresses.

## Updating

Change `SENDORA_VERSION` in `.env`, then `docker compose pull && docker compose up -d`. See [Upgrades and backups](Upgrades-and-Backups).

**From 0.2 to 0.3** the database and the stored files need an offline conversion (`sendora-db upgrade-encryption`, then `sendora-db files-reencrypt`) before Sendora starts with them again; the commands for Compose are in [Upgrading from 0.2 to 0.3](Docker-Deployment#upgrading-from-02-to-03). Back up `data` and the key first.

Full instructions: [deploy/compose/README.md](https://github.com/sendora-app/sendora/blob/main/deploy/compose/README.md).
