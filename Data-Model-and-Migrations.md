The database tables, how the schema evolves (additive migrations only), settings, database import sanitising, encrypted backups and the offline tool.

See also: [Architecture](Architecture#database-sqlcipher-with-one-pooled-connection) · [How to extend](How-To-Extend#add-a-database-column) · [Configuration loader](Configuration-Loader)

## Opening the database

`internal/store/cipher.go` → `OpenEncrypted` (the only production opener, called through `OpenEncryptedRecovering`):

1. Key must be 32 bytes. A missing `sendora.db` is only created when `SENDORA_DB_INITIALIZE=true`. Every opener resolves the path through `store.DBPath` (`internal/store/dbfile.go`), which first renames an old `fileshare.db` and its sidecars once (sidecars before the main file, so an interrupted rename resumes; both names present is an error).
2. An existing file whose header is `SQLite format 3\0` is **plaintext** → refused ("requires offline SQLCipher migration").
3. The file is first opened read-only to prove the key works, before any chmod, WAL PRAGMA or migration write.
4. A wrong or missing key makes SQLite report "file is not a database" (`sqlite3.ErrNotADB`) while `openCipherDB` reads `PRAGMA cipher_version`; that error is mapped to `database cannot be read with supplied key`. Any other failure there, or a version that does not start with `4.20.0 `, gives `required SQLCipher 4.20.0 engine unavailable` (before 0.1.4 a wrong key gave this message too).
5. `openStore` (`store.go`): create data directories (0700), chmod DB/WAL/SHM to 0600, `openCipherDB`, `initSchema` (PRAGMAs + base `schema`), `runMigrations`.

`store.Open` (plaintext) exists only for tests and legacy fixtures.

## Tables

Base tables are in the `schema` constant of [`internal/store/store.go`](https://github.com/sendora-app/sendora/blob/main/internal/store/store.go); later columns and tables come from the `migrate*` functions.

| Table | Holds | Added columns / notes (migration) |
|---|---|---|
| `users` | Accounts incl. guests (`is_guest`). `password_hash=''` = provider-only or guest. Triggers `users_email_insert`/`users_email_update` refuse a duplicate email (case-insensitive) for new/changed rows. | `quota_bytes`, `quota_inherits_default`, `login_failures`, `login_locked_until` (`MigratePolicy`); `mfa_policy`, `mfa_epoch` (`migrateMFA`); `pending_registration` (`migratePendingRegistration`); `language`, `ui_language` (`migrateMailLocalization`); unique `username COLLATE NOCASE` index (`migrateUsernameCase`); `is_auditor` (`migrateAudit`); `disabled_at`, `disabled_by`, `disabled_reason`, `created_by`, `last_login_at`, `role_changed_at`/`_by`, `email_changed_at`/`_by` (`migrateAccounts`); `terms_accepted_version`, `terms_accepted_at`, `erased_at` (`migrateAccountSecurity`); `password_changed_at`, `password_rotation_exempt`, `password_expiry_warned_at` (`migratePasswordPolicy`). |
| `settings` | `key`, `value`, `grp` — all configuration and email templates. | See [Settings and groups](#settings-and-groups). |
| `refresh_tokens` | SHA-256 of refresh tokens, `user_id`, `expires_at`. One session = one refresh-token family. | `issued_at` (`migrateIdle`), `session_started` (`migrateSessions`); `session_id` (indexed; carried in the access token as `sid`), `user_agent`, `ip`, `auth_method` (`migrateAccounts`). |
| `refresh_spent` | Rotated refresh-token hashes for reuse detection. | `migrateSessions`. |
| `revoked_access_tokens` | Hashes of logged-out access tokens until expiry. | |
| `password_resets` | Reset/welcome token hashes. | `kind` = `reset` or `welcome` (`MigratePolicy`). |
| `email_verifications` | One 8-digit code per user (6 digits before 0.1.5). | |
| `verification_attempts` | Attempt counter per user for verification codes. | **Created in `internal/app/server.go` → `New`**, not in the store; listed in `externalTables` in `import.go`. |
| `shares` | Share metadata: `long_id` (public ID and folder name), password hash, status (`active`/`expired`), limits, expiry, `user_id` (owner), `invite_id`. | |
| `files` | Files of a share: `name`, `full_path` (path inside the share/ZIP), `size`, `type`, `disk_path`. | `storage_id` (0 = local data directory, otherwise a `storage_locations` row) and `object_key` (`files/<32 hex>` in that location) (`migrateStorage`, 0.2.0; trigger `files_remote_deleted` queues the object in `storage_pending_deletes` when the row is deleted); `sha256`, `integrity`, `enc`, `enc_id` (`migrateIntegrity`; `enc=1` means the stored file is encrypted; `enc_id` is the hex of the 16-byte file ID of format v2, empty for v1 and plain files; see [Encryption](Encryption) and [`docs/FILE-FORMAT.md`](https://github.com/sendora-app/sendora/blob/main/docs/FILE-FORMAT.md)). |
| `downloads` | Download start records (`ip`, `file_id`, `created_at`); kept 90 days. `ip` stays empty unless `audit_log_ip` is on (`BlankDownloadIPs`, `migrateDownloadIP`). | index `downloads_share_history` (`migrateMailLocalization`). |
| `upload_sessions` | Resumable uploads in progress; quota reservation. | `quota_owner_id` + triggers "required" and "immutable" (`MigratePolicy`); `share_id` for append uploads (`migrateShareAppend`). |
| `upload_files` | Declared files of a session: `idx`, `size`, `received`. | `sha256` (`migrateIntegrity`). |
| `themes` | Colour themes, bundled and custom; one `active`. | Seeded by `seed`. |
| `auth_providers` | Sign-in providers (type, client ID/secret, issuer, flags). | `managed` (`migrateManagedProviders`). |
| `user_auth_providers` | Links `(provider_id, provider_user_id)` → `user_id`. | |
| `reverse_invites` | Upload invitations; guest user per accepted invite. | `reusable`, `max_uploads`, `parent_id` (`migrateReverseOpen`). |
| `audit_log` | Tamper-evident audit log: `seq`, `ts`, `category`, actor (`actor_id`, `actor_name`, `actor_role`), `action`, `target`, `outcome`, `detail`, `ip`, `prev_hash`, `hash` (HMAC-SHA256 chain keyed from the database key). Append-only apart from the retention purge. | `migrateAudit` (also drops the old `event_log` table and the `logging_enabled`/`log_retention_hours` settings). See [Audit log](Audit-Log). |
| `audit_checkpoint` | One row: seq, hash and MAC of the last record removed by retention, so the remaining chain still verifies. | `migrateAudit`. |
| `audit_guard` | One counter `gen`, raised by triggers on every UPDATE/DELETE of `audit_log` and every out-of-order INSERT; a change restarts the incremental verification. | `migrateAudit`. |
| `password_history` | Bcrypt hashes of earlier passwords (newest `account_password_history` per account; cascade on delete). | `migratePasswordPolicy`. |
| `user_signin_seen` | Keyed hashes of (browser family, address class) per account for the new-sign-in notification; no addresses. | `migrateAccountSecurity`. |
| `mfa_reset_requests` | Hash of the emailed MFA-reset confirmation link, user, requester, expiry (24 h), `used`. Purged when expired or used. | `migrateMFA`. |
| `user_totp`, `user_recovery_codes`, `user_webauthn` | MFA factors. | `migrateMFA`. |
| `ip_bans` | Persistent address bans. | `migrateIPBans`. |
| `ui_translations` | Imported UI dictionaries. | `migrateUITranslations`. |
| `mail_languages` | Email languages (5 built-in + custom, max 32). | `migrateMailLanguages`. |
| `download_mail_outbox` | Persistent download-notification queue. | `migrateMailLocalization`. |
| `storage_locations` | One row per distinct storage place (backend, endpoint, region, bucket or container, prefix; `identity` is unique) with the configuration and credentials it was last used with (JSON, in the encrypted database), so earlier files stay readable after a switch. | `migrateStorage` (0.2.0), [`internal/store/storage.go`](https://github.com/sendora-app/sendora/blob/main/internal/store/storage.go). See [Storage backends](Storage-Backends). |
| `storage_pending_deletes` | Remote objects to delete (`location_id`, `object_key`, `not_before`, `attempts`), filled by the trigger `files_remote_deleted` in the same transaction; retried with backoff. | `migrateStorage` (0.2.0). |
| `storage_migrations` | History of file migrations: status, target location, total, done, failed, bytes, started by, times, error. | `migrateStorage` (0.2.0). |

### Multi-tenant mode (0.2.0)

Each tenant's `tenants/<id>/sendora.db` has exactly the tables above (plus the trigger `tenant_user_limit` on `users`, created by `internal/app/mt_tenant.go`, which enforces the tenant's maximum number of users). The platform has its own SQLCipher database `DATA_DIR/platform.db` (schema in [`internal/platform/platform.go`](https://github.com/sendora-app/sendora/blob/main/internal/platform/platform.go)), opened with `HKDF-SHA256(master, "sendora/v1/platform-db")` (`internal/store/tenant.go`):

| Table | Holds |
|---|---|
| `tenants` | Random ID (26 base32 characters), `slug`, `name`, `status` (`active`, `suspended`, `importing`), quotas `max_users` and `max_storage_bytes`, `key_mode` (`derived` or `legacy`) and `legacy_root` (an imported tenant's old key when it differs from the master key), `primary_domain`, cached counts (`stat_users`, `stat_storage_bytes`, `stat_updated_at`), `allow_private_targets` (SSRF guard exception). |
| `tenant_domains` | Custom domains: `domain`, `tenant_id`, `verified`, `verify_token` (DNS TXT challenge). |
| `tenant_storage` | The platform's storage decision per tenant: `offer` (`none`, `platform`, `local`), `tenant_managed` (own storage allowed), `mode`, `prefix`, `config`. |
| `platform_admins` | Platform administrators: username, email, bcrypt hash, TOTP secret and last counter (replay protection), failures and lock, `must_change_password` (after `platform-admin-reset -password`). |
| `platform_sessions` | Console sessions (hash, stage `mfa`/`enroll`/`full`, times). |
| `settings`, `audit_log`, `audit_checkpoint`, `audit_guard` | Platform settings (`platform_schema_version`, base domain, MFA requirement, storage offer, platform storage and SMTP) and the platform audit log, with the same chain as a tenant's. |

Time columns: values written by Go are bound by the driver as text in `SQLiteTimestampFormats[0]` (local time with offset); `DEFAULT CURRENT_TIMESTAMP` columns hold UTC without offset. Some cleanup queries compare the two kinds (see [Mail and background jobs](Mail-and-Background-Jobs#the-maintenance-job)).

## Migration pattern: additive only

`store.go` → `runMigrations` is the **single** ordered list, used both at startup and for imported databases (`PrepareImported`):

```go
for _, step := range []func() error{s.MigratePolicy, s.migrateIntegrity, s.migrateReverseOpen,
    s.migrateShareAppend, s.migrateMFA, s.migrateIdle, s.migrateUITranslations, s.migrateUsernameCase,
    s.migrateIPBans, s.migrateReplyToFormat, s.migrateSessions, s.migratePendingRegistration,
    s.migrateManagedProviders, s.migrateAudit, s.migrateAccounts, s.migrateDownloadIP,
    s.migrateAccountSecurity, s.migratePasswordPolicy} { ... }
s.seed()                       // default settings and themes: INSERT OR IGNORE
s.migrateMailLocalization()    // needs seeded template settings
s.migrateMailLanguages()
```

There is **no** schema version number. Every step is idempotent and checks the current schema itself:

```go
rows, err := s.DB.Query("PRAGMA table_info(refresh_tokens)")   // internal/store/sessions.go
found := false
for rows.Next() { /* scan cid, name, type, notnull, dflt, pk */ found = found || name == "session_started" }
err = rows.Err(); rows.Close()                                 // close BEFORE the next statement
if !found {
    s.DB.Exec(`ALTER TABLE refresh_tokens ADD COLUMN session_started DATETIME`)
}
s.DB.Exec(`CREATE TABLE IF NOT EXISTS refresh_spent (...)`)
```

Rules that follow from the code and from [`CONTRIBUTING.md`](https://github.com/sendora-app/sendora/blob/main/CONTRIBUTING.md):

* **Only add.** `ALTER TABLE ... ADD COLUMN`, `CREATE TABLE/INDEX/TRIGGER IF NOT EXISTS`, `INSERT OR IGNORE`. Never drop, rename or change a column type; databases and backups from every earlier version must still open and migrate. The one deliberate exception is `migrateAudit` in 0.1.5, which drops the retired `event_log` table (24 hours of best-effort entries at most) and its two settings.
* **Defaults for new installations only.** `seed` uses `INSERT OR IGNORE`, so a changed default never touches an existing value. When an existing installation needs a different starting value, a migration that runs before `seed` inserts it (`migratePasswordPolicy`: `account_password_max_age_days=0` when accounts exist; new installations get 365). Floors are enforced by raising lower stored values (`audit_retention_days` to 90, `account_password_min_length` to 8), with a log line.
* A new `NOT NULL` column needs a `DEFAULT`. Choose the default that keeps existing rows' behaviour (e.g. `pending_registration DEFAULT 0` so existing accounts are never auto-deleted).
* Backfills only touch rows that are clearly in the old state (`UPDATE ... WHERE issued_at IS NULL` in `migrateIdle`; `refinedMailDefaults` only replaces a template that still equals the previous default).
* A migration may refuse to start rather than silently drop data (`MigratePolicy` fails on unattributable upload reservations).
* Close `rows` before the next statement (single connection). Multi-column steps may run in one `Tx` (`MigratePolicy`, `migrateMFA`) — then use `tx.Query`/`tx.Exec` only.

### Adding a migration safely

1. Write `func (s *Store) migrateXxx() error` in a new file in `internal/store/` with a comment explaining why it exists and why existing rows keep their meaning.
2. Append it to the list in `runMigrations` (before `seed` unless it needs seeded settings).
3. Add the column to every `SELECT`/`INSERT` that needs it. `scanUser` (`internal/app/auth.go`) scans `userCols` positionally — update both together.
4. Test: fresh DB, DB from before the change (run the migration twice — it must be a no-op the second time), and an imported database. See `internal/store/migration_test.go` for examples.
5. Imports: `PrepareImported` refuses tables/columns this binary does not know (`referenceSchema`), so a newer backup cannot be imported into an older binary. A table created outside the store (like `verification_attempts`) must be added to `externalTables`.

## Settings and groups

`settings(key, value, grp)`. Defaults: `defaults` slice in `store.go`, inserted by `seed` with `INSERT OR IGNORE` (an upgrade adds new keys, never overwrites values).

| Group | Contents | Editable via |
|---|---|---|
| `system` | Most settings (expiry, sizes, policies, MFA, audit log, account security, ...) | `GET/PUT /api/settings`, `SENDORA_*` |
| `ui` | Name, language, backgrounds, logo/favicon file names | same (logo/favicon only via upload endpoints) |
| `email` | `smtp_*` | same |
| `uploads` | `default_storage_quota_bytes` (inserted by `MigratePolicy`) | same |
| `email_templates` | `tpl_<event>[_<lang>]`, `subj_<event>_<lang>` | `/api/email-templates` only |
| `secret` | `jwt_secret` (group set in `app.New`), `audit_key_fingerprint` (fingerprint of the database key at the last start; a change is audited as `key_fingerprint_changed`) | never exposed |

Access: `Store.Setting`, `SettingBool` (`"true"` case-insensitive), `SettingInt(key, def)`, `SetSetting` (upsert; **new keys get group `system`**; bumps `SettingsGen`, used by the cached `audit_log_ip` value; `SettingsChanged` bumps it after the settings screen's own transaction). `putSettings` writes with its own transaction and only updates existing keys outside `secret`/`email_templates`.

Settings are read from the DB on every use — there is no general cache.

## Database import sanitising

An uploaded database is untrusted input. Flow: `internal/app/db_import.go` → `prepareImport` (multipart: optional `key_hex`/`key_file` **before** the file; max 4 GiB) → `store.ImportDatabase` → `store.PrepareImported` → summary → `applyImport` (token + confirm word `IMPORT` + current password) → pre-import backup → swap → re-exec.

[`internal/store/import.go`](https://github.com/sendora-app/sendora/blob/main/internal/store/import.go):

| Step | Function | Purpose |
|---|---|---|
| Re-key | `ImportDatabase` → `ExportDatabase` | Decrypts with the given key (or this store's key), verifies integrity, writes a copy encrypted with **this** server's key. Errors become safe `ImportError` messages. |
| No elevated trust | `PrepareImported` | `PRAGMA trusted_schema=OFF`; generated columns refused. |
| Is it Sendora? | `PrepareImported` | `users`, `settings`, `shares`, `files` must exist. |
| Strip objects | `stripForeignObjects` | Virtual tables refused; every trigger, view and explicit index dropped; `initSchema` recreates only Sendora's own. |
| Drop reservations | `PrepareImported` | `upload_files` and `upload_sessions` emptied (staging belongs to the old server). |
| Migrate | `runMigrations` | Bring the copy to this version. |
| Clear secrets | `clearImportedSecrets` | Empties `refresh_tokens`, `password_resets`, `email_verifications`, `revoked_access_tokens`, `verification_attempts`, `ip_bans`, `refresh_spent`, `mfa_reset_requests`; deletes `jwt_secret`. MFA factors stay. |
| Uniqueness | `PrepareImported` | Unique indexes on `shares.long_id` and `users.username`. |
| Path containment | `rebaseImportedFiles` | Every `long_id` must pass `ValidLongID`; every `disk_path` is rewritten to `DATA_DIR/shares/<long_id>/<base name>` via `SharePath`. |
| Newer version? | `PrepareImported` | Any table/column unknown to `referenceSchema` (this binary's schema built in a temp DB) → refused. |
| Lock-out guard | `PrepareImported` | At least one non-guest admin required. |
| Finalise | `PrepareImported` | WAL checkpoint, `VerifyDatabase`, chmod 0600. |

Applying needs the administrator's local password and a fresh step-up. Apply and recovery: `runImportSwap` stops HTTP and jobs through `GracefulStop` (which writes `system_stop`), copies **this** instance's audit log into the imported file (`CarryAuditLog`; the backup's own audit log is not kept), closes the store, `SwapImportedDatabase` (marker `import-pending`, old DB → `sendora.db.pre-import`, new file in place, fsync, clear `uploads/`), then `syscall.Exec` of itself. At the next start `OpenEncryptedRecovering` removes marker and pre-import copy if the new DB opens, otherwise restores the previous DB.

Uploaded files are not part of the database; the summary reports missing share folders (`ScanImportedCopy`).

## Backups and SQLCipher

`internal/app/admin.go` → `makeBackupAs` → `store.ExportEncryptedBackup` → `exportConnection` (`cipher.go`):

1. Create the destination exclusively (`O_EXCL`, 0600).
2. On a dedicated `db.Conn` (the single connection — all other DB users wait during a backup): `ATTACH ... AS encrypted_export KEY x'..'`, `BEGIN`, `SELECT sqlcipher_export('encrypted_export')`, copy `user_version`/`application_id`.
3. Compare `databaseDigest` of source and export (schema, every row and column) inside the same snapshot.
4. Re-open the export with the key and run `cipher_integrity_check`, `integrity_check`, `foreign_key_check`; opening it **without** a key must fail.
5. fsync. The app writes to `backups/.pending-<name>` and renames to `sendora-encrypted-YYYYMMDD-HHMMSS-<12 hex>.db`.

Backups use the live key: keep the key file to restore them. Automatic pruning (`jobs.go` → `pruneBackups`) keeps `backup_keep` files matching `sendora-encrypted-*` only; `sendora-preimport-*` and `sendora-plain-*` (plaintext test fixtures) are never pruned. Share files on disk are not in the backup.

## The offline tool: `sendora-db`

[`internal/dbcli/main.go`](https://github.com/sendora-app/sendora/blob/main/internal/dbcli/main.go), part of the `sendora` binary since 0.2.0 (`sendora db <command>`, or `sendora-db <command>` through a link). Stop the application first; outputs must not exist yet.

| Command | Flags | Calls | Effect |
|---|---|---|---|
| `keygen` | `-key-file` | — | New 32-byte random key file (0600, `O_EXCL`). |
| `migrate` | `-source -destination -key-file` | `ExportDatabase(src, dst, nil, key)` | Plaintext legacy DB → new encrypted DB. Source unchanged. |
| `backup` | `-source -destination -key-file` | `ExportDatabase(src, dst, key, key)` | Verified encrypted copy. |
| `snapshot-plaintext` | `-source -destination` | `SnapshotPlaintext` | `VACUUM INTO` rollback copy of a **plaintext** legacy DB, digest-verified. |
| `verify` | `-source [-key-file] [-plaintext]` | `VerifyDatabase` | Integrity checks; prints row counts of `users`, `shares`, `files`, `upload_sessions` as JSON. |
| `verify-files` | `-source -key-file [-data-dir] [-json] [-names] [-all]` | `VerifyFilesStream` | Checks every stored share file (header, size, file ID, every chunk tag, SHA-256) and lists orphan files. Only problems are printed unless `-all`; `-json` writes JSON Lines (one object per row, then a summary). No keys, plaintext or names unless `-names`. Non-zero exit on any problem. `-data-dir` defaults to the directory of `-source`. |
| `audit-verify` | `-source -key-file [-json]` | `VerifyAuditDatabase` | Verifies the whole audit chain offline; prints the record count and last seq, or the first broken seq and reason. Non-zero exit on a break. |
| `mfa-reset` | `-source -key-file -user` | `ResetUserMFA` | Removes a user's factors and sessions, bumps `mfa_epoch`, clears lockout. |
| `storage-migrate` | `-source -key-file [-data-dir] [-dry-run] [-tenant]` | `internal/dbcli/storage.go` | Moves files to the configured storage location (copy, verify, switch, delete the source); records a `storage_migrations` row and audit records (actor `sendora-db`). |
| `tenant-import` | `-data-dir -key-file -slug [-name] [-source-key-file] [-from] [-custom-domain] [-abort]` | `platform.ImportSingleTenant` | Converts (or with `-from` copies) a single-tenant installation into a tenant; journal `DATA_DIR/tenant-import.json`, resumable. |
| `platform-admin-reset` | `-data-dir -key-file -user [-mfa] [-password]` | `internal/dbcli/platform_admin.go` | Removes a platform administrator's TOTP and/or sets a temporary password; ends sessions; audited. |

With `-tenant <id>` the database key is derived from `-key-file` (the master key); `-legacy-root` (with `-source-key-file` for a tenant copied with `-from`) selects the old key as the root of the file and audit keys.

`-key-file` defaults to `SENDORA_DB_KEY_FILE`.
