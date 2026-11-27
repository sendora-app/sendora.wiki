Where Sendora keeps its data, how to back it up and restore it, how to import or migrate a database, and how to upgrade safely.

This page is for administrators. For the database schema and migrations see [Data-Model-and-Migrations](Data-Model-and-Migrations).

**Contents**

- [The data directory](#the-data-directory)
- [What is encrypted and what is not](#what-is-encrypted-and-what-is-not)
- [What to back up](#what-to-back-up)
- [Built-in database backups](#built-in-database-backups)
- [Offline database backup with sendora-db](#offline-database-backup-with-sendora-db)
- [Full backups](#full-backups)
- [Restoring a full backup](#restoring-a-full-backup)
- [Importing a database](#importing-a-database)
- [Automatic clean-up](#automatic-clean-up)
- [Offline plaintext-to-SQLCipher migration](#offline-plaintext-to-sqlcipher-migration)
- [Moving between local and Docker storage](#moving-between-local-and-docker-storage)
- [Upgrades](#upgrades)
- [Upgrading to 0.3.0](#upgrading-to-030)
- [Upgrading to 0.2.0](#upgrading-to-020)
- [Backups with object storage and multi-tenancy](#backups-with-object-storage-and-multi-tenancy)
- [Upgrading to 0.1.5](#upgrading-to-015)
- [sendora-db command reference](#sendora-db-command-reference)

---

> **Run exactly one Sendora process per data directory.** Never run two instances, a backup tool that writes, or a migration against a data directory or database that a running instance uses, not even briefly.

## The data directory

All state lives in `DATA_DIR` (in the container: `/data`). Accounts survive restarts and upgrades as long as the same data directory is kept.

| Path | Contents |
| --- | --- |
| `sendora.db` | The SQLCipher-encrypted database: accounts, bcrypt password hashes, settings, provider links and secrets, share and file metadata, tokens, download history, mail queue, audit log. Since 0.3.0 personal data, names and secrets are also encrypted per column, and the database holds its own key log and wrapped data keys |
| `sendora.db.pre-column-encryption-*`, `sendora.db.pre-key-rotation-*` | Safety copies written by `sendora-db upgrade-encryption` and `sendora-db rotate-key`; remove them once you have checked the installation |
| `sendora.db-wal`, `sendora.db-shm` | SQLite write-ahead log and coordination files, when present |
| `shares/<share id>/` | The published files, one folder per share (with an [object store](Storage-Backends) only empty folders; the files are in the bucket) |
| `uploads/` | Parts of uploads that are not finished yet |
| `branding/`, `backgrounds/` | Uploaded logo, favicon and background images |
| `backups/` | Database-only backups (manual, automatic, pre-import), plus temporary `.pending-*` and `.import-*` files while a backup or import is being prepared |
| `.verified-download-*` | Private temporary download snapshots, removed after serving or at the next start after a crash |
| `platform.db`, `tenants/<id>/`, `sendora-mode.json` | Only in [multi-tenant mode](Multi-Tenant): the platform database, one directory per tenant with the layout above, and the stored mode |

Sendora creates its main directories with mode `0700` and the database and managed files with mode `0600` where it can.

**Not in the data directory**, and therefore not covered by copying it:

- the database key file (`SENDORA_DB_KEY_FILE`),
- an external `JWT_SECRET`, if you set one (otherwise the signing secret is generated and stored in the database),
- your deployment configuration (Compose file, environment, Kubernetes manifests, secrets).

## What is encrypted and what is not

SQLCipher encrypts:

- the database, including secrets held in it (SMTP password, provider secrets, MFA secrets),
- the page contents of the write-ahead log,
- database backups made by current versions.

Since 0.3.0 values inside the database are encrypted a second time, per column and per row (AES-256-GCM), under data keys that the administrator can rotate (Admin → Keys). See [Encryption](Encryption) and [`docs/ENCRYPTION.md`](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md).

SQLCipher does **not** encrypt:

- upload staging (share files themselves are separately encrypted since 0.1.2, see [Encryption](Encryption)),
- branding and background images,
- temporary download snapshots,
- old plaintext backups,
- all filesystem and SHM coordination metadata.

Use volume or disk encryption and restricted access for the whole data directory.

> **Key loss is unrecoverable.** A copied database does not contain its key. Keep a protected copy of `SENDORA_DB_KEY_FILE` off the host, separate from the backups. A backup is unreadable without the key it was made with, and so are the share files uploaded since 0.1.2.

## What to back up

| Item | Built-in database backup | Full backup |
| --- | --- | --- |
| Accounts, settings, shares metadata | yes | yes |
| Shared files (`shares/`) | **no** | yes (local backend only; files in an object store are protected by the provider's durability, versioning and your bucket policy) |
| Upload parts (`uploads/`) | no | yes (optional) |
| Branding and backgrounds | **no** | yes |
| Remote copy in the object store (`backup_remote_enabled`) | yes (automatic backups) | — |
| Database key | no | no: back up separately |
| External `JWT_SECRET`, deployment configuration | no | no: back up separately |

A database restored without the matching files restores sign-ins but leaves old shares undownloadable.

## Built-in database backups

**Admin → Backups** can create, download and delete database backups.

- New backups use SQLCipher's keyed export to make a consistent encrypted snapshot **with the same key** as the live database, followed by integrity checks and a check that schema and content match.
- File names: `sendora-encrypted-<timestamp>-<random>.db`. Backups written before a database import are named `sendora-preimport-...`.
- **Automatic backups** are on by default (`backups_enabled`). The maintenance loop runs every ten minutes; it makes the first scheduled backup on a tick after startup and then roughly every 24 hours while the process keeps running. This is not a fixed daily time and not an external backup service.
- **Retention**: after each automatic backup, only the newest **7** `sendora-encrypted-*` backups are kept (`backup_keep`; this includes backups you made by hand; `0` turns pruning off). Pre-import backups and legacy backups are never pruned automatically.
- **Database name**: the database is `sendora.db`. On the first start, Sendora renames an existing `fileshare.db` (with `-wal`, `-shm` and `.pre-import`) once and logs `renamed database fileshare.db to sendora.db`. If both files exist it refuses to start: keep the current one and move the other away. Old plaintext `fileshare-*.db` backups are no longer listed; treat them as sensitive and retire them deliberately.

Built-in backups live inside the data directory. Copy them somewhere else as well; a backup on the same volume does not protect against losing the volume.

## Offline database backup with sendora-db

For a verified encrypted snapshot while Sendora is stopped (for example before an upgrade):

```sh
sendora-db backup \
  -source /srv/sendora/data/sendora.db \
  -destination /srv/sendora-recovery/pre-upgrade.db \
  -key-file /run/secrets/sendora/database.key

sendora-db verify \
  -source /srv/sendora-recovery/pre-upgrade.db \
  -key-file /run/secrets/sendora/database.key
```

- Stop the application first.
- The destination must not exist; the tool never overwrites and leaves the source unchanged.
- The backup uses the same key as the source. Protect the recovery directory and keep the key separately.
- `verify` prints the row counts as JSON when the database is intact.

The Docker image contains the tool as `/usr/local/bin/sendora-db`. Run it in a separate, offline container, never next to a running instance on the same data.

## Full backups

A full recovery point contains the whole data directory plus the things kept outside it.

1. **Stop** every process that uses the data directory and make sure no uploads, downloads or background jobs are running.
2. Take an offline copy of the **entire data directory**, preserving permissions and every SQLite file present. Do **not** copy only `sendora.db` from a live database: committed changes may still be in the write-ahead log.
3. Save the deployment configuration and external secrets (database key, `JWT_SECRET` if set) separately.
4. Keep a protected copy outside the application's own volume.
5. Test the restore on an isolated copy.

## Restoring a full backup

1. Stop the application.
2. Restore the database **together with the matching files**, with the correct service-user ownership (UID 10001 in the container image).
3. Use the original key.
4. Start **only** the restored instance.
5. Check existing accounts, downloads of old single files and ZIPs, branding, and the settings that matter to you.

Startup runs schema migrations and maintenance, so keep an untouched pre-upgrade backup before testing a new version on restored data.

## Importing a database

**Admin → Backups → Import database** replaces the **whole** database with a Sendora backup, from the web interface. It is meant for restoring a built-in backup or moving an instance to a new server.

### Step 1: Check

1. Choose an **encrypted** Sendora backup (`.db`, at most 4 GiB). Unencrypted SQLite files are refused.
2. If the backup was made with a **different key**, enter that key (64 hexadecimal characters) or upload its 32-byte key file. The key is used only for this check and is never stored or logged. The database is re-encrypted with this server's key; the keys that protect the share files and the audit chain are carried over, so files written by 0.3 stay readable once you copy them over (see [Encryption](Encryption#backups-moving-and-keys)).
   A backup made by **0.2** is a 0.2 database: restore it offline and convert it as described in [Upgrading to 0.3.0](#upgrading-to-030) instead of importing it here.
3. Sendora verifies the file completely without touching the live database, and shows a review.

The check refuses a file that:

- fails integrity checks or migrations, or has an incompatible schema,
- comes from a **newer** Sendora version,
- has **no administrator**,
- is not a Sendora database,
- contains virtual tables or generated columns,
- contains a share ID of unknown format,
- has two shares with the same link ID (they would share a storage folder) or duplicate usernames.

The imported file is treated as untrusted input:

- It is inspected without trusting its schema (`trusted_schema` off).
- Triggers, views and extra indexes in it are dropped; only this version's own are recreated.
- Sessions, password-reset and verification codes, pending MFA-reset confirmation links and the signing secret are cleared, so **everyone must sign in again**.
- **This instance's audit log is kept**; the audit log in the backup is not imported. The stop before the import is recorded.
- Address blocks (`ip_bans`) are cleared.
- Unfinished upload sessions in the file are discarded.
- Every file location is rewritten to this server's `DATA_DIR/shares/<share id>/<file name>`.

The review shows the number of users, administrators, shares and files, warnings, and **how many files (in how many shares) the import references that are missing on this server**. The prepared import stays valid for **15 minutes**.

### Step 2: Import

1. Type `IMPORT` and enter your current **local** password (an administrator without one must set a password under their profile first). The import is a critical action: it is recorded in the audit log before it runs and refused if that record cannot be stored.
2. Sendora switches to maintenance mode and writes a **pre-import backup** of the current database (`sendora-preimport-...`, listed under Backups, never pruned automatically). If that backup fails, nothing is changed.
3. It swaps the database, clears upload staging, and **restarts itself** (the process re-executes in place; in Docker the container keeps running).

### After the import

- **Uploaded files are not imported.** Database backups do not contain them. Copy each share's folder into `DATA_DIR/shares/<share id>/` on this server and its downloads work. The review told you how many are missing.
- No accounts from the current database are kept. Everyone, including you, signs in again with accounts from the imported database.
- Login providers and settings come over exactly as they were in the file. Review them if the backup is not your own.
- If the new database fails to open after the swap, the previous database is restored automatically at startup.
- **To undo** a successful import, import the pre-import backup the same way (it uses this server's key).

## Automatic clean-up

Some default maintenance is destructive. Review it before you rely on the data directory as an archive.

| What | When | Setting |
| --- | --- | --- |
| Unfinished upload sessions | older than 24 hours | fixed |
| Files of expired shares | `clean_files_days` after expiry (default 7) | `auto_clean_files` (default on), `clean_files_days` |
| Download history | older than 90 days | fixed |
| Never-confirmed self-registrations | after 48 hours | fixed |
| Audit log records | after the retention period (90–365 days, default 90) | `audit_retention_days` |
| Expired or used MFA-reset requests | automatically | fixed |
| Sessions (refresh tokens) | at sign-out or expiry (at most 30 days) | fixed |

## Offline plaintext-to-SQLCipher migration

Only needed for a database created by an old, unencrypted version. Startup refuses a plaintext database, a wrong or missing key, or an unreadable database, **without converting or replacing anything**. `SENDORA_DB_INITIALIZE=true` is not a migration option; it only creates a new, empty database.

Build `sendora-db` in the same SQLCipher/CGO environment as the server, or use `/usr/local/bin/sendora-db` from the Docker image in an isolated, offline utility container. Never run it against live application storage.

1. **Stop and back up.** Stop the source service, disable automatic restarts, and confirm every process using the database has exited. Keep an untouched full offline backup of the entire data directory, including WAL/SHM files, shared files and deployment secrets. Work on an offline copy, never on the only original.
2. **Create the key.** Create a new key if needed and back it up separately:

   ```sh
   sendora-db keygen -key-file /srv/sendora-keys/database.key
   ```

   Keep the key outside the data volume and the source tree. Export only its **path** as `SENDORA_DB_KEY_FILE`.
3. **Snapshot, export and verify.** Make a verified standalone plaintext rollback snapshot, then a separate encrypted export. Output paths must not exist.

   ```sh
   export SENDORA_DB_KEY_FILE=/srv/sendora-keys/database.key
   sendora-db snapshot-plaintext \
     -source /srv/sendora-offline/sendora.db \
     -destination /srv/sendora-offline/rollback-plaintext.db
   sendora-db migrate \
     -source /srv/sendora-offline/rollback-plaintext.db \
     -destination /srv/sendora-offline/encrypted-export.db
   sendora-db verify -plaintext -source /srv/sendora-offline/rollback-plaintext.db
   sendora-db verify -source /srv/sendora-offline/encrypted-export.db
   ```

   The tool uses SQLCipher's keyed export, checks that schema and content of source and export match, checks database and cipher integrity, and never overwrites output files. It **only exports**: it does not replace the source, swap files or restart the application. The plaintext rollback snapshot is sensitive; protect it like the original backup.
4. **Cut over, still offline.** Use the verified encrypted export as the destination `sendora.db`, with the matching `shares/` directory and correct service-user ownership. **Never** pair the exported database with old `-wal`/`-shm` files. Keep the original database and its sidecar files for rollback instead of overwriting your only copy.
5. **Start and test.** Start exactly one instance with the new key and `SENDORA_DB_INITIALIZE=false`. Test accounts, metadata, downloads of old single files and ZIPs, settings, and recovery from an encrypted backup before retiring the source. Keep the protected plaintext rollback, the full backup and the separate key backup until your retention policy retires them.

## Moving between local and Docker storage

Sendora does not trust the directory recorded for a file in the database. It always looks for a file at:

```
DATA_DIR/shares/<share id>/<file name>
```

using only the file name from the database. So when you move an instance (local to Docker, Docker to Kubernetes, or to a new path), downloads keep working as long as every share folder is copied over intact under the new `shares/` directory.

Steps:

1. **Stop the source instance** and make sure it cannot restart. Never run source and destination against the same directory or database, even briefly.
2. Take a full offline backup and keep it untouched. Work on a copy.
3. Finish or abort pending uploads if possible (unfinished uploads are not worth moving).
4. Copy the **entire data directory**, not only the `.db` file, to the new location (for the supplied Compose file that is `./sendora-data`, mounted at `/data`). Do not bring stale `-wal`/`-shm` files without the database they belong to; copying the whole stopped directory keeps them consistent.
5. Set ownership for the new environment (UID 10001 for the container image).
6. Configure the destination: `DATA_DIR`, the same database key, `APP_URL`, proxy settings (`SENDORA_TRUSTED_PROXIES`) and external secrets.
7. Start **one** destination instance.
8. Test signing in and downloading old single files and ZIPs before retiring the source. Keep the untouched backup and a rollback plan.

Alternatively, create a fresh instance and use [Importing a database](#importing-a-database), then copy the share folders.

Neither changing `DATA_DIR` nor any manifest copies data for you.

## Upgrades

Database migrations run automatically at startup and only add tables or columns. The upgrade from 0.2 to 0.3 additionally needs an offline conversion, see [Upgrading to 0.3.0](#upgrading-to-030). **Rolling back to an older version after an upgrade is not supported** once new columns exist; restore the backup taken before the upgrade instead.

### Before every upgrade

1. Read the [changelog](https://github.com/sendora-app/sendora/blob/main/CHANGELOG.md).
2. Make a verified backup: Admin → Backups (download it), or offline with `sendora-db backup` (see above). For a full recovery point, back up the whole data directory.
3. Make sure you have the database key.

### Docker

1. Pull the new image, pinned to a version rather than `latest`: `docker pull ghcr.io/sendora-app/sendora:<version>`.
2. Stop and remove the old container (the data stays in the volume or bind mount).
3. Start a new container with the same volume, key secret and environment, using the new image tag.
4. Watch the log: `docker logs -f sendora`.

See [Docker-Deployment](Docker-Deployment).

### Docker Compose

The Compose files in [`deploy/compose/`](https://github.com/sendora-app/sendora/blob/main/deploy/compose/README.md) use the published image. Set the new version in `.env` (`SENDORA_VERSION=0.3.0`), then:

```sh
docker compose pull
docker compose up -d
docker compose logs -f
```

The development `docker-compose.yml` in the repository root builds from source: update the source, then `docker compose up -d --build`. Keep `SENDORA_DB_INITIALIZE=false`.

### Kubernetes

1. Change the image to the new version (pin a version or digest, not `latest`) and apply.
2. With the `Recreate` strategy the old pod stops before the new one starts.
3. Watch the start: `kubectl -n sendora rollout status deployment/sendora` and `kubectl -n sendora logs deploy/sendora`.

Since 0.3.0 the example manifests `deploy/kubernetes.yaml` and `deploy/kubernetes-multi-tenant.yaml` no longer contain NetworkPolicies; they are in `deploy/networkpolicy.yaml` and `deploy/networkpolicy-multi-tenant.yaml`, to apply when your CNI enforces NetworkPolicy. Re-applying a manifest does not delete policies an earlier version created. A Helm chart is available in `deploy/helm/sendora` ([`docs/helm.md`](https://github.com/sendora-app/sendora/blob/main/docs/helm.md)).

See [Kubernetes-Deployment](Kubernetes-Deployment).

### From source

Build the new version as described in [Installation-From-Source](Installation-From-Source), stop the old process, replace the binary, and start it again with the same configuration. Since 0.2.0 there is no separate `sendora-db` binary: remove an old one and use `sendora db <command>` or a link `sendora-db` → `sendora`.

### After the upgrade

- Sign in and check the version under Admin → Statistics.
- Test a download of an existing share.
- Some security or session changes can require everyone to sign in again; accounts are not affected.
- New installations get new defaults; an upgraded database keeps its existing values (for example the old 10 GiB storage quota, see [Accounts-and-Authentication](Accounts-and-Authentication#storage-quotas)).

## Upgrading to 0.3.0

Read the [0.3.0 changelog](https://github.com/sendora-app/sendora/blob/main/CHANGELOG.md) and the upgrade notes in [`docs/CHOOSING-A-FLAVOUR.md`](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md#upgrading-from-02-to-03). The image is `ghcr.io/sendora-app/sendora:0.3.0`.

| Topic | What to know |
| --- | --- |
| Mode | Without `SENDORA_FLAVOUR`, 0.3 starts in the mode 0.2 used (single-tenant or multi-tenant). |
| Database | **Breaking:** a database created by 0.2 is refused at start, with a message naming the command, until `sendora-db upgrade-encryption` has converted it offline. |
| Share files | **Breaking:** files written by 0.2 are refused (HTTP 503) until they are re-encrypted under the new `files` key. `sendora-db verify-files` reports them as `legacy-key`. |
| Audit log | The audit chain written by 0.2 is not converted: `audit-verify` reports it as broken from its first record. The records themselves stay. Start a new database if an unbroken chain matters to you. |
| Backups | Backups made before the upgrade are 0.2 databases and need the same conversion after a restore. |
| API clients | `POST /api/auth/mfa/webauthn/finish` requires the `challenge_id` returned by `.../begin` (the web app sends it). |
| License | 0.3.0 is licensed under AGPL-3.0-or-later; releases up to 0.2.0 stay MIT. |
| Cluster | The Cluster flavour (PostgreSQL, several replicas; preview) is not an upgrade target: it starts fresh, see [`docs/cluster/QUICKSTART.md`](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md). |

Steps, with Sendora stopped:

1. **Back up first**: the whole data directory and the key file (see [Full backups](#full-backups)).
2. Install the 0.3.0 image or binary, but do not start the server yet.
3. **Convert the database.** The tool first writes a safety copy next to the database (`<database>.pre-column-encryption-<timestamp>`) and then encrypts the plaintext values in place.

   ```sh
   # single-tenant
   sendora-db upgrade-encryption -source /data/sendora.db -data-dir /data -key-file /run/secrets/database.key

   # multi-tenant: the platform database once, then every tenant (each directory in /data/tenants),
   # all with the master key
   sendora-db upgrade-encryption -platform -data-dir /data -key-file /run/secrets/database.key
   sendora-db upgrade-encryption -source /data/tenants/<id>/sendora.db -data-dir /data/tenants/<id> \
     -key-file /run/secrets/database.key -tenant <id>
   ```

   For a tenant that was imported from a single-tenant installation and still uses that installation's key, add `-legacy-root` (and `-source-key-file <old key>` if the old key differs from the master key).
4. **Re-encrypt the share files** with the same flags (back up the data directory first, the files are rewritten):

   ```sh
   sendora-db files-reencrypt -source /data/sendora.db -data-dir /data -key-file /run/secrets/database.key
   # multi-tenant: per tenant, with -tenant <id> as in step 3
   ```

   Alternatively start the server and let an administrator use **Admin → Keys → Convert legacy files** (`POST /api/admin/keys/reencrypt-files`, needs step-up). `GET /api/admin/keys` shows `legacy_files`, the number of files still waiting.
5. Start the server, check sign-in and downloads of existing shares, then delete the safety copies.

After the upgrade administrators can rotate keys under **Admin → Keys** (see [`docs/ENCRYPTION.md`](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md#rotating-keys)). Keep the key file: it still opens the database and protects every data key.

## Upgrading to 0.2.0

Read the [0.2.0 changelog](https://github.com/sendora-app/sendora/blob/main/CHANGELOG.md). What changes for an existing installation:

| Topic | What to know |
| --- | --- |
| Default behaviour | **Nothing changes.** Files stay in `DATA_DIR/shares/` (backend `local`) and the installation stays single-tenant. Nobody is signed out. |
| Database | Automatic additive migration: `files.storage_id`, `files.object_key` and the tables `storage_locations`, `storage_pending_deletes`, `storage_migrations`. |
| `sendora-db` | Now part of the main binary. The image keeps `/usr/local/bin/sendora-db` (and `/sendora-db`) as links to `/sendora`, so `docker exec ... sendora-db` and Kubernetes Jobs keep working. Outside the image use `sendora db <command>`. |
| Image | 134 MB uncompressed (41.3 MiB compressed), up from 126 MB, because of the storage SDKs. |
| New settings | Object storage (`storage_*`, `backup_remote_enabled`) and multi-tenant variables; all optional. See [Configuration](Configuration#object-storage). |
| Translations | German, French and Spanish are now complete for the whole interface, including the new pages. |

Optional next steps after the upgrade:

| Goal | How |
| --- | --- |
| Move share files to an object store | Configure Admin → Storage, test, save; then *Migrate files* (or `sendora-db storage-migrate`). Allow egress to the provider. See [Storage backends](Storage-Backends). |
| Become a multi-tenant platform | Admin → Multi-tenant (conversion wizard) or offline `sendora-db tenant-import`. Prepare wildcard DNS and TLS first. See [Multi-tenant](Multi-Tenant#conversion-wizard). |

Going back to 0.1.x is only possible with the pre-upgrade backup, and not at all for files already moved to an object store or a converted data directory.

## Backups with object storage and multi-tenancy

| Situation | What a complete recovery point contains |
| --- | --- |
| Single-tenant, `local` backend | The whole `DATA_DIR` plus the key (as above). |
| Single-tenant, object store | `DATA_DIR` (database, local backups, branding) plus the key, **and** the bucket protected by versioning or soft delete. A database restore needs the objects it refers to; `sendora-db verify-files` reports missing objects. Optionally `backup_remote_enabled` keeps database backups next to the files. |
| Multi-tenant | The whole `DATA_DIR` (`platform.db` and every `tenants/<id>/`), taken while stopped or from a consistent snapshot, plus the **master key**, plus each object store in use. |
| One tenant | Its backups are in `tenants/<id>/backups/`, encrypted with the tenant key. Restore offline: stop, replace `tenants/<id>/sendora.db` (check with `sendora-db verify -source <backup> -tenant <id>`), remove `-wal`/`-shm`, start. The in-app database import is disabled for tenants. |

The database key (or master key) is never uploaded to an object store. Keep its protected copy off the host; `sendora-db shamir-split` prints Shamir shares of a key file for offline custody (`shamir-combine` rebuilds it).

A restored backup made by 0.2 must be converted as described in [Upgrading to 0.3.0](#upgrading-to-030), including `files-reencrypt` for files written by 0.2. Backups of the Cluster flavour are PostgreSQL backups; see [`docs/cluster/QUICKSTART.md`](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md).

## Upgrading to 0.1.5

Read the [0.1.5 changelog](https://github.com/sendora-app/sendora/blob/main/CHANGELOG.md). What changes for an existing installation:

- **Everyone must sign in again.** Access, second-step and share-unlock tokens are now signed with separate keys derived from the stored secret, so existing tokens stop working. Recipients of password-protected shares enter the password again. Accounts are not affected.
- **New defaults apply only to new installations.** An upgraded installation keeps its stored `mfa_policy` (new installations: `optional`), and `account_password_max_age_days` starts at **0** (never) when accounts already exist (new installations: 365), so nobody is forced to change their password at the upgrade. Turn it on deliberately; existing passwords then count as set at the upgrade.
- **Raised minimums:** a stored `account_password_min_length` below 8 is raised to 8. The password history (`account_password_history`, default 5) starts empty.
- **Audit log:** the old 24-hour activity log is **dropped** by the migration (export it first if you need it) and replaced by the always-on [audit log](Audit-Log), retention 90 days by default. `logging_enabled`, `log_retention_hours` and their `SENDORA_*` variables are ignored; remove them.
- **Secret files:** Sendora now refuses to start when `JWT_SECRET_FILE`, the SMTP password file or a provider client-secret file is group-writable, world-accessible or owned by another user. Fix the modes (`0400`/`0440`) before upgrading. `JWT_SECRET` needs at least 8 distinct characters; `SENDORA_SETUP_CODE` at least 16 characters.
- **Admin screens:** two-step verification, the account password policy, sessions and audit-log settings moved to **Admin → Security**; the *Logs* tab is now *Audit log*.
- **Image:** Debian 13 "trixie", `sendora healthcheck` replaces wget in the health check. Custom health checks that call `wget` inside the container must change. Images are signed from 0.1.5 ([verify them](Security-Notes#verifying-release-images)).
- **Kubernetes:** the example manifest now enforces Pod Security "restricted" and ships default-deny NetworkPolicies; replace the ingress namespace placeholder before applying it (see [Kubernetes deployment](Kubernetes-Deployment)).
- **Files:** new uploads use encrypted file format v2; files from 0.1.2–0.1.4 stay readable. Optionally check all files with `sendora-db verify-files` (below).
- Administrators can no longer set another user's password; use **Send password reset link**.

## sendora-db command reference

`sendora-db` is the offline database tool. Stop Sendora before using it. `-key-file` defaults to the `SENDORA_DB_KEY_FILE` environment variable.

| Command | Purpose |
| --- | --- |
| `keygen -key-file <path>` | Create a new random 32-byte key file (mode 0600; refuses to overwrite) |
| `backup -source <db> -destination <new> [-key-file]` | Verified encrypted copy with the same key |
| `verify -source <db> [-key-file]` | Check an encrypted database; prints row counts as JSON |
| `verify -plaintext -source <db>` | Check a legacy plaintext database |
| `snapshot-plaintext -source <db> -destination <new>` | Verified standalone copy of a legacy plaintext database |
| `migrate -source <plaintext db> -destination <new> [-key-file]` | Encrypted export of a plaintext database |
| `verify-files -source <db> -data-dir <dir> [-key-file] [-json] [-all] [-names] [-progress]` | Check every stored share file (header, size, file ID, chunk tags, SHA-256) and list orphans; problems only unless `-all`; `-json` writes JSON Lines; exit status non-zero on any problem (see [Encryption](Encryption#verify-it-yourself)) |
| `audit-verify -source <db> [-key-file] [-json]` | Verify the audit-log chain; exit status non-zero on a break (see [Audit log](Audit-Log#tamper-evidence-and-verification)) |
| `mfa-reset -source <db> -user <name> [-key-file]` | Remove all two-step factors and sessions of one user (see [Accounts-and-Authentication](Accounts-and-Authentication#recovery)) |
| `storage-migrate -source <db> -data-dir <dir> [-key-file] [-dry-run] [-tenant <id>]` | Move share files to the configured storage location, verified (0.2.0; see [Storage backends](Storage-Backends#migration)) |
| `tenant-import -data-dir <dir> -key-file <master> -slug <name> [-name] [-source-key-file] [-from <old dir>] [-custom-domain] [-abort]` | Convert or copy a single-tenant installation into a tenant (0.2.0; see [Multi-tenant](Multi-Tenant#tenant-import)) |
| `platform-admin-reset -data-dir <dir> -key-file <master> -user <name> [-mfa] [-password]` | Reset a platform administrator's authenticator and/or password (0.2.0; see [Multi-tenant](Multi-Tenant#recovery)) |
| `upgrade-encryption -source <db> [-data-dir <dir>] [-key-file]` | Convert a 0.2 database to column encryption in place, after a safety copy (0.3.0; see [Upgrading to 0.3.0](#upgrading-to-030)) |
| `upgrade-encryption -platform -data-dir <dir> -key-file <master>` | The same for the platform database of a multi-tenant installation (0.3.0) |
| `files-reencrypt -source <db> -data-dir <dir> [-key-file]` | Re-encrypt stored share files under the active `files` key, including files written by 0.2 (0.3.0) |
| `rotate-key -source <db> -data-dir <dir> [-key-file] -purpose <p>` | Create the next version of a key (`data`, `files`, `index`, `secrets`, `audit-enc`) and run the re-encryption to completion, after a safety copy (0.3.0) |
| `retire-key -source <db> -data-dir <dir> [-key-file] -purpose <p> -version <n>` | Retire a decrypt-only key version that nothing uses any more (0.3.0) |
| `shamir-split -key-file <key> [-threshold 3] [-shares 5]` | Print Shamir shares of a 32-byte key file (0.3.0) |
| `shamir-combine -destination <new file> -shares a,b,c` | Rebuild a key file from enough shares (0.3.0) |
| `kek-generate`, `tenant-unlock`, `cluster-check` | Cluster flavour only: tenant keys and the PostgreSQL prerequisites check (0.3.0; see [`docs/ENCRYPTION.md`](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md#offline-commands) and [`docs/cluster/QUICKSTART.md`](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md)) |

`sendora-db` is the same program as `sendora` since 0.2.0 (`sendora db <command>` works too). In multi-tenant mode, `verify`, `verify-files`, `audit-verify`, `storage-migrate`, `upgrade-encryption`, `files-reencrypt`, `rotate-key` and `retire-key` take `-tenant <id>` (key derived from the master key) and, for an imported tenant, `-legacy-root` (plus `-source-key-file <old key>` when its old key differs from the master key).

Destinations must not exist; the tool never replaces a database.
