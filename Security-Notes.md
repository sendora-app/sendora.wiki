What Sendora does to protect your data, what it leaves to you, its current limitations, and how to report a vulnerability.

For step-by-step hardening of a deployment (reverse proxy, HTTPS, trusted proxies, backups, monitoring) see the [Hardening-Guide](Hardening-Guide).

**Contents**

- [Please read first: how Sendora was made](#please-read-first-how-sendora-was-made)
- [Built-in protections](#built-in-protections)
- [Blocking repeated failed sign-ins](#blocking-repeated-failed-sign-ins)
- [Rate limits and abuse controls](#rate-limits-and-abuse-controls)
- [Operational caveats](#operational-caveats)
- [Verifying release images](#verifying-release-images)
- [Known trade-offs](#known-trade-offs)
- [Remaining registration leak](#remaining-registration-leak)
- [Current limitations](#current-limitations)
- [Reporting a vulnerability](#reporting-a-vulnerability)

---

## Please read first: how Sendora was made

> Sendora is **vibe coded**: almost all of the code, tests and documentation were written by an AI coding assistant ([Claude Code](https://claude.com/claude-code)) in conversation with the maintainer, who is **not a software developer**.

What that means for you:

- The code has automated tests (Go and Node), the behaviour was checked by hand and it has had code reviews, but it has **not been audited by an independent security professional**, and there has been **no external penetration test**. Treat it accordingly, especially before exposing it to the internet or storing sensitive data in it.
- Security-sensitive parts such as passkeys (WebAuthn), single sign-on and the database encryption handling are tested against software test setups and have not been verified in every real-world environment.
- It is provided under the [GNU AGPL v3.0 or later](https://github.com/sendora-app/sendora/blob/main/LICENSE) **without warranty**.
- Reviews, bug reports and responsible disclosure from experienced developers are very welcome (see [CONTRIBUTING.md](https://github.com/sendora-app/sendora/blob/main/CONTRIBUTING.md) and [Reporting a vulnerability](#reporting-a-vulnerability)).

## Built-in protections

**Accounts and sign-in**

- Passwords are stored as bcrypt hashes (cost 12, maximum 72 bytes), at least 8 characters, screened against common, personal and trivial passwords, optionally against Have I Been Pwned (k-anonymity). Optional maximum age (365 days on new installations) and a password history (default 5).
- Per-account lockout: 5 wrong passwords or codes lock password sign-in for 15 minutes.
- Per-address blocking of repeated failures, see [below](#blocking-repeated-failed-sign-ins).
- Two-step verification with authenticator apps, passkeys/security keys and recovery codes; policies `off`, `optional` (default), `admins`, `privileged` (administrators and auditors) and `all`.
- Sessions end after at most 30 days; reused refresh tokens sign out every session of the account; automatic sign-out after inactivity (15 minutes for administrators). Users see and end their own sessions.
- Access, second-step and share-unlock tokens are signed with separate keys derived (HKDF-SHA256) from the signing secret.
- Critical administrator actions need a fresh step-up confirmation and can be limited to an address allowlist; administrators cannot set another user's password or remove their second factor without the user's confirmation.
- Email notifications for password changes, second-factor changes, new recovery codes and sign-ins from a new browser and network.
- Failed sign-ins take the same time whether or not the account exists.
- Usernames are restricted to plain ASCII letters, digits, `.`, `_` and `-`, so they cannot imitate other names or email addresses.
- External sign-in uses the authorization-code flow with PKCE, state and nonce; accounts are linked by the provider's stable ID, never by email.

Details: [Accounts-and-Authentication](Accounts-and-Authentication).

**First-run setup**

- Setup needs a one-time code from the server log (or `SENDORA_SETUP_CODE`), so a fresh instance cannot be claimed by whoever reaches it first.

**Data at rest**

- In the single-tenant and multi-tenant flavours the database is encrypted with SQLCipher using an external key (`SENDORA_DB_KEY_FILE`); this also covers database backups. The Cluster flavour uses PostgreSQL, which has no transparent encryption: use encrypted volumes and backups there.
- **Column encryption** (0.3, every flavour): user names, email addresses and password hashes, share names, descriptions, link IDs and password hashes, file names, paths and checksums, invitation recipients and messages, session user agents and addresses, sign-in provider secrets, storage credentials, audit actor, target and detail, and every setting value are encrypted per row with AES-256-GCM under per-tenant, versioned keys, bound to table, column and row. The keys are wrapped by a KEK; each database has an authenticated control log of its key events that is verified at every start (a log that does not verify stops the database from opening). Lookups use keyed blind indexes. Tenant administrators rotate the keys online (Admin → Keys).
- Share files are encrypted per file under the tenant's own `files` key (format v2 binds each file to its database row), and the audit chain is MACed under the tenant's `audit-mac` key. See [Encryption](Encryption) and [ENCRYPTION.md](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md).
- Stays in plaintext for whoever reads the decrypted database: IDs, timestamps, statuses, quotas and counters, exact file sizes, tenant slugs and domains, the audit log's role, action, category and outcome, and blind indexes (they reveal equality within one tenant).
- Secret files (`JWT_SECRET_FILE`, SMTP password, provider client secrets) must not be group-writable or world-accessible, or Sendora refuses to start. On Linux core dumps are disabled and the process is non-dumpable.
- Directories are created with mode 0700 and the database and managed files with 0600 where possible.

Details: [Upgrades-and-Backups](Upgrades-and-Backups#what-is-encrypted-and-what-is-not).

**Web interface**

- Served with a Content-Security-Policy (same origin only). HSTS is sent when requests arrive over HTTPS.
- Request-origin checks on state-changing requests.
- The plain version label is shown in the footer to signed-in users and to administrators under Statistics. Since 0.3 every page, public ones included, links to the source of the running version (AGPL-3.0, "Powered by Sendora"); that link names the release, so the version can be inferred on public pages.
- Mutating requests accept an `Idempotency-Key`; a retry of a completed request gets the stored response instead of running twice.

**Shares and files**

- Password-protected shares reveal nothing, not even the share name, before the password is entered (since 0.1.5). Wrong passwords: a client is blocked after 10 failures in 10 minutes, the whole share only after 50. The unlock token expires after 2 hours, is bound to the current password and never leaves the site (`Referrer-Policy: no-referrer`).
- Previews use a fixed allowlist of content types and a sandboxing Content-Security-Policy. SVG, HTML and PDF are never shown inline.
- SHA-256 checks on upload and download; unchecked bytes are never served.
- File and share names may not contain invisible formatting or text-direction override characters (zero-width joiners are allowed); path segments are limited to 200 bytes; unsafe archive paths block a ZIP instead of being rewritten.
- Accepting an upload invitation is a POST, so link scanners that only fetch a link cannot use it up.
- A guest never receives the link of the share created from their upload; only the inviter does. An invitation cannot be used to publish files on your domain.
- Turning *Allow reverse shares* off also stops invitations already sent.

Details: [Sharing-and-Transfers](Sharing-and-Transfers).

**Audit log**

- Always on and tamper-evident (HMAC-SHA256 chain under the tenant's `audit-mac` key; actor, target and detail encrypted under `audit-enc`), readable by administrators and auditors, with off-host forwarding. See [Audit log](Audit-Log).
- Never records passwords, tokens, share names, link IDs or file names (shares appear as `share#N`); IP addresses only when `audit_log_ip` is on.
- CSV export neutralises cells that a spreadsheet could read as a formula, also when they start with spaces, control characters or full-width operators.

**Database import**

- An imported database is treated as untrusted: its schema is not trusted, triggers and views are dropped, its key log must verify, sessions and secrets are cleared, and file locations are rebased to this server's data directory. Database import exists only in the single-tenant flavour. See [Upgrades-and-Backups](Upgrades-and-Backups#importing-a-database).

## Blocking repeated failed sign-ins

A fail2ban-style block per client address, on by default (`ip_ban_enabled`).

| Rule | Value |
| --- | --- |
| Trigger | **10 failed attempts within 10 minutes** from one address |
| What counts as a failure | wrong password, wrong two-step or recovery code, wrong share password |
| First block | **30 minutes** |
| Repeat offenders | each block twice as long: 30 min, 1 h, 2 h ... at most **24 hours** |
| Strikes forgotten | after 24 hours without a new block, or when an administrator unblocks the address |
| IPv6 | grouped by /64 prefix |

- A blocked address gets HTTP 429 with `Retry-After` on the sign-in-style routes: sign-in, two-step verification, share unlock, registration and password reset, invitation accept, setup, and the start of external sign-in.
- Public downloads, previews, token refresh and existing signed-in sessions keep working.
- Blocks are stored in the database (table `ip_bans`), so a restart does not lift them. A database import clears them. In the Cluster flavour strikes and blocks are shared by every replica.
- **Admin → Security** lists blocked addresses with an **Unblock** button, lets you switch the feature off, and keeps an allowlist (`ip_ban_allowlist`) of addresses or ranges that are never counted or blocked. Put your own network there; the screen shows your current address.
- The audit log records that a block happened; the address only when `audit_log_ip` is on.
- It complements, and does not replace, the per-account lockout.
- **Recovery** if you blocked yourself: restart with `SENDORA_DISABLE_IP_BANS=true`.

> **Behind a reverse proxy, set `SENDORA_TRUSTED_PROXIES` first.** Without it every visitor appears to come from the proxy's address, so one attacker would block everybody. See the [Hardening-Guide](Hardening-Guide) and [Configuration](Configuration).

## Rate limits and abuse controls

- **Per-route-class rate limits**: sign-in, token refresh, share unlock, invitation accept, setup, two-step verification (30 per minute), and public downloads/previews each have their own budget, so flooding one does not block the others. Budgets are per client address (IPv6 grouped by /64). In the Cluster flavour the console and sign-in budgets are shared by every replica.
- **Client address**: by default the TCP peer address; forwarded headers are ignored. With `SENDORA_TRUSTED_PROXIES` set, only those proxies are believed and the right-most untrusted forwarded address is used. Behind a proxy without it, all visitors share one budget.
- **Email**: a signed-in user may send at most **100** notification/invitation emails per hour; the whole instance at most **500** per hour. Download notifications are limited to one per share per minute. Outgoing mail goes through a bounded worker queue.
- **Text fields** of shares and invitations are length-limited.
- **Transfers**: uploads and downloads must keep an average of at least **16 KiB/s** after the first 90 seconds, or the connection is closed. There are three verified-download slots, and one address can hold at most two, so a single slow client can never block all downloads; a further parallel download from the same address waits up to 5 seconds. Downloads via POST are rate limited like GET downloads.
- **Open upload links**: an accepted link that never starts uploading releases its slot after one hour; the upload limit is checked again when uploading starts. Expired, unused guest invitations and guest accounts are removed automatically.
- **Registrations** that are never verified are deleted after 48 hours.

These measures, bounded work queues and the integrity checks are **not a complete abuse or denial-of-service defence**. Add proxy-level limits and monitoring rather than blindly trusting client-supplied forwarding headers.

## Operational caveats

- **Keep first-run setup private.** Protect administrator access and service secrets.
- **Never expose** the data directory, backups or raw SQLite files through a web server.
- **Share and invitation URLs are bearer capabilities**, including open upload links and the QR codes that encode them. Treat them as sensitive, add passwords when appropriate, and send passwords through a separate channel. Expiry cannot revoke a copy already downloaded.
- **Not zero-knowledge.** The database, its columns and share files are encrypted ([Encryption](Encryption)), but the running server holds the keys and has access to plaintext data. Not encrypted: files uploaded before 0.1.2, upload staging parts (`uploads/*.part`), temporary download snapshots, branding images, old plaintext backups and some volume metadata. Use volume encryption for the whole data directory.
- **Upgrading from 0.2**: a 0.2 database is refused until `sendora-db upgrade-encryption` has converted it, and share files written by 0.2 are refused (HTTP 503) until the files re-encryption job has converted them (Admin → Keys or `sendora-db files-reencrypt`). An audit chain written by 0.2 does not verify under the new `audit-mac` key.
- **Configure the canonical public HTTPS URL** (`APP_URL`) so cookie security, origin checks, OIDC callbacks, passkeys and email links agree.
- **Signing secret**: changing `JWT_SECRET` or applying security/session upgrades can require users to sign in again. It should never require recreating accounts.
- **Unlock tokens in URLs**: share unlock tokens appear as `?token=` in download and preview links. Configure the reverse proxy not to log query strings if that matters to you.
- **No antivirus, no bandwidth quota**, and no guarantee of external mail or provider availability.
- **Disk capacity**: per-user quotas cover stored and reserved bytes only. Upload staging, download snapshots and backups still compete for disk space; plan capacity separately.
- **Public operation** needs privacy and retention policies, abuse handling, monitoring, capacity limits, protected backups, tested restores, dependency updates, and validation of your real SMTP and OAuth integrations.
- **Object storage** (0.2.0): files are encrypted before upload and objects have random names, but the provider sees object sizes, times and access patterns, and keeps deleted objects as long as its versioning or soft delete retains them. Keep buckets private, TLS-only and least-privilege ([recommended bucket settings](https://github.com/sendora-app/sendora/blob/main/docs/STORAGE.md#9-recommended-bucket-settings)).
- **Multi-tenant mode** (0.2.0): tenants are isolated from each other and from the platform console, **not from the host operator**, who holds the master key. With `platform_mfa_required=false` a stolen console password controls every tenant. See [Multi-tenant](Multi-Tenant#security-and-isolation).
- **Cluster flavour** (0.3, preview): the master key exists only in the controller pods; web replicas receive derived keys from the controllers' key endpoint (TLS 1.3, authenticated with the pod's ServiceAccount token, rate limited and audited). Whoever controls a controller pod or can read the master key Secret can read every platform-managed tenant; a compromised web pod yields the derived keys of the tenants it served while it runs. A tenant may supply its own KEK: then the operator holds nothing that decrypts its data, the tenant is locked (HTTP 423) after every controller restart until the key is presented again, and **losing that key loses the data**, backups included. See [ENCRYPTION.md](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md#6-tenant-managed-kek-cluster-only).
- **The database key** (`SENDORA_DB_KEY_FILE`) is the only secret that cannot be regenerated: every key of the database derives from it in the SQLite flavours, so losing it makes the database, its backups and the encrypted share files unreadable. Keep a separate, protected copy (`sendora-db shamir-split` makes Shamir shares) and never commit it. Whoever holds the key file can read everything; column encryption does not protect against that.
- The name "Sendora" has not been checked for trademark or domain availability.

## Verifying release images

From 0.1.5, release images (`ghcr.io/sendora-app/sendora`) are built natively for amd64 and arm64 by the release workflow only after the full test suite passed for the tag, **signed keylessly with [cosign](https://docs.sigstore.dev/)** and published with GitHub **build-provenance and SBOM (SPDX) attestations**. Nothing is built or published until a maintainer approves the run in the protected `release` environment, and a published version is never rebuilt or overwritten. Images up to and including 0.1.4 have no signature or attestations.

Verify by digest; get the digest of a version from the package page or with `docker buildx imagetools inspect ghcr.io/sendora-app/sendora:<version>`.

Signature (cosign 3 or newer):

```sh
cosign verify ghcr.io/sendora-app/sendora@sha256:<digest> \
  --certificate-identity-regexp '^https://github.com/sendora-app/sendora/.github/workflows/release.yml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Build provenance and SBOM attestations (GitHub CLI):

```sh
gh attestation verify oci://ghcr.io/sendora-app/sendora:<version> -R sendora-app/sendora
gh attestation verify oci://ghcr.io/sendora-app/sendora:<version> -R sendora-app/sendora \
  --predicate-type https://spdx.dev/Document/v2.3
```

A successful check proves the image was built from this repository's release workflow for a version tag; it says nothing about whether the code is free of vulnerabilities. In Kubernetes, pin the verified digest (`image: ghcr.io/sendora-app/sendora:0.3.0@sha256:<digest>`).

The image is based on Debian 13 "trixie" with base images pinned by digest, has no setuid/setgid programs and no sqlcipher shell, and uses `sendora healthcheck` instead of wget. CI runs govulncheck, npm audit, CodeQL, the storage backends against emulators, an image smoke test and a weekly Trivy scan; Dependabot keeps dependencies, base images and actions (pinned to commit SHAs) current. See [VULNERABILITY-AND-DEPENDENCY-MANAGEMENT.md](https://github.com/sendora-app/sendora/blob/main/docs/compliance/VULNERABILITY-AND-DEPENDENCY-MANAGEMENT.md).

## Known trade-offs

These are documented, deliberate decisions, not undisclosed bugs:

- **Account lockout**: anyone who knows a username can lock that account's password sign-in for 15 minutes. Administrators can unlock it.
- **Invite tokens** are stored in the database without column encryption (protected by SQLCipher in the SQLite flavours; readable by a PostgreSQL administrator in the Cluster flavour).
- **Outgoing OpenID Connect requests** (discovery, keys, token exchange) go to addresses an administrator configures. Since 0.1.5 they refuse loopback, link-local and cloud-metadata targets after DNS resolution; private (RFC 1918) networks stay reachable on purpose, for identity providers on the local network. Treat provider configuration as privileged. In multi-tenant mode (0.2.0) targets a tenant administrator configures (SMTP, OIDC, audit forwarding, storage endpoints) are refused on private, loopback, link-local, CGNAT and metadata addresses as well, at save time and on every connection, unless the platform allows private targets for that tenant.
- **Passkeys** are verified against a software authenticator and test vectors, not against every real device. Keep a recovery code.
- **Unlock token in query strings**, for the browser reasons described above.

## Remaining registration leak

Registration answers a taken email address exactly like a successful registration. Even so, with self-registration switched on, someone determined can still find out whether an address has an account: register a new name with that address, then try to sign in with it. Self-registration is **off by default**; keep it off or restrict it to your own domains if that matters.

## Current limitations

More background: the [threat model](https://github.com/sendora-app/sendora/blob/main/docs/THREAT-MODEL.md) and the [compliance documents](Compliance-and-Privacy#compliance-documents).

**Architecture**

- The single-tenant and multi-tenant flavours use SQLite with **exactly one application process per data directory** (in multi-tenant mode one process serves all tenants); they have no high availability. Share files can be kept in an object store since 0.2.0, but the volume is still needed for the database and temporary transfer data.
- The Cluster flavour (several web and controller replicas on Kubernetes with PostgreSQL on CloudNativePG) is a **preview** in 0.3.0. There is no external KMS or HSM: the KEK is a key file or the tenant's own key.
- Uploads use Sendora's own resumable PATCH API, not the tus protocol. There is no persistent browser upload manager guaranteed to survive page reloads.

**Accounts**

- Registration domain restrictions do not apply to external providers; use each provider's own tenant or domain controls.
- No SMS or email codes as a second factor (authenticator apps, passkeys/security keys and recovery codes exist).
- No LDAP login.
- No linking of additional login providers to an existing account (existing links can be removed). Because of this, an administrator can only switch off local login after an external login was linked at the first external sign-in.
- Microsoft Entra ID: single tenant only, no sovereign clouds. Sendora does not enforce Conditional Access or app assignment itself, and signing out does not end the Microsoft session.

**Files**

- No end-to-end encryption of shared files. New share files are encrypted at rest by the server (see [Encryption](Encryption)), but there is no built-in encryption of old files, upload staging, temporary snapshots or the volume.
- No antivirus scanning and no bandwidth quotas. Per-user storage quotas are implemented.
- QR codes support links up to 213 bytes.
- The gallery uses full-size images, not generated thumbnails. Previews are not checksum-verified and are unavailable for shares with a download limit. Test gallery and preview behaviour in real browsers in your deployment.
- Browser-verified large downloads depend on browser support (File System Access API over HTTPS) and on temporary disk space on the server.

**Operations**

- Someone who holds the database key and can write the database can rebuild a consistent audit chain and control log; forward the audit log off the host to detect that. There are no independent journal or WORM anchors. Whole-database rollback is not detected.
- Backups taken under an earlier key version stay decryptable with the old wrapped keys; retiring a version does not reach into backups.
- Database-only backups do not replace full storage backups (with an object store, protect the bucket with versioning or soft delete).
- Most offline `sendora-db` actions are not audited; `storage-migrate`, `tenant-import` and `platform-admin-reset` are.
- Upload staging parts (and temporary download snapshots) are plaintext on the volume during transfers, also with an object store.
- Multi-tenant mode: quotas limit storage and users, not request rates; a busy tenant can slow others. The platform does not issue TLS certificates for custom domains. Importing a database restores the database only; share files must be copied separately.
- There is no PWA and no stock-photo background integration.
- Real SMTP delivery, OAuth provider configuration, browser behaviour, reverse-proxy settings and disaster recovery must be validated for each deployment. Automated tests do not establish production readiness.

## Reporting a vulnerability

Please **do not** open a public issue for a security problem.

1. Use GitHub's private vulnerability reporting for the repository: the **Security** tab → **Report a vulnerability** at [github.com/sendora-app/sendora](https://github.com/sendora-app/sendora/security).
2. Include the version or commit, how to reproduce the problem, and what an attacker gains.
3. Do **not** include real user data or credentials.

Response goals (a volunteer project, so goals, not guarantees): acknowledgement within **5 working days**, a first assessment within **14 days**, and for critical issues a fix or documented mitigation within **30 days**. Please allow reasonable time for a fix before you disclose the problem publicly.

**Supported versions**: only the latest release (or the `main` branch) receives security fixes.

**In scope**

- the Go server and the web interface,
- authentication (passwords, MFA, OIDC) and sessions,
- shares and uploads,
- the database encryption handling,
- the import and backup tooling,
- the container image and example manifests.

**Out of scope**

- problems that need an already compromised server, administrator account or database key,
- denial of service through unlimited traffic (put a proxy in front and set `SENDORA_TRUSTED_PROXIES`, see [Configuration](Configuration)),
- social engineering,
- missing hardening of your own deployment (see the [Hardening-Guide](Hardening-Guide)).

The policy itself is in [SECURITY.md](https://github.com/sendora-app/sendora/blob/main/SECURITY.md).
