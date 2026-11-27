Common problems and their causes.

| Symptom | Cause and fix |
|---|---|
| `database missing; explicit initialization required` | New, empty data folder: start once with `SENDORA_DB_INITIALIZE=true` |
| `database key must be a restricted regular file` | Key readable by others or wrong owner: `chmod 0440` (container) or `0600`, owned by you/root. On Windows a key in a Windows folder always shows up as `rwxrwxrwx` in the container: keep the key in a Docker volume ([Installation: Docker](Installation-Docker#windows-powershell)) |
| `database cannot be read with supplied key` | Wrong or missing key for this database. Sendora has not changed the database: put the original key back and start again; never generate a new key for existing data |
| `the database holds plaintext in columns that must be encrypted ...; run: sendora-db upgrade-encryption` | A database created by 0.2, started with 0.3. Stop Sendora, back up, and convert it offline with `sendora-db upgrade-encryption` (multi-tenant: the platform database with `-platform -data-dir <DATA_DIR>`, then every tenant with `-tenant <id>`). See [Upgrading from 0.2 to 0.3](Docker-Deployment#upgrading-from-02-to-03) |
| Downloads of older shares answer 503 after upgrading to 0.3 | Files written by 0.2 are refused until they are re-encrypted: Admin → Keys (convert legacy files), `POST /api/admin/keys/reencrypt-files`, or offline `sendora-db files-reencrypt`. `sendora-db verify-files` lists them as `legacy-key` |
| Audit chain reported broken from the first record after upgrading to 0.3 | Expected: a chain written by 0.2 does not verify under the new `audit-mac` key. The records stay; start a new database if an unbroken chain matters |
| Database refused because its control log or keys do not verify | Sendora does not open a database whose column-encryption control log or keys fail verification, for example after changes outside Sendora. Restore a verified backup ([Encryption](Encryption)) |
| Start stops with an explanation about `SENDORA_FLAVOUR` or `SENDORA_ROLE` | Unknown or contradictory values, for example `SENDORA_FLAVOUR=single` with `SENDORA_MULTI_TENANT=true`, or `SENDORA_ROLE` without `SENDORA_FLAVOUR=cluster`. Changing the flavour of existing data is a migration, not a changed variable |
| `required SQLCipher 4.20.0 engine unavailable` | Built against another SQLite; use the official image or build SQLCipher 4.20.0. With 0.1.3 or older this message could also mean a wrong key (see the row above) |
| Pod `Pending`, PVC `Pending`: "no storage class is set" / "unbound immediate PersistentVolumeClaims" | The cluster has no default StorageClass: set `storageClassName` on the PVC, mark a class as default, or create a matching PersistentVolume ([Kubernetes](Installation-Kubernetes)) |
| No traffic reaches Sendora after applying `deploy/networkpolicy.yaml` | The ingress-controller namespace placeholder was not replaced. The manifests do not apply NetworkPolicies themselves; on a CNI that does not enforce them they are silently ignored |
| `chmod /data: operation not permitted` | Data folder not owned by UID 10001: `chown 10001:10001`, or the init container on local Kubernetes |
| `configuration: SENDORA_…` at start | A configured value is invalid, or a `_FILE` points to a missing file |
| Setup page asks for a code | Read it from the log (`docker logs …`, `kubectl logs …`, look for `setup code`; take the last line, it changes on every restart). Details: [First-run setup code](Accounts-and-Authentication#first-run-setup-code) |
| Sign-in returns 403 "cross-origin request refused" | You open Sendora on another address than `APP_URL`. `localhost`, `127.0.0.1` and `[::1]` (same scheme and port) count as one address when `APP_URL` is a loopback address; any other host must match `APP_URL` exactly |
| Links in emails point to localhost | `APP_URL` is not the public HTTPS address |
| Everybody is rate limited or blocked together | Behind a proxy without `SENDORA_TRUSTED_PROXIES` |
| Locked out after enabling "external login only" | Start with `SENDORA_FORCE_LOCAL_LOGIN=true`, fix the provider, remove the variable |
| Blocked your own address | Admin → Security → Unblock, add your network to the allowlist, or start with `SENDORA_DISABLE_IP_BANS=true` |
| Lost two-step verification | Use a recovery code; an admin can request a reset (the user confirms through a link mailed to their verified address); offline: `sendora-db mfa-reset` |
| `<VARIABLE>: file permissions are too open` or `file is owned by another user` at start | `JWT_SECRET_FILE`, the SMTP password file and provider client-secret files follow the key-file rule: owned by root or the Sendora user, mode `0400` or `0440` |
| `JWT_SECRET` refused at start | It needs at least 32 characters with at least 8 distinct ones |
| Everyone was signed out after upgrading to 0.1.5 | Expected: tokens are signed with new derived keys. Sign in again |
| Administration pages answer 403 "administration is not allowed from this network address" | `admin_ip_allowlist` does not contain your address: restart with `SENDORA_DISABLE_ADMIN_IP_ALLOWLIST=true`, fix the list, remove the variable |
| Critical admin action asks for your password or code again | Step-up re-authentication (`admin_stepup_minutes`, default 5 minutes) |
| Admin action refused with 503 | The audit record written before a critical action could not be stored (disk full or database read-only); check the log and `GET /api/health/ready` |
| Asked to change your password at sign-in | It expired (`account_password_max_age_days`); choose a new one. An administrator can exempt an account under Users |
| Chain status of the audit log shows a break | Records were changed outside Sendora; see [Audit log](Audit-Log#tamper-evidence-and-verification) and verify with `sendora-db audit-verify` |
| Download answers 409 "integrity check failed" | A stored encrypted file was modified or replaced; check with `sendora-db verify-files` ([Encryption](Encryption#verify-it-yourself)) |
| Gmail shows another sender | Gmail replaces From addresses that are not a verified *Send mail as* alias |
| Entra: `AADSTS700016` application not found | Client ID is the Object ID; use the Application (client) ID |
| Entra: redirect URI rejected | Register exactly the callback URL shown in Admin → Login providers (Web platform); Entra accepts `http://` only for `localhost` |
