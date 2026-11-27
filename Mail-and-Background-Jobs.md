How Sendora sends email (SMTP, templates, languages, limits, the download-notification outbox) and what the periodic maintenance job does.

See also: [Architecture](Architecture#background-work) · [How to extend](How-To-Extend#add-a-mail-event) · user docs [Email and notifications](Email-and-Notifications)

All code is in `internal/app/` unless stated otherwise.

## SMTP sending

`mail.go` → `sendMail(to, subject, body)`:

| Aspect | Behaviour |
|---|---|
| Settings | Read through `smtpSetting` (`mt_tenant.go`): a tenant without an SMTP server of its own uses the platform's default mail server as a whole (multi-tenant and Cluster). |
| Precondition | `smtpConfigured()`: `smtp_host` set, `smtp_port` 1–65535, sender (`smtp_from`, else `smtp_user`) parses as an address, `smtp_tls` ∈ `none`/`tls`/`starttls`. |
| Connection | 15 s dial timeout, 30 s deadline for the whole conversation. `tls` = implicit TLS; `starttls` = plain then `STARTTLS`; TLS ≥ 1.2 with `ServerName = smtp_host`. A tenant's own SMTP server is dialled through `netguard.Control` (no platform-internal addresses). |
| Auth | `smtp.PlainAuth` when `smtp_user` is set (Go's `net/smtp` only sends PLAIN over TLS or to localhost). |
| Message | `mailMessageReplyTo`: `From`, optional `Reply-To` (`smtp_reply_to`), `To`, Q-encoded `Subject` (CR/LF removed), `Date`, `Message-ID` on the sender's domain, `Auto-Submitted: auto-generated`, `text/plain; charset=UTF-8`, quoted-printable body. |
| Errors to the browser | Only the test button shows them, mapped to fixed categories by `smtpErrorCategory`; details go to the server log. |

Concurrency: every send path takes one of 8 `mailSlots` (`deliverTemplate`, `processDownloadMail`).

## Delivery paths

| Path | Used for | Behaviour on overload/failure |
|---|---|---|
| `queueMail(to, subject, key, data)` (`mailguard.go`) | verification code, share created, share expiring, upload invitation, security notifications (`notify_security.go`), email-changed notice to the old address, MFA reset done, password expiry reminder | 4 workers, 256-slot channel; full → message **dropped** with a log line. |
| `go s.deliverTemplate(...)` | password reset (`forgotPassword`) | failure deletes the reset token. |
| `go s.notifyInviteCompleted(...)` → `sendTemplate` | guest upload finished | logged. |
| `deliverTemplate` synchronously | welcome mail (`welcome.go` → `sendWelcome`), administrator reset link (`admin_password_reset`), MFA reset confirmation link (`mfa_reset_requested`) (`account_security.go`) | failure deletes the token; admin sees the outcome (never the link). |
| `download_mail_outbox` + `RunDownloadMail` | share downloaded | persistent, retried. |
| `sendMail` directly | admin test mail (`testEmail`), template preview with `send:true` (`previewTemplate`) | error returned to the admin. |

The `subject` argument of `queueMail`/`sendTemplate` is not used for the message: the subject always comes from the `subj_<event>_<lang>` template (`deliverTemplate` → `renderMail`).

## Templates

Events: `store.MailEvents` in [`internal/store/mail_defaults.go`](https://github.com/sendora-app/sendora/blob/main/internal/store/mail_defaults.go): `share_created`, `share_downloaded`, `share_expiring`, `password_reset`, `verify_email`, `reverse_invite`, `reverse_completed`, `welcome`, and since 0.1.5 `admin_password_reset`, `account_email_changed_notice`, `mfa_reset_requested`, `mfa_reset_done` (`mail_security_defaults.go`), `password_changed`, `mfa_factor_changed`, `recovery_codes_regenerated`, `new_signin` (`mail_account_defaults.go`) and `password_expiry_warning` (`mail_password_defaults.go`). Events after `welcome` are in `OptionalMailEvents`: a translation file without them still imports.

Storage (settings group `email_templates`, seeded by `migrateMailLocalization`):

| Key | Meaning |
|---|---|
| `tpl_<event>_<lang>` | Body for a language |
| `subj_<event>_<lang>` | Subject for a language |
| `tpl_<event>` | Legacy English body; kept in sync when `tpl_<event>_en` is saved (`putTemplates`) and mapped to `_en` by `templateKey` |

### Validation (`validateMailTemplate`)

Applied on save (`putTemplates`, bundle import) **and** before every render:

* Body ≤ 64 KiB, subject ≤ 500 bytes and one line; valid UTF-8, no NUL.
* Parsed with `text/template`; the top-level nodes may only be text or an action that is exactly one field of depth one: `{{.Var}}`. No `if`, `range`, `with`, pipes, functions, variables or `define`.
* `Var` must be in `mailVars`: `ApplicationName, RecipientName, SenderName, URL, Message, Expires, ShareName, Code, DownloadCount, FileName, FileNames, StartedAt, Username, LoginURL, SetPasswordURL, ExpiresDays, Time, Browser`.
* A trial render with all variables set to `"example"` must succeed.

Rendering (`executeMailTemplate`): `missingkey=error`, output capped at 128 KiB (`limitedMailWriter`). `text/template` does no HTML escaping — mails are plain text.

### Language selection (`renderMail`, `recipientLanguage`)

1. If the recipient address belongs to exactly one non-guest user → that user's `language`.
2. Else the language chosen by the sender (`EmailLanguage` in the data, e.g. on share creation or invitation).
3. Else `en`.

For subject and body separately: try the stored template of that language, then English; a missing or invalid template is skipped. If both fail, the built-in English default (`store.MailDefaults(event, "en")`) is used. `ApplicationName` is always filled from the setting; variables not supplied render as empty strings.

### Languages

* Built-in: `en`, `nl`, `de`, `fr`, `es` (`store.MailLanguages`) with default texts in `mail_defaults.go`.
* Custom: `POST /api/email-languages` (`mail_languages.go` → `createMailLanguage`) adds a row to `mail_languages` (max 32, code syntax `ValidMailCode`, e.g. `pt-br`) and empty `tpl_`/`subj_` keys for every event. Empty templates fall back to English.
* Export/import of one language as JSON: `mail_bundle.go` (`format: "sendora-email-templates"`, `version: 1`; bundles without `welcome` are still accepted).

Admin API (all admin-only, in `server.go` → `Router`): `GET/PUT /api/email-templates`, `POST /api/email-templates/preview`, `POST /api/email-templates/test`, `GET /api/email-templates/export`, `POST /api/email-templates/import`, `POST /api/email-languages`. Public: `GET /api/auth/email-languages`.

## Limits

| Limit | Value | Code |
|---|---|---|
| Recipients per user per hour (share recipients, invitation, welcome) | 100 | `mailguard.go` → `takeMail`, `mailRecipientsPerHour` |
| All user-triggered recipients of the instance per hour | 500 | `mailRecipientsPerHourTotal` |
| Recipients per share | 20 | `completeUpload` |
| Verification mail | 1 per minute per user + address | `auth.go` → `sendVerification` |
| Password reset mail | 1 per minute per user | `forgotPassword` |
| Download notification | 1 per share per minute (in memory) | `downloadMailAllowed` |
| Pending download notifications | 1000 (`downloadMailCapacity`) | `reserveDownload` |

`takeMail` uses the same in-memory fixed-window buckets as the rate limiter (`allowN` in `security.go`), so limits reset on restart.

## Download notification outbox

Why: a download should notify the share owner exactly when the transfer really started, survive restarts and never block on SMTP.

```
reserveDownload (tx)      INSERT download_mail_outbox status='reserved'
        │                 (refused with 503 + Retry-After 30 when ≥1000 reserved/pending)
first 200/206 header      UPDATE status='pending', data.StartedAt=..., wake worker      shares.go → downloadResponse
response never starts     DELETE reserved row                                          releaseDownloadMail
server start              DELETE all 'reserved' rows (ReleaseAllReserved)              server.go → newServer
worker                    oldest pending with next_attempt<=now (NextDue)
  claim (own tx)          next_attempt = now + 2 min lease; mail only after a clean commit   barrier.Claim
                          → render share_downloaded → sendMail
  success                 DELETE row
  failure                 attempts++, next_attempt = now + attempts×30s; after 3 → status='failed'
                          (only the newest 1000 failed rows are kept)
```

Worker: `mail.go` → `RunDownloadMail` / `processDownloadMail`, one goroutine, polls every second or when `downloadMailWake` is signalled. The claim runs in a transaction of its own through `internal/barrier`: only a claim whose commit outcome is clean sends the mail; an unknown outcome is logged, counted in `sendora_commit_outcome_unknown_total`, and the job is retried later. In the Cluster flavour the claim also checks the tenant's job fence (`jobFence`), so a former controller leader sends nothing, and web replicas wake the leader's worker with a `download_mail` work signal. Delivery is at-least-once: a crash after SMTP acceptance may send a duplicate. Data stored per row: `ShareName`, `DownloadCount`, `FileName`/`FileNames` (full paths joined by ", "), `StartedAt`.

Note: when the outbox is full, downloads of shares whose owner has an email address are refused (503) until it drains.

## The maintenance job

`jobs.go` → `RunJobs` starts the outbox worker (`RunDownloadMail`) and the key-job worker (`RunKeyJobs`), writes `system_start` (`auditStartup`; skipped for Cluster tenants), starts the audit forwarding heartbeat and one full audit chain verification in the background, runs `maintain()` once, then every 10 minutes. After each tick, if `backups_enabled` and more than 24 h since the last successful backup: `autoBackup` → `makeBackup()` then `pruneBackups()` (keep `backup_keep` newest `sendora-encrypted-*`) and the remote copy (`copyBackupRemote`), audited as `backup_created_auto` / `backup_failed_auto` and `backup_pruned`. In single-tenant mode "last backup" starts at the process start, so the first automatic backup runs about 10 minutes after start; a tenant's server takes the age of its newest backup (`initialLastBackup`), because tenants are opened and closed many times a day. `GracefulStop` cancels the loop, waits for it (bounded) and writes `system_stop`.

In the multi-tenant flavour every open tenant server runs `RunJobs`, and `TenantHost` opens idle tenants every `tenant_maintenance_hours` for `RunTenantMaintenance`. In the Cluster flavour only the controller leader runs them; web replicas only serve.

`maintain()` in order:

| # | Task | Rule |
|---|---|---|
| 1 | Import leftovers | `cleanImportFiles`: discard an expired prepared import, remove stray `backups/.import-*`. |
| 2 | Expire shares | `status='expired'` for active shares past `expires_at` or at their download limit (`shares_expired`). |
| 3 | Expiry warnings | If `expiry_warning_days > 0` and a trusted base URL exists: one `share_expiring` mail per active share expiring within that many days (`expiry_warned=1`). |
| 3a | Password expiry reminders | `warnExpiringPasswords` (`password_rotation.go`): when `account_password_max_age_days > 0`, SMTP and a trusted base URL exist, one `password_expiry_warning` mail per local, non-exempt, enabled account with a verified address whose password expires within 7 days (`password_expiry_warned_at`, cleared at every password change); audited as `password_expiry_warning_sent`. |
| 4 | Delete old share files | If `auto_clean_files`: non-active shares whose `COALESCE(expires_at, created_at)` is older than `clean_files_days` → `removeShareIf` (re-checked under the write lock); one `share_files_purged` record per run. |
| 5 | Stale uploads | Sessions older than 24 h → `removeUploadSession` under the upload stripe, after re-checking the session still exists. |
| 6 | Expired rows | `PruneExpiredCredentials`: `revoked_access_tokens`, `verification_attempts`, `refresh_tokens`, `refresh_spent`, `password_resets`, `email_verifications`; `mfa_reset_requests` that expired or were used. |
| 6a | Idempotency keys | Keys older than 24 hours (`idempotencyTTL`). |
| 7 | Download history | `downloads` older than 90 days; `BlankDownloadIPs` empties stored recipient addresses while `audit_log_ip` is off. |
| 8 | Unverified registrations | Delete users with `pending_registration=1`, unverified, older than 48 h, with a password, no provider link, no shares, no upload sessions (`account_removed_auto`). |
| 9 | Open-link guests | Guests of expired, unused child invites (no upload session), then those child invites (`account_removed_auto`). |
| 10 | IP bans | `pruneIPBans`: bans that ended and had no strike for 24 h. |
| 11 | Audit retention | `purgeAudit` → `Store.AuditPurge`: records older than `audit_retention_days` (90–365) are removed and the last removed seq/hash stored in `audit_checkpoint` in the same transaction (`audit_purged`). A purge is refused when the records to be removed do not verify; `audit_purge_failed` is recorded once when purging starts to fail. |
| 12 | Remote deletions | `kickDeletes`: queued deletions of remote objects and their retries. |

The statements are methods of the maintenance repository (`s.St.Repos().Maintenance()`); each returns its candidates as a complete slice, so the single connection is free again before the step acts. Errors are logged or ignored; the job never stops the server.

Time comparison: the stale-upload, download-history and pending-registration cut-offs are passed to the repository as UTC text (`staleBefore` in `jobs.go`); the adapter compares them in UTC (SQLite `datetime(col)`, PostgreSQL `AT TIME ZONE 'UTC'`). `expires_at` values are written by Go and compared with a Go `time.Time`.

## Other background goroutines

* Audit forwarding sinks (`audit_forward.go`): one goroutine per configured destination with a 10,000-record queue, exponential backoff (1 s to 5 min), chain-head heartbeat every 5 minutes. The audit log itself is written synchronously by the request ([Audit log](Audit-Log)).
* Background full verification of the audit chain at start (`RunJobs`).
* Key-job worker (`keys_admin.go` → `RunKeyJobs`): runs the rotations, retirements and file re-encryptions of Admin → Keys and the operator's forced rotations one at a time, in small compare-and-swap batches (`internal/keyops`); it wakes on a request (`WakeKeyJobs`) or every minute and continues a job a restart interrupted. It runs only where the control log may be written: the process itself in the Community flavours, the controller leader in the Cluster flavour.
* No other timers: rate-limit buckets, MFA token IDs and spent WebAuthn ceremony IDs are cleaned lazily when touched.
