The database tables, column encryption, how the schema evolves (additive steps on SQLite, versioned migrations on PostgreSQL), settings, database import sanitising, encrypted backups and the offline tool.

Since 0.3 all SQL lives in the database adapters `internal/adapters/sqlite` and `internal/adapters/postgres`, behind the repository interfaces in `internal/ports` (`ports.Store`, `ports.PlatformStore`). `internal/store` opens, keys and migrates a database and sequences the adapter functions; `internal/app` reaches the data through `s.St.Repos()`. The recipe is in [`docs/cluster/REPOSITORY-PATTERN.md`](https://github.com/sendora-app/sendora/blob/main/docs/cluster/REPOSITORY-PATTERN.md). The single-tenant and multi-tenant flavours use SQLCipher; the Cluster flavour uses PostgreSQL ([PostgreSQL schema](#postgresql-schema-cluster)).

See also: [Architecture](Architecture#database-sqlcipher-with-one-pooled-connection) · [How to extend](How-To-Extend#add-a-database-column) · [Configuration loader](Configuration-Loader)

## Opening the database

`internal/store/cipher.go` → `OpenEncrypted` (the only production opener of a SQLCipher database, called through `OpenEncryptedRecovering`):

1. Key must be 32 bytes. A missing `sendora.db` is only created when `SENDORA_DB_INITIALIZE=true`. Every opener resolves the path through `store.DBPath` (`internal/store/dbfile.go`), which first renames an old `fileshare.db` and its sidecars once (sidecars before the main file, so an interrupted rename resumes; both names present is an error).
2. An existing file whose header is `SQLite format 3\0` is **plaintext** → refused ("requires offline SQLCipher migration").
3. The file is first opened read-only to prove the key works, before any chmod, WAL PRAGMA or migration write.
4. `openCipherDB` (`sqlite.OpenCipherDB` in [`internal/adapters/sqlite/cipher.go`](https://github.com/sendora-app/sendora/blob/main/internal/adapters/sqlite/cipher.go)) opens one connection and reads `PRAGMA cipher_version`. A wrong or missing key makes SQLite report "file is not a database" (`sqlite3.ErrNotADB`); that error is mapped to `database cannot be read with supplied key`. Any other failure there, or a version that does not start with `4.20.0 `, gives `required SQLCipher 4.20.0 engine unavailable`.
5. `openStoreRoot` (`store.go`): create data directories (0700), chmod DB/WAL/SHM to 0600, `openCipherDB`, `initSchema` (PRAGMAs + base schema), `runSchemaMigrations`, then `enableColumnEncryption` (`columns.go`, see [Column encryption](#column-encryption)), then `runSettingsMigrations` (setting values are sealed, so these steps need the keys).

A database written by 0.2 holds plaintext in columns that must be encrypted and is refused (`ErrLegacyColumns`) until `sendora-db upgrade-encryption` has converted it.

`store.Open` (plaintext, no column encryption) exists only for tests and legacy fixtures. A PostgreSQL-backed store is created with `store.OpenRemote` (`remote.go`) on the PostgreSQL adapter; it never migrates (the Cluster controller does).

## Column encryption

Every encrypted database has its own keyring and authenticated control log ([Encryption](Encryption), [`docs/ENCRYPTION.md`](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md)):

- **KEK.** For SQLCipher databases derived with HKDF from the key that opens the file (label `sendora/v1/column-kek`, `internal/store/columns.go`). In the Cluster flavour it is derived from the master key version named in the tenant's record, or it is the tenant's own key.
- **Tables.** `control_log` (hash-chained, MACed key events: created, wrapped, confirmed, activated, retired, KEK hand-over) and `tenant_keyring` (the wrapped data keys per purpose and version). In SQLite they are created on first use; a database that never recorded a key event does not have them. The log is verified at every start; a log that does not verify stops the database from opening.
- **Purposes.** `data` (column values; a subkey per `table.column`), `index` (blind indexes), `secrets` (reserved), `audit-enc` (audit actor name, target and detail), `files` (stored share files), `audit-mac` (audit chain HMAC, fixed at version 1).
- **Sealed columns** (`encryptedColumns` in [`internal/adapters/sqlite/encrypt.go`](https://github.com/sendora-app/sendora/blob/main/internal/adapters/sqlite/encrypt.go)): `users.name`, `username`, `email`, `password_hash`; `shares.name`, `description`, `long_id`, `password_hash`; `files` and `upload_files` `name`, `full_path`, `sha256`; `password_history.hash`; `reverse_invites.recipient_name`, `recipient_email`, `message`; `refresh_tokens.user_agent`, `ip`; `auth_providers.client_secret`; `storage_locations.config`; `audit_log.actor_name`, `target`, `detail`; `settings.value`; in the platform database `platform_admins.totp_secret`, `pending_totp_secret` and `tenants.legacy_root`. Each value is bound to its table, column and row; an empty value stays empty. With a codec, a non-empty plaintext value in a sealed column is an error (fail closed).
- **Blind indexes.** Equality lookups and uniqueness use `users.username_bi`, `users.email_bi` and `shares.long_id_bi` (HMAC-SHA256 under the `index` key of the normalised value, each with a UNIQUE index). Matching is Unicode case-insensitive.
- **Key jobs.** Rotations and re-encryptions are rows in `key_jobs` (created on first use), run in compare-and-swap batches by the process that may write the control log.

## Tables

Base tables are in `BaseSchema` in [`internal/adapters/sqlite/schema.go`](https://github.com/sendora-app/sendora/blob/main/internal/adapters/sqlite/schema.go); later columns and tables come from the `migrate*` steps in `internal/store`, which call the `Migrate*` functions of the SQLite adapter. The PostgreSQL schema has the same tables and columns, plus a few of its own (for example `audit_issued` and the Cluster coordination tables).

| Table | Holds | Added columns / notes (migration) |
|---|---|---|
| `users` | Accounts incl. guests (`is_guest`). `password_hash=''` = provider-only or guest. User name, email and password hash are sealed; one address per account is enforced by the UNIQUE index on `email_bi` (the empty address has no index). | `quota_bytes`, `quota_inherits_default`, `login_failures`, `login_locked_until` (`MigratePolicy`); `mfa_policy`, `mfa_epoch` (`migrateMFA`); `pending_registration` (`migratePendingRegistration`); `language`, `ui_language` (`migrateMailLocalization`); unique `username COLLATE NOCASE` index (`migrateUsernameCase`; the column now holds ciphertext, so case-insensitive uniqueness comes from `username_bi`); `is_auditor` (`migrateAudit`); `disabled_at`, `disabled_by`, `disabled_reason`, `created_by`, `last_login_at`, `role_changed_at`/`_by`, `email_changed_at`/`_by` (`migrateAccounts`); `terms_accepted_version`, `terms_accepted_at`, `erased_at` (`migrateAccountSecurity`); `password_changed_at`, `password_rotation_exempt`, `password_expiry_warned_at` (`migratePasswordPolicy`); `username_bi`, `email_bi` with UNIQUE indexes, and the earlier email triggers dropped (`migrateLookupIndexes`). |
| `settings` | `key`, `value` (sealed), `grp` — all configuration and email templates. | See [Settings and groups](#settings-and-groups). |
| `refresh_tokens` | SHA-256 of refresh tokens, `user_id`, `expires_at`. One session = one refresh-token family. | `issued_at` (`migrateIdle`), `session_started` (`migrateSessions`); `session_id` (indexed; carried in the access token as `sid`), `user_agent`, `ip`, `auth_method` (`migrateAccounts`). |
| `refresh_spent` | Rotated refresh-token hashes for reuse detection. | `migrateSessions`. |
| `revoked_access_tokens` | Hashes of logged-out access tokens until expiry. | |
| `password_resets` | Reset/welcome token hashes. | `kind` = `reset` or `welcome` (`MigratePolicy`). |
| `email_verifications` | One 8-digit code per user (6 digits before 0.1.5). | |
| `verification_attempts` | Attempt counter per user for verification codes. | **Created by `app.New`** (`internal/app/server.go`, through `store.MigrateVerificationAttempts`), not by the migration sequence; listed in `externalTables` in `import.go`. |
| `shares` | Share metadata: `long_id` (public ID and folder name), password hash, status (`active`/`expired`), limits, expiry, `user_id` (owner), `invite_id`. Name, description, `long_id` and password hash are sealed. | `long_id_bi` with a UNIQUE index (`migrateLookupIndexes`). |
| `files` | Files of a share: `name`, `full_path` (path inside the share/ZIP), `size`, `type`, `disk_path`. | `storage_id` (0 = local data directory, otherwise a `storage_locations` row) and `object_key` (`files/<32 hex>` in that location) (`migrateStorage`, 0.2.0; trigger `files_remote_deleted` queues the object in `storage_pending_deletes` when the row is deleted); `sha256`, `integrity`, `enc`, `enc_id` (`migrateIntegrity`; `enc=1` means the stored file is encrypted; `enc_id` is `<file id hex>.<files key version>` for a file under the tenant's `files` DEK, a value without a version is a file written before 0.3 under the legacy key (`store.ParseEncRef`), empty for v1 and plain files; see [Encryption](Encryption) and [`docs/FILE-FORMAT.md`](https://github.com/sendora-app/sendora/blob/main/docs/FILE-FORMAT.md)). |
| `downloads` | Download start records (`ip`, `file_id`, `created_at`); kept 90 days. `ip` stays empty unless `audit_log_ip` is on (`BlankDownloadIPs`, `migrateDownloadIP`). | index `downloads_share_history` (`migrateMailLocalization`). |
| `upload_sessions` | Resumable uploads in progress; quota reservation. | `quota_owner_id` + triggers "required" and "immutable" (`MigratePolicy`); `share_id` for append uploads (`migrateShareAppend`). |
| `upload_files` | Declared files of a session: `idx`, `size`, `received`. | `sha256` (`migrateIntegrity`). |
| `themes` | Colour themes, bundled and custom; one `active`. | Seeded by `seed`. |
| `auth_providers` | Sign-in providers (type, client ID/secret, issuer, flags). | `managed` (`migrateManagedProviders`). |
| `user_auth_providers` | Links `(provider_id, provider_user_id)` → `user_id`. | |
| `reverse_invites` | Upload invitations; guest user per accepted invite. | `reusable`, `max_uploads`, `parent_id` (`migrateReverseOpen`). |
| `audit_log` | Tamper-evident audit log: `seq`, `ts`, `category`, actor (`actor_id`, `actor_name`, `actor_role`), `action`, `target`, `outcome`, `detail`, `ip`, `prev_hash`, `hash` (HMAC-SHA256 chain under the tenant's `audit-mac` DEK, computed over the plaintext). `actor_name`, `target` and `detail` are sealed under `audit-enc`. Append-only apart from the retention purge. | `migrateAudit` (also drops the old `event_log` table and the `logging_enabled`/`log_retention_hours` settings). See [Audit log](Audit-Log). |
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
| `idempotency_keys` | Stored responses of mutating requests with an `Idempotency-Key`: `scope`, `key_hash`, `request_hash`, `status`, `http_status`, `response`, lease and times (Unix seconds); kept 24 hours. | `migrateIdempotency` (0.3). |
| `control_log`, `tenant_keyring` | The database's key events and wrapped data keys, see [Column encryption](#column-encryption). | Created on first use (0.3). |
| `key_jobs` | Key rotation, retirement and file re-encryption jobs: `op`, `purpose`, `version`, `status`, `detail`, `actor`, times. | Created on first use (0.3). |
| `job_fences` | Per-job fence values that stop a former Cluster leader from applying job effects. | Created on first use; the Community flavours do not fence jobs. |

### Multi-tenant mode (0.2.0)

Each tenant's `tenants/<id>/sendora.db` has exactly the tables above (plus the table `tenant_limits` and the trigger `tenant_user_limit` on `users`, which enforces the tenant's maximum number of users; `tenantLimitRepo` in `internal/adapters/sqlite/tenant.go`). The platform has its own SQLCipher database `DATA_DIR/platform.db` (schema `PlatformSchema` and `MigratePlatform` in [`internal/adapters/sqlite/platform.go`](https://github.com/sendora-app/sendora/blob/main/internal/adapters/sqlite/platform.go); opened by [`internal/platform/platform.go`](https://github.com/sendora-app/sendora/blob/main/internal/platform/platform.go)), keyed with `HKDF-SHA256(master, "sendora/v1/platform-db")` (`internal/store/tenant.go`):

| Table | Holds |
|---|---|
| `tenants` | Random ID (26 base32 characters), `slug`, `name`, `status` (`active`, `suspended`, `importing`), quotas `max_users` and `max_storage_bytes`, `key_mode` (`derived` or `legacy`) and `legacy_root` (an imported tenant's old key when it differs from the master key), `primary_domain`, cached counts (`stat_users`, `stat_storage_bytes`, `stat_updated_at`), `allow_private_targets` (SSRF guard exception), `kek_mode` (`platform` or `tenant`) and `kek_fingerprint` (tenant-supplied KEK, Cluster), `master_version` (master key version the tenant's keys derive from, Cluster). |
| `tenant_domains` | Custom domains: `domain`, `tenant_id`, `verified`, `verify_token` (DNS TXT challenge). |
| `tenant_storage` | The platform's storage decision per tenant: `offer` (`none`, `platform`, `local`), `tenant_managed` (own storage allowed), `mode`, `prefix`, `config`. |
| `platform_admins` | Platform administrators: username, email, bcrypt hash, TOTP secret (sealed) and last counter (replay protection), failures and lock, `must_change_password` (after `platform-admin-reset -password`). |
| `platform_sessions` | Console sessions (hash, stage `mfa`/`enroll`/`full`, times). |
| `settings`, `audit_log`, `audit_checkpoint`, `audit_guard` | Platform settings (`platform_schema_version`, base domain, MFA requirement, storage offer, platform storage and SMTP; values sealed) and the platform audit log, with the same chain as a tenant's. |

The platform database seals only its secrets per column (TOTP secrets, legacy roots, setting values); its other columns are protected by SQLCipher and the key file.

Time columns: values written by Go are bound by the driver as text in `SQLiteTimestampFormats[0]` (local time with offset); `DEFAULT CURRENT_TIMESTAMP` columns hold UTC without offset. Some cleanup queries compare the two kinds (see [Mail and background jobs](Mail-and-Background-Jobs#the-maintenance-job)).

## Migration pattern: additive only

This section is about SQLite. `store.go` → `runMigrations` is the **single** ordered sequence, used both at startup and for imported databases (`PrepareImported`). It has two parts, because setting values are sealed and the column keys are set up in between:

```go
// runSchemaMigrations: steps that change no setting value
for _, step := range []func() error{s.MigratePolicy, s.migrateIntegrity, s.migrateReverseOpen,
    s.migrateShareAppend, s.migrateMFA, s.migrateIdle, s.migrateUITranslations, s.migrateUsernameCase,
    s.migrateIPBans, s.migrateSessions, s.migratePendingRegistration, s.migrateManagedProviders,
    s.migrateAudit, s.migrateAccounts, s.migrateAccountSecurity, s.migratePasswordPolicy,
    s.migrateStorage, s.migrateIdempotency, s.migrateLookupIndexes} { ... }

// enableColumnEncryption runs here when opening (openStoreRoot)

// runSettingsMigrations: steps that read or write setting values
for _, step := range []func() error{s.migratePolicySettings, s.migrateReplyToFormat,
    s.migrateAuditSettings, s.migrateDownloadIP, s.migrateAccountSecuritySettings,
    s.migratePasswordPolicySettings} { ... }
s.seed()                       // default settings and themes: insert if absent
s.migrateMailLocalization()    // needs seeded template settings
s.migrateMailLanguages()
```

There is **no** schema version number in SQLite. Every step is idempotent and checks the current schema itself. The steps in `internal/store` delegate to the adapter (`internal/adapters/sqlite/migrate_*.go` and the domain files):

```go
func MigrateSessions(db *sql.DB) error {                // internal/adapters/sqlite/migrate_auth.go
    found, err := hasColumn(db, "refresh_tokens", "session_started")
    if err != nil { return err }
    if !found {
        db.Exec(`ALTER TABLE refresh_tokens ADD COLUMN session_started DATETIME`)
    }
    _, err = db.Exec(`CREATE TABLE IF NOT EXISTS refresh_spent (...)`)
    return err
}
```

Rules that follow from the code and from [`CONTRIBUTING.md`](https://github.com/sendora-app/sendora/blob/main/CONTRIBUTING.md):

* **Only add.** `ALTER TABLE ... ADD COLUMN`, `CREATE TABLE/INDEX/TRIGGER IF NOT EXISTS`, `INSERT OR IGNORE`. Never drop, rename or change a column type; databases and backups from earlier versions must still open and migrate (a 0.2 database after `upgrade-encryption`). The deliberate exceptions are `migrateAudit` in 0.1.5, which drops the retired `event_log` table (24 hours of best-effort entries at most) and its two settings, and `migrateLookupIndexes` in 0.3, which drops the plaintext email triggers that the blind-index UNIQUE index replaces.
* **Defaults for new installations only.** `seed` uses `INSERT OR IGNORE`, so a changed default never touches an existing value. When an existing installation needs a different starting value, a migration that runs before `seed` inserts it (`migratePasswordPolicy`: `account_password_max_age_days=0` when accounts exist; new installations get 365). Floors are enforced by raising lower stored values (`audit_retention_days` to 90, `account_password_min_length` to 8), with a log line.
* A new `NOT NULL` column needs a `DEFAULT`. Choose the default that keeps existing rows' behaviour (e.g. `pending_registration DEFAULT 0` so existing accounts are never auto-deleted).
* Backfills only touch rows that are clearly in the old state (`UPDATE ... WHERE issued_at IS NULL` in `migrateIdle`; `refinedMailDefaults` only replaces a template that still equals the previous default).
* A migration may refuse to start rather than silently drop data (`MigratePolicy` fails on unattributable upload reservations).
* Close `rows` before the next statement (single connection). Multi-column steps may run in one `Tx` (`MigratePolicy`, `migrateMFA`) — then use `tx.Query`/`tx.Exec` only.
* A step that reads or writes setting values belongs in `runSettingsMigrations` and must seal through the codec.

### Adding a migration safely

1. Write `func MigrateXxx(db *sql.DB) error` in `internal/adapters/sqlite/` with a comment explaining why it exists and why existing rows keep their meaning, and a `func (s *Store) migrateXxx() error` in `internal/store/` that calls it.
2. Append it to `runSchemaMigrations` (or to `runSettingsMigrations` if it touches setting values).
3. Add the same change to PostgreSQL as a **new migration version** in [`internal/adapters/postgres/schema.go`](https://github.com/sendora-app/sendora/blob/main/internal/adapters/postgres/schema.go) (never edit a released version).
4. Add the column to every query that needs it, in both adapters. `scanUser` scans `userCols` positionally (`internal/adapters/sqlite/users.go`, and the PostgreSQL equivalent) — update both together. A column with personal data or secrets is sealed: add it to `encryptedColumns`.
5. Test: fresh DB, DB from before the change (run the migration twice — it must be a no-op the second time), an imported database, and a contract test in `internal/conformance` for any new port method. See `internal/store/migration_test.go` for examples.
6. Imports: `PrepareImported` refuses tables/columns this binary does not know (`referenceSchema`), so a newer backup cannot be imported into an older binary. A table created outside the migration sequence (like `verification_attempts`) must be added to `externalTables`.

## PostgreSQL schema (Cluster)

The Cluster flavour stores each tenant in its own PostgreSQL database `t_<id>` (owner and app roles, DML-only grants, the app role connecting through PgBouncer in transaction mode) and the platform in a platform database. [`internal/adapters/postgres/schema.go`](https://github.com/sendora-app/sendora/blob/main/internal/adapters/postgres/schema.go) holds **versioned, transactional migrations**, recorded in `schema_migrations(version, name)`. `Migrate` applies the missing versions in one transaction under an advisory lock; the controller runs it as the database owner, web replicas never migrate. Released versions are never edited.

| Schema | Version | Content |
|---|---|---|
| tenant | 1 | the tenant schema as the 0.2 SQLite sequence leaves it, translated (identity columns, `timestamptz`, `bytea`, PL/pgSQL triggers, `tenant_limits` from the start) |
| tenant | 2 | `idempotency_keys` |
| tenant | 3 | `job_fences` |
| tenant | 4 | `control_log` and `tenant_keyring` |
| tenant | 5 | blind-index columns of the encrypted lookup columns with UNIQUE indexes |
| tenant | 6 | `key_jobs` |
| platform | 1 | the 0.2 platform schema |
| platform | 2 | Cluster coordination: `coord_signals`, `coord_versions`, `coord_locks`, `rate_buckets` (UNLOGGED), `rate_blocks` |
| platform | 3 | `control_log` and `tenant_keyring` |
| platform | 4 | `tenants.kek_mode`, `kek_fingerprint` |
| platform | 5 | `tenants.master_version` |

The app role only reads `control_log` and `tenant_keyring`; the controller writes them. PostgreSQL has no transparent encryption, so column encryption is the only database-level protection; use encrypted volumes and backups. Dialect differences (locking, `ON CONFLICT`, collation) are listed in the repository pattern document.

## Settings and groups

`settings(key, value, grp)`; `value` is sealed per row. Defaults: `defaults` slice in `store.go`, inserted by `seed` (`sqlite.Seed`) only when the key is absent (an upgrade adds new keys, never overwrites values).

| Group | Contents | Editable via |
|---|---|---|
| `system` | Most settings (expiry, sizes, policies, MFA, audit log, account security, ...) | `GET/PUT /api/settings`, `SENDORA_*` |
| `ui` | Name, language, backgrounds, logo/favicon file names | same (logo/favicon only via upload endpoints) |
| `email` | `smtp_*` | same |
| `uploads` | `default_storage_quota_bytes` (inserted by `MigratePolicy`) | same |
| `email_templates` | `tpl_<event>[_<lang>]`, `subj_<event>_<lang>` | `/api/email-templates` only |
| `secret` | `jwt_secret` (group set in `app.New`), `audit_key_fingerprint` (fingerprint of the database key at the last start; a change is audited as `key_fingerprint_changed`) | never exposed |

Access: `Store.Setting`, `SettingBool` (`"true"` case-insensitive), `SettingInt(key, def)`, `SetSetting` (upsert through `s.Repos().Settings()`; **new keys get group `system`**; bumps `SettingsGen`, used by the cached `audit_log_ip` value; `SettingsChanged` bumps it after the settings screen's own transaction). `putSettings` (`internal/app/admin.go`) writes in one transaction with `tx.Settings().UpdateEditable`, which only updates existing keys outside `secret`/`email_templates`.

Settings are read from the DB (and opened) on every use — there is no general cache. Comparisons on setting values run in the application, not in SQL.

## Database import sanitising

An uploaded database is untrusted input. Database import exists only in the single-tenant flavour (capability `database_import`). Flow: `internal/app/db_import.go` → `prepareImport` (multipart: optional `key_hex`/`key_file` **before** the file; max 4 GiB) → `store.ImportDatabase` → `store.PrepareImported` → summary → `applyImport` (token + confirm word `IMPORT` + current password) → pre-import backup → swap → re-exec.

[`internal/store/import.go`](https://github.com/sendora-app/sendora/blob/main/internal/store/import.go), with the SQL in [`internal/adapters/sqlite/import.go`](https://github.com/sendora-app/sendora/blob/main/internal/adapters/sqlite/import.go):

| Step | Function | Purpose |
|---|---|---|
| Re-key | `ImportDatabase` → `ExportDatabase` | Decrypts with the given key (or this store's key), verifies integrity, writes a copy encrypted with **this** server's key. With a different key the column layer is re-keyed too (`resealExport`): values are opened with the source's keys and sealed under new ones; the `files`, `audit-mac` and `audit-enc` keys are carried over. Errors become safe `ImportError` messages. |
| No elevated trust | `PrepareImported` | `PRAGMA trusted_schema=OFF`; generated columns refused. |
| Is it Sendora? | `PrepareImported` | `users`, `settings`, `shares`, `files` must exist. |
| Strip objects | `stripForeignObjects` | Virtual tables refused; every trigger, view and explicit index dropped; `initSchema` recreates only Sendora's own. |
| Drop reservations | `PrepareImported` | `upload_files` and `upload_sessions` emptied (staging belongs to the old server). |
| Keys | `columnCodecFor` | The copy's own control log must verify ("the database's keys do not verify" otherwise). |
| Migrate | `runMigrations` | Bring the copy to this version. |
| Clear secrets | `clearImportedSecrets` | Empties `refresh_tokens`, `password_resets`, `email_verifications`, `revoked_access_tokens`, `verification_attempts`, `ip_bans`, `refresh_spent`, `mfa_reset_requests`; deletes `jwt_secret`. MFA factors stay. |
| Uniqueness | `sqlite.EnforceImportUniqueness` | Unique indexes on the blind indexes `shares.long_id_bi` and `users.username_bi`. |
| Path containment | `rebaseImportedFiles` | Every `long_id` must pass `ValidLongID`; every `disk_path` is rewritten to `DATA_DIR/shares/<long_id>/<base name>` via `SharePath`. |
| Newer version? | `PrepareImported` | Any table/column unknown to `referenceSchema` (this binary's schema built in a temp DB) → refused. |
| Lock-out guard | `PrepareImported` | At least one non-guest admin required. |
| Finalise | `PrepareImported` | WAL checkpoint, `VerifyDatabase`, chmod 0600. |

Applying needs the administrator's local password and a fresh step-up. Apply and recovery: `runImportSwap` stops HTTP and jobs through `GracefulStop` (which writes `system_stop`), copies **this** instance's audit log into the imported file (`CarryAuditLog`; the backup's own audit log is not kept), closes the store, `SwapImportedDatabase` (marker `import-pending`, old DB → `sendora.db.pre-import`, new file in place, fsync, clear `uploads/`), then `syscall.Exec` of itself. At the next start `OpenEncryptedRecovering` removes marker and pre-import copy if the new DB opens, otherwise restores the previous DB.

Uploaded files are not part of the database; the summary reports missing share folders (`ScanImportedCopy`).

## Backups and SQLCipher

`internal/app/admin.go` → `makeBackupAs` → `store.ExportEncryptedBackup` → `exportConnection` (`sqlite.ExportConnection` in `internal/adapters/sqlite/cipher.go`):

1. Create the destination exclusively (`O_EXCL`, 0600).
2. On a dedicated `db.Conn` (the single connection — all other DB users wait during a backup): `ATTACH ... AS encrypted_export KEY x'..'`, `BEGIN`, `SELECT sqlcipher_export('encrypted_export')`, copy `user_version`/`application_id`.
3. Compare `databaseDigest` of source and export (schema, every row and column) inside the same snapshot.
4. Re-open the export with the key and run `cipher_integrity_check`, `integrity_check`, `foreign_key_check`; opening it **without** a key must fail.
5. fsync. The app writes to `backups/.pending-<name>` and renames to `sendora-encrypted-YYYYMMDD-HHMMSS-<12 hex>.db`.

Backups use the live key and keep the database's keyring and control log: keep the key file to restore them. Automatic pruning (`jobs.go` → `pruneBackups`) keeps `backup_keep` files matching `sendora-encrypted-*` only; `sendora-preimport-*` and `sendora-plain-*` (plaintext test fixtures) are never pruned. Share files on disk are not in the backup. The Cluster flavour has no SQLCipher backups (`ErrRemoteStore`); PostgreSQL backups are the operator's job (CloudNativePG).

## The offline tool: `sendora-db`

[`internal/dbcli/main.go`](https://github.com/sendora-app/sendora/blob/main/internal/dbcli/main.go), part of the `sendora` binary since 0.2.0 (`sendora db <command>`, or `sendora-db <command>` through a link). Stop the application first; outputs must not exist yet.

| Command | Flags | Calls | Effect |
|---|---|---|---|
| `keygen` | `-key-file` | — | New 32-byte random key file (0600, `O_EXCL`). |
| `shamir-split`, `shamir-combine` | `-key-file [-threshold -shares]`; `-destination -shares a,b,c` | `internal/dbcli/shamir.go` | Prints Shamir shares of a key file; rebuilds a key file from enough shares. |
| `kek-generate` | `[-shares 3-of-5]` | `internal/dbcli/kek.go` | Cluster: prints a new tenant key (base64) and its fingerprint, optionally as Shamir shares. |
| `tenant-unlock` | `-tenant (-kek-file \| -shares)` | same | Cluster: presents a tenant's own key to every controller (run in a web pod). |
| `cluster-check` | `-direct-host -pooler-host -ca-file -provisioner-secret ...` | `internal/dbcli/clustercheck.go` | Cluster: checks a CloudNativePG cluster against the prerequisites. |
| `migrate` | `-source -destination -key-file` | `ExportDatabase(src, dst, nil, key)` | Plaintext legacy DB → new encrypted DB. Source unchanged. The copy still needs `upgrade-encryption` before it opens. |
| `upgrade-encryption` | `-source [-data-dir] -key-file [-tenant]`, or `-platform -data-dir -key-file` | `UpgradeColumnEncryption`, `UpgradePlatformColumnEncryption` | Converts a database from before column encryption in place: creates its keys and seals every plaintext value. Writes a safety copy `<source>.pre-column-encryption-<time>` first. |
| `rotate-key`, `retire-key` | `-source [-data-dir] -key-file -purpose [-version] [-tenant]` | `internal/dbcli/rotatekey.go` | Creates the next version of a purpose (`data`, `files`, `index`, `secrets`, `audit-enc`) and runs the re-encryption to completion, or retires a decrypt-only version. `audit-mac` is refused. |
| `files-reencrypt` | `-source [-data-dir] -key-file [-tenant]` | same | Re-encrypts stored files that are not under the active `files` key, including files written by 0.2. |
| `backup` | `-source -destination -key-file` | `ExportDatabase(src, dst, key, key)` | Verified encrypted copy. |
| `snapshot-plaintext` | `-source -destination` | `SnapshotPlaintext` | `VACUUM INTO` rollback copy of a **plaintext** legacy DB, digest-verified. |
| `verify` | `-source [-key-file] [-plaintext]` | `VerifyDatabase` | Integrity checks; prints row counts of `users`, `shares`, `files`, `upload_sessions` as JSON. |
| `verify-files` | `-source -key-file [-data-dir] [-json] [-names] [-all]` | `VerifyFilesStream` | Checks every stored share file (header, size, file ID, every chunk tag, SHA-256) and lists orphan files. Only problems are printed unless `-all`; `-json` writes JSON Lines (one object per row, then a summary). No keys, plaintext or names unless `-names`. Non-zero exit on any problem. `-data-dir` defaults to the directory of `-source`. |
| `audit-verify` | `-source -key-file [-json]` | `VerifyAuditDatabaseRoot` | Verifies the whole audit chain offline; prints the record count and last seq, or the first broken seq and reason. Non-zero exit on a break. |
| `mfa-reset` | `-source -key-file -user` | `ResetUserMFA` | Removes a user's factors and sessions, bumps `mfa_epoch`, clears lockout. |
| `storage-migrate` | `-source -key-file [-data-dir] [-dry-run] [-tenant]` | `internal/dbcli/storage.go` | Moves files to the configured storage location (copy, verify, switch, delete the source); records a `storage_migrations` row and audit records (actor `sendora-db`). |
| `tenant-import` | `-data-dir -key-file -slug [-name] [-source-key-file] [-from] [-custom-domain] [-abort]` | `platform.ImportSingleTenant` | Converts (or with `-from` copies) a single-tenant installation into a tenant; journal `DATA_DIR/tenant-import.json`, resumable. |
| `platform-admin-reset` | `-data-dir -key-file -user [-mfa] [-password]` | `internal/dbcli/platform_admin.go` | Removes a platform administrator's TOTP and/or sets a temporary password; ends sessions; audited. |

With `-tenant <id>` the database key is derived from `-key-file` (the master key); `-legacy-root` (with `-source-key-file` for a tenant copied with `-from`) selects the old key as the root of the tenant's keys. Offline actions recorded in the audit log (actor `sendora-db`): `storage-migrate`, `tenant-import` (custom domain), `platform-admin-reset`.

`-key-file` defaults to `SENDORA_DB_KEY_FILE`.
