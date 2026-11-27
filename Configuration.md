The complete reference for configuring Sendora 0.3: server environment variables, the flavour, every admin setting with its `SENDORA_` variable, secrets from files, login providers and deployment examples.

- [How configuration works](#how-configuration-works)
- [Server environment variables](#server-environment-variables)
- [Flavour](#flavour)
- [Multi-tenant mode](#multi-tenant-mode)
- [Settings from the environment or a ConfigMap](#settings-from-the-environment-or-a-configmap)
- [Settings reference](#settings-reference)
  - [General](#general) · [Sharing](#sharing) · [Accounts and registration](#accounts-and-registration) · [Two-step verification](#two-step-verification) · [Security and address blocking](#security-and-address-blocking) · [Sessions and sign-in](#sessions-and-sign-in) · [Administrator protection](#administrator-protection) · [Mail (SMTP)](#smtp) · [Appearance](#appearance) · [Privacy and terms](#privacy-and-terms) · [Audit log](#audit-log) · [Backups and cleanup](#backups-and-cleanup) · [Object storage](#object-storage) · [Legacy settings](#legacy-settings)
- [Secrets from files (`_FILE`)](#secrets-from-files-_file)
- [Login providers (`SENDORA_PROVIDER_<ID>_<FIELD>`)](#login-providers)
- [Examples: Docker, Compose, Kubernetes](#examples)
- [Not configurable through variables](#not-configurable-through-variables)

## How configuration works

Sendora has two kinds of configuration:

| Kind | Where it lives | How to change it |
|---|---|---|
| **Server variables** (bind address, data directory, database key, public URL, proxies, recovery switches) | Process environment only | Change the environment and restart |
| **Admin settings** (SMTP, registration, sharing limits, policies, appearance, object storage, …) | The database (SQLCipher in the Community flavours, PostgreSQL in Cluster); every value is encrypted per row ([Encryption](Encryption)) | **Admin → Settings** (and related admin screens), *or* a `SENDORA_<KEY>` variable, which then wins and makes the field read-only |

Login providers can also be configured in either place (**Admin → Login providers** or `SENDORA_PROVIDER_<ID>_<FIELD>`). Email templates, logo, favicon, themes, uploaded backgrounds and encryption keys (**Admin → Keys**) are only managed in the admin interface.

The repository's [`docs/configuration.md`](https://github.com/sendora-app/sendora/blob/main/docs/configuration.md) is the authoritative variable reference; this page adds the validation rules and examples.

## Server environment variables

These are read once at startup. None of them is stored in the database.

| Variable | Default | Purpose |
|---|---|---|
| `HOST` | `127.0.0.1` (Docker image: `0.0.0.0`) | HTTP bind address. |
| `PORT` | `8080` | HTTP port. |
| `DATA_DIR` | `./data` (Docker image: `/data`) | Root for the database (`sendora.db`), stored files (unless an [object store](#object-storage) is configured) and `backups/`; in [multi-tenant mode](#multi-tenant-mode) `platform.db` and `tenants/<id>/`. Sendora restricts the directory to mode `0700`, so it must be owned by the process user (UID 10001 in the image). |
| `SENDORA_DB_KEY_FILE` | **required**, no default | Path to a regular file containing **exactly 32 raw bytes**, the database encryption key (in multi-tenant mode the master key). See [Database key file](#database-key-file). Also used as the default `-key-file` of the `sendora-db` tool. In the Cluster flavour it is mounted on the controllers only and may be a directory of `master-<n>` files for master key rotation. |
| `SENDORA_DB_INITIALIZE` | `false` | Only the exact value `true` allows creating a **new** encrypted database when none exists. Set it for the private first start only, then set it back to `false`. An existing plaintext database is never migrated automatically, and an existing, empty or unreadable database is never overwritten. |
| `APP_URL` | unset | Canonical public origin, for example `https://files.example.com` (no path). Used for links in emails, OAuth/OIDC callbacks, origin checks and secure-cookie decisions. Takes precedence over the `application_url` admin setting. A trailing `/` is removed. When it is a loopback address, `localhost`, `127.0.0.1` and `[::1]` on the same port are accepted as the same origin. |
| `JWT_SECRET` | generated and stored in the database | (`JWT_SECRET_FILE`: read it from a mounted file.) Optional override for the session-signing secret. Must be **at least 32 characters with at least 8 distinct ones**, otherwise Sendora refuses to start. Keep it stable and high-entropy; changing it signs everyone out. Since 0.1.5 access, second-step and share-unlock tokens are signed with separate keys derived from it (HKDF-SHA256). A value in the plain variable is logged as a warning (never the value); prefer `JWT_SECRET_FILE`. |
| `SENDORA_SOURCE_URL` | the release tag `https://github.com/sendora-app/sendora/tree/v<version>` | Target of the **Source code** link next to "Powered by Sendora" in every page footer (AGPL section 13). **Forks and modified builds must set it** to their own source; `{version}` and `{revision}` are filled in. Only `http(s)` URLs; an invalid value logs a warning and the default is used. The link and attribution cannot be hidden. |
| `SENDORA_KEY_JOB_CONCURRENCY` | `3` | How many key jobs (re-encryption after a key rotation) one process runs at the same time; the rest wait for a free slot. |
| `SENDORA_KEY_OPS_PER_HOUR` | `10` | How many key operations (rotate, retire, convert files, tenant-key actions) a tenant may start per hour; forced rotations by a platform administrator have their own budget of the same size. Raise it only for testing. |
| `SENDORA_SETUP_CODE` | generated | Optional fixed one-time code for the first-run setup page, for automated deployments. Trimmed and converted to upper case. Must be **at least 16 characters** and not one repeated character or a sequential run; otherwise it is ignored, a random code is generated and a log line says so. Only used while no account exists. Without it, a new code is printed in the log at every start until setup is done. Failed setup attempts count towards the address ban and are limited to 10 per minute across all addresses. |
| `SENDORA_TRUSTED_PROXIES` | unset | IPs/CIDRs (separated by commas, spaces or newlines) of reverse proxies whose `X-Forwarded-For` / `X-Forwarded-Proto` headers are trusted, for example `10.0.0.0/8,127.0.0.1`. See [Reverse proxies](#reverse-proxies). An invalid entry stops the server. |
| `SENDORA_FORCE_LOCAL_LOGIN` | unset | Exact value `true` re-enables local username/password sign-in even when `local_login_enabled` is `false`, without changing the database. Recovery switch for a broken external provider; a warning is logged at startup. Remove it afterwards. |
| `SENDORA_DISABLE_IP_BANS` | unset | Exact value `true` switches address blocking off regardless of `ip_ban_enabled`. Recovery switch if an administrator blocked their own address; remove it afterwards. |
| `SENDORA_DISABLE_ADMIN_IP_ALLOWLIST` | unset | Exact value `true` switches off the [administrator network restriction](#administrator-protection) (`admin_ip_allowlist`) and allows saving a list that does not contain your own address. Recovery switch after locking yourself out; remove it afterwards. |
| `SENDORA_AUDIT_FORWARD_WEBHOOK_TOKEN_FILE` | unset | File with the bearer token for the audit-log webhook (optional). See [Audit log](Audit-Log#forwarding-off-the-host). |
| `SENDORA_METRICS_TOKEN_FILE` | unset | File with the bearer token for `GET /api/metrics` (Prometheus). Without it the endpoint answers 404. |
| `SENDORA_VERIFIED_DOWNLOAD_MAX_BYTES` | `17179869184` (16 GiB) | Maximum size in bytes of each temporary verified-download snapshot (one ZIP may need slightly more disk than the source files). Must be a positive integer; invalid or non-positive values silently fall back to the default. |
| `TZ` | depends on the environment (Compose and the Kubernetes example set `UTC`) | Container time zone. |

**Secret files.** Since 0.1.5 every secret file (`JWT_SECRET_FILE`, the SMTP password file, provider client-secret files, the webhook and metrics token files) must be owned by root or the Sendora user and have **no group-write and no world access** (for example mode `0400` or `0440`), the same rule as the database key file. Otherwise Sendora refuses to start. At startup Sendora also warns about a non-loopback `HOST` without an `https` application URL, risky self-registration, and (once) `X-Forwarded-For` headers without `SENDORA_TRUSTED_PROXIES`.

> **Remote deployments:** set `APP_URL` to your canonical `https://` origin **before** sending email or configuring OAuth. Sendora never builds token-bearing links (password reset, welcome, share and invitation emails) or OAuth callbacks from the request `Host` or forwarded headers. Without a configured URL these only work on a loopback address (`localhost`, `127.0.0.1`), and plain `http://` is accepted only for loopback hosts.

### Database key file

`SENDORA_DB_KEY_FILE` must point to a file that:

1. is a **regular file** containing exactly **32 raw bytes** (not hex, not base64);
2. is owned by **root or the user Sendora runs as**;
3. has **no group-write and no "other" permissions** (group-read is allowed, so a Kubernetes Secret projected with mode `0440` and `fsGroup` works).

Never put the key value itself into an environment variable or command-line argument, and never store it inside `DATA_DIR`. See [Upgrades and Backups](Upgrades-and-Backups) for key handling during restore.

### Reverse proxies

- **Empty** `SENDORA_TRUSTED_PROXIES`: the TCP peer is the client; forwarded headers are ignored.
- **Configured**: the right-most `X-Forwarded-For` address that is not itself a trusted proxy is the client address used for rate limits, address blocking and download records, and `X-Forwarded-Proto: https` marks cookies `Secure` and enables HSTS.
- **Set this whenever Sendora runs behind an ingress or reverse proxy.** Otherwise every visitor appears to come from the proxy and all share one rate-limit budget (and one address block).

## Flavour

One binary and one image (`ghcr.io/sendora-app/sendora:0.3.0`) run as one of three flavours. Which one to choose: [`docs/CHOOSING-A-FLAVOUR.md`](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md).

| Variable | Default | Purpose |
|---|---|---|
| `SENDORA_FLAVOUR` | unset (detected) | `single` (Community single-tenant), `multi` (Community multi-tenant; `SENDORA_MULTI_TENANT=true` is an alias) or `cluster` (PostgreSQL on CloudNativePG with several replicas; **preview**). Without it the mode is detected: `SENDORA_MULTI_TENANT`, then the mode stored by a conversion, then single-tenant, so an upgraded 0.2 installation starts in the mode it had. |
| `SENDORA_ROLE` | unset | `web` or `controller`; only with `SENDORA_FLAVOUR=cluster`. |

Contradictory settings stop the start (`single` with `SENDORA_MULTI_TENANT=true`, `multi` with `SENDORA_MULTI_TENANT=false`, `SENDORA_ROLE` without `cluster`, unknown values). Changing the flavour of existing data is a migration (Admin → Multi-tenant or `sendora-db tenant-import`), never only a changed variable; there is no migration from the SQLite flavours to Cluster. `GET /api/capabilities` reports the running flavour and its features.

The Cluster flavour has its own variables (`SENDORA_PG_*`, `SENDORA_KEY_*`, lease settings); they are listed in [`docs/configuration.md`](https://github.com/sendora-app/sendora/blob/main/docs/configuration.md#cluster-flavour-configuration-preview) and the [Cluster quickstart](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md).

> **Upgrading from 0.2:** a 0.2 database is refused until `sendora-db upgrade-encryption` has converted it, and share files written by 0.2 are refused until they are re-encrypted. See [Upgrades and Backups](Upgrades-and-Backups) and [`CHOOSING-A-FLAVOUR.md`](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md#upgrading-from-02-to-03).

## Multi-tenant mode

Optional: one process serves many tenants on `<slug>.<base domain>` and a platform console on `admin.<base domain>`. Without `SENDORA_FLAVOUR=multi` / `SENDORA_MULTI_TENANT=true` (or a conversion from Admin → Multi-tenant) none of this applies. Design, console and operations: [Multi-tenant](Multi-Tenant).

| Variable | Default | Purpose |
|---|---|---|
| `SENDORA_MULTI_TENANT` | unset | `true` (alias of `SENDORA_FLAVOUR=multi`) enables multi-tenant mode: `DATA_DIR` holds `platform.db` and `tenants/<id>/`, and `SENDORA_DB_KEY_FILE` is the master key from which every database key is derived. `false` forces single-tenant mode. When unset, the mode stored by a conversion (`DATA_DIR/sendora-mode.json`) applies. |
| `SENDORA_BASE_DOMAIN` | required in multi-tenant mode (or stored by the conversion or the console) | Platform host name, optionally with `:port` used only in generated URLs (`sendora.example.com`, `localhost:9090`). URLs are `https` except for `localhost` base domains. Overrides a stored base domain. |
| `SENDORA_PLATFORM_SETUP_CODE` | generated | Fixed one-time code for creating the first platform administrator (otherwise printed in the log). |
| `SENDORA_TENANT_IDLE_MINUTES` | `15` | Close a tenant after this many minutes without requests (1–1440). |
| `SENDORA_MAX_OPEN_TENANTS` | `50` | Maximum tenants open at once; the least recently used idle one is closed first (1–10000). |
| `SENDORA_TENANT_MAINTENANCE_HOURS` | `6` | How often idle tenants are opened for their periodic jobs (1–168). |
| `SENDORA_DEFAULT_MAX_USERS`, `SENDORA_DEFAULT_MAX_STORAGE_BYTES` | `0` | Quotas proposed for new tenants (0 = unlimited). |
| `SENDORA_PLATFORM_AUDIT_RETENTION_DAYS` | `365` | Retention of the platform audit log (90–36500). `SENDORA_AUDIT_RETENTION_DAYS` keeps setting the tenants' own audit retention. |
| `SENDORA_PLATFORM_SMTP_HOST`, `_PORT`, `_USER`, `_PASSWORD` / `_PASSWORD_FILE`, `_FROM`, `_TLS` | unset, `587`, …, `starttls` | Default SMTP server for tenants without their own. |
| `SENDORA_PLATFORM_STORAGE_BACKEND` and the other `SENDORA_PLATFORM_STORAGE_*` | `local` | The platform default storage (the platform bucket): the fields of [Object storage](#object-storage) with `PLATFORM_` in front, for example `SENDORA_PLATFORM_STORAGE_S3_BUCKET`, `SENDORA_PLATFORM_STORAGE_S3_SECRET_KEY_FILE`. Tenants on it store their files under `<prefix>tenants/<tenant id>/`. |
| `SENDORA_NEW_TENANT_STORAGE_OFFER` | `none` | Storage provided to new tenants: `none` (they set up their own), `platform` (the platform bucket; needs a platform default backend) or `local` (the server's disk). Preselected in the create-tenant form. |
| `SENDORA_PLATFORM_MFA_REQUIRED` | `true` | Platform administrators must use an authenticator app (TOTP). `false` allows password-only sign-in to the console (enrolment stays possible). Changing it in the console needs a fresh confirmation and is audited. |
| `SENDORA_RESTART_MODE` | `exec` | How *Restart now* (Admin → Multi-tenant, platform console) restarts after an orderly stop: `exec` replaces the process with the same executable, arguments and environment; `exit` exits with code 75 for a supervisor (systemd, Docker restart policy, Kubernetes). |
| `SENDORA_ALLOW_SELF_RESTART` | unset | `true` tells Sendora a supervisor restarts it after it exits (detected automatically as container PID 1 or in Kubernetes); only affects hints in the restart screens and a warning for `SENDORA_RESTART_MODE=exit`. |

| Rule in multi-tenant mode | |
|---|---|
| Ignored variables | `APP_URL`, `JWT_SECRET` (each tenant's URL comes from its domain, each tenant has its own signing secret) and `SENDORA_STORAGE_*` (each tenant sets up its own storage). |
| Other `SENDORA_<SETTING>` variables | Apply to **every** tenant and are read-only in each tenant's admin screen: use them for platform-wide policy. Leave per-tenant choices (SMTP, branding, providers) to the tenants. |
| Recovery switches | `SENDORA_TRUSTED_PROXIES`, `SENDORA_FORCE_LOCAL_LOGIN`, `SENDORA_DISABLE_IP_BANS` and `SENDORA_DISABLE_ADMIN_IP_ALLOWLIST` apply to all tenants. |
| Platform settings | Can also be changed in the console unless set by a variable; a changed base domain is stored in the data directory and applies after a restart. |
| Network targets | SMTP servers, OIDC issuers, audit webhook and syslog targets and storage endpoints a tenant configures must not resolve to loopback, private, link-local, CGNAT or metadata addresses (checked when saved and on every connection). The console can allow private targets per tenant. |

## Settings from the environment or a ConfigMap

Every setting of **Admin → Settings** (and the related settings on the Branding and Blocked addresses screens) can be set by the deployment. This suits Docker env files, Kubernetes ConfigMaps and GitOps.

**Naming.** The variable name is `SENDORA_` plus the setting key in capitals: `smtp_host` → `SENDORA_SMTP_HOST`, `allow_self_registration` → `SENDORA_ALLOW_SELF_REGISTRATION`. One alias exists: `SENDORA_SMTP_PASSWORD` for `smtp_pass`.

**Rules:**

1. **The configuration wins.** At every start each configured value is validated with exactly the same rules as the admin screen and written to the database.
2. **Read-only in the screen.** A configured setting is disabled in the admin interface, and the Settings page lists all managed settings at the top. To change it, change the variable and restart (in Kubernetes: edit the ConfigMap, then restart the pod).
3. **Invalid values stop the server** with a message naming the variable, so a wrong value never silently falls back to a default.
4. **Removing a variable** makes the setting editable again; it keeps its last value.
5. **Booleans** are `true` or `false` (case-insensitive). Other spellings such as `1` or `yes` are rejected for settings.
6. **Numbers** are whole numbers within the ranges listed below.
7. **Whitespace** around values is trimmed (except for the SMTP password).
8. **Secrets** (SMTP password, client secrets) belong in a Secret, not a ConfigMap. Use the [`_FILE` suffix](#secrets-from-files-_file).

> **Caveats**
> - Misspelled *setting* names (for example `SENDORA_SMTP_HOSTT`) are **ignored without a warning**, because any `SENDORA_*` name that is not a setting key is simply not read. Check the list of managed settings at the top of Admin → Settings after a deploy. (Misspelled *provider* variables do stop the server, see [Login providers](#login-providers).)
> - Some safety checks of the admin screen are interactive and do **not** run for configured values: turning `local_login_enabled` off without a working external administrator, or setting `mfa_policy` to `admins`/`all` before you have a second factor yourself, can lock you out. Use `SENDORA_FORCE_LOCAL_LOGIN=true` to recover from the first; for the second, set up two-step verification first or keep `mfa_policy` out of the configuration until you have.
> - When the SMTP host, port, user or security mode are changed in the screen, the stored SMTP password must be typed again. This protection does not apply to values from the configuration (the deployment is trusted).

## Settings reference

Columns: **Key** is the setting name (also used by the API), **Variable** is the environment name, **Default** is the value of a new installation, **Allowed values** is what validation accepts. "Bool" means `true` or `false`.

### General

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `application_name` | `SENDORA_APPLICATION_NAME` | `Sendora` | 1–80 characters, no control characters | Name shown in the interface and available as `{{.ApplicationName}}` in email templates. |
| `application_url` | `SENDORA_APPLICATION_URL` | empty | empty, or `http(s)://host[:port]` without path, query, fragment or credentials (trailing `/` removed) | Public URL ("Public URL" in the screen). Used for email links and origin checks when `APP_URL` is not set; `APP_URL` always takes precedence. |
| `default_language` | `SENDORA_DEFAULT_LANGUAGE` | `en` | a built-in interface language (`en`, `nl`, `de`, `fr`, `es`) or an imported custom interface language code | Interface language for visitors who have not chosen one. See [Translations](Translations). |
| `show_language_selector` | `SENDORA_SHOW_LANGUAGE_SELECTOR` | `true` | Bool | Show the language menu in the header and on the sign-in page. |

### Sharing

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `default_expiry_time` | `SENDORA_DEFAULT_EXPIRY_TIME` | `7` | 1–3650 (days) | Expiry pre-selected for new shares, and used when an upload does not specify one. |
| `max_expiry_time` | `SENDORA_MAX_EXPIRY_TIME` | `30` | 0–3650 (days); `0` = no maximum | Longest expiry a non-administrator may set, also when extending or changing a share's expiry. While a maximum is set, non-administrators cannot choose "never expires". Administrators are exempt when editing expiry. |
| `max_share_size` | `SENDORA_MAX_SHARE_SIZE` | `2048` | 0–104857600 (MB); `0` = no limit | Maximum total size of one share, including files added later. "MB" here means MiB (1024 × 1024 bytes). Separate from the storage quota; not a bandwidth limit. |
| `default_storage_quota_bytes` | `SENDORA_DEFAULT_STORAGE_QUOTA_BYTES` | `10000000000` (10 GB) | whole number of **bytes**, 0 to 9007199254740991 (digits only) | Storage quota (stored plus reserved bytes) of every user who follows the default. The screen shows it in decimal GB. Personal quota overrides under Admin → Users are not changed. `0` means users on the default cannot store anything. |
| `allow_reverse_shares` | `SENDORA_ALLOW_REVERSE_SHARES` | `true` | Bool | Allow upload invitations (email invitations and open upload links) so guests can upload files to users. When off, existing guest sessions cannot upload either. |
| `allow_preview` | `SENDORA_ALLOW_PREVIEW` | `true` | Bool | Allow in-browser preview of images, video and audio on share pages. |
| `require_share_password` | `SENDORA_REQUIRE_SHARE_PASSWORD` | `false` | Bool | Require a password on every new (non-guest) share. |
| `share_password_min_length` | `SENDORA_SHARE_PASSWORD_MIN_LENGTH` | `8` | 1–72 | Minimum length of share passwords. |
| `share_password_require_upper` | `SENDORA_SHARE_PASSWORD_REQUIRE_UPPER` | `false` | Bool | Share passwords need an uppercase letter. |
| `share_password_require_lower` | `SENDORA_SHARE_PASSWORD_REQUIRE_LOWER` | `false` | Bool | Share passwords need a lowercase letter. |
| `share_password_require_digit` | `SENDORA_SHARE_PASSWORD_REQUIRE_DIGIT` | `false` | Bool | Share passwords need a digit. |
| `share_password_require_symbol` | `SENDORA_SHARE_PASSWORD_REQUIRE_SYMBOL` | `false` | Bool | Share passwords need a symbol. |

The share password policy applies to passwords set on new shares; existing shares keep their passwords. If the stored policy is ever corrupt, Sendora fails closed (requires a 72-character password). More in [Sharing and Transfers](Sharing-and-Transfers).

### Accounts and registration

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `allow_self_registration` | `SENDORA_ALLOW_SELF_REGISTRATION` | `false` | Bool | Allow public sign-up. The "Create account" option only appears when this is on, local sign-in is enabled **and** SMTP is configured. Public sign-up always requires email verification. See [Email and Notifications](Email-and-Notifications#public-registration). |
| `registration_email_domains` | `SENDORA_REGISTRATION_EMAIL_DOMAINS` | empty (any domain) | up to 50 domains separated by commas, spaces or newlines; plain lowercase hostnames with at least two labels (`example.com`), no `@`, wildcard, scheme or path; use punycode for international names | Only addresses in these **exact** domains may self-register (subdomains are not included). Stored one per line, lower case, duplicates removed. Does not affect accounts created by administrators or external providers. |
| `account_password_min_length` | `SENDORA_ACCOUNT_PASSWORD_MIN_LENGTH` | `8` | 8–72 | Minimum length of local account passwords. A stored value below 8 is raised to 8 at upgrade. |
| `account_password_max_age_days` | `SENDORA_ACCOUNT_PASSWORD_MAX_AGE_DAYS` | `365` on a **new** installation, `0` on an installation upgraded with existing accounts | 0–365 (days); `0` = never | Local passwords older than this must be changed. See [Password maximum age](Accounts-and-Authentication#password-maximum-age-and-history). |
| `account_password_history` | `SENDORA_ACCOUNT_PASSWORD_HISTORY` | `5` | 0–24; `0` = no check | A new password must differ from the current one and from this many earlier ones. |
| `password_breach_check_online` | `SENDORA_PASSWORD_BREACH_CHECK_ONLINE` | `false` | Bool | Also check new account passwords against the Have I Been Pwned range API (only the first 5 hex characters of the SHA-1 hash leave the server). |
| `account_password_require_upper` | `SENDORA_ACCOUNT_PASSWORD_REQUIRE_UPPER` | `false` | Bool | Account passwords need an uppercase letter. |
| `account_password_require_lower` | `SENDORA_ACCOUNT_PASSWORD_REQUIRE_LOWER` | `false` | Bool | Account passwords need a lowercase letter. |
| `account_password_require_digit` | `SENDORA_ACCOUNT_PASSWORD_REQUIRE_DIGIT` | `false` | Bool | Account passwords need a digit. |
| `account_password_require_symbol` | `SENDORA_ACCOUNT_PASSWORD_REQUIRE_SYMBOL` | `false` | Bool | Account passwords need a symbol. |

The account password policy applies whenever a local password is set or changed (setup, registration, reset, profile, administrators). Existing passwords keep working until they are next changed (or expire). New account passwords are also screened against an embedded list of common passwords, the username, email and application name, and simple repetitions or sequences. In the screen these settings are under **Admin → Security → Account password policy**. Passwords are limited to 72 bytes (bcrypt). More in [Accounts and Authentication](Accounts-and-Authentication).

### Two-step verification

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `mfa_policy` | `SENDORA_MFA_POLICY` | `optional` (new installations; upgraded installations keep their stored value) | `off`, `optional`, `admins`, `privileged`, `all` | `off`: no two-step verification at all (no enrolment, no reminder). `optional`: everyone may set it up, nobody is forced. `admins`: required for administrators. `privileged`: required for administrators and auditors. `all`: required for everyone. Individual users can be set to *required* or *exempt* under Admin → Users. A corrupt stored value is treated as `all`. |
| `mfa_reminder_days` | `SENDORA_MFA_REMINDER_DAYS` | `1` | 0–365 (days); `0` = at every sign-in | A dismissed "Two-step verification is not set up yet" reminder returns after this many days. Not shown with `off`, to provider accounts or to guests. |
| `mfa_totp_enabled` | `SENDORA_MFA_TOTP_ENABLED` | `true` | Bool | Allow authenticator apps (TOTP). |
| `mfa_webauthn_enabled` | `SENDORA_MFA_WEBAUTHN_ENABLED` | `true` | Bool | Allow passkeys and security keys. Only effective with an `https` public URL (`APP_URL`/`application_url`) or on localhost. |

Two-step verification applies to local accounts; external providers use their own MFA. In the screen (**Admin → Security**), `admins`/`privileged`/`all` can only be chosen after you set up a factor for your own account.

### Security and address blocking

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `ip_ban_enabled` | `SENDORA_IP_BAN_ENABLED` | `true` | Bool | Block client addresses after repeated failed sign-in style requests (wrong password, wrong two-step code, wrong share password). Overridden by `SENDORA_DISABLE_IP_BANS=true`. |
| `ip_ban_allowlist` | `SENDORA_IP_BAN_ALLOWLIST` | empty | at most 50 IPs or CIDR ranges, separated by commas, semicolons, spaces or newlines; at most 4096 characters | Addresses that are never blocked ("Never block these addresses" on Admin → Blocked addresses). Stored one canonical entry per line. |

How blocking works (fixed values): 10 failures within 10 minutes block the address for 30 minutes; repeat offenders are blocked twice as long each time, up to 24 hours; strikes are forgotten after 24 hours without a new block. IPv6 clients are grouped by `/64`. Downloads of public shares, token refresh and existing sessions are not affected. Blocks survive restarts and can be lifted under Admin → Blocked addresses. Behind a proxy, set [`SENDORA_TRUSTED_PROXIES`](#reverse-proxies). See [Security Notes](Security-Notes).

### Sessions and sign-in

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `idle_logout_minutes` | `SENDORA_IDLE_LOGOUT_MINUTES` | `60` | 0–10080 (minutes, one week); `0` = never | Sign users out after this much inactivity, with a warning one minute before. Running uploads and downloads count as activity. A corrupt stored value falls back to 60. |
| `provider_session_max_hours` | `SENDORA_PROVIDER_SESSION_MAX_HOURS` | `24` | 1–720 (hours) | A session started through a sign-in provider (and every session of an account without a local password) must sign in at the provider again after this many hours, so an account disabled at the identity provider loses access here too. |
| `notify_new_signin` | `SENDORA_NOTIFY_NEW_SIGNIN` | `true` | Bool | Email users when they sign in from a browser family and network not seen for the account in the last 30 days (only keyed hashes are stored). |
| `local_login_enabled` | `SENDORA_LOCAL_LOGIN_ENABLED` | `true` | Bool | Allow sign-in with a local username and password. Turn off to allow external providers only. In the screen this is only possible when you are linked to an enabled provider yourself. Recovery: `SENDORA_FORCE_LOCAL_LOGIN=true`. With local login off, public registration and welcome emails are unavailable. |

### Administrator protection

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `admin_stepup_minutes` | `SENDORA_ADMIN_STEPUP_MINUTES` | `5` | 1–60 (minutes) | Critical administrator actions (deleting or erasing users, role changes, sign-in providers, security and storage settings, backup download/delete/restore, MFA reset requests, key rotation and retirement under Admin → Keys) need a sign-in or confirmation (second factor, otherwise password) not older than this. |
| `admin_idle_logout_minutes` | `SENDORA_ADMIN_IDLE_LOGOUT_MINUTES` | `15` | 0–10080 (minutes); `0` = same as `idle_logout_minutes` | Administrator sessions end after this much inactivity (the stricter of this and `idle_logout_minutes`). |
| `admin_ip_allowlist` | `SENDORA_ADMIN_IP_ALLOWLIST` | empty (no restriction) | IP addresses and CIDR ranges, one per line, at most 4096 characters | Limits the administration and audit pages to these client addresses. Refusals get `403` and an `access_denied` audit record. A list without your own current address cannot be saved. Recovery: `SENDORA_DISABLE_ADMIN_IP_ALLOWLIST=true`. |

More in [Accounts and Authentication](Accounts-and-Authentication#administrator-safeguards).

### SMTP

Mail (SMTP) settings. See [Email and Notifications](Email-and-Notifications#smtp-setup) for a step-by-step setup.

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `smtp_host` | `SENDORA_SMTP_HOST` | empty | hostname or IP, at most 253 characters, no spaces, `/`, `\` or `@` | SMTP server. Empty = outgoing mail disabled. |
| `smtp_port` | `SENDORA_SMTP_PORT` | `587` | 1–65535 | SMTP port. |
| `smtp_tls` | `SENDORA_SMTP_TLS` | `starttls` | `starttls`, `tls`, `none` | `starttls`: plain connection that must upgrade to TLS. `tls`: implicit TLS (typically port 465). `none`: unencrypted, only for an intentionally trusted mail transport. TLS 1.2 or newer, certificate verified against the host name. |
| `smtp_user` | `SENDORA_SMTP_USER` | empty | at most 320 characters, no control characters | SMTP sign-in user. Empty = no authentication. Also used as the sender when `smtp_from` is empty. |
| `smtp_pass` | `SENDORA_SMTP_PASS` or `SENDORA_SMTP_PASSWORD` (prefer `_FILE`) | empty | any text | SMTP password. Never shown by the API. A blank value in the screen keeps the stored password. |
| `smtp_from` | `SENDORA_SMTP_FROM` | empty | empty or one address, optionally with a name: `Sendora <files@example.com>` | Sender (`From`) of all mail. |
| `smtp_reply_to` | `SENDORA_SMTP_REPLY_TO` | empty | empty or one address, optionally with a name, at most 320 characters | Optional `Reply-To` added to every message. |

### Appearance

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `ui_builtin_background` | `SENDORA_UI_BUILTIN_BACKGROUND` | `koenigssee` | `koenigssee` (Misty lake), `medicine-bow` (Mountain lake), `hakkoda` (Autumn reflection), `northern-lights`, `starry-fjord`, `forest-dawn` (Forest illustration), `none` | Built-in background image (Admin → Branding). `none` shows the plain theme colour. Uploaded background images always replace the built-in one. |

Logo, favicon, uploaded backgrounds and themes are managed in the admin interface only.

### Privacy and terms

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `privacy_url` | `SENDORA_PRIVACY_URL` | empty | empty or an `https://` address (max. 500 characters) | Privacy statement, linked in the footer, on the sign-in page and on public share pages. |
| `terms_url` | `SENDORA_TERMS_URL` | empty | empty or an `https://` address | Terms of use, linked in the same places. |
| `terms_version` | `SENDORA_TERMS_VERSION` | empty | at most 40 characters | Version label of the terms. Changing it asks everyone to accept again. |
| `terms_acceptance_required` | `SENDORA_TERMS_ACCEPTANCE_REQUIRED` | `false` | Bool | Every signed-in account must accept the current terms version once (needs `terms_url` and `terms_version`). See [Compliance and privacy](Compliance-and-Privacy#privacy-and-terms). |

### Audit log

The audit log is always on (since 0.1.5). These settings are under **Admin → Security → Logging**; details in [Audit log](Audit-Log).

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `audit_retention_days` | `SENDORA_AUDIT_RETENTION_DAYS` | `90` | 90–365 (days) | Records older than this are purged. A stored value below 90 is raised to 90 at upgrade. |
| `audit_log_ip` | `SENDORA_AUDIT_LOG_IP` | `false` | Bool | Store the client address in audit records; also decides whether the recipient address of a download is stored. |
| `audit_forward_stdout` | `SENDORA_AUDIT_FORWARD_STDOUT` | `false` | Bool | Write every record as a JSON line to standard output. |
| `audit_forward_syslog` | `SENDORA_AUDIT_FORWARD_SYSLOG` | empty (off) | `host:port` | Send records as RFC 5424 syslog over TCP. |
| `audit_forward_syslog_tls` | `SENDORA_AUDIT_FORWARD_SYSLOG_TLS` | `true` | Bool | Use TLS for syslog (certificate verified). |
| `audit_forward_webhook_url` | `SENDORA_AUDIT_FORWARD_WEBHOOK_URL` | empty (off) | `https://` URL (`http://` only for `localhost`) | POST records as JSON batches. Bearer token from `SENDORA_AUDIT_FORWARD_WEBHOOK_TOKEN_FILE`; never put credentials in the URL. |

### Backups and cleanup

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `backups_enabled` | `SENDORA_BACKUPS_ENABLED` | `true` | Bool | Create an encrypted database backup in `DATA_DIR/backups` once every 24 hours (checked every 10 minutes; the first one about 10 minutes after start). |
| `backup_keep` | `SENDORA_BACKUP_KEEP` | `7` | 1–365 | Number of automatic backups to keep; older ones are deleted (also the remote copies). Pre-import backups and old plaintext backups are never pruned. |
| `backup_remote_enabled` | `SENDORA_BACKUP_REMOTE_ENABLED` | `false` | Bool; needs a non-local `storage_backend` | Also upload every automatic backup to `<prefix>backups/` of the object store. See [Storage backends](Storage-Backends#remote-backup-copies). |
| `auto_clean_files` | `SENDORA_AUTO_CLEAN_FILES` | `true` | Bool | Delete the files of shares that are no longer active (expired or download limit reached). |
| `clean_files_days` | `SENDORA_CLEAN_FILES_DAYS` | `7` | 0–3650 (days) | How long after the expiry date (or the creation date, for shares without expiry) files of inactive shares are deleted. Until then an owner can still reactivate the share. |
| `expiry_warning_days` | `SENDORA_EXPIRY_WARNING_DAYS` | `2` | 0–365 (days); `0` = off | Email share owners this many days before a share expires (once per share; requires SMTP, an owner email address and a valid public URL). |

Backups and restore: [Upgrades and Backups](Upgrades-and-Backups).

### Object storage

Share files can be stored in an object store instead of `DATA_DIR`. The settings are under **Admin → Storage**; only the settings of the selected backend are used. Changing them, testing a connection and migrating need a step-up and are audited. When a secret is stored, changing the endpoint, account or access key it belongs to requires entering the secret again. An incomplete configuration of the selected backend stops the server at start. Background, credentials, migration and bucket settings: [Storage backends](Storage-Backends).

| Key | Variable | Default | Allowed values | Meaning |
|---|---|---|---|---|
| `storage_backend` | `SENDORA_STORAGE_BACKEND` | `local` | `local`, `s3`, `azure`, `gcs` | Where **new** files go; existing files stay where they are until migrated. |
| `storage_s3_endpoint` | `SENDORA_STORAGE_S3_ENDPOINT` | empty (AWS S3) | `https://…`; `http://` only for loopback, private and internal hosts | Service URL of an S3-compatible service. |
| `storage_s3_region` | `SENDORA_STORAGE_S3_REGION` | `us-east-1` | region name; `auto` for R2 | Signing region (required). |
| `storage_s3_bucket` | `SENDORA_STORAGE_S3_BUCKET` | empty | S3 bucket naming rules | Bucket. |
| `storage_s3_prefix` | `SENDORA_STORAGE_S3_PREFIX` | `sendora/` | letters, digits, `.`, `_`, `-`, `/` (normalized to end with `/`) | Folder inside the bucket. |
| `storage_s3_path_style` | `SENDORA_STORAGE_S3_PATH_STYLE` | `false` | Bool | `true` for MinIO and most S3-compatible services. |
| `storage_s3_auth` | `SENDORA_STORAGE_S3_AUTH` | `static` | `static`, `default` | Access key + secret key, or the AWS default chain (environment, IRSA/web identity, EKS Pod Identity, ECS, instance profile). |
| `storage_s3_access_key` | `SENDORA_STORAGE_S3_ACCESS_KEY` | empty | | Access key ID. |
| `storage_s3_secret_key` | `SENDORA_STORAGE_S3_SECRET_KEY` (use `_FILE`) | empty | | Secret key (write-only). |
| `storage_azure_account` | `SENDORA_STORAGE_AZURE_ACCOUNT` | empty | 3–24 lowercase letters and digits | Storage account. |
| `storage_azure_container` | `SENDORA_STORAGE_AZURE_CONTAINER` | empty | 3–63 lowercase letters, digits, single hyphens | Container. |
| `storage_azure_endpoint` | `SENDORA_STORAGE_AZURE_ENDPOINT` | empty (`https://<account>.blob.core.windows.net/`) | URL | Sovereign clouds, private endpoints, Azurite. |
| `storage_azure_prefix` | `SENDORA_STORAGE_AZURE_PREFIX` | `sendora/` | as for S3 | Folder inside the container. |
| `storage_azure_auth` | `SENDORA_STORAGE_AZURE_AUTH` | `shared_key` | `shared_key`, `sas`, `identity` | `identity` = `DefaultAzureCredential` (workload or managed identity, environment, Azure CLI). |
| `storage_azure_account_key` | `SENDORA_STORAGE_AZURE_ACCOUNT_KEY` (use `_FILE`) | empty | | Account key (write-only). |
| `storage_azure_sas_token` | `SENDORA_STORAGE_AZURE_SAS_TOKEN` (use `_FILE`) | empty | | SAS token (write-only). |
| `storage_gcs_bucket` | `SENDORA_STORAGE_GCS_BUCKET` | empty | | Bucket. |
| `storage_gcs_endpoint` | `SENDORA_STORAGE_GCS_ENDPOINT` | empty (`https://storage.googleapis.com`) | URL | Emulators only. |
| `storage_gcs_prefix` | `SENDORA_STORAGE_GCS_PREFIX` | `sendora/` | as for S3 | Folder inside the bucket. |
| `storage_gcs_auth` | `SENDORA_STORAGE_GCS_AUTH` | `service_account` | `service_account`, `default`, `none` | JSON key, Application Default Credentials (GKE workload identity), or none (only with a custom endpoint). |
| `storage_gcs_credentials_json` | `SENDORA_STORAGE_GCS_CREDENTIALS_JSON` (use `_FILE`) | empty | | Service-account key (write-only). |

In multi-tenant mode `SENDORA_STORAGE_*` is ignored: each tenant sets up its own storage, and the platform default uses `SENDORA_PLATFORM_STORAGE_*` (see [Multi-tenant mode](#multi-tenant-mode)).

### Legacy settings

These keys still exist, are validated and can be set, but **have no effect** in the current version. They are listed so that a managed configuration does not fail on them.

| Key | Variable | Default | Allowed values | Notes |
|---|---|---|---|---|
| `logging_enabled`, `log_retention_hours` | `SENDORA_LOGGING_ENABLED`, `SENDORA_LOG_RETENTION_HOURS` | | | Settings of the old 24-hour activity log. **Ignored since 0.1.5**; the audit log is always on. Remove them from your configuration. |
| `require_email_verification` | `SENDORA_REQUIRE_EMAIL_VERIFICATION` | `true` | Bool | Public sign-up **always** requires email verification, whatever this says. |
| `ui_default_background` | `SENDORA_UI_DEFAULT_BACKGROUND` | `true` | Bool | Replaced by `ui_builtin_background`. An old `false` was converted to `ui_builtin_background=none` once during upgrade. |
| `ui_background` | `SENDORA_UI_BACKGROUND` | empty | at most 200 characters, no `/` or `\` | Not used. |
| `ui_use_unsplash` | `SENDORA_UI_USE_UNSPLASH` | `false` | Bool | Not used by the interface. |
| `ui_slideshow_seconds` | `SENDORA_UI_SLIDESHOW_SECONDS` | `30` | 5–3600 | Not used by the interface. |

## Secrets from files (`_FILE`)

Every setting variable and every provider variable can be read from a file instead: add `_FILE` to the name and give the path.

```sh
SENDORA_SMTP_PASSWORD_FILE=/run/secrets/sendora-config/smtp-password
SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE=/run/secrets/sendora-config/entra-client-secret
```

- If both `NAME_FILE` and `NAME` are set, the file wins.
- The file content is used as-is, except that trailing newline characters (`\r`, `\n`) are removed.
- Files larger than 64 KiB, or files that cannot be read, stop the server with an error naming the variable.
- A plain variable (without `_FILE`) also works, but exposes the secret in the process environment. Prefer files mounted from a Kubernetes Secret or Docker/Compose secret.
- For the SMTP password, the names are checked in this order: `SENDORA_SMTP_PASS_FILE`, `SENDORA_SMTP_PASS`, `SENDORA_SMTP_PASSWORD_FILE`, `SENDORA_SMTP_PASSWORD`. The first one found is used.

This mechanism is for admin settings and providers. Of the server variables only `JWT_SECRET` has a file form (`JWT_SECRET_FILE`); the database key is always a file (`SENDORA_DB_KEY_FILE`), and the webhook and metrics tokens are only read from files. Every secret file must meet the [permission rule](#server-environment-variables) (owner root or the Sendora user, no group-write, no world access), or Sendora refuses to start.

## Login providers

Login providers can be configured with `SENDORA_PROVIDER_<ID>_<FIELD>` instead of Admin → Login providers.

- `<ID>` is 1–32 **capital letters and digits** (no underscores). It keeps the provider's identity and callback URL stable. The callback URL to register at the identity provider is
  `<APP_URL>/api/auth/oidc/config-<id>/callback` with `<id>` in lower case.
- Each field can also be given as `<FIELD>_FILE` (see [Secrets from files](#secrets-from-files-_file)).

| Field | Required | Meaning |
|---|---|---|
| `TYPE` | yes | `entra`, `oidc`, `google` or `github` (case-insensitive). |
| `NAME` | no | Text on the sign-in button. Default: the ID in lower case. |
| `CLIENT_ID` | yes | Application (client) ID. |
| `CLIENT_SECRET` / `CLIENT_SECRET_FILE` | usually | Client secret. Prefer the `_FILE` form. If left empty on a later start, the previously stored secret is kept. |
| `TENANT_ID` | for `entra` | Microsoft Entra directory (tenant) ID. |
| `ISSUER_URL` | for `oidc` | Issuer URL (`http`/`https` with a host). |
| `ENABLED` | no | `true` (default) or `false`. |
| `ALLOW_REGISTRATION` | no | Create accounts at first sign-in: `false` (default) or `true`. |
| `TRUST_EMAIL` | no | Trust the provider's verified email address: `false` (default) or `true`. Never used for Entra. |
| `ICON` | no | Optional icon name. |

Provider booleans accept `true`/`false`, `1`/`0` and `yes`/`no`; an empty value means the default.

**Behaviour:**

- Configured providers are marked *Managed by configuration* under Admin → Login providers and cannot be edited or deleted there.
- **Unknown `SENDORA_PROVIDER_*` variables stop the server**, so typos in field names are caught.
- An incomplete or invalid provider (missing type, client ID, tenant or issuer) stops the server.
- The type, client ID or issuer of a provider that already has **linked accounts** cannot change: the server refuses to start. Use a new `<ID>` instead.
- Removing all variables of a provider makes it editable in the screen again (it is not deleted).

Example for Microsoft Entra ID:

```sh
SENDORA_PROVIDER_ENTRA_TYPE=entra
SENDORA_PROVIDER_ENTRA_NAME="Company login"
SENDORA_PROVIDER_ENTRA_TENANT_ID=00000000-0000-0000-0000-000000000000
SENDORA_PROVIDER_ENTRA_CLIENT_ID=00000000-0000-0000-0000-000000000000
SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE=/run/secrets/sendora-config/entra-client-secret
SENDORA_PROVIDER_ENTRA_ALLOW_REGISTRATION=true
# callback URL to register in Entra: <APP_URL>/api/auth/oidc/config-entra/callback
```

Generic OpenID Connect:

```sh
SENDORA_PROVIDER_SSO_TYPE=oidc
SENDORA_PROVIDER_SSO_NAME="Single sign-on"
SENDORA_PROVIDER_SSO_ISSUER_URL=https://id.example.com/realms/main
SENDORA_PROVIDER_SSO_CLIENT_ID=sendora
SENDORA_PROVIDER_SSO_CLIENT_SECRET_FILE=/run/secrets/sendora-config/sso-client-secret
# callback: <APP_URL>/api/auth/oidc/config-sso/callback
```

Provider details: [Accounts and Authentication](Accounts-and-Authentication).

## Examples

### Docker

```sh
docker run -d --name sendora --restart unless-stopped -p 127.0.0.1:8080:8080 \
  -v "$PWD/data:/data" \
  -v "$PWD/database.key:/run/secrets/database.key:ro" \
  -v "$PWD/smtp-password:/run/secrets/smtp-password:ro" \
  -e SENDORA_DB_KEY_FILE=/run/secrets/database.key \
  -e APP_URL=https://files.example.com \
  -e SENDORA_TRUSTED_PROXIES=192.0.2.10 \
  -e SENDORA_SMTP_HOST=smtp.example.com \
  -e SENDORA_SMTP_USER=sendora@example.com \
  -e SENDORA_SMTP_PASSWORD_FILE=/run/secrets/smtp-password \
  -e "SENDORA_SMTP_FROM=Sendora <sendora@example.com>" \
  -e SENDORA_IDLE_LOGOUT_MINUTES=30 \
  ghcr.io/sendora-app/sendora:0.3.0
```

For the very first start add `-e SENDORA_DB_INITIALIZE=true` once, then recreate the container without it. More in [Docker Deployment](Docker-Deployment).

### Docker Compose

`docker-compose.yml`:

```yaml
services:
  sendora:
    image: ghcr.io/sendora-app/sendora:0.3.0
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080"
    env_file: sendora.env
    environment:
      APP_URL: https://files.example.com
      SENDORA_DB_KEY_FILE: /run/secrets/sendora_db_key
      SENDORA_DB_INITIALIZE: "${SENDORA_DB_INITIALIZE:-false}"
      SENDORA_SMTP_PASSWORD_FILE: /run/secrets/smtp_password
      TZ: UTC
    volumes:
      - ./sendora-data:/data
    secrets:
      - sendora_db_key
      - smtp_password

secrets:
  sendora_db_key:
    file: ./secrets/database.key   # raw 32 bytes, owned by root or UID 10001, mode 0400/0440
  smtp_password:
    file: ./secrets/smtp-password
```

`sendora.env` (every line is optional; values here are read-only in Admin → Settings):

```sh
SENDORA_ALLOW_SELF_REGISTRATION=false
SENDORA_IDLE_LOGOUT_MINUTES=60
SENDORA_SMTP_HOST=smtp.example.com
SENDORA_SMTP_PORT=587
SENDORA_SMTP_TLS=starttls
SENDORA_SMTP_USER=sendora@example.com
SENDORA_SMTP_FROM=Sendora <sendora@example.com>
SENDORA_SMTP_REPLY_TO=support@example.com
```

Compose local-file secrets keep the host file's owner and mode on Linux; Compose cannot remap them. Give the key file root or UID 10001 ownership and mode `0400` (UID 10001) or `0440` (root, group 10001) on the host. A complete example is in [`deploy/compose/`](https://github.com/sendora-app/sendora/blob/main/deploy/compose/README.md). More in [Installation-Docker-Compose](Installation-Docker-Compose).

### Kubernetes ConfigMap and Secret

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sendora-config
  namespace: sendora
data:
  SENDORA_ALLOW_SELF_REGISTRATION: "false"
  SENDORA_IDLE_LOGOUT_MINUTES: "60"
  SENDORA_SMTP_HOST: smtp.example.com
  SENDORA_SMTP_PORT: "587"
  SENDORA_SMTP_TLS: starttls
  SENDORA_SMTP_USER: sendora@example.com
  SENDORA_SMTP_FROM: Sendora <sendora@example.com>
  SENDORA_PROVIDER_ENTRA_TYPE: entra
  SENDORA_PROVIDER_ENTRA_NAME: Company login
  SENDORA_PROVIDER_ENTRA_TENANT_ID: 00000000-0000-0000-0000-000000000000
  SENDORA_PROVIDER_ENTRA_CLIENT_ID: 00000000-0000-0000-0000-000000000000
  SENDORA_PROVIDER_ENTRA_ALLOW_REGISTRATION: "true"
```

Create the Secrets from files (no secret values in YAML):

```sh
kubectl -n sendora create secret generic sendora-db-key --from-file=database.key=./database.key
kubectl -n sendora create secret generic sendora-secrets \
  --from-file=smtp-password=./smtp-password \
  --from-file=entra-client-secret=./entra-secret
```

The relevant parts of the Deployment:

```yaml
spec:
  template:
    spec:
      securityContext:
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
      containers:
        - name: sendora
          env:
            - name: HOST
              value: "0.0.0.0"
            - name: DATA_DIR
              value: /data
            - name: SENDORA_DB_KEY_FILE
              value: /run/secrets/sendora/database.key
            - name: SENDORA_DB_INITIALIZE
              value: "false"
            - name: APP_URL
              value: https://files.example.com
            - name: SENDORA_TRUSTED_PROXIES
              value: 10.0.0.0/8
            - name: TZ
              value: UTC
            - name: SENDORA_SMTP_PASSWORD_FILE
              value: /run/secrets/sendora-config/smtp-password
            - name: SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE
              value: /run/secrets/sendora-config/entra-client-secret
          envFrom:
            - configMapRef:
                name: sendora-config
          volumeMounts:
            - name: database-key
              mountPath: /run/secrets/sendora
              readOnly: true
            - name: config-secrets
              mountPath: /run/secrets/sendora-config
              readOnly: true
      volumes:
        - name: database-key
          secret:
            secretName: sendora-db-key
            defaultMode: 0440
            items:
              - key: database.key
                path: database.key
        - name: config-secrets
          secret:
            secretName: sendora-secrets
            defaultMode: 0440
```

After changing the ConfigMap, restart the pod (`kubectl -n sendora rollout restart deployment/sendora`); values are only applied at startup. Full manifests: [`deploy/kubernetes.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes.yaml) (NetworkPolicies separately in `deploy/networkpolicy.yaml`), or the Helm chart [`deploy/helm/sendora`](https://github.com/sendora-app/sendora/blob/main/docs/helm.md). More in [Kubernetes Deployment](Kubernetes-Deployment).

## Not configurable through variables

- The session-signing secret (generated automatically, or `JWT_SECRET`).
- Encryption keys: rotation and retirement under Admin → Keys (or `sendora-db rotate-key` / `retire-key` offline), see [Encryption](Encryption).
- Uploaded logo, favicon and background images; themes.
- Email template texts and email languages: edit them under Admin → Email templates or import JSON ([Email and Notifications](Email-and-Notifications#email-templates-and-languages)).
- Interface translations: Admin → Languages ([Translations](Translations)).
- Per-user settings such as personal quotas, two-step exemptions and password-rotation exemptions (Admin → Users).
