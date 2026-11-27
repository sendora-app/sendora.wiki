Features and documents for audits, access reviews and data-protection requests, and where to find the compliance documentation. In the multi-tenant and Cluster flavours everything on this page applies per tenant.

> Sendora has **not** been independently audited or penetration tested. Nothing here is a certification. The operator of a deployment is responsible for its own controls (see the shared-responsibility matrix below).

**Contents**

- [Compliance documents](#compliance-documents)
- [Access review](#access-review)
- [Sessions](#sessions)
- [Disabling accounts](#disabling-accounts)
- [Personal data (GDPR)](#personal-data-gdpr)
- [Privacy and terms](#privacy-and-terms)
- [Evidence for an audit](#evidence-for-an-audit)

## Compliance documents

The repository keeps the documents an auditor, security officer or data-protection officer needs. They are written from the source code and state plainly what is not provided.

| Document | Use it for |
|---|---|
| [Compliance index](https://github.com/sendora-app/sendora/blob/main/docs/compliance/README.md) | Overview, reading order, `security.txt` example |
| [Security whitepaper](https://github.com/sendora-app/sendora/blob/main/docs/compliance/SECURITY-WHITEPAPER.md) | Architecture, trust boundaries, authentication, authorisation, cryptography, logging, known limitations |
| [Shared responsibility](https://github.com/sendora-app/sendora/blob/main/docs/compliance/SHARED-RESPONSIBILITY.md) | ISO/IEC 27001:2022 Annex A and SOC 2 matrix: application vs. operator, evidence, gaps |
| [Data flow](https://github.com/sendora-app/sendora/blob/main/docs/compliance/DATA-FLOW.md) | Every data flow with protocol, encryption and authentication |
| [Personal data](https://github.com/sendora-app/sendora/blob/main/docs/compliance/PERSONAL-DATA.md) | Personal-data inventory: purpose, retention, deletion, data-subject rights |
| [Audit events](https://github.com/sendora-app/sendora/blob/main/docs/compliance/AUDIT-EVENTS.md) | Complete catalogue of audit actions and the `chain_head` heartbeat |
| [Vulnerability and dependency management](https://github.com/sendora-app/sendora/blob/main/docs/compliance/VULNERABILITY-AND-DEPENDENCY-MANAGEMENT.md) | Scanning, Dependabot, supported versions, response goals, release signing |
| [Encryption](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md) | What is encrypted per column, key hierarchy, key rotation, what each compromise exposes |
| [Choosing a flavour](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md) | Single-tenant, multi-tenant and Cluster compared, including which encryption layers each has |
| [Threat model](https://github.com/sendora-app/sendora/blob/main/docs/THREAT-MODEL.md) | Assets, actors, security properties with code and test references, residual risks |
| [File format](https://github.com/sendora-app/sendora/blob/main/docs/FILE-FORMAT.md) | Specification of the encrypted file format, with test vectors |
| [SECURITY.md](https://github.com/sendora-app/sendora/blob/main/SECURITY.md) | Reporting vulnerabilities, response goals, verifying release images |

## Access review

**Admin → Access review** (also available to auditors, at `/access-review`) lists every account except guests, for periodic access reviews (ISO 27001 A.5.18, SOC 2 CC6.2–6.3):

- role, sign-in sources, two-step status and policy, email verification;
- created at and by, last role change and last email change (when and by whom), last sign-in;
- lock and disabled state;
- password age, rotation exemption and expiry (`password_age_days`, `password_rotation_exempt`, `password_expires_at`);
- share count and storage (counts only, never share names).

Export as CSV or JSON Lines. The export is recorded **before** it is served (`access_review_exported`); if the record cannot be written, the export is refused. API: `GET /api/access-review`, `GET /api/access-review/export?format=csv|jsonl`.

## Sessions

- **Profile → Your sessions** lists your signed-in browsers (start time, last use, browser, sign-in method; the address only while `audit_log_ip` is on) with **Sign out** per session and **Sign out all other sessions**.
- Administrators can **Sign out everywhere** a user under Admin → Users (`user_signed_out`).
- A signed-out session's access tokens stop working immediately.
- Sessions started through a sign-in provider must sign in at the provider again after `provider_session_max_hours` (default 24), so deprovisioning at the identity provider takes effect here too.

More in [Accounts and authentication](Accounts-and-Authentication#sessions).

## Disabling accounts

Instead of deleting an account, an administrator can **Disable** it under Admin → Users: it cannot sign in, its sessions end and its tokens are refused at once, its share links answer like expired shares and pending uploads and invitations are cancelled. Nothing is deleted; **Enable** restores it (`user_disabled` / `user_enabled`).

## Personal data (GDPR)

| Right | How |
|---|---|
| Access and portability (art. 15, 20) | **Profile → Your data → Download my data**: a JSON file with profile, settings, two-step overview (no secrets), linked logins, shares and file list (no contents), download history (no addresses), invitations, sessions (times only) and the user's own audit records. Recorded as `personal_data_exported` before it is served. Guests cannot export. |
| Erasure by the user (art. 17) | **Profile → Your data → Delete my account** (password or recent sign-in). |
| Erasure by an administrator | Admin → Users → **Erase personal data** (step-up confirmation; `user_erased`). The last administrator cannot be erased. |

Erasure deletes shares and files, upload sessions, invitations and their guest accounts, sessions, reset and verification codes, second factors, linked sign-ins, sign-in fingerprints and the password history, and pseudonymises the account (`erased-<id>`, no name, email or password).

**Documented exceptions:**

- **Audit records** written while the account existed keep the former username until the audit retention (90–365 days) removes them. The audit log is a tamper-evident chain kept for the security of the service and the accountability of administrators (GDPR art. 6(1)(f); art. 17(3)(e)), so it is not rewritten.
- **Backups** made before the erasure contain the account until they are rotated out (`backup_keep`) or deleted.
- Copies already **forwarded** to syslog or a webhook are outside Sendora.
- In the Cluster flavour a tenant that uses its own key (tenant-managed KEK) can make all its data, backups included, unreadable by destroying that key (crypto-shredding).

**Data minimisation:** client addresses are stored in audit records, sessions and download records only while `audit_log_ip` is on (default off); stored download addresses are cleared otherwise.

**Encryption of personal data:** besides the encrypted database file (Community flavours) and the encrypted share files, personal data is encrypted per row with the tenant's own keys: user names, e-mail addresses, password hashes and history, share names and descriptions, file names, invitation recipients and messages, session user agents and addresses, and the audit log's actor, target and detail. Lookups use keyed blind indexes. IDs, timestamps, statuses, counters, exact file sizes and users' TOTP secrets are not encrypted per column (the database encryption protects them in the Community flavours). Tenant administrators can rotate the keys under **Admin → Keys**. Details: [Encryption](Encryption) and [`docs/ENCRYPTION.md`](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md#2-what-is-encrypted).

Full inventory: [PERSONAL-DATA.md](https://github.com/sendora-app/sendora/blob/main/docs/compliance/PERSONAL-DATA.md).

## Privacy and terms

| Setting | Meaning |
|---|---|
| `privacy_url` | `https://` link to your privacy statement, shown in the footer, on the sign-in page and on public share pages |
| `terms_url` | `https://` link to your terms of use, shown in the same places |
| `terms_version` | Version label (max. 40 characters); changing it asks everyone to accept again |
| `terms_acceptance_required` | Every signed-in account accepts the current version once (needs `terms_url` and `terms_version`). Until then only its profile, the acceptance, the personal-data export and deleting the account work. Recorded as `terms_accepted` |

All four are under Admin → Settings or `SENDORA_*` variables ([Configuration](Configuration#privacy-and-terms)).

## Evidence for an audit

| Evidence | How to get it |
|---|---|
| Audit log and export | Admin → Audit log (or `/audit` as auditor); CSV/JSON Lines with chain hashes. See [Audit log](Audit-Log) |
| Chain verification | Chain status in the interface, readiness check `audit_chain`, offline `sendora-db audit-verify` (a chain written by 0.2 does not verify after the upgrade, see [Audit log](Audit-Log#upgrading-from-02)) |
| Off-host audit copy | Forwarding to standard output, syslog or webhook with a chain-head heartbeat |
| Access review | Admin → Access review export |
| Key status | Admin → Keys or `GET /api/admin/keys`: per purpose the active version, state, fingerprint and values still on older versions (never key material); key events in the audit log |
| File integrity | `sendora-db verify-files -source <db> -key-file <key> -data-dir <dir> [-json] [-all]` (see [Encryption](Encryption)) |
| Image provenance | cosign signature and GitHub attestations of the release image (see [Security notes](Security-Notes#verifying-release-images)) |
