# Release notes

What is new in each Sendora release, newest first. This page covers the main features; every change, including the technical details, is in the [full CHANGELOG on GitHub](https://github.com/sendora-app/sendora/blob/main/CHANGELOG.md). Before upgrading, read [[Upgrades and backups|Upgrades-and-Backups]].

## 0.2.0 (2026-11-21)

- **Object storage**: keep share files on an S3-compatible service (AWS S3, MinIO, Cloudflare R2, Wasabi, Backblaze B2), Azure Blob Storage or Google Cloud Storage instead of the local disk, with workload identity support. See [[Storage backends|Storage-Backends]].
- **Encrypted before upload**: files are encrypted by Sendora before they leave the server; the provider only sees ciphertext under random names, never file names, link IDs or keys.
- **File migration**: move existing files to the new backend from Admin → Storage or with `sendora-db storage-migrate`; every copy is verified before the original is removed, and earlier files stay readable meanwhile.
- **Remote backup copies**: the daily encrypted database backups can also be copied to the bucket.
- **Multi-tenancy (optional)**: one installation serves many organisations on their own subdomains or custom domains, each with its own encrypted database, keys, users, settings, branding and audit log. See [[Multi-tenant|Multi-Tenant]].
- **Platform console**: manage organisations, quotas, custom domains and platform settings on `admin.<base domain>`, with a tamper-evident platform audit log. The console sees counts only, never tenant content.
- **Bring your own storage**: each organisation sets up its own S3, Azure or GCS account, or uses storage the platform offers (a shared platform bucket or the local disk) with a per-organisation storage limit.
- **Network protection for tenants**: servers an organisation's administrator configures (mail, sign-in providers, audit forwarding, storage) cannot point at the platform's internal network.
- **Conversion wizard**: turn an existing installation into the first organisation of a multi-tenant platform from Admin → Multi-tenant, with *Restart now*; a failed conversion is rolled back automatically.
- **Tenant import and moving hosts**: `sendora-db tenant-import` converts an installation offline, or copies it from another server into an existing platform (`-from`), verified and resumable.
- **Platform administrator safeguards**: authenticator app required by default (switchable by the owner, audited) and an offline reset with `sendora-db platform-admin-reset`.
- **One binary and live password feedback**: `sendora-db` is now part of the `sendora` program; every password field shows a live checklist of the password rules.

**Also:** complete German, French and Spanish translations of the whole interface, tidier form layout (fields aligned at the top, hints below), code-scanning fixes for file paths and outgoing mail, new Kubernetes example `deploy/kubernetes-multi-tenant.yaml` with wildcard TLS, and updated compliance documents.

### Upgrade notes

- **Nothing changes by default.** Without new settings an installation keeps storing files in the data directory and stays single-tenant; the database gets a few new columns and tables automatically.
- New settings: `storage_backend` with `storage_s3_*`, `storage_azure_*`, `storage_gcs_*` and `backup_remote_enabled` (also as `SENDORA_*`), and the multi-tenant variables (`SENDORA_MULTI_TENANT`, `SENDORA_BASE_DOMAIN`, `SENDORA_PLATFORM_*`, `SENDORA_NEW_TENANT_STORAGE_OFFER`, `SENDORA_RESTART_MODE`, ...). See [[Configuration]].
- `sendora-db` is now a link to `/sendora` in the image; commands and scripts keep working. When building from source, use `sendora db <command>` or create the link.
- The image grows from 126 MB to 134 MB (about 41 MiB compressed) because of the storage libraries.
- Files moved to an object store and a converted multi-tenant data directory cannot be used by 0.1.x: back up the volume and the key before switching.

## 0.1.5 (2026-11-18)

- **Tamper-evident audit log**: always on and hash-chained, with a read-only auditor role, word search, CSV and JSON Lines export and offline verification (`sendora-db audit-verify`). Replaces the old 24-hour activity log. See [[Audit log|Audit-Log]].
- **Audit forwarding**: send audit records off the server to standard output, syslog or an HTTPS webhook.
- **Access review**: one overview of every account with role, sign-in methods, two-step status, password age and last sign-in, with export. See [[Compliance and privacy|Compliance-and-Privacy]].
- **Disable accounts** instead of deleting them: sign-in, sessions and share links stop at once, nothing is removed.
- **Your sessions**: see where you are signed in and sign out a single session or all others; administrators can sign a user out everywhere.
- **Personal data**: "Download my data", self-service account deletion and administrator erasure.
- **Password policy**: screening against common passwords (optional Have I Been Pwned check), maximum password age with banner and email reminders, and password history. See [[Accounts and authentication|Accounts-and-Authentication]].
- **Two-step verification**: new `optional` and `privileged` policies and a "set it up now" reminder for accounts without a second factor.
- **Administrator safeguards**: re-authentication before critical actions, idle sign-out, an optional IP allowlist, and no more silent account takeover (password and two-step resets go through the user by email).
- **Security emails**: users are told about password changes, added or removed second factors and sign-ins from a new browser.
- **Stronger file encryption**: each encrypted file is bound to its database record, and `sendora-db verify-files` checks every stored file. See [[Encryption]].
- **Theme editor and operations**: live theme preview, privacy and terms links, a readiness probe and optional Prometheus metrics.

**Also:** share names stay hidden until a password-protected share is unlocked; administrator statistics show counts only; stricter limits on share-password guessing; sturdier uploads and verified downloads; safer sign-in with external providers; signed release images with provenance and SBOM on Debian 13; a Kubernetes manifest with Pod Security "restricted" and NetworkPolicies. See the [[Hardening guide|Hardening-Guide]].

### Upgrade notes

- **Everyone must sign in again** after the upgrade, because sign-in tokens are now signed with new derived keys.
- **New defaults apply only to new installations** (two-step policy `optional`, password maximum age 365 days); existing installations keep their stored settings and nobody is forced to change a password at the upgrade.
- The account password minimum is raised to 8 and the audit retention to at least 90 days where lower values were stored.
- The old activity log is removed during the upgrade; `logging_enabled`, `log_retention_hours` and their variables are ignored.
- Administrators can no longer set another user's password; use "Send password reset link" (needs a verified email address and working outgoing email).
- Applying a database import requires the administrator's own local password.
- Sendora refuses to start when a secret file (JWT secret, SMTP password, provider client secret) is readable by the group or others, or when `JWT_SECRET` has fewer than 8 distinct characters.
- External sign-in providers are no longer reached through `HTTP_PROXY`/`HTTPS_PROXY`. Kubernetes users of `deploy/kubernetes.yaml` must replace the ingress namespace placeholder in the NetworkPolicies.

## 0.1.4 (2026-11-18)

- **Clearer key error**: a wrong or missing database key is now reported as such, instead of as a missing SQLCipher engine.
- **Windows instructions**: tested Docker and Kubernetes steps for Windows 11 with Docker Desktop and PowerShell.

## 0.1.3 (2026-11-17)

- **Version in the footer**: signed-in users see the running version; public pages still do not show it.

## 0.1.2 (2026-11-17)

- **Encrypted share files**: new uploads are stored encrypted (AES-256-GCM) with a key derived from the database key. See [[Encryption]].
- **Private shares**: administrators can no longer see or open other users' shares.
- **New design**: a floating "glass" interface with a dark mode.
- **Folder tree**: folder uploads and public shares show a collapsible tree with counts, sizes and progress.

**Also:** a clearer hint where to find the first-run setup code; no false startup warnings for Kubernetes service variables.

**Upgrade note:** keep the same database key when restoring or moving an instance, or files uploaded since 0.1.2 cannot be read; there is no rollback after the first encrypted upload without the pre-upgrade backup.
