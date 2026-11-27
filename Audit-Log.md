Since 0.1.5 Sendora keeps an **always-on, tamper-evident audit log**. It replaces the optional, best-effort 24-hour activity log of earlier versions. This page is for administrators, auditors and whoever runs the log collector. The complete list of actions is in the repository: [`docs/compliance/AUDIT-EVENTS.md`](https://github.com/sendora-app/sendora/blob/main/docs/compliance/AUDIT-EVENTS.md).

**Contents**

- [What is recorded](#what-is-recorded)
- [Who can read it](#who-can-read-it)
- [Searching and exporting](#searching-and-exporting)
- [Tamper evidence and verification](#tamper-evidence-and-verification)
- [Retention and IP addresses](#retention-and-ip-addresses)
- [Forwarding off the host](#forwarding-off-the-host)
- [Readiness and metrics](#readiness-and-metrics)
- [Upgrading from the activity log](#upgrading-from-the-activity-log)

## What is recorded

Every record has a sequence number (`seq`), a UTC timestamp, a category (`auth`, `account`, `admin`, `security`, `share`, `system`), the actor (ID, name at the time, role), the action, a target, an outcome (`ok`, `denied`, `failed`, `attempted`), a short detail and, only when switched on, the client address.

- **Sign-in and sessions:** sign-ins, failures, lockouts, second-step events, sign-outs, idle and absolute session ends, refresh-token reuse.
- **Accounts:** created, changed, disabled/enabled, erased, role changes, password changes and resets (`password_changed`, `password_reset`), password expiry, MFA enrolment and reset requests, personal-data exports, terms acceptance.
- **Administration:** settings changes (with old and new value for audit settings; secret values are never written), sign-in providers, backups (including `backup_downloaded`, recorded before the file is served), database import, IP bans.
- **Critical administrator actions** (users and roles, settings, login providers, backups, database import, MFA reset, password reset) first write an **`attempted`** record. If that record cannot be stored, the action is **refused with 503** and not performed.
- **Every other mutating request** is recorded by a middleware as `METHOD /route/pattern` (the `api_mutation` rule), and a signed-in, verified user who is refused gets an `access_denied` record. Requests without a valid token are not recorded, so the log cannot be flooded from the internet.
- **Shares** are named only by number: **`share#N`**, never by name, link ID or file name. Downloads (`download_started`, at most once per share every 5 minutes), share changes and integrity failures (`file_decrypt_failed`) are recorded.
- **System:** start and orderly stop (`system_stop`), automatic backups and pruning, clean-up of expired share files, automatic account removal, purge failures (`audit_purge_failed`).

Never recorded: passwords, tokens, secrets, secret setting values, share names, link IDs, file names, file contents. Read access in general is not recorded (exceptions: reading the audit log, exports, backup downloads, public downloads and previews). The `sendora-db` tool writes no records.

Records are written **synchronously**. A failed write is retried once, reported on standard error and counted (`sendora_audit_write_failures_total`).

## Who can read it

| Who | Where | What |
|---|---|---|
| **Auditor** (read-only role, since 0.1.5) | `/audit` (auditors see only the audit log, the access review and their profile) | All categories, export, chain status |
| **Administrator** | Admin → **Audit log** (same page) | Exactly the same log; administrators cannot switch it off or wipe it |

Auditors are assigned under Admin → Users; the role excludes the administrator role. Nobody can read share content through the log. With `admin_ip_allowlist` set, the audit pages are restricted to the listed addresses as well (see [Accounts and authentication](Accounts-and-Authentication#administrator-safeguards)). API: `GET /api/audit`, `/api/audit/export`, `/api/audit/status` (the older `/api/logs*` routes give administrators the same data).

## Searching and exporting

**Search works on words.** Spaces, underscores, dashes and `*` separate words, and each word may occur anywhere in the action, user, target, detail or category: `create_user`, `user create` and `create` all find `user_created`. Further filters: action, user, category, outcome and a time range (dates follow your time zone). Totals are capped at 10,000 (`total_capped`).

**Export** as **CSV** or **JSON Lines**, with the current filters. Both formats contain every field including `seq`, `ip`, `prev_hash` and `hash` (the first CSV column is `seq`), so an export can be checked against the chain.

**Every download of the audit log is recorded** as `audit_exported` (person, role, format, number of records and the filters). The record is written **before** the export is served; if it cannot be written, the export is refused. Very large exports are refused with 413; narrow the filters.

## Tamper evidence and verification

Every record is chained to the previous one: `hash = HMAC-SHA256(audit key, record including seq and prev_hash)`, with the audit key derived (HKDF) from the database key. Editing, deleting, inserting or reordering a record is detected **at a definite sequence number**.

- **Chain status** in the interface and at `GET /api/audit/status`. It is verified incrementally; a full check runs in the background at every start.
- **Offline check** with the `sendora-db` tool (in the image at `/usr/local/bin/sendora-db`), against a stopped instance's database or a copy of it:

  ```sh
  sendora-db audit-verify \
    -source /srv/sendora/data/sendora.db \
    -key-file /run/secrets/sendora/database.key \
    [-json]
  ```

  It exits non-zero on a break.
- Importing a database keeps this instance's audit log instead of replacing it with the one in the backup.

What it does **not** do: someone who holds the database key and can write the file can rebuild a consistent chain. Against that, forward the log off the host (below) and compare the receiver's copy and the chain-head heartbeat with the local log.

## Retention and IP addresses

| Setting | Default | Range | Meaning |
|---|---|---|---|
| `audit_retention_days` | 90 | 90–365 | Older records are purged. A stored value below 90 is raised to 90 at upgrade, so evidence cannot be wiped by lowering the retention. Changes are audited with old and new value. |
| `audit_log_ip` | off | Bool | Store the client address in records. Also decides whether a download record keeps the recipient's address; with it off, stored addresses are cleared. |

Both are under **Admin → Security → Logging** or in the environment (`SENDORA_AUDIT_RETENTION_DAYS`, `SENDORA_AUDIT_LOG_IP`). Records of an erased account keep the former username until retention removes them (see [Compliance and privacy](Compliance-and-Privacy#personal-data-gdpr)).

## Forwarding off the host

A copy outside the host survives an attacker who controls the server. Up to three destinations can run at the same time (Admin → Security → Logging, or variables):

| Destination | Setting | Format |
|---|---|---|
| **Standard output** | `audit_forward_stdout=true` | One JSON line per record, `{"sendora_audit":{...}}`, for the container log collector |
| **Syslog** | `audit_forward_syslog=host:port`, `audit_forward_syslog_tls` (default `true`) | RFC 5424 over TCP with octet counting (RFC 6587; RFC 5425 with TLS, certificate verified). Facility 13 (log audit), severity warning for denied/failed, informational otherwise; APP-NAME `sendora`, MSGID `audit` or `chain_head` |
| **Webhook** | `audit_forward_webhook_url=https://...` | HTTPS `POST` of a JSON array (up to 100 records), TLS verified, no redirects; any 2xx counts as delivered. Bearer token from the file in `SENDORA_AUDIT_FORWARD_WEBHOOK_TOKEN_FILE`. Never put credentials in the URL. `http://` only for `localhost` |

**Heartbeat.** At start, every five minutes and at an orderly stop, each destination gets `{"sendora_audit_chain_head":{"last_seq":…,"hash":"…","ts":"…","reason":"start|periodic|stop"}}`. It is not part of the chain. A head that moves backwards, or records missing below it, means the local log was changed or truncated.

**Delivery never blocks Sendora.** Each destination has an in-memory queue of 10,000 records with retries (1 second up to 5 minutes); a full queue drops and counts records. Delivery is at least once: deduplicate on `seq`. The status endpoint reports per destination `last_success`, `last_error` (an error class, never an address or secret), `queued`, `dropped`, `failed` and `delivered`. Link-local destinations (including cloud metadata services) are refused.

Example (Compose environment):

```sh
SENDORA_AUDIT_FORWARD_SYSLOG=siem.example.com:6514
SENDORA_AUDIT_FORWARD_SYSLOG_TLS=true
SENDORA_AUDIT_RETENTION_DAYS=365
```

## Readiness and metrics

- `GET /api/health/ready` (no authentication) answers 200 or 503 with checks for `database`, `audit_log` (the last audit write succeeded), `disk`, `backup` (age of the newest backup, while backups are on) and `audit_chain`. Use it as the readiness probe.
- `GET /api/metrics` (Prometheus) is off unless `SENDORA_METRICS_TOKEN_FILE` is set. It includes `sendora_audit_write_failures_total`, `sendora_audit_forward_dropped_total{sink}`, `sendora_audit_forward_failed_total{sink}` and `sendora_audit_forward_queue_length{sink}`.

Details: [Configuration](Configuration#audit-log) and the repository's [`docs/configuration.md`](https://github.com/sendora-app/sendora/blob/main/docs/configuration.md#forwarding-the-audit-log).

## Upgrading from the activity log

- The migration to 0.1.5 **drops the old event log** (it held 24 hours at most). Export it first if you need it.
- `logging_enabled`, `log_retention_hours` and their `SENDORA_*` variables are ignored; remove them from your configuration.
- The old `logs_exported` action is now `audit_exported`; `mfa_reset` is now `mfa_reset_requested` / `mfa_reset_confirmed`.
- The admin **Logs** tab is now called **Audit log**.
