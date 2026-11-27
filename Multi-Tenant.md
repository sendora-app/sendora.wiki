One Sendora process can serve many organisations ("tenants") since 0.2.0, each on its own subdomain or custom domain, with its own users, settings, branding, SMTP server, sign-in providers, storage, shares, audit log and backups. Multi-tenancy is **optional**: without it Sendora runs exactly as a single-tenant installation. Since 0.3.0 this is the **Community multi-tenant** flavour (`SENDORA_FLAVOUR=multi`, or `SENDORA_MULTI_TENANT=true`) of the one Sendora image; the Cluster flavour (several replicas on Kubernetes with PostgreSQL, preview) is described in [`docs/CHOOSING-A-FLAVOUR.md`](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md) and [`docs/cluster/QUICKSTART.md`](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md).

See also: [Storage backends](Storage-Backends) · [Configuration](Configuration#multi-tenant-mode) · [Kubernetes deployment](Kubernetes-Deployment#multi-tenant-deployment) · [Security notes](Security-Notes) · the full reference [`docs/MULTI-TENANT.md`](https://github.com/sendora-app/sendora/blob/main/docs/MULTI-TENANT.md)

## How multi-tenancy works

This section explains multi-tenancy in plain language for administrators and decision makers. The sections after it give the technical details.

### Platform and organisations

A **platform** is one Sendora installation that serves several **organisations** (in the technical text also called *tenants*). Each organisation gets its own Sendora: its own web address, users, shares, settings, look and feel, and audit log. To the people of an organisation it looks like a Sendora of their own. They do not see that other organisations share the same server.

| Role | Who it is | What they do |
|---|---|---|
| **Platform administrator** | The party that runs the installation (for example an IT department, hosting company or MSP) | Creates and removes organisations, sets quotas and storage limits, verifies custom domains, chooses platform-wide settings. Works in the **platform console** on `admin.<base domain>`. |
| **Organisation administrator** | An administrator within one organisation | Manages that organisation's users, settings, branding, mail server, sign-in providers and storage, exactly like the administrator of a single installation. Sees only their own organisation. |
| **Users** | The people of one organisation | Upload, share and receive files as usual. They only ever see their own organisation. |

### How a visitor reaches the right organisation

Every organisation has its own host name. The platform looks only at the host name in the address bar to decide where a request goes:

| Address | Goes to |
|---|---|
| `acme.sendora.example.com` | the organisation with subdomain `acme` |
| `files.acme.com` (a verified custom domain) | the same organisation |
| `admin.sendora.example.com` | the platform console |
| any other address | a plain "page not found", the same for every unknown address, so nobody can probe which organisations exist |

```
  browser                     one Sendora process
 ─────────                   ─────────────────────────────────────────────────────
  acme.sendora.example.com ─┐
  files.acme.com ───────────┼──► router ──► Acme      ──► own database + own storage
  globex.sendora.example.com┼──► (by host) ──► Globex  ──► own database + own storage
  admin.sendora.example.com ┘            └──► platform console ──► platform database
                                                (organisations, quotas, domains;
                                                 counts only, no content)
```

### What is kept separate

| Kept separate per organisation | What that means |
|---|---|
| Database | Each organisation has its own encrypted database file. |
| Encryption keys | Each database has its own key, derived from the platform's master key, and its own data keys for column and file encryption, which the organisation can rotate. A link, sign-in session or file of one organisation does not work in another. |
| Files | Stored apart and encrypted with the organisation's own key, also when several organisations share one bucket. |
| Audit log | Each organisation has its own tamper-evident audit log; the platform has a separate one for console actions. |
| Settings and look | Branding, themes, email texts, policies, quotas and languages. |
| Sign-in | Each organisation has its own accounts, two-step verification and sign-in providers (for example its own Microsoft Entra ID). |
| Mail | Its own mail server, or the platform's mail server as a fallback. |

### What the platform administrator can and cannot see

| Can see and do | Cannot see or do |
|---|---|
| The list of organisations, their status and web addresses | Users, user names or email addresses inside an organisation |
| Counts: number of users, bytes stored | Shares, file names or file contents |
| Quotas, storage limits, custom domains | The organisation's audit records |
| Which kind of storage an organisation uses ("Own storage (Azure)") and how much | The organisation's own bucket, account names or keys; it can neither change nor test them |
| Suspend, resume or delete an organisation | Sign in as an organisation's user |
| Key management: each organisation's key mode, key fingerprint, last rotation and running key jobs; force a rotation of the data keys of one or all organisations (step-up and a written reason) | Key material of any kind |

Every console action is recorded in the platform audit log, and actions that affect an organisation also appear in that organisation's own audit log, so the organisation can see what the platform did. Note: whoever runs the server and holds the master key can technically decrypt everything with offline tools. Multi-tenancy separates organisations from each other and from the console, not from the operator of the server.

### Storage choices

A new organisation starts **without storage**: until storage is set up, nobody in it can upload. The platform decides what is allowed and offered; the organisation chooses.

| Option | Who provides it | Limit |
|---|---|---|
| **Own storage** (allowed by default) | The organisation connects its own S3-compatible, Azure Blob or Google Cloud Storage account under Admin → Storage | No platform limit; the organisation pays its own provider |
| **Platform bucket** (optional offer) | The platform's shared bucket, with a separate folder per organisation | A storage limit in GB, set per organisation in the console |
| **Local disk** (optional offer) | The server's own disk | The same storage limit in GB |

Files are always encrypted by Sendora before they are stored. With object storage, an upload takes a little longer before the share is ready (the file is encrypted and copied to the bucket first), and downloads are read back from the bucket, so large files or a far-away region are slower. The screens show this notice when remote storage is chosen.

### How to start

| Starting point | What to do |
|---|---|
| **A new platform** | Start Sendora with multi-tenant mode on and a base domain, create the first platform administrator with the setup code from the log, then create organisations in the console. |
| **An existing Sendora installation** | Use **Admin → Multi-tenant** (the conversion wizard). The installation becomes the first organisation; users, shares and links are kept. After *Restart now* the platform is live. If something goes wrong, the installation starts unchanged. |
| **An existing installation moving to a new environment** | Copy its data directory and key to the new platform and run `sendora-db tenant-import -from ...`. It becomes a new organisation next to the existing ones; the old installation is only read and can keep running until you switch DNS. |

### DNS and certificates

| Requirement | Why |
|---|---|
| A wildcard DNS record `*.sendora.example.com` pointing to the server or ingress | Every organisation and the console get their own subdomain |
| A wildcard TLS certificate for `*.sendora.example.com` (for example Let's Encrypt with a DNS-01 challenge) | HTTPS for all those subdomains |
| Per custom domain: a DNS record to the platform, a TXT verification record, and a certificate | Organisations can use their own address |

**Tip for local testing:** use the base domain `localhost:9090` (or another port). Browsers send every `*.localhost` name to your own computer, so `http://acme.localhost:9090` and `http://admin.localhost:9090` work without any DNS. When the server is not reached on port 80 or 443, enter that port in the base domain's port field; the wizard warns when the port does not match.

### Limits

| Limit | Meaning |
|---|---|
| One process | All organisations are served by one Sendora process on one server or pod. This flavour has no clustering or failover; scale by giving the server more CPU and memory. Several replicas need the Cluster flavour (preview), which starts fresh: there is no migration from SQLite to Cluster. |
| SQLite | Each organisation's database is a single file with one writer at a time; very busy organisations can slow others down. Quotas limit users and storage, not traffic. |
| One master key | Losing the master key means losing every organisation. Keep a protected copy off the server. |
| Certificates | Sendora does not issue certificates itself; your ingress or proxy does. |

## Architecture

```
                  ┌──────────────────── one sendora process ─────────────────────┐
 acme.example   → │ TenantHost ─► app.Server (acme)  ─► tenants/<id1>/sendora.db  │
 globex.example → │ (routes by    app.Server (globex) ─► tenants/<id2>/sendora.db │
 files.acme.nl  → │  host)        … opened on demand, closed when idle (LRU)      │
 admin.example  → │            ─► platform console ─► platform.db                 │
 anything else  → │            ─► plain 404                                       │
                  └───────────────────────────────────────────────────────────────┘
```

| Part | What it is |
|---|---|
| Platform database | `DATA_DIR/platform.db` (SQLCipher): tenants (random ID, subdomain, name, status, quotas, cached counts), custom domains, the platform's storage decisions, platform administrators and the platform audit log. |
| Tenant data | `DATA_DIR/tenants/<tenant id>/`: the tenant's own `sendora.db` plus `shares/`, `uploads/`, `backups/`, `branding/`, `backgrounds/`, exactly the layout of a single-tenant data directory. The directory name is the random ID, never the subdomain. |
| One server per tenant | Each tenant is served by its own server instance with its own store. Only the process, the embedded web build and the routing table are shared. |
| Lazy open, idle close | A tenant opens on its first request and closes after `tenant_idle_minutes` (default 15). At most `max_open_tenants` (default 50) are open; the least recently used idle one is closed first. |
| Background jobs | Expiry, clean-up, mails, audit retention and the daily backup run for every open tenant; every `tenant_maintenance_hours` (default 6) idle tenants are opened briefly so their jobs run. |

## Key derivation

The file named by `SENDORA_DB_KEY_FILE` is the **master key**. In multi-tenant mode it is never used directly as a database key.

| Key | Derivation |
|---|---|
| Platform database | `HKDF-SHA256(master, info = "sendora/v1/platform-db")` |
| Tenant database | `HKDF-SHA256(master, info = "sendora/v1/tenant-db/<tenant id>")`, tenant ID = 128 random bits |
| Inside a tenant | As in single-tenant mode: a key-encryption key derived from the tenant's database key wraps the tenant's random, versioned data keys (`data`, `index`, `secrets`, `audit-enc`, `files`, `audit-mac`) for column encryption, blind indexes, share files and the audit chain. The token signing secret and all HMAC keys are random values in the tenant's own database. `JWT_SECRET` and `APP_URL` are ignored. |

| Consequence | |
|---|---|
| Tokens, cookies, links | A token, cookie, refresh token, reset link, MFA ticket or share link of tenant A never verifies in tenant B. |
| Files | A file of tenant A cannot be decrypted with tenant B's keys. |
| Copies | Copying a tenant's directory elsewhere gives no access without the master key and the tenant ID. |
| Key loss | Losing the master key loses **all** tenants: keep a protected recovery copy. |

## Routing

| Host | Goes to |
|---|---|
| `<slug>.<base domain>` | that tenant |
| a **verified** custom domain | that tenant |
| `admin.<base domain>` | the platform console |
| anything else (the bare base domain, unknown subdomains) | a plain `404 page not found`, identical for every unknown host |

| Rule | Behaviour |
|---|---|
| Forwarded host | `X-Forwarded-Host` counts only from `SENDORA_TRUSTED_PROXIES`; ports in `Host` are ignored for routing. |
| Suspended tenant | `503` (a small page for browsers, JSON for the API). |
| One origin per tenant | The tenant's primary domain (`https://<slug>.<base domain>` or a verified custom domain chosen as primary). Other hosts redirect there (`308` for GET/HEAD, `421` otherwise), so cookies, passkeys and links use one origin. |
| Cookies | Host-only: never sent to another tenant or to the console. |
| Health | `/api/health` answers on every host. |
| Local testing | `SENDORA_BASE_DOMAIN=localhost:9090` serves `http://acme.localhost:9090` and `http://admin.localhost:9090` (`http` only for `localhost` base domains). |

## Setup

A new multi-tenant installation (to convert an existing one, see [Conversion wizard](#conversion-wizard) or [Tenant import](#tenant-import)):

| Step | What to do |
|---|---|
| 1. DNS and TLS | A wildcard record and certificate for `*.<base domain>` (see [DNS and wildcard TLS](#dns-and-wildcard-tls)). |
| 2. Start | `SENDORA_FLAVOUR=multi` (or `SENDORA_MULTI_TENANT=true`), `SENDORA_BASE_DOMAIN=sendora.example.com`, `SENDORA_DB_KEY_FILE`, `SENDORA_TRUSTED_PROXIES` and, once, `SENDORA_DB_INITIALIZE=true` to create `platform.db`. |
| 3. First platform administrator | The log shows `platform console setup code: XXXX-XXXX-XXXX`. Open `https://admin.<base domain>`, enter the code, choose a username and password (at least 12 characters, screened), then enrol an authenticator app. |
| 4. Platform settings | Optionally the platform SMTP server (default for tenants without their own), the default storage (platform bucket) and *Storage for new tenants*. |
| 5. First tenant | *Create tenant*: subdomain, name, first administrator's email and username, quotas and storage offer. The administrator gets a "choose your password" link (7 days) by mail, or the console shows it once. |
| 6. Tenant storage | The tenant's administrator sets up storage under Admin → Storage, unless the platform offers storage. |

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `SENDORA_FLAVOUR` | unset | `multi` selects this flavour (`single` forces single-tenant). Without it the mode is detected as in 0.2. Contradictory values (for example `SENDORA_FLAVOUR=single` with `SENDORA_MULTI_TENANT=true`) stop the start. |
| `SENDORA_MULTI_TENANT` | unset | `true` enables multi-tenant mode (`false` forces single-tenant); an alias of `SENDORA_FLAVOUR=multi`. |
| `SENDORA_BASE_DOMAIN` | required | Platform host name, optionally with `:port` used only in generated URLs. |
| `SENDORA_PLATFORM_SETUP_CODE` | generated | Fixed one-time code for the first platform administrator. |
| `SENDORA_TENANT_IDLE_MINUTES` | `15` | Close an idle tenant after this many minutes (1–1440). |
| `SENDORA_MAX_OPEN_TENANTS` | `50` | Maximum open tenants (1–10000). |
| `SENDORA_TENANT_MAINTENANCE_HOURS` | `6` | How often idle tenants are opened for their jobs (1–168). |
| `SENDORA_DEFAULT_MAX_USERS`, `SENDORA_DEFAULT_MAX_STORAGE_BYTES` | `0` | Quotas proposed for new tenants (0 = unlimited). |
| `SENDORA_PLATFORM_AUDIT_RETENTION_DAYS` | `365` | Retention of the platform audit log (90–36500). |
| `SENDORA_PLATFORM_SMTP_HOST`, `_PORT`, `_USER`, `_PASSWORD` / `_PASSWORD_FILE`, `_FROM`, `_TLS` | unset, `587`, …, `starttls` | Default SMTP server for tenants without their own. |
| `SENDORA_PLATFORM_STORAGE_*` | `local` | Platform default storage: the `SENDORA_STORAGE_*` fields with `PLATFORM_` in front. |
| `SENDORA_NEW_TENANT_STORAGE_OFFER` | `none` | Storage provided to new tenants: `none`, `platform` or `local`. |
| `SENDORA_PLATFORM_MFA_REQUIRED` | `true` | Platform administrators must use an authenticator app. |
| `SENDORA_RESTART_MODE` | `exec` | *Restart now*: `exec` (re-execute itself) or `exit` (exit code 75 for a supervisor). |
| `SENDORA_KEY_OPS_PER_HOUR` | `10` | Key operations a tenant may start per hour; the platform administrators' forced rotations have their own budget of the same size, per administrator. |

Every other `SENDORA_<SETTING>` variable applies to **every** tenant and is read-only in each tenant's admin screen: use it for platform-wide policy (for example `SENDORA_MFA_POLICY=required`). `SENDORA_STORAGE_*`, `APP_URL` and `JWT_SECRET` are ignored. All platform settings can also be changed in the console unless set by a variable (a changed base domain applies after a restart). Full list: [Configuration](Configuration#multi-tenant-mode).

## Platform console

`https://admin.<base domain>`, served only on that host.

| Area | What the console does |
|---|---|
| Sign-in | Password, then a TOTP code (replay-protected). Five failures lock the account for 15 minutes; sessions end after 30 minutes idle or 12 hours. Host-only, `HttpOnly`, `SameSite=Strict` cookie. |
| Tenants | Create, list and search (status, user count, storage used), suspend and resume, rename, delete (type the subdomain **and** confirm with a current code; removes the objects in object storage, the database, files and backups; refused when objects cannot be removed unless *force* is chosen). |
| Quotas | Maximum users (enforced by a database trigger in the tenant) and the storage limit (see below). |
| Domains | Custom domains with a DNS TXT record `_sendora-challenge.<domain>` = `sendora-verify=<token>`; only verified domains are routed; one can be made primary. |
| Storage | The platform default storage and, per tenant, the platform's decision and the kind and usage of the tenant's storage (see below). |
| Key management | Per tenant the key mode, key fingerprint, last rotation, old versions kept and running key jobs. *Rotate* forces a rotation of the `data`, `index`, `secrets` and `files` keys of one tenant or of all tenants, for example after an incident (step-up, written reason, recorded in the platform and the tenant audit log, limited by `SENDORA_KEY_OPS_PER_HOUR`). The operator never sees key material. |
| Network targets | Per tenant, *Allow private network targets* switches the SSRF guard off for that tenant (fresh confirmation, audited in both logs). |
| Platform settings | Base domain (host and port; stored for the next start unless `SENDORA_BASE_DOMAIN` is set), SMTP, storage, MFA requirement, idle and maintenance timing, *Restart now*. |
| Administrators | Add, remove, reset another administrator's authenticator (fresh confirmation; the last administrator cannot be removed). Change your own password under *My account*. |
| Platform audit log | Tamper-evident, with chain verification. |

**What the console never shows**: tenant users, shares, file names, files, the tenant's audit records or the configuration of a tenant's own storage. Counts (users, stored bytes) are the only tenant data it reads. Actions that affect a tenant (created, suspended, resumed, quota, domains, storage, network targets, forced key rotations) are also recorded in the tenant's own audit log with the role `platform_admin`.

### Platform MFA requirement

| `platform_mfa_required` | Behaviour |
|---|---|
| `true` (default) | Every platform administrator signs in with password and authenticator code. |
| `false` | Password-only sign-in; enrolment stays available under *My account*; destructive actions are confirmed with the code, or with the password by an administrator without an authenticator. |

Changing it shows a warning, needs a fresh confirmation and is recorded as `platform_mfa_requirement_changed`. Switching it back on ends the sessions of administrators without an authenticator. Keep it on unless the console is otherwise protected: without a second factor a stolen password controls every tenant.

## Storage offers and limits

**A new tenant has no storage**: until its administrator sets up storage under Admin → Storage, uploads, new shares and reverse-share invitations are refused ("Set up storage first under Admin → Storage"); administrators see a banner and users a notice. Database backups stay in the tenant's directory.

| Platform decision | Meaning |
|---|---|
| **Tenant may configure its own storage** (default on) | The tenant's administrators configure S3, Azure Blob or GCS in Admin → Storage (same form, *Test connection*, re-authentication and audit as single-tenant mode). Explicit credentials only (never the server's IAM role, managed or workload identity, or application default credentials), and the endpoint must pass the SSRF guard. Off: the tenant sees its storage read-only. |
| **Storage provided by the platform** (default *none*) | Optional: the **platform bucket** (the platform default storage under `<prefix>tenants/<tenant id>/`) or the **local disk** of the server. Appears as the first choice in the tenant's form. |

| Setting | Where | Behaviour |
|---|---|---|
| Storage for new tenants (`new_tenant_storage_offer`) | console *Platform settings* or `SENDORA_NEW_TENANT_STORAGE_OFFER` | Preselected in the create-tenant form (`none`, `platform`, `local`); re-authentication; audited as `platform_new_tenant_storage_changed`. The platform bucket can only be offered while a platform default backend is configured. |
| Storage limit (GB) | the tenant's *Storage* card (the `max_storage_bytes` quota) | Applies only while the tenant stores new files on storage the platform provides. Uploads beyond it are refused ("the storage limit of this organisation is reached"); tenant administrators see *used / limit*. Re-authentication; audited as `tenant_quota_changed`. Own storage has no platform limit. |
| Maximum users | the tenant's *Quotas* card | Enforced for every way of creating an account. |

| Rule | |
|---|---|
| Privacy | The platform never sees a tenant's own storage: the console shows only the kind ("Own storage (Azure)") and the bytes stored, and cannot change or test it. |
| Encryption | Files are encrypted with the tenant's own file key before upload; tenants on the platform bucket share it but never a key space. |
| Earlier files | Every file keeps the location it was written to; the tenant moves earlier files with Admin → Storage → *Move files* (offline: `sendora-db storage-migrate ... -tenant <id>`). |
| Deleting a tenant | Removes everything under its prefix in the platform bucket and Sendora's objects (`files/`, `backups/`, `probe/`) in the storage the tenant configured itself. |

## Conversion wizard

A single-tenant administrator can convert the installation from **Admin → Multi-tenant**.

| Field | Notes |
|---|---|
| Base domain | Host and port as separate fields (the port is prefilled from the address in use, empty for 80/443), stored as `host[:port]`. The resulting addresses are shown live; a warning appears when the port differs from the one the server is reached on. |
| First organisation | Subdomain and name for the current installation. |
| First platform administrator | Username, email, password (screened like console passwords, with live feedback). |
| MFA | Whether platform administrators must use an authenticator. |
| Custom domain | Optionally the current address (preselected from `APP_URL`), added as a verified custom domain so existing share links keep working. |

The page lists the requirements first: wildcard DNS and TLS for `*.<base domain>`, an ingress that passes those hosts, that everyone signs in again when `JWT_SECRET` is set, and that the originals stay in `pre-tenant-import-<time>/`.

| Stage | What happens |
|---|---|
| Confirm | Re-authentication; writes `DATA_DIR/multitenant-pending.json` (0600, password only as a bcrypt hash); audited as `multitenant_conversion_scheduled`. *Cancel* removes it. The page then shows the details and the resulting addresses. |
| Restart now | Re-authentication, audited as `restart_requested`: an orderly stop (no new requests, running requests finish, jobs end, database closed), then the process re-executes itself. With `SENDORA_RESTART_MODE=exit` it exits with code 75 for a supervisor. The page waits and links to the console and the organisation. Without *Restart now*, restart the server yourself. |
| Next start | A verified encrypted database backup (`pre-multitenant-backup-<time>.db`), the tenant import, the platform administrator, MFA setting, custom domain and local storage for the organisation; the mode is stored in `DATA_DIR/sendora-mode.json`. |
| Failure | Rolled back: the new platform database goes to `failed-conversion-<time>/`, the request becomes `multitenant-pending.json.failed`, and the server starts single-tenant unchanged with the error shown in Admin → Multi-tenant. |

The mode is decided as `SENDORA_MULTI_TENANT` > `sendora-mode.json` > single-tenant; `SENDORA_BASE_DOMAIN` overrides the stored base domain.

## Tenant import

`sendora-db tenant-import` converts a single-tenant installation offline (server stopped).

| Mode | Command | What happens |
|---|---|---|
| Convert in place | `sendora-db tenant-import -data-dir /data -slug acme -name "Acme" -key-file <master key> [-source-key-file <old key>]` | Creates `platform.db` if needed, re-encrypts the database under the tenant key, **moves** `shares/`, `uploads/`, `branding/`, `backgrounds/` into `tenants/<id>/`, re-encrypts backups, verifies everything (database, audit chain, every share file), then archives the originals in `pre-tenant-import-<time>/`. |
| Copy from another host | `sendora-db tenant-import -data-dir /data -key-file <master key> -from /srv/import/acme -source-key-file /srv/import/acme.key -slug acme -name "Acme" [-custom-domain files.acme.example]` | **Copies** an old installation into an existing multi-tenant environment (other tenants may exist). The source is only read (it may be mounted read-only). The imported tenant keeps local storage; `-custom-domain` adds the old host as a verified domain. |
| Abort | `sendora-db tenant-import -data-dir /data -abort` | Puts everything back (or removes the partial tenant for `-from`) until the last step. |

| Property | |
|---|---|
| Resumable | Progress is kept in `DATA_DIR/tenant-import.json`; running the command again continues. |
| Files and audit chain | The database is re-keyed, but the keys that protect the share files and the audit chain are carried into the tenant's new keyring unchanged, so no file is rewritten and the chain stays verifiable. The old key is kept as the tenant's *legacy root* (`key_mode = legacy`) only for files written by 0.2, which are refused until `sendora-db files-reencrypt` (or Admin → Keys → *Convert legacy files*) converts them. A different old key is stored in the encrypted platform database. |
| Sessions | Survive only when `JWT_SECRET` was not used. |
| Links | Keep the old host name working as a custom domain (made primary if wanted). |
| Checking a tenant | `sendora-db verify-files` and `audit-verify` with `-tenant <id> -legacy-root` (plus `-source-key-file <old key>` for a copied tenant). |

Moving an installation to another host, step by step:

| Step | Action |
|---|---|
| 1 | On the old host stop Sendora (or take a consistent volume snapshot). |
| 2 | Copy the old `DATA_DIR` and its key (mode 0600) to the new host, or mount the old volume read-only. |
| 3 | On the new host stop the multi-tenant server and run `tenant-import -from` as above. |
| 4 | Start the server, check the tenant, then switch DNS for the old host name (and `<slug>.<base domain>`). |
| 5 | Remove the copied source and its key. |

## DNS and wildcard TLS

| Item | What is needed |
|---|---|
| DNS | A wildcard record `*.sendora.example.com` (covers `admin.`) pointing to the ingress. Custom domains need their own record (CNAME to the platform) plus the TXT verification record. |
| TLS | A wildcard certificate for `*.sendora.example.com` needs a DNS-01 challenge (cert-manager example below). Custom domains get their own certificate (HTTP-01 works). Sendora does not issue certificates. |
| Ingress | Must pass the original `Host` (or `X-Forwarded-Host`); the proxy addresses must be in `SENDORA_TRUSTED_PROXIES`. |
| Example | [`deploy/kubernetes-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes-multi-tenant.yaml): wildcard Ingress and TLS, ConfigMap, one replica. NetworkPolicies are in [`deploy/networkpolicy-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy-multi-tenant.yaml), applied separately when your CNI enforces NetworkPolicy (replace the ingress-controller namespace placeholder). The Helm chart `deploy/helm/sendora` also covers this flavour. See [Kubernetes deployment](Kubernetes-Deployment#multi-tenant-deployment). |

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: sendora-wildcard
  namespace: sendora
spec:
  secretName: sendora-wildcard-tls
  dnsNames:
    - "sendora.example.com"
    - "*.sendora.example.com"
  issuerRef:
    name: letsencrypt-dns01
    kind: ClusterIssuer
```

## Security and isolation

| Control | What it does |
|---|---|
| Separate databases and keys | Each tenant has its own SQLCipher database with an HKDF-derived key, plus its own column and file keys; tokens, cookies, links and files never cross tenants (tested). The platform database encrypts its secrets per column as well. |
| Host routing | Unknown hosts get an identical 404, so hosts cannot be used to find tenants; `X-Forwarded-Host` only from trusted proxies. |
| Console privacy | The console reads counts only; tested by `TestMTNewTenantWithoutStorageAndConsolePrivacy`. |
| SSRF guard | Servers a tenant administrator configures (SMTP, OIDC issuers, audit webhook and syslog, own storage endpoint) must not resolve to loopback, private (RFC 1918, ULA), link-local (including `169.254.169.254`), CGNAT, multicast or other special addresses, also inside IPv4-mapped, NAT64 or 6to4 addresses, nor to internal names (`localhost`, `.local`, `.internal`, `.svc`, `.cluster.local`, ...). Checked when saved and on **every connection** after DNS resolution, so DNS rebinding and redirects cannot get around it. Platform-provided targets are not affected; the platform can allow private targets per tenant. |
| Storage credentials | Tenants use explicit credentials only, never the server's cloud identity. |
| Platform audit log | Every console action, tamper-evident; tenant-affecting actions also in the tenant's log. |
| Safety switches | A single-tenant start refuses a `DATA_DIR` with `platform.db`; a multi-tenant start refuses one with a single-tenant `sendora.db`. The in-app database import is disabled for tenants. |

| Residual risk | Mitigation |
|---|---|
| The host operator holds the master key and can decrypt every tenant offline | Isolation is between tenants and from the console, not from the host operator; contract and key custody |
| Platform MFA switched off | Keep `platform_mfa_required=true` |
| One process, shared CPU and memory | Quotas limit storage and users, not request rates; scale vertically |

## Recovery

| Situation | What to do |
|---|---|
| Platform administrator lost the authenticator or password, no other administrator | Stop the server, then `sendora-db platform-admin-reset -data-dir /data -key-file <master key> -user <name> [-mfa] [-password]`. `-mfa` removes the authenticator; `-password` prints a temporary password that only allows choosing a new one. The account is unlocked, its sessions end, and `platform_admin_offline_reset` is recorded. |
| Another administrator lost the authenticator | A platform administrator resets it in the console (fresh confirmation). |
| Restore one tenant | Stop the process, replace `tenants/<id>/sendora.db` with a backup from `tenants/<id>/backups/` (check it first with `sendora-db verify -source <backup> -tenant <id>`), remove the `-wal`/`-shm` files, start again. A backup made by 0.2 must first be converted with `sendora-db upgrade-encryption ... -tenant <id>` (see [Upgrading a multi-tenant installation to 0.3](#upgrading-a-multi-tenant-installation-to-03)). |
| Full platform backup | The whole `DATA_DIR` (platform database plus all tenant directories, taken while stopped or from a consistent snapshot) **plus the master key**. |
| Failed conversion | The server starts single-tenant unchanged; read the error in Admin → Multi-tenant and the log, fix it and schedule again. |
| Interrupted `tenant-import` | Run the same command again, or `-abort`. |

## Tenant keys

Each tenant's administrators rotate the tenant's own data keys under **Admin → Keys** (or offline with `sendora-db rotate-key ... -tenant <id>`); the platform administrator can force the same rotation from the console's *Key management* tab. A tenant that holds its own key-encryption key is a Cluster-only feature. Details: [`docs/MULTI-TENANT.md`](https://github.com/sendora-app/sendora/blob/main/docs/MULTI-TENANT.md#12-rotating-a-tenants-data-keys) and [`docs/ENCRYPTION.md`](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md).

## Upgrading a multi-tenant installation to 0.3

A 0.2 platform database and 0.2 tenant databases are refused by 0.3 until they are converted. With the server stopped and after a full backup (the whole `DATA_DIR` plus the master key):

| Step | Command |
|---|---|
| 1. Platform database | `sendora-db upgrade-encryption -platform -data-dir /data -key-file <master key>` |
| 2. Every tenant | `sendora-db upgrade-encryption -source /data/tenants/<id>/sendora.db -data-dir /data/tenants/<id> -key-file <master key> -tenant <id>` (add `-legacy-root`, and `-source-key-file <old key>` if needed, for an imported tenant) |
| 3. Share files of every tenant | `sendora-db files-reencrypt` with the same flags, or the tenant's administrator uses Admin → Keys → *Convert legacy files* after the start. Files written by 0.2 answer 503 until then. |

Each conversion writes a safety copy next to the database first; delete them after checking. The audit chain written by 0.2 does not verify afterwards. Full upgrade notes: [Upgrades and backups](Upgrades-and-Backups#upgrading-to-030).

## Limits

| Limit | |
|---|---|
| One process, SQLite | Run one replica on a single `ReadWriteOnce` volume; each tenant database allows one writer at a time. |
| Opening a tenant | A few milliseconds plus server start-up; keep `max_open_tenants` above the number of simultaneously active tenants. Each open and close writes `system_start`/`system_stop` to the tenant's audit log. |
| Custom domains | Routed only after DNS verification; no automatic TLS certificates. |
