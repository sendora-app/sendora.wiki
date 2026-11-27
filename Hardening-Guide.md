A step-by-step guide to running Sendora securely in production, with the reason behind each step and snippets you can copy.

> **Read this first.** Sendora was written largely by an AI coding assistant for a maintainer who is not a software developer. It has automated tests but has **not** been audited or penetration tested by an independent security professional. Hardening reduces risk; it does not replace a review. See [Security Notes](Security-Notes) for the security model and [Known limitations](#8-known-limitations-to-account-for) below.

This page describes Sendora 0.3 and mainly the Community flavours (single-tenant and multi-tenant, SQLite with SQLCipher). The Cluster flavour (several replicas on Kubernetes with PostgreSQL on CloudNativePG; preview) has its own prerequisites and security notes in the [Cluster quickstart](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md) and [docs/helm.md](https://github.com/sendora-app/sendora/blob/main/docs/helm.md#9-security-notes); see [Choosing a flavour](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md).

Throughout this page `files.example.com` is the public host name, `X.Y.Z` is a released Sendora version, and `192.0.2.x` / `10.x` are example addresses. Replace them with your own.

## Contents

1. [Before going public: checklist](#1-before-going-public-checklist)
2. [Secrets](#2-secrets)
3. [Network and TLS](#3-network-and-tls)
4. [Container hardening (Docker and Compose)](#4-container-hardening-docker-and-compose)
5. [Kubernetes hardening](#5-kubernetes-hardening)
6. [Application settings that harden](#6-application-settings-that-harden)
7. [Operations](#7-operations)
8. [Known limitations to account for](#8-known-limitations-to-account-for)

---

## 1. Before going public: checklist

Work through this list before you open DNS, the firewall or the Ingress to the internet. Each item links to the section that explains it.

| # | Check | Why it matters |
|---|---|---|
| 1 | `APP_URL` is the exact public **HTTPS** origin, for example `https://files.example.com` (no path, no trailing slash). | Sendora uses it for secure cookies, the cross-origin check, OAuth callbacks, passkeys and every link in emails. A wrong value breaks sign-in or weakens cookie protection. See [3.1](#31-terminate-tls-at-a-reverse-proxy-and-set-app_url). |
| 2 | `SENDORA_TRUSTED_PROXIES` names your reverse proxy / Ingress controller, and nothing broader. | Without it every visitor appears to come from the proxy address: rate limits are shared by everyone and **one attacker can get the whole world blocked**. See [3.2](#32-set-sendora_trusted_proxies). |
| 3 | First-run setup is finished, privately. `SENDORA_DB_INITIALIZE` is back to `false`; `SENDORA_SETUP_CODE` is removed. | While no account exists, whoever knows the setup code can claim the instance. `SENDORA_DB_INITIALIZE=true` lets a missing database be created silently on a wrong volume. |
| 4 | Self-registration is **off** (`SENDORA_ALLOW_SELF_REGISTRATION=false`, the default), or restricted with `SENDORA_REGISTRATION_EMAIL_DOMAINS` and email verification on. | An open registration lets anyone create an account, use storage and send mail from your domain. See [6.1](#61-registration). |
| 5 | Test accounts, test shares and test login providers are deleted. | Forgotten accounts with weak passwords are the easiest way in. Shares are bearer links: a test link still works until it expires. |
| 6 | An MFA policy is chosen (at least `admins`, or `privileged` when you have auditors), and every administrator has enrolled a factor and stored their recovery codes. New installations start at `optional`. | An administrator account controls all data, providers and settings. See [6.2](#62-multi-factor-authentication). |
| 7 | A full backup exists (data folder **and** database), the database key has an **off-site copy**, and a restore has been tested. | Losing the key makes the database, all its backups and the encrypted share files unreadable forever. See [2.1](#21-the-database-key) and [7.2](#72-backups-and-restore-tests). |
| 8 | The Sendora port is not reachable from the internet except through the proxy. | The proxy is where TLS, body limits, access logs and extra rate limits live. See [3.4](#34-do-not-expose-the-sendora-port-directly). |
| 9 | Admin → Security shows **your real address** as "your address", not the proxy's. | Quick proof that item 2 works. |
| 10 | SMTP and login providers have been tested with real accounts, including a failure case (wrong password, disabled user). | Automated tests do not prove that your mail server or identity provider is configured correctly. |
| 11 | The [audit log](Audit-Log) is forwarded off the host (standard output to your log collector, syslog or a webhook), and you have checked the chain once with `sendora-db audit-verify`. | A copy outside the server survives an attacker who controls it. See [6.9](#69-audit-log). |
| 12 | The image you run is verified (cosign signature, provenance) and pinned by digest. | Proves it was built by the project's release workflow. See [4.4](#44-verify-the-image-signature-provenance-and-sbom). |
| 13 | With an object store: the bucket is private, TLS-only, versioned or soft-deleted, and Sendora's credentials are limited to its bucket or prefix (or a workload identity is used). | The provider holds every share file (encrypted). See [6.13](#613-object-storage). |
| 14 | In multi-tenant mode: the console requires an authenticator (`platform_mfa_required=true`), wildcard TLS is in place, and the master key has an off-site copy. | A console password controls every tenant; the master key protects every tenant. See [6.14](#614-multi-tenant-platforms). |
| 15 | After an upgrade from 0.2: the database is converted with `sendora-db upgrade-encryption` and no legacy share files remain (Admin → Keys shows none waiting; `sendora-db verify-files` reports no `legacy-key`). | Unconverted 0.2 files are refused (HTTP 503) and stay under the old key derivation. See [7.1](#71-updates) and [6.15](#615-encryption-keys-and-rotation). |
| 16 | In Kubernetes, the recommended NetworkPolicies from `deploy/networkpolicy.yaml` are applied (they are not part of the manifests) and your CNI enforces them. | Without them any pod can reach Sendora and forge `X-Forwarded-For` from a trusted range. See [5.3](#53-networkpolicy). |

---

## 2. Secrets

Sendora has these secrets:

| Secret | How Sendora reads it | Recoverable if lost? |
|---|---|---|
| Database key (in multi-tenant mode: the master key) | File named by `SENDORA_DB_KEY_FILE` (required) | **No.** The database, every database backup and the encrypted share files become unreadable. |
| Session signing secret | Generated and stored in the encrypted database, or `JWT_SECRET` / `JWT_SECRET_FILE` | Yes, but everyone is signed out. |
| SMTP password | `SENDORA_SMTP_PASSWORD_FILE` (or `SENDORA_SMTP_PASS_FILE`), or the admin screen | Yes, set a new one. |
| Login provider client secrets | `SENDORA_PROVIDER_<ID>_CLIENT_SECRET_FILE`, or the admin screen | Yes, rotate at the provider. |
| First-run setup code | Generated and printed in the log, or `SENDORA_SETUP_CODE` (at least 16 characters; a repeated character or sequential run is ignored) | Only relevant until the first account exists. |
| Audit webhook token, metrics token | `SENDORA_AUDIT_FORWARD_WEBHOOK_TOKEN_FILE`, `SENDORA_METRICS_TOKEN_FILE` (optional) | Yes, set a new one. |

### 2.1 The database key

The key encrypts the SQLite database (with SQLCipher), its write-ahead log and every new database backup. Since 0.3.0 a key encryption key derived from it also wraps the database's own versioned data keys: sensitive columns (user names, e-mail addresses, password hashes, share and file names, settings, audit details, ...) are encrypted per row, share files are encrypted under the `files` data key and the audit chain is authenticated under the `audit-mac` key. One key file protects everything; see [Encryption](Encryption) and [ENCRYPTION.md](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md). In multi-tenant mode the file is the master key from which every tenant's database key is derived. It is checked strictly at start:

- It must be a **regular file** containing **exactly 32 raw bytes** (not hex, not base64, no trailing newline).
- Its permissions must have **no group-write and no "other" bits** (`mode & 0027 == 0`). `0400`, `0600` and `0440` are fine.
- Its owner must be **root** or the **user Sendora runs as** (UID 10001 in the image).

Otherwise Sendora refuses to start with `database key must be a restricted regular file`, `database key file owner is not trusted` or `database key file must contain exactly 32 raw bytes`.

**Generate it once**, on a trusted machine, outside the data volume and outside any repository. Either command works:

```sh
# OpenSSL: umask makes it private, set -C refuses to overwrite an existing key
(umask 077; set -C; openssl rand 32 > database.key)

# or the bundled tool (refuses to overwrite, creates the file with mode 0600)
sendora-db keygen -key-file ./database.key
```

The `openssl` line does not work on Windows (no `openssl` by default, and in Windows PowerShell 5.1 the `>` redirect re-encodes the 32 bytes into a 72-byte file). On Windows create the key as described in [Installation: Docker](Installation-Docker#windows-powershell) (inside a Docker volume) or [Installation: Kubernetes](Installation-Kubernetes#windows-powershell) (with PowerShell).

**Store and protect it:**

```sh
# Docker on Linux: readable by the container user through the group only
sudo chown root:10001 database.key
sudo chmod 0440 database.key
```

**Make an off-site copy immediately**, before you create the first account: a password manager, an offline encrypted USB stick, or a secrets vault that is backed up separately from the server. A Kubernetes Secret or a file next to the data is **not** a backup: if the server or cluster is lost, the copy is lost with it.

**Never:**

- put the key value in an environment variable, a command-line argument, a ConfigMap, a `.env` file, an image or Git;
- generate a new key for an existing database (it will not open; Sendora never overwrites an unreadable database);
- store the key in the same backup archive as the data. Anyone who has both can read the database.

**Split custody.** `sendora-db shamir-split -key-file database.key` prints Shamir shares (default 3 of 5, `-threshold` and `-shares` change it) for separate offline custody; `sendora-db shamir-combine -destination <new file> -shares a,b,c` rebuilds the file.

**Rotation.** The data keys under the database key (`data`, `index`, `secrets`, `audit-enc`, `files`) are rotated online in **Admin → Keys** or offline with `sendora-db rotate-key` ([6.15](#615-encryption-keys-and-rotation)). The key file itself has no in-place "rekey" command; it is changed through a database import into a fresh instance:

1. Convert any share files still written by 0.2 first (**Admin → Keys → Convert legacy files**): they use a key derived from the old database key and would be unreadable afterwards.
2. Make an encrypted backup with the old key (Admin → Backups) and a copy of the `shares/` folder (with local storage).
3. Start a fresh instance with the **new** key and an empty data folder (`SENDORA_DB_INITIALIZE=true` for that first start only), finish setup with a temporary administrator.
4. Admin → Backups → Import database: choose the old backup and enter the **old** key (64 hex characters or the key file). The data is re-encrypted with the new key, and the column layer is re-keyed; the `files`, `audit-mac` and `audit-enc` keys are carried over, so stored files stay readable and the audit chain stays verifiable. Everyone signs in again; the signing secret and sessions are cleared.
5. Copy the share folders into `DATA_DIR/shares/` (the import review shows how many files are missing).

Old backups stay readable only with the old key, so keep the old key as long as you keep those backups. Plan a rotation like a migration and test it on a copy first. Details: [Upgrades and Backups](Upgrades-and-Backups).

### 2.2 The session signing secret (`JWT_SECRET`)

By default Sendora generates a random signing secret on first start and stores it inside the encrypted database. For most installations **leave `JWT_SECRET` unset**: the secret is then protected by the database key and travels with database backups.

Set `JWT_SECRET` only if you need to control it (for example to sign everybody out by changing it). Rules:

- At least **32 characters with at least 8 distinct ones**, otherwise Sendora refuses to start. Use a random value: `openssl rand -hex 32`.
- Prefer `JWT_SECRET_FILE` pointing to a mounted secret file (same permission rule as the key, see [2.3](#23-smtp-and-provider-secrets-through-_file)). A plain `JWT_SECRET` environment variable works but is logged as a warning at start (never the value); in Kubernetes then use `valueFrom.secretKeyRef`, never a ConfigMap.
- Since 0.1.5 access, second-step and share-unlock tokens are signed with separate keys derived from this secret (HKDF-SHA256), not with the secret itself.
- An external `JWT_SECRET` is **not** in database backups; back it up separately.
- Changing it invalidates every session and sign-in token: everyone must sign in again. Accounts are not affected.

```yaml
# Kubernetes: JWT_SECRET from a Secret (optional)
env:
  - name: JWT_SECRET
    valueFrom:
      secretKeyRef:
        name: sendora-jwt
        key: jwt-secret
```

### 2.3 SMTP and provider secrets through `_FILE`

Every setting variable accepts a `_FILE` suffix that names a file holding the value (up to 64 KiB; one trailing newline is removed). Use it for every password and client secret, so the value never appears in the environment, in `docker inspect` output or in a ConfigMap:

| Value | Variable |
|---|---|
| SMTP password | `SENDORA_SMTP_PASSWORD_FILE` (or `SENDORA_SMTP_PASS_FILE`) |
| Provider client secret | `SENDORA_PROVIDER_<ID>_CLIENT_SECRET_FILE`, for example `SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE` |

A `_FILE` variable that points to a missing or unreadable file **stops the server**, so create the secret first.

**Permissions (since 0.1.5).** `JWT_SECRET_FILE`, the SMTP password file and provider client-secret files follow the rule of the database key: owned by root or the Sendora user, no group-write and no access for others (`0400` or `0440`). Otherwise Sendora refuses to start. A secret given as a plain environment variable is accepted but logged as a warning (never the value).

**Compose:**

```yaml
services:
  sendora:
    environment:
      SENDORA_SMTP_PASSWORD_FILE: /run/secrets/smtp_password
      SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE: /run/secrets/entra_secret
    secrets:
      - smtp_password
      - entra_secret

secrets:
  smtp_password:
    file: ./secrets/smtp-password       # chmod 0440, owner root:10001
  entra_secret:
    file: ./secrets/entra-client-secret
```

**Kubernetes:**

```sh
kubectl -n sendora create secret generic sendora-secrets \
  --from-file=smtp-password=./smtp-password \
  --from-file=entra-client-secret=./entra-client-secret
```

```yaml
env:
  - name: SENDORA_SMTP_PASSWORD_FILE
    value: /run/secrets/sendora-config/smtp-password
  - name: SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE
    value: /run/secrets/sendora-config/entra-client-secret
volumeMounts:
  - name: config-secrets
    mountPath: /run/secrets/sendora-config
    readOnly: true
# ...
volumes:
  - name: config-secrets
    secret:
      secretName: sendora-secrets
      defaultMode: 0440
```

If you set secrets in the plain-text `sendora.env` file instead, protect it with `chmod 600 sendora.env`.

### 2.4 Where secrets must never go

- **ConfigMaps** are readable by anyone who can read the namespace's configuration and are often stored unencrypted. Put only non-secret settings there.
- **Images**: never `COPY` a key or `.env` into an image; images are pushed, cached and shared.
- **Git**: `.env`, `sendora.env`, `database.key` and `data/` are git-ignored in the Compose folder for this reason. Keep it that way in your own repositories (or use an encrypted secrets tool such as SOPS or Sealed Secrets).
- **Logs and tickets**: the setup code is printed in the log until setup is done; restrict who can read the logs during that time.

---

## 3. Network and TLS

### 3.1 Terminate TLS at a reverse proxy and set `APP_URL`

Sendora itself speaks plain HTTP on port 8080. Put a reverse proxy or Ingress with a valid certificate in front of it and set:

```sh
APP_URL=https://files.example.com
```

Why `APP_URL` matters:

- **Cookies**: when `APP_URL` starts with `https://` (or the request arrived over HTTPS), cookies are marked `Secure`.
- **Cross-origin protection**: unsafe requests (POST, PUT, DELETE, PATCH) whose `Origin` does not match `APP_URL` are refused, as are requests with `Sec-Fetch-Site: cross-site`.
- **Passkeys**: the passkey relying party is the host of `APP_URL`. Passkeys require `https://` with a domain name. Changing the domain later makes existing passkeys unusable.
- **Links and callbacks**: share links, emails and OAuth redirect URIs are built from it.

`APP_URL` overrides the admin setting `application_url`.

### 3.2 Set `SENDORA_TRUSTED_PROXIES`

By default Sendora treats the **TCP peer** as the client and ignores `X-Forwarded-For` and `X-Forwarded-Proto`. Behind a proxy that means every visitor has the proxy's address. This affects:

- **Rate limits**: per route class and per client address (for example 60 sign-in attempts per minute). Behind a proxy without this setting, all visitors share one budget.
- **Address blocking**: after 10 failed attempts in 10 minutes an address is blocked. Without this setting, **one attacker blocks everybody**.
- **Download records**: the address stored for downloads.
- **HTTPS detection**: `X-Forwarded-Proto: https` is believed only from a trusted proxy.

Set it to the address(es) of your proxy, as IPs or CIDRs separated by commas or spaces:

```sh
SENDORA_TRUSTED_PROXIES=192.0.2.10              # one proxy host
SENDORA_TRUSTED_PROXIES=172.31.250.0/24         # the Compose HTTPS example (Caddy's network)
SENDORA_TRUSTED_PROXIES=10.244.0.0/16           # example pod network of an Ingress controller
```

How Sendora picks the client address: only when the TCP peer is a trusted proxy, it reads `X-Forwarded-For` from **right to left** and uses the first address that is **not** itself a trusted proxy (everything further left is client-controlled). An unparsable entry falls back to the peer. An invalid list stops the server at start. When the list is set, the log says `trusting X-Forwarded-For/-Proto from N configured proxy range(s)`.

**Keep the range as narrow as possible.** Anything inside it can claim to be any client by sending its own `X-Forwarded-For`. In Kubernetes, if you trust the whole pod network, add a NetworkPolicy so that only the Ingress controller can reach Sendora ([5.3](#53-networkpolicy)).

**Make sure the proxy sees the real client.** If the Ingress controller itself sits behind a cloud load balancer, configure `externalTrafficPolicy: Local` or the PROXY protocol on that load balancer; otherwise the controller only sees node addresses and forwards those.

**Verify:** sign in as administrator and open **Admin → Security**. "Your address" must show your own public address, not the proxy's.

### 3.3 HSTS, body size and timeouts

**HSTS.** Sendora sends `Strict-Transport-Security: max-age=15552000` (180 days) whenever the request arrived over HTTPS or `APP_URL` is `https://`. It does not add `includeSubDomains` or `preload`. If you want a longer period or those flags, set the header at the proxy (and make sure the proxy replaces, not duplicates, Sendora's header). Also redirect HTTP to HTTPS at the proxy.

Other headers Sendora always sends: `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY`, a same-origin Content-Security-Policy for the web interface and `Cache-Control: no-store` on `/api/`.

**Body size.** The browser uploads files in **8 MB chunks** (the server accepts at most 64 MiB per chunk). Ordinary API requests are limited to 1 MiB by the server; branding uploads to 8 MiB. Set the proxy limit to about **100 MB**. Exception: **Admin → Backups → Import database** sends the whole backup in one request (server limit 4 GiB). If you use the import through the proxy, raise the limit for that time or for `/api/backups/import` only.

**Timeouts.** Sendora's own limits:

| Limit | Value |
|---|---|
| Request headers | 10 s |
| Idle keep-alive connection | 120 s |
| Normal request body | must arrive within 30 s |
| Upload chunks and database import | must keep moving (60 s idle) and average at least 16 KiB/s after the first 90 s |
| Downloads | same minimum speed rule; no fixed total time |

The proxy must allow long downloads and uploads: use a generous read timeout (10 minutes in the examples) and **no write timeout** for responses, and turn off response buffering if your proxy buffers to disk.

**Caddy** (from the Compose HTTPS example, with an optional longer HSTS):

```caddy
{$SENDORA_DOMAIN} {
	encode zstd gzip
	header Strict-Transport-Security "max-age=31536000"
	# Large uploads arrive in 8 MB chunks; long downloads must not time out.
	request_body {
		max_size 100MB
	}
	reverse_proxy sendora:8080 {
		transport http {
			read_timeout 10m
			write_timeout 0
		}
	}
}
```

Caddy writes no access log unless you add a `log` directive, and replaces `X-Forwarded-For` with the real peer by default, which is what Sendora expects.

**nginx** (sketch):

```nginx
server {
    listen 443 ssl;
    server_name files.example.com;
    # ssl_certificate / ssl_certificate_key ...

    add_header Strict-Transport-Security "max-age=31536000" always;
    client_max_body_size 100m;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;   # set, do not append client input
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
        proxy_request_buffering off;
        proxy_buffering off;
    }
}
```

With nginx on the same host, `SENDORA_TRUSTED_PROXIES=127.0.0.1`.

**ingress-nginx** annotations (adjust for your controller; these are not portable):

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-request-buffering: "off"
    nginx.ingress.kubernetes.io/proxy-buffering: "off"
```

ingress-nginx redirects to HTTPS and sends HSTS by default when the Ingress has a `tls` section.

**Query strings in access logs.** For password-protected shares the short-lived unlock token (2 hours, bound to the current share password) is accepted as `?token=` on download and preview links, because browsers cannot send headers for media elements and file downloads. If that matters to you, configure the proxy not to log query strings (for nginx, log `$uri` instead of `$request`).

### 3.4 Do not expose the Sendora port directly

- **Compose**: the base file publishes the port on `127.0.0.1` only (`SENDORA_BIND=127.0.0.1`). The HTTPS override removes the published port entirely (`ports: !reset []`), so only Caddy can reach Sendora. Do not change `SENDORA_BIND` to `0.0.0.0` on a public server.
- **Docker run**: publish as `-p 127.0.0.1:8080:8080`, never `-p 8080:8080`. Note that Docker's port publishing bypasses many host firewalls (such as `ufw`).
- **Kubernetes**: keep the Service as `ClusterIP`; do not use `NodePort` or `LoadBalancer` for Sendora itself. Expose it only through the Ingress.
- **From source**: the binary binds to `127.0.0.1` by default (`HOST`). Only the container image sets `HOST=0.0.0.0`.

Why: a direct connection bypasses the proxy's TLS, body limits, access logs and any IP filtering, and, if the direct client's address happens to fall inside `SENDORA_TRUSTED_PROXIES`, it could also forge `X-Forwarded-For`.

### 3.5 Restrict administrator access by network (optional)

**Built in (since 0.1.5).** `admin_ip_allowlist` (Admin → Security, or `SENDORA_ADMIN_IP_ALLOWLIST`) limits the administration routes and the audit log to client addresses in the list: one IP address or CIDR range per line, empty means no restriction. The client address is determined as everywhere else, so set `SENDORA_TRUSTED_PROXIES` first ([3.2](#32-set-sendora_trusted_proxies)). Refused requests get `403` and an `access_denied` record in the [audit log](Audit-Log). A list that does not contain your own current address cannot be saved. If you lock yourself out (for example after the office address changed), restart with `SENDORA_DISABLE_ADMIN_IP_ALLOWLIST=true`, fix the list and remove the variable again.

**At the proxy (extra layer).** If your administrators work from known networks, you can also restrict the administrator API at the proxy, on top of the built-in list, the administrator's password and MFA.

Do it by source address on the **same** host name. A separate internal host name for administration does not work well: `APP_URL` names one origin, and the cross-origin check refuses unsafe requests whose `Origin` differs from it.

The administrator-only endpoints are mixed with user endpoints under `/api/`. Notably `/api/users/me` (every user's own profile and MFA settings) and `/api/shares/{id}` are **not** administrator endpoints, so the rule must not catch them. Example for nginx:

```nginx
# Administrator-only API, reachable only from the office network (192.0.2.0/24)
location ~ ^/api/(admin|settings|users(?!/me)|auth-providers|backups|ip-bans|logs|audit|access-review|stats|themes|backgrounds|ui-languages|email-templates|email-languages|storage|multitenant)(/|$) {
    allow 192.0.2.0/24;
    deny  all;
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

The admin screens in the browser will then show errors from other networks, which is the intended effect. Paths can change between versions: check the router (`internal/app/server.go`, see [Request Flow](Request-Flow)) after each upgrade, and test that normal users can still sign in, edit their profile and manage their shares from outside.

---

## 4. Container hardening (Docker and Compose)

The official image is already built for a locked-down runtime:

- It runs as **UID/GID 10001** (`USER 10001:10001`), never as root.
- It needs only `/data` (writable volume) and `/tmp` writable; the root filesystem can be read-only.
- It needs **no Linux capabilities**.
- It contains a `HEALTHCHECK` (`sendora healthcheck`, against `/api/health`); no `wget` or shell tools are needed for it.
- Since 0.1.5 it is based on Debian 13 "trixie" slim with base images pinned by digest, contains **no setuid or setgid programs** and no `sqlcipher` shell, and carries OCI labels (`org.opencontainers.image.version`, `revision`, `source`, ...).

### 4.1 Compose

The shipped `deploy/compose/docker-compose.yml` already sets `read_only`, a `tmpfs` for `/tmp`, `no-new-privileges`, `cap_drop: ALL` and (since 0.1.5) resource limits (`mem_limit: 1g`, `cpus: 2`, `pids_limit: 200`). The Caddy service of the HTTPS override is pinned by digest and runs the same way, with only `NET_BIND_SERVICE` added. A complete hardened service:

```yaml
services:
  sendora:
    image: ghcr.io/sendora-app/sendora:${SENDORA_VERSION:?set SENDORA_VERSION in .env}
    restart: unless-stopped
    user: "10001:10001"
    ports:
      - "127.0.0.1:8080:8080"          # or no ports at all behind the Caddy override
    environment:
      APP_URL: https://files.example.com
      SENDORA_DB_KEY_FILE: /run/secrets/sendora_db_key
      SENDORA_DB_INITIALIZE: "false"
      SENDORA_TRUSTED_PROXIES: 172.31.250.0/24
      TZ: UTC
    env_file:
      - path: sendora.env
        required: false
    volumes:
      - ./data:/data
    secrets:
      - sendora_db_key
    read_only: true
    tmpfs:
      - /tmp:size=1g
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    mem_limit: 1g
    cpus: 2
    pids_limit: 256

secrets:
  sendora_db_key:
    file: ./database.key
```

Why each line matters:

| Setting | Effect |
|---|---|
| `user: "10001:10001"` | Explicit, in case someone builds a derived image that changes `USER`. |
| `read_only: true` | An attacker who gets code execution cannot modify the binary or drop tools into the image filesystem. |
| `tmpfs: /tmp:size=1g` | Gives Sendora a small, size-limited scratch space without making the root filesystem writable. |
| `cap_drop: ALL` | Removes all Linux capabilities; Sendora needs none (it listens on unprivileged port 8080). |
| `no-new-privileges` | Blocks privilege gain through setuid binaries. |
| `mem_limit`, `cpus`, `pids_limit` | Limits damage from a runaway process or an abusive workload on a shared host. SQLite keeps temporary data in memory, so do not set memory too low; 1 GiB matches the Kubernetes example. |

**Host folder ownership (Linux):**

```sh
mkdir -p data
sudo chown 10001:10001 data && sudo chmod 700 data
sudo chown root:10001 database.key && sudo chmod 0440 database.key
```

Sendora restricts its directories to `0700` and its database files to `0600`. Also protect `.env` and `sendora.env` with `chmod 600`.

### 4.2 `docker run`

```sh
docker run -d --name sendora \
  --restart unless-stopped \
  --user 10001:10001 \
  --read-only --tmpfs /tmp:size=1g \
  --cap-drop ALL --security-opt no-new-privileges:true \
  --memory 1g --cpus 2 --pids-limit 256 \
  -p 127.0.0.1:8080:8080 \
  -v /srv/sendora/data:/data \
  -v /srv/sendora/database.key:/run/secrets/sendora_db_key:ro \
  -e SENDORA_DB_KEY_FILE=/run/secrets/sendora_db_key \
  -e APP_URL=https://files.example.com \
  -e SENDORA_TRUSTED_PROXIES=127.0.0.1 \
  ghcr.io/sendora-app/sendora:X.Y.Z
```

### 4.3 Pin image versions and digests

- Use a **release version**, never `latest`. `latest` moves with every new release, so a restart could silently upgrade (and database migrations cannot be undone without a backup).
- For full reproducibility pin the **digest**. Find it with:

  ```sh
  docker buildx imagetools inspect ghcr.io/sendora-app/sendora:X.Y.Z
  ```

  and use it in `.env`. The Compose file builds the reference as `sendora:${SENDORA_VERSION}`, so this works:

  ```sh
  SENDORA_VERSION=X.Y.Z@sha256:<digest from the command above>
  ```

- The release workflow also publishes a `MAJOR.MINOR` tag that moves with patch releases. Pin the full version or digest in production.

### 4.4 Verify the image (signature, provenance and SBOM)

Since 0.1.5 the [release workflow](https://github.com/sendora-app/sendora/blob/main/.github/workflows/release.yml) builds the image natively for `linux/amd64` and `linux/arm64` (no emulation), only after the full test suite passed for that tag, signs it **keylessly with [cosign](https://docs.sigstore.dev/)** and publishes GitHub **build-provenance** and **SBOM (SPDX)** attestations. A manual release never overwrites a published version. Verify by digest; take the digest of a version from the package page or with `docker buildx imagetools inspect ghcr.io/sendora-app/sendora:X.Y.Z`.

Signature (cosign 3 or newer):

```sh
cosign verify ghcr.io/sendora-app/sendora@sha256:<digest> \
  --certificate-identity-regexp '^https://github.com/sendora-app/sendora/.github/workflows/release.yml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Build provenance and SBOM attestations (GitHub CLI):

```sh
gh attestation verify oci://ghcr.io/sendora-app/sendora:X.Y.Z -R sendora-app/sendora
gh attestation verify oci://ghcr.io/sendora-app/sendora:X.Y.Z -R sendora-app/sendora \
  --predicate-type https://spdx.dev/Document/v2.3
```

A successful check proves that the image was built from this repository's release workflow for a version tag; it says nothing about whether the code is free of vulnerabilities. Pin the verified digest afterwards ([4.3](#43-pin-image-versions-and-digests); in Kubernetes `image: ghcr.io/sendora-app/sendora:X.Y.Z@sha256:<digest>`). Use the SBOM with a vulnerability scanner (for example Trivy or Grype) before you upgrade; the project itself runs govulncheck, npm audit, CodeQL and a weekly Trivy scan of the image.

Images up to and including 0.1.4 were published before signing was introduced and have **no signature or GitHub attestations**. For those, or if you need your own chain of trust, build the image yourself from a reviewed tag (see [Installation From Source](Installation-From-Source)) and sign it in your own pipeline. Policy engines such as Kyverno or Sigstore policy-controller can enforce the signature at admission time with the identity and issuer above.

---

## 5. Kubernetes hardening

Start from the example [deploy/kubernetes.yaml](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes.yaml) (or `deploy/kubernetes-multi-tenant.yaml`); it already contains most of what follows. It creates the `sendora` namespace with Pod Security "restricted" enforced and a dedicated `sendora` ServiceAccount with `automountServiceAccountToken: false`. Since 0.3.0 the NetworkPolicies are **not** part of the manifest: they are in the separate files `deploy/networkpolicy.yaml` and `deploy/networkpolicy-multi-tenant.yaml`, to apply when your CNI enforces NetworkPolicy ([5.3](#53-networkpolicy)). The [Helm chart](https://github.com/sendora-app/sendora/blob/main/docs/helm.md) (`deploy/helm/sendora`, all three flavours) renders restricted-PSS pods as well; its NetworkPolicy is off by default (`networkPolicy.enabled`). Full installation steps: [Kubernetes Deployment](Kubernetes-Deployment).

### 5.1 Pod and container `securityContext`

```yaml
spec:
  serviceAccountName: sendora               # own account, no roles bound
  automountServiceAccountToken: false        # Sendora never talks to the Kubernetes API
  enableServiceLinks: false
  terminationGracePeriodSeconds: 60
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001                           # makes the 0440 key Secret readable
    fsGroupChangePolicy: OnRootMismatch
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: sendora
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      volumeMounts:
        - name: data
          mountPath: /data
        - name: tmp
          mountPath: /tmp
        - name: database-key
          mountPath: /run/secrets/sendora
          readOnly: true
  volumes:
    - name: tmp
      emptyDir:
        sizeLimit: 1Gi
    - name: database-key
      secret:
        secretName: sendora-db-key
        defaultMode: 0440                    # root-owned, group 10001 via fsGroup
        items:
          - key: database.key
            path: database.key
```

Why: `automountServiceAccountToken: false` removes the API token an attacker could otherwise use from inside the pod. `seccomp RuntimeDefault` blocks rarely needed, risky system calls. The `0440` key projection passes Sendora's key check (no group-write, no "other" access, owner root).

### 5.2 Pod Security "restricted"

The example Deployment (without the commented init container) meets the **restricted** Pod Security Standard, and the manifest's `Namespace` object already carries the `enforce`, `audit` and `warn` labels for `restricted`. For a namespace you create yourself, label it:

```sh
kubectl label namespace sendora \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted
```

**Volume ownership without the root init container.** Sendora restricts `/data` to mode `0700` at start, which requires that the volume root is **owned by UID 10001**. `fsGroup` changes only the group, and does not give permission to `chmod`. Storage that cannot set the owner (for example hostPath/local-path on kind, minikube or k3s) fails with `chmod /data: operation not permitted`. The example's commented `volume-owner` init container fixes that, but it runs as root, which "restricted" forbids. Alternatives that keep the namespace restricted:

1. **Storage that sets ownership.** Many CSI drivers support it, for example a provisioner parameter or mount option for the UID/GID (`uid=10001,gid=10001` for SMB/Azure Files, an access point with owner UID 10001 for NFS/EFS). Check your driver's documentation.
2. **Pre-provisioned volume.** The storage administrator creates the PersistentVolume with its root already owned by `10001:10001` and mode `0700`, and binds it to the claim.
3. **One-time fix outside the restricted namespace.** Before the first start (and after restoring files), let a cluster administrator run the `chown 10001:10001 /data && chmod 700 /data` step once, for example from a short-lived Job in a namespace with the `privileged` level, or by temporarily relabelling the namespace and labelling it back right after. Remember that restored files must be owned by UID 10001 too.

### 5.3 NetworkPolicy

Start with a default deny, then allow only what Sendora needs. NetworkPolicies need a CNI plugin that enforces them (Calico, Cilium, Antrea and most managed offerings do); on a CNI that does not (kindnet, plain Flannel, ...) Kubernetes accepts them and silently ignores them, so check yours before relying on them.

NetworkPolicies are **recommended, but not applied by default**. Since 0.3.0 the manifests contain none; the recommended policies are in [`deploy/networkpolicy.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy.yaml) (single-tenant) and [`deploy/networkpolicy-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy-multi-tenant.yaml) (multi-tenant), applied with `kubectl apply -f deploy/networkpolicy.yaml` after the manifest. Re-applying a 0.3 manifest does not delete policies that an earlier manifest created. For the Cluster flavour see the [Cluster quickstart](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md#45-networkpolicy-recommended-not-applied); the Helm chart renders its own variant with `networkPolicy.enabled: true`.

`deploy/networkpolicy.yaml` contains a `default-deny` policy for the namespace and a `sendora` policy that allows ingress on port 8080 only from the namespace of your ingress controller, and egress only to cluster DNS, HTTPS (443) and SMTP (587, 465) to any address except link-local `169.254.0.0/16`. **Replace the placeholder** `kubernetes.io/metadata.name: ingress-controller-namespace` with your controller's or gateway's namespace before applying, or all traffic to Sendora is blocked. Narrow the HTTPS and SMTP rules as below, or remove them when you use no login provider or no mail. The examples below show a stricter variant.

**Ingress: only from the Ingress controller.** This also makes it safe to put the controller's pod network in `SENDORA_TRUSTED_PROXIES`, because no other pod can reach Sendora and forge `X-Forwarded-For`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sendora-default-deny
  namespace: sendora
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sendora-ingress
  namespace: sendora
spec:
  podSelector:
    matchLabels:
      app: sendora
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx     # your controller's namespace
          podSelector:
            matchLabels:
              app.kubernetes.io/name: ingress-nginx          # your controller's pod labels
      ports:
        - protocol: TCP
          port: 8080
```

Kubelet health probes are not affected by NetworkPolicy on most CNIs.

**Egress: only DNS, SMTP and the identity provider.**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sendora-egress
  namespace: sendora
spec:
  podSelector:
    matchLabels:
      app: sendora
  policyTypes:
    - Egress
  egress:
    # DNS
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
    # SMTP relay (use your server's address and SENDORA_SMTP_PORT: 587, 465 or 25)
    - to:
        - ipBlock:
            cidr: 192.0.2.25/32
      ports:
        - protocol: TCP
          port: 587
    # Identity provider (HTTPS). Replace with your provider's ranges or an egress proxy.
    - to:
        - ipBlock:
            cidr: 192.0.2.0/24
      ports:
        - protocol: TCP
          port: 443
```

Notes:

- Sendora contacts the identity provider from the server (discovery, token exchange, signing keys) for OIDC, Entra, Google and GitHub logins. Large providers such as Microsoft Entra ID use many, changing IP ranges, which plain NetworkPolicy (IP-based) handles poorly. Options: a CNI with **FQDN policies** (Cilium `toFQDNs`, Calico DNS policies) allowing for example `login.microsoftonline.com`, or an **egress HTTP proxy**. Since 0.1.5 provider requests **no longer use `HTTP_PROXY`/`HTTPS_PROXY`**, so an egress proxy must be transparent; SMTP does not use a proxy either.
- Since 0.1.5 outgoing OpenID Connect requests time out after 5 seconds, follow at most 3 redirects and refuse loopback, link-local and cloud-metadata addresses after DNS resolution. Private (RFC 1918) networks stay reachable on purpose, so an egress policy is still your defence if an administrator account is misused to point a provider at an internal address.
- Without login providers and SMTP, egress can be DNS only (or nothing at all).
- With an object store allow egress to the provider's endpoints (TCP 443; a MinIO on port 9000 needs its own rule). GKE workload identity also needs `169.254.169.254/32` port 80, which the example policy blocks. See [Storage backends](Storage-Backends#kubernetes-and-network).
- In multi-tenant mode the SSRF guard refuses private targets for tenant-configured servers in the application itself; keep the egress policy anyway as the second layer. It matters more there, because tenant administrators choose SMTP, sign-in and webhook targets.

### 5.4 Resources, replicas and disruptions

```yaml
spec:
  replicas: 1
  strategy:
    type: Recreate
  template:
    spec:
      containers:
        - name: sendora
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
              ephemeral-storage: 256Mi
            limits:
              cpu: "2"
              memory: 1Gi
              ephemeral-storage: 2Gi     # the 1Gi /tmp emptyDir plus container logs
```

- **Exactly one replica, `Recreate` strategy** (single and multi flavours). Sendora uses SQLite and process-local jobs, locks and rate-limit counters. Two pods on the same data would corrupt state; `RollingUpdate` would briefly run two. Never add a HorizontalPodAutoscaler. Only the Cluster flavour runs several web and controller replicas ([Cluster quickstart](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md)).
- **Requests and limits** keep one tenant from starving the node and protect Sendora from noisy neighbours. The `/tmp` `emptyDir` has `sizeLimit: 1Gi`.
- **PodDisruptionBudget.** With one replica, a PDB of `minAvailable: 1` (or `maxUnavailable: 0`) **blocks node drains forever** and stalls cluster upgrades. Either do not create a PDB and accept a short outage during a drain, or plan maintenance windows. A brief restart is safe: Sendora shuts down gracefully within the 60 s grace period, uploads resume from the last chunk, and rate-limit counters reset (address blocks are stored in the database and survive).

### 5.5 Secrets encryption at rest and RBAC

**Encrypt Secrets at rest** in etcd. On managed clusters enable the provider's KMS encryption option. On self-managed control planes configure the API server with an `EncryptionConfiguration`, preferably with a KMS provider:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - kms:
          apiVersion: v2
          name: my-kms
          endpoint: unix:///var/run/kms-plugin/socket.sock
      - identity: {}
```

**RBAC.** The single and multi flavours need no Kubernetes API permissions; the example manifest uses its own `sendora` ServiceAccount with no roles bound and `automountServiceAccountToken: false`. (The Cluster flavour's controllers need a Role for Leases and TokenReview; web pods hold no master key. See [docs/helm.md](https://github.com/sendora-app/sendora/blob/main/docs/helm.md#9-security-notes).) The bigger risk is people:

- `get`/`list` on **Secrets** in the namespace reveals the database key.
- `pods/exec`, `pods/attach` and `pods/portforward` give a shell or a direct connection that bypasses the Ingress and NetworkPolicies.
- Write access to Deployments lets someone mount the key into another container.
- Read access to **pod logs** reveals the setup code until first-run setup is done.

Give day-to-day operators a role without those rights:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: sendora-operator
  namespace: sendora
rules:
  - apiGroups:
      - ""
    resources:
      - pods
      - pods/log
      - services
      - persistentvolumeclaims
      - configmaps
      - events
    verbs:
      - get
      - list
      - watch
  - apiGroups:
      - apps
    resources:
      - deployments
    verbs:
      - get
      - list
      - watch
  - apiGroups:
      - apps
    resources:
      - deployments/scale
    verbs:
      - get
# No secrets, no pods/exec, no pods/portforward, no deployment updates.
```

Keep the off-cluster copy of the database key outside the cluster's reach entirely.

---

## 6. Application settings that harden

Every setting below can be changed in **Admin → Settings** or pinned with an environment variable `SENDORA_<SETTING>` (ConfigMap or `sendora.env`). A pinned setting wins at every start and is **read-only** in the admin screen, which is itself a hardening measure: a stolen administrator session cannot quietly switch it off. Full list: [Configuration](Configuration).

Since 0.1.5 the security-related settings (two-step verification, account password policy, sessions, audit log, administrator network) are on the **Admin → Security** tab. Changing them needs a recent re-authentication (step-up, see [6.5](#65-idle-sign-out-session-limits-and-step-up)), and every change is written to the [audit log](Audit-Log) with the old and new value.

> **Caution with pinning.** Values from the environment skip the admin screen's safety checks. The screen refuses to enforce MFA before the acting administrator has a factor, and refuses to turn off local login before an administrator is linked to an external provider. `SENDORA_MFA_POLICY` and `SENDORA_LOCAL_LOGIN_ENABLED` do **not** check this. Set them in the screen first, confirm you can still sign in, and only then pin them.

A good baseline for an internal company instance:

```sh
SENDORA_ALLOW_SELF_REGISTRATION=false
SENDORA_MFA_POLICY=privileged          # administrators and auditors; "all" for sensitive data
SENDORA_ACCOUNT_PASSWORD_MIN_LENGTH=12
SENDORA_ACCOUNT_PASSWORD_HISTORY=5
SENDORA_PASSWORD_BREACH_CHECK_ONLINE=true   # optional, Have I Been Pwned range check
SENDORA_ADMIN_STEPUP_MINUTES=5
SENDORA_ADMIN_IDLE_LOGOUT_MINUTES=15
SENDORA_NOTIFY_NEW_SIGNIN=true
SENDORA_IDLE_LOGOUT_MINUTES=60
SENDORA_IP_BAN_ENABLED=true
SENDORA_IP_BAN_ALLOWLIST=192.0.2.0/24
SENDORA_SHARE_PASSWORD_MIN_LENGTH=10
SENDORA_MAX_EXPIRY_TIME=30
SENDORA_MAX_SHARE_SIZE=2048
SENDORA_DEFAULT_STORAGE_QUOTA_BYTES=10000000000
SENDORA_AUDIT_RETENTION_DAYS=365
SENDORA_AUDIT_FORWARD_STDOUT=true      # or SENDORA_AUDIT_FORWARD_SYSLOG / _WEBHOOK_URL
# SENDORA_ALLOW_REVERSE_SHARES=false   # if nobody uses upload invitations
```

### 6.1 Registration

| Setting | Default | Recommendation |
|---|---|---|
| `allow_self_registration` | `false` | Keep off unless you need it. |
| `registration_email_domains` | empty (no restriction) | If registration is on, list your own domains (one per line or comma separated). |
| `require_email_verification` | `true` | Keep on, so a domain restriction cannot be bypassed with someone else's address. |

Accounts created by public registration that never confirm their address are removed after 48 hours. With self-registration on, a determined attacker can still find out whether an address has an account. Registration domain restrictions do **not** apply to external login providers: use the provider's own tenant or domain controls, and its "Create accounts on first login" switch (`SENDORA_PROVIDER_<ID>_ALLOW_REGISTRATION`, default `false`).

### 6.2 Multi-factor authentication

| Setting | Values | Notes |
|---|---|---|
| `mfa_policy` | `optional` on new installations (existing installations keep their stored value); also `off`, `admins`, `privileged`, `all` | `off`: no enrolment and no reminder at all. `optional`: nobody is forced, everyone can set it up. `admins`: required for administrators. `privileged`: required for administrators **and** auditors. `all`: required for every local account. Use `admins` or `privileged` at least; `all` for sensitive data. A corrupt value fails closed to `all`. |
| `mfa_reminder_days` | `1` (`0` = at the next sign-in) | Local-password accounts without a second factor get a "Two-step verification is not set up yet" dialog (*Set up now* / *Remind me later*); a dismissed reminder returns after this many days. Not shown with `off`, to provider accounts or to guests. |
| `mfa_totp_enabled` | `true` | Authenticator apps (TOTP). |
| `mfa_webauthn_enabled` | `true` | Passkeys and security keys; need an `https://` `APP_URL` with a domain name. Stronger than TOTP against phishing. |

Safe order: `optional` → every administrator (and auditor) enrols and stores the 10 recovery codes → `admins`, `privileged` or `all`. A required policy applies only to local accounts. Users get an email when a factor is added or removed or recovery codes are regenerated. Resetting another user's MFA is a two-step flow since 0.1.5: the administrator's request mails a 24-hour confirmation link to the user's verified address, and the factors are removed only when the user confirms (without a verified address use `sendora-db mfa-reset`). Per user an administrator can set `required` (force even under `optional`) or `exempt` (for example a service account; setting it is logged). MFA covers **local accounts** only; guests and external-login-only accounts rely on the provider's MFA and Conditional Access. Passkeys have been tested against a software authenticator, not every real device: try yours before making MFA mandatory, and keep a recovery code.

### 6.3 Password policy

| Setting | Default | Recommendation |
|---|---|---|
| `account_password_min_length` | `8` (8 to 72; a stored lower value is raised to 8) | 12 or more. Length beats composition rules. |
| `account_password_require_upper` / `_lower` / `_digit` / `_symbol` | `false` | Optional. |
| `password_breach_check_online` | `false` | Turn on if the server may reach `api.pwnedpasswords.com`: new passwords are checked against Have I Been Pwned with k-anonymity (only the first 5 hex characters of the SHA-1 hash leave the server; 3-second timeout; if the service cannot be reached the password is accepted and a warning is logged). |
| `account_password_max_age_days` | `365` on new installations, `0` on installations upgraded with existing accounts (0 to 365, `0` = never) | Local passwords older than this must be changed. Keep 365 or use 0 together with screening and MFA (NIST SP 800-63B prefers those over frequent rotation). |
| `account_password_history` | `5` (0 to 24, `0` = no check) | A new password may not equal the current one or the last N (stored as bcrypt hashes only). |

The policy applies wherever a local password is set (setup, registration, reset, profile, admin-created users). Since 0.1.5 every new account password is also **screened**: it is refused when it is on the embedded list of common passwords, contains the username, the local part of the email address or the application name, or is a simple repetition or sequence. Existing passwords keep working until they are next changed or expire; sign-in never checks the composition policy. Passwords are limited to 72 bytes (bcrypt, cost 12 for new hashes; older hashes are upgraded at the next sign-in).

**Maximum age.** An expired local password must be changed before anything else: at the next sign-in, or, for a session that is already running, within one access-token lifetime, which ends the running session so the user signs in again and then chooses a new password. A banner warns from 14 days before expiry, and one email (`password_expiry_warning`) is sent 7 days before (verified address, SMTP and a public URL needed). Guests, provider-only accounts and users an administrator marks *Exempt from password rotation* under Users are not affected (the exemption is audited). The access review shows each account's password age and expiry date. More: [Accounts and authentication](Accounts-and-Authentication).

**Administrators cannot set another user's password** (since 0.1.5): use *Send password reset link*, which mails a one-time link to the user's verified address.

### 6.4 Lockout and address blocking

Two independent protections:

| | Account lockout | Address blocking |
|---|---|---|
| Trigger | 5 consecutive failed local password or second-step attempts on one account | 10 failed attempts within 10 minutes from one address (IPv6: one /64), across accounts and share passwords |
| Effect | That account's local password sign-in is locked for 15 minutes | The address gets HTTP 429 on sign-in style routes for 30 minutes, doubling for repeat offenders up to 24 hours |
| Configurable | No | `ip_ban_enabled` (default `true`), `ip_ban_allowlist` |
| Undo | Admin → Users → unlock | Admin → Security → Unblock |

**Address blocking** covers login, two-step, share unlock, registration and password reset, invite accept, setup and external login start. Public downloads, previews, token refresh and normal signed-in use keep working. Blocks are stored in the database, so a restart does not lift them; strikes are forgotten after 24 hours without a new block.

- **Allowlist your own network** (`ip_ban_allowlist`, up to 50 addresses or CIDRs). Allowlisted addresses are never counted or blocked. They are still subject to the per-route rate limits.
- It only works with a correct `SENDORA_TRUSTED_PROXIES` ([3.2](#32-set-sendora_trusted_proxies)).
- **Recovery** if you blocked yourself and cannot reach Admin → Security: start with `SENDORA_DISABLE_IP_BANS=true`, unblock, then remove the variable.

Account lockout is a deliberate trade-off: anyone who knows a username can lock that account's password sign-in for 15 minutes. External-provider logins and existing sessions are not affected.

### 6.5 Idle sign-out, session limits and step-up

| Setting | Default | Notes |
|---|---|---|
| `idle_logout_minutes` | `60` (0 to 10080, `0` = never) | Do not use `0` in production. |
| `admin_idle_logout_minutes` | `15` (`0` = same as `idle_logout_minutes`) | Administrators get the stricter of the two. |
| `admin_stepup_minutes` | `5` (1 to 60) | Critical administrator actions (deleting or erasing users, administrator/auditor role changes, sign-in providers, security settings, backup download/delete/restore, MFA reset requests) need a sign-in or confirmation not older than this: the second factor if enrolled, otherwise the password; provider-only administrators without a factor sign in at the provider again. |
| `provider_session_max_hours` | `24` (1 to 720) | Sessions started through a sign-in provider (and every session of an account without a local password) must sign in at the provider again after this many hours, so an account disabled at the identity provider loses access here as well. |
| `notify_new_signin` | `true` | Email on a sign-in from a browser family and network not seen for the account in 30 days (only keyed hashes are stored). |

Users see and end their own sessions under Profile → *Your sessions* (also "Sign out all other sessions"); administrators can sign a user out everywhere. Signing a session out ends its access tokens immediately. A disabled account cannot sign in at all, its sessions end at once and its share links answer like expired shares; nothing is deleted.

Fixed session limits (not configurable): access tokens live 15 minutes; a session lasts at most **30 days** after sign-in; refresh tokens are single use, and reuse of an old one more than 60 seconds later signs out **all** sessions of that account. Server side, a refresh token older than the idle limit plus 20 minutes is rejected. Guest sessions are exempt from the idle limit. Running uploads and downloads keep the session alive.

### 6.6 Shares

| Setting | Default | Recommendation |
|---|---|---|
| `require_share_password` | `false` | `true` if shares regularly contain confidential data. |
| `share_password_min_length` | `8` | 10 or more if passwords are required. |
| `share_password_require_upper` / `_lower` / `_digit` / `_symbol` | `false` | Optional. |
| `max_expiry_time` (days) | `30` (`0` = no maximum) | Keep a maximum; links are bearer tokens. |
| `default_expiry_time` (days) | `7` | Short defaults reduce forgotten links. |
| `max_share_size` (MB) | `2048` (`0` = no limit) | Match your disk and use case. |
| `allow_preview` | `true` | Previews are sandboxed; SVG, HTML and PDF are never previewed inline. Turn off if you do not need them. |
| `auto_clean_files`, `clean_files_days` | `true`, `7` | Keep on so expired files are actually deleted. |

Share and invitation links (and their QR codes) are bearer capabilities: whoever has the link has access. Send share passwords through a separate channel. Expiry cannot revoke a copy already downloaded.

### 6.7 Quotas

`default_storage_quota_bytes` (default 10 GB, in bytes; `0` means zero storage, not unlimited) applies to every user without a personal override. Usage includes reserved bytes of unfinished uploads; guest uploads count against the inviting user. Quotas do **not** limit bandwidth, backups or temporary download snapshots (`SENDORA_VERIFIED_DOWNLOAD_MAX_BYTES`, default 16 GiB per snapshot): monitor disk space separately.

### 6.8 Mail limits

Built in and not configurable: a signed-in user may send notification and invitation emails to at most **100 recipients per hour**, the whole instance to **500 per hour**; download notifications are limited to one per share per minute; mail goes through a bounded queue. Changing the SMTP server, port, user or TLS mode requires typing the SMTP password again, so a hijacked admin session cannot redirect it. Use `SENDORA_SMTP_TLS=starttls` or `tls`, not `none`, unless the relay is local.

### 6.9 Audit log

The audit log is **always on** and tamper-evident: every record is chained to the previous one with an HMAC-SHA256 keyed with the `audit-mac` data key (wrapped under the key derived from the database key), so editing, deleting, inserting or reordering a record is detected at a definite sequence number. Since 0.3.0 the actor name, target and detail of each record are also encrypted per row under the `audit-enc` key. A chain written by 0.2 does not verify under the new `audit-mac` key after the upgrade; the records stay. Details: [Audit log](Audit-Log).

| Setting | Default | Notes |
|---|---|---|
| `audit_retention_days` | `90` (90 to 365) | Lower values are refused and a stored value below 90 is raised, so evidence cannot be wiped by lowering the retention. Use 365 if your policy asks for a year. |
| `audit_log_ip` | `false` | Store the client address in records (and the recipient address of downloads). Turn on if you need addresses for investigations and your privacy policy allows it. |
| `audit_forward_stdout` | `false` | One JSON line per record on standard output, for the container log collector. |
| `audit_forward_syslog`, `audit_forward_syslog_tls` | empty, `true` | `host:port`; RFC 5424 over TCP, TLS with certificate verification by default. |
| `audit_forward_webhook_url` | empty | HTTPS `POST` of JSON batches; bearer token from the file named by `SENDORA_AUDIT_FORWARD_WEBHOOK_TOKEN_FILE`. Never put credentials in the URL. |

**Forward the log off the host.** A copy outside the server survives an attacker who controls it. Every forwarded record carries `seq`, `prev_hash` and `hash`, and every five minutes (and at start and stop) a chain-head heartbeat `{"sendora_audit_chain_head":{...}}` reports the current end of the chain: a head that moves backwards, or missing records below it, means the local log was changed or truncated. Delivery never blocks Sendora; per-destination status is shown under Admin → Security → Logging and in `GET /api/audit/status`.

**Who can read it.** Administrators and the read-only **auditor** role read the same log (Admin → Audit log), with CSV or JSON Lines export including the chain hashes. Every export is itself recorded before it is served; if that record cannot be written, the export is refused. Shares appear only as `share#N`, never with name, link ID or file name.

**Verify offline** (also after restoring a backup):

```sh
sendora-db audit-verify -source /data/sendora.db -key-file /run/secrets/sendora_db_key   # add -json for machine output
```

It exits non-zero on a break. Critical administrator actions write an `attempted` record before they run and are refused with 503 when that record cannot be stored.

### 6.10 Reverse shares (upload invitations)

If nobody needs guests to upload files, set `allow_reverse_shares=false`. This also stops invitations that were already sent. When enabled, a guest never receives the link of the share created from their upload (only the inviter does), so an invitation cannot be used to publish files on your domain. Invite tokens are stored in the database in plain text.

### 6.11 External-login-only mode and its recovery

With an identity provider such as Microsoft Entra ID you can turn off local passwords (`local_login_enabled=false`), so all sign-ins go through the provider's MFA and Conditional Access. The admin screen allows this only when at least one provider is enabled **and** your own account is linked to it. Because there is no way to link a provider to an existing account afterwards, the administrator link only exists if the administrator signed in through the provider at first external sign-in.

Before you switch:

1. Test sign-in through the provider with a second administrator account.
2. Keep at least two administrators linked to the provider.
3. Write down the recovery procedure below.

**Recovery** when the provider fails or is misconfigured: start Sendora with `SENDORA_FORCE_LOCAL_LOGIN=true`. Local sign-in is active again without changing the stored setting, and a warning is logged at every start. Fix the provider, then **remove the variable** and restart. An account needs a local password for this to help, so keep one break-glass administrator with a strong local password and MFA, stored securely.

### 6.12 Privacy, terms and personal data

`privacy_url` and `terms_url` (https) add links to the footer, the sign-in page and public share pages. With `terms_acceptance_required=true` and a `terms_version`, every signed-in account accepts the current version once (`terms_accepted` in the audit log); changing the version asks everyone again. Users can download their data and delete their own account; administrators can erase an account under Users. See [Compliance and privacy](Compliance-and-Privacy).

### 6.13 Object storage

Share files can live in an S3-compatible service, Azure Blob Storage or Google Cloud Storage ([Storage backends](Storage-Backends)). Sendora encrypts every file before upload, so the provider never sees contents, names or keys; it does see sizes and access times.

| Measure | Why |
|---|---|
| Private bucket, block public access, TLS-only policy | Ciphertext only, but no reason to expose it |
| Least-privilege credentials for one bucket or prefix, or workload identity (IRSA, Azure workload identity, GKE) | A leaked key then reaches only Sendora's objects |
| Secrets from `_FILE` (`SENDORA_STORAGE_S3_SECRET_KEY_FILE`, ...) | Keeps them out of the environment and the ConfigMap |
| Versioning or soft delete with a retention that matches your erasure statements | Protects against deletion by the provider or an attacker; state the retention in your privacy notice |
| Lifecycle rule to abort incomplete multipart uploads after 1 day | Housekeeping |
| `sendora-db verify-files` periodically | Detects missing, changed or orphan objects |
| Keep the database key out of the bucket | A remote backup copy plus the key would decrypt everything |

Changing storage settings, testing and migrating require a step-up and are audited; a stored secret cannot be redirected to another endpoint without re-entering it.

### 6.14 Multi-tenant platforms

| Measure | Why |
|---|---|
| Keep `platform_mfa_required=true` (default) | Without a second factor a stolen console password controls every tenant |
| Limit platform administrators; review the platform audit log | Every console action is recorded there (and tenant-affecting ones in the tenant's log) |
| Reach the console only from trusted networks if possible (`admin.<base domain>` at the proxy) | The console is the most powerful interface |
| Protect the master key like the database key, with an off-site copy | It derives every tenant's database key and, from that, its column, file and audit keys |
| Use the console's **Key management** tab after an incident | It shows each tenant's key status and forces a rotation for one or all tenants (step-up, written reason, audited, `SENDORA_KEY_OPS_PER_HOUR`); it never shows key material |
| Leave *Allow private network targets* off unless a tenant needs it | The SSRF guard keeps tenants away from the platform's network |
| Set storage limits for platform-provided storage and user quotas | Prevents one tenant from filling the platform's disk or bucket |
| Use `SENDORA_<SETTING>` variables for platform-wide policy (for example `SENDORA_MFA_POLICY=required`) | They apply to every tenant and are read-only there |

See [Multi-tenant](Multi-Tenant#security-and-isolation).

### 6.15 Encryption keys and rotation

Since 0.3.0 every database (each tenant's in multi-tenant mode) keeps versioned data keys for column encryption (`data`), blind indexes (`index`), settings secrets (`secrets`), audit text (`audit-enc`) and share files (`files`), plus the fixed `audit-mac` key, under an authenticated control log that is verified at every start: a database whose log or keys do not verify is refused.

| Measure | Why |
|---|---|
| Rotate keys after an incident or by policy in **Admin → Keys** (or `POST /api/admin/keys/rotate`; offline `sendora-db rotate-key`) | A background job re-encrypts values in batches, rebuilds blind indexes or rewrites files; a concurrent write is never lost |
| Retire old versions once nothing uses them (**Retire**, `sendora-db retire-key`) | A retired version can no longer decrypt anything |
| Keep `SENDORA_KEY_OPS_PER_HOUR` at its default (10) | Limits what a stolen administrator session can start |
| Run **Convert legacy files** after an upgrade from 0.2 (or `sendora-db files-reencrypt`) | Moves 0.2 files under the `files` key |

Rotate, retire and convert need a fresh step-up and are audited; the screens and APIs show versions, states and fingerprints, never key material. `audit-mac` cannot be rotated. What column encryption does and does not protect (for example sizes, timestamps and IDs stay in plaintext) is in [ENCRYPTION.md](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md#7-honest-limits).

---

## 7. Operations

### 7.1 Updates

Only the latest release receives security fixes. For each update:

1. Read the [changelog](https://github.com/sendora-app/sendora/blob/main/CHANGELOG.md).
2. Make a full backup ([7.2](#72-backups-and-restore-tests)).
3. Change the pinned version (and digest), verify the signature ([4.4](#44-verify-the-image-signature-provenance-and-sbom)), check the SBOM if you scan images, pull and restart.
4. Watch the log. Migrations run at start; going back means restoring the backup.

**Upgrading to 0.1.5** signs everyone out once (tokens are now signed with derived keys), and its new defaults (`mfa_policy` `optional`, password maximum age 365 days) apply only to new installations; an upgraded installation keeps its stored values and starts with password maximum age 0. The old `logging_enabled` / `log_retention_hours` settings and their variables are ignored and the old 24-hour event log is dropped: remove them from your ConfigMap or `sendora.env`.

**Upgrading to 0.3.0** is breaking for existing data ([upgrade notes](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md#upgrading-from-02-to-03)). Without `SENDORA_FLAVOUR`, 0.3 starts in the mode 0.2 used. A 0.2 database is refused until it is converted offline with `sendora-db upgrade-encryption -source /data/sendora.db -data-dir /data` (in multi-tenant mode first `sendora-db upgrade-encryption -platform -data-dir /data`, then every tenant with `-tenant <id>`); the tool writes a safety copy first. Share files written by 0.2 are refused (HTTP 503) until **Admin → Keys → Convert legacy files** or `sendora-db files-reencrypt` has converted them. The 0.2 audit chain does not verify under the new key. In Kubernetes the NetworkPolicies moved to `deploy/networkpolicy*.yaml` ([5.3](#53-networkpolicy)). Delete the safety copies once you have checked the installation.

**Upgrading to 0.2.0** changes nothing by default (local storage, single-tenant); `sendora-db` becomes a link to the main binary in the image. See [Upgrades and Backups](Upgrades-and-Backups#upgrading-to-020).

Subscribe to the repository's releases and security advisories on GitHub. Keep the host, container runtime, proxy and Kubernetes up to date as well. Details: [Upgrades and Backups](Upgrades-and-Backups).

### 7.2 Backups and restore tests

- **Admin → Backups** makes encrypted **database-only** backups, automatically about every 24 hours (7 kept by default). They do **not** contain the shared files.
- A **complete** backup is the whole data folder, taken while Sendora is stopped (or from a consistent volume snapshot):

  ```sh
  docker compose stop
  tar -czf sendora-backup-$(date +%F).tar.gz data
  docker compose start
  ```

- Share files uploaded since 0.1.2 are encrypted by Sendora (see [Encryption](Encryption)); files uploaded earlier, upload staging and branding images are **not**. Encrypt backup archives and the volume (disk or storage-class encryption) yourself.
- Backups made before an upgrade to 0.3 are 0.2 databases and need `sendora-db upgrade-encryption` after a restore.
- Store the database key **separately** from the backups. Store an external `JWT_SECRET` separately too.
- **Test a restore** at least after every major change: start a separate instance from the backup with the key, sign in, open a share and download a file. An untested backup is a hope, not a backup.
- Never expose the data directory, backups or raw database files through a web server.

### 7.3 Monitoring

- **Health endpoint**: `GET /api/health` returns `{"status":"ok"}` when the HTTP server is running (liveness; used by `sendora healthcheck`). It does **not** check the database, free disk space, SMTP or the HTTPS route.
- **Readiness** (since 0.1.5): `GET /api/health/ready` (no authentication) answers `200` or `503` with checks for the database, the last audit write, free disk (256 MiB), backup age (48 hours while backups are on) and the audit chain. Use it as the Kubernetes readiness probe and in external monitoring. Monitor the public URL end to end as well, and alert on disk usage of the data volume.
- **Metrics** (optional): `GET /api/metrics` serves Prometheus counters and gauges (sign-ins, MFA failures, audit write and forwarding failures, decrypt failures, address blocks, transfers) when `SENDORA_METRICS_TOKEN_FILE` names a token file; scrapers send `Authorization: Bearer <token>`. Without the file the endpoint answers 404. Alert on `sendora_audit_write_failures_total` and `sendora_audit_forward_dropped_total`.
- **Server log** (stdout): startup errors, configuration errors (naming the variable), warnings such as `SENDORA_FORCE_LOCAL_LOGIN=true is set` or `local login is disabled`, and the setup code before first setup. Alert on restarts and on these warnings. Sendora writes **no per-request access log**; use the proxy's logs for that.
- **Proxy logs**: watch for bursts of HTTP 429 (rate limits and address blocks) and 401/403 on `/api/auth/` routes.
- **Admin → Security**: review blocked addresses and the audit forwarding status from time to time.
- **Access review** (Admin → Access review, also for auditors): review accounts, roles, two-step status, last sign-in and password age periodically (for example quarterly) and export the result as evidence.
- **Certificates**: monitor certificate expiry if your proxy does not renew automatically.

### 7.4 What the audit log records, and what it does not

Sendora records sign-ins and failures, two-step and session events, account changes (created, disabled, erased, roles, password changed or reset, MFA reset requested and confirmed), every settings change with old and new value (secret values are never written), backups and imports, audit and access-review exports, address blocks, share and invitation events, decrypt failures and system events (start, stop, automatic backups and clean-up). Critical administrator actions get an `attempted` record first. A middleware records every other mutating request (`api_mutation`) and every refusal of a signed-in user (`access_denied`); unauthenticated requests are not recorded, so the log cannot be flooded from the internet.

It **never** records passwords, codes, tokens, secret setting values, share names, link IDs, file names or file contents, and stores client addresses only with `audit_log_ip` on. Records are written synchronously; a failed write is retried once, reported on stderr and counted. The complete list of actions is in [docs/compliance/AUDIT-EVENTS.md](https://github.com/sendora-app/sendora/blob/main/docs/compliance/AUDIT-EVENTS.md); see also [Audit log](Audit-Log) and [Compliance and privacy](Compliance-and-Privacy). Combine it with the proxy's access logs if you need request-level detail.

### 7.5 Incident response

| Situation | Action |
|---|---|
| Legitimate users or you are blocked | Admin → Security → **Unblock**. If you cannot reach it: start with `SENDORA_DISABLE_IP_BANS=true`, unblock, remove the variable. Add your network to the allowlist. |
| Account locked after failed passwords | Admin → Users → **unlock login**. |
| User lost their authenticator | Use a recovery code; otherwise Admin → Users → **reset MFA**: the user receives a 24-hour confirmation link at their verified address, and the factors are removed (and all sessions signed out) only when they confirm. Without a verified address use the offline `sendora-db mfa-reset` below. |
| The only administrator is locked out of MFA | Stop Sendora, then run offline: `sendora-db mfa-reset -source /data/sendora.db -key-file /run/secrets/sendora_db_key -user <name>`. Start Sendora again. |
| Account suspected compromised | Admin → Users → **disable** the account (sign-in refused, sessions and access tokens end at once, share links answer like expired; nothing is deleted) or **sign out everywhere**, then **force password reset** (mails the user a one-time reset link; the administrator never sees it). Reset its MFA if factors may be compromised. For external-login-only accounts, also disable the user at the provider. Check the [audit log](Audit-Log) for what the account did. |
| Sign everybody out | Set or change `JWT_SECRET` (or `JWT_SECRET_FILE`) and restart. Accounts are unaffected. |
| Audit chain broken (`audit_chain` fails in `/api/health/ready`, or `sendora-db audit-verify` reports a break) | Treat it as a possible compromise: the output names the first sequence number that does not verify. Compare with the forwarded copy, preserve the data folder and investigate before restoring. |
| Locked out by `admin_ip_allowlist` | Restart with `SENDORA_DISABLE_ADMIN_IP_ALLOWLIST=true`, fix the list, remove the variable. |
| SMTP or provider secret leaked | Rotate it at the mail provider or identity provider, update the Secret or file, restart. Provider type, client ID and issuer cannot change while accounts are linked; the secret can. |
| Share link leaked | Delete the share or change its password. Expiry and deletion cannot recall copies already downloaded. |
| Database key leaked | Assume the database, its backups and the encrypted share files are readable by whoever has the key **and** a copy of the data; copies already taken stay readable. The key file cannot be changed in place: move to a new key through a database import into a new instance ([2.1](#21-the-database-key)), then rotate the `data`, `index`, `secrets`, `audit-enc` and `files` keys in **Admin → Keys** ([6.15](#615-encryption-keys-and-rotation)) so that values and files are re-encrypted under keys the old key never wrapped. Restrict access to the data and its backups, rotate all other secrets, and let shares expire or remove them. |
| External provider down, local login disabled | Start with `SENDORA_FORCE_LOCAL_LOGIN=true`, remove it afterwards. |
| Object storage credentials leaked | Rotate them at the provider, enter the new secret in Admin → Storage (or update the Secret and restart). Changing only the credentials of the same bucket updates the stored location. Files stay encrypted. |
| Platform administrator locked out (multi-tenant) | Another administrator resets the authenticator in the console; otherwise stop the server and run `sendora-db platform-admin-reset -data-dir /data -key-file <master key> -user <name> -mfa` (and/or `-password`). |
| Tenant misbehaving (multi-tenant) | Suspend it in the console (answers 503 at once); check the platform audit log. |

Report vulnerabilities in Sendora itself privately through GitHub's **Security → Report a vulnerability** on the repository, not in a public issue. See [SECURITY.md](https://github.com/sendora-app/sendora/blob/main/SECURITY.md).

---

## 8. Known limitations to account for

Plan your deployment around these; they are documented trade-offs, not hidden bugs.

- **No independent review.** Sendora has not been audited or penetration tested.
- **Single instance** (single and multi flavours). SQLite, exactly one process per data directory. No high availability or multiple replicas. Share files can be in an object store; the database stays on the volume. The Cluster flavour (several replicas, PostgreSQL) is a **preview** and cannot be reached by upgrading a SQLite installation.
- **Multi-tenant isolation** is between tenants and from the console, not from the host operator, who holds the master key.
- **Share files are encrypted at rest** (see [Encryption](Encryption)); since 0.3.0 sensitive database columns are also encrypted per row. Not covered: files uploaded before 0.1.2, upload staging (`.part` files until an upload is completed), temporary download snapshots, branding images, old plaintext backups and some volume metadata. Keep using volume and backup encryption. Sendora is not zero-knowledge: the running server holds the key and sees the plaintext.
- **Key loss is final.** The data keys rotate online, but the database key file itself has no in-place rotation.
- **Account lockout can be triggered by anyone** who knows a username (15 minutes, password sign-in only).
- **Invite tokens are stored in plain text** in the (encrypted) database.
- **Outgoing OpenID Connect requests** refuse loopback, link-local and cloud-metadata targets (since 0.1.5), but private (RFC 1918) networks stay reachable on purpose; use egress controls.
- **Passkeys** are tested against a software authenticator and test vectors, not every real device. Keep recovery codes.
- **MFA does not cover** guests or external-login-only accounts (use the provider's MFA). No SMS or email codes.
- **Account existence can leak** through self-registration (register with an address, then try to sign in). Keep registration off or domain-restricted.
- **Registration domain restrictions** do not apply to external providers.
- **No linking** of additional login providers to existing accounts, so external-only mode needs administrators linked at their first external sign-in.
- **Unlock tokens in URLs** (`?token=`, 2 hours) can end up in proxy access logs.
- **Rate limits and blocking are not a complete DoS defence.** Rate counters are in memory and reset on restart. Add limits and monitoring at the proxy or a CDN; denial of service through unlimited traffic is out of scope for Sendora itself.
- **No antivirus scanning and no bandwidth quotas.** Storage quotas do not replace disk capacity planning.
- **Audit log integrity** is tamper-evident, not tamper-proof: someone with the database key and write access can rewrite the whole chain. Forward it off the host to keep an independent copy.
- **Audit records keep the former name** of an erased account until retention removes them (documented GDPR exception, see [Compliance and privacy](Compliance-and-Privacy)).
- **Images up to 0.1.4 are not signed**; from 0.1.5 on images carry a cosign signature and provenance and SBOM attestations.
- **Real-world integrations** (SMTP delivery, identity providers, browsers, reverse proxy settings, disaster recovery) must be validated in your own deployment.

See also: [Security Notes](Security-Notes), [Configuration](Configuration), [Kubernetes Deployment](Kubernetes-Deployment), [Docker Deployment](Docker-Deployment), [Accounts and Authentication](Accounts-and-Authentication), [Upgrades and Backups](Upgrades-and-Backups), [Troubleshooting](Troubleshooting).
