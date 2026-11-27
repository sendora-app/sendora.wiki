How files get in (resumable chunked uploads, quotas, checksums, invitations) and out (verified snapshots, ZIP, previews), and how paths stay inside the data directory.

See also: [Architecture](Architecture#where-state-lives) · [Request flow](Request-Flow) · [Data model](Data-Model-and-Migrations#tables)

All code is in `internal/app/` unless stated otherwise.

## Upload protocol

```
POST   /api/uploads                     {files:[{name, full_path, size, type, sha256?}], share_id?}  → 201 {id}
GET    /api/uploads/{id}                → {id, files:[{idx, size, received}]}
PATCH  /api/uploads/{id}/files/{idx}    Upload-Offset: <received>   body = next bytes   → {received}
POST   /api/uploads/{id}/complete       {name, description, password, expires_in_days, download_limit,
                                         recipients[], message, email_language}       → 201 {id, long_id, url}
DELETE /api/uploads/{id}                abort
```

All routes need a signed-in user (or an invitation guest). A session belongs to the user who created it (`ownUpload` → 404 otherwise). The browser client is `web/src/uploader.js`.

### 1. Create (`uploads.go` → `createUpload`)

Checks before the transaction:

* 1–5000 files; sizes ≥ 0 without overflow; optional `sha256` must be 64 lower-case hex (`validSHA256`).
* Total ≤ `max_share_size` MB (0 = unlimited) → 413.
* Guests: `allow_reverse_shares` must be on; no `share_id`.

In one transaction (write lock first via `UPDATE users SET quota_bytes=quota_bytes ...`):

| Check | Limit / rule |
|---|---|
| Pending sessions of this user | < 16; guests: none → 429 |
| Guest invitation | exactly one invite, open, unexpired, inviter not a guest; for open links the parent's `max_uploads` is re-checked |
| Append (`share_id`) | share owned by the user, not deleted, folder exists; new total passes `shareTotalProblem` (max share size **and** snapshot limit) |
| Quota | `store.StorageUsageTx(tx, owner)`: stored + reserved ≤ quota and total ≤ available → else 413 "storage quota exceeded" |
| Paths | every file passes the path checks below; within a new share duplicate paths (case-insensitive) get " (2)", " (3)" … (`uniqueSharePath`); a path that is also a folder of another file is refused |

Then `upload_sessions` (with `quota_owner_id`) and `upload_files` rows are inserted, `DATA_DIR/uploads/<id>/` is created, and the transaction commits.

### 2. Chunks (`uploadChunk`)

* One chunk per session at a time (`chunkBusy`): a second chunk while one is in flight → **409** `{busy:true, received}` with `Retry-After: 1`; the web client waits and retries.
* `Upload-Offset` header required (400). It must equal `received` in the DB, otherwise **409** `{error:"offset mismatch", received}` — the client then resumes from `received`.
* The body is first received into `uploads/<id>/<idx>.chunk` **without** holding the stripe lock (since 0.1.5), so a slow chunk no longer blocks other users. At most `min(size-offset, 64 MiB)` per request; more → 413 "chunk exceeds declared size".
* Then `lockStripe(&s.uploadLocks, id)` is taken only for the offset re-check, the copy into `<idx>.part` at the offset and the `upload_files.received` update. Bytes that arrived before a broken connection are still kept.
* Body deadlines: see [Transfer deadlines](#transfer-deadlines-and-minimum-speed).

Resume = `GET /api/uploads/{id}`, then continue each file at `received`.

### 3. Complete (`completeUpload` → `completeUploadWithShareID`)

1. Session with `share_id` → `completeAppend` (`share_files.go`).
2. Validate body: email language, ≤ 20 recipients, text lengths (`validateText`); every file must have `received == size`.
3. Expiry: `expires_in_days ≤ 0` → `default_expiry_time`; capped at `max_expiry_time` (0 = no cap).
4. Owner checks: guests must have an invite reservation; their password and recipients are ignored. Users: `takeMail` for recipients, share password policy (`validateSharePassword`).
5. `claimShareDir` (`share_ids.go`): generate a share ID, check the DB, `os.Mkdir` the folder — **before** the transaction (single connection).
6. For each file: copy (not rename) `<idx>.part` to `shares/<long_id>/<idx>_<name>` (`stageUploadFile`, exact size), hash it (`hashDisk`), compare with the client checksum if one was declared.
7. Transaction: re-check session/owner/invite, insert `shares` and `files`, mark the invite completed, delete the session. Commit.
8. Only then remove `uploads/<id>/`. On any failure before commit the new share folder is removed and the parts stay, so the client can retry.
9. Queue recipient mails (if `emailBaseURL` is trustworthy), notify the inviter for guest uploads. Guests get `{ok:true}` only — never the link.

`files.integrity` is `expected_checksum_verified` when the client sent a SHA-256 that matched, otherwise `server_baseline`.

### Append to an existing share (`share_files.go` → `completeAppend`)

Same staging and hashing, but files are stored as `<8 random hex>_<name>` in the existing folder, paths are made unique against the files already in the share, the size limits are checked again in the transaction, and on failure only the newly staged files are removed. Single files can be removed with `DELETE /api/shares/{id}/files/{fileId}` (`deleteShareFile`); the last file cannot (409).

### Abort and cleanup

`abortUpload` and the maintenance job (sessions older than 24 h) call `removeUploadSession`: delete the folder **first**, then the row, so a failed disk cleanup keeps the quota reserved.

## Quotas and reservations

`internal/store/policy.go`:

* Effective quota: `users.quota_bytes`, or `default_storage_quota_bytes` when `quota_inherits_default=1` (`ResolveQuota`; corrupt values fail closed).
* Usage = stored (sum of `files.size` of shares owned by the user, expired ones included) + reserved (sum of declared `upload_files.size` of sessions whose `quota_owner_id` is the user — the **full** declared size, not just received bytes) (`StorageUsageTx`).
* Guest uploads are charged to the inviter (`quota_owner_id`). Triggers make `quota_owner_id` required and immutable.
* Storage stays charged until disk cleanup succeeded (`removeShareIf`, `removeUploadSession`).

## Checksums

| When | What | Code |
|---|---|---|
| Upload create | Optional client SHA-256 per file stored in `upload_files.sha256` | `createUpload` |
| Complete | Server hashes the staged copy; mismatch with the declared hash → 409 | `hashDisk` |
| Every download | Bytes copied into the snapshot are hashed while copying; must match `files.sha256`; legacy rows without a hash get one on first download | `integrity.go` → `copyVerifiedSource` |
| Response | `Repr-Digest: sha-256=:<base64>:` and `X-Checksum-SHA256` of the whole served file/ZIP | `setDownloadChecksum` |

## Share storage layout and path containment

```
DATA_DIR/shares/<long_id>/<idx>_<name>          new share
DATA_DIR/shares/<long_id>/<random8>_<name>      appended file
DATA_DIR/uploads/<session id>/<idx>.part
```

* **Share IDs** (`share_ids.go` → `generateShareID`): `word-word-word-NNNNNNN-word-NNNNNNN-word` from a built-in list of ≥ 256 words and two 7-digit numbers (≥ 86 bits). Old shares may have 16 hex characters. `store.ValidLongID` (`internal/store/sharepath.go`) accepts exactly these two formats.
* **Never trust `disk_path`.** `store.SharePath(dataDir, longID, diskPath)` uses only the base name of the stored path under `DATA_DIR/shares/<valid long id>/`. `shareFiles` (`shares.go`) applies it to every file; an unsafe record gets an empty path that cannot be opened. Imports rewrite `disk_path` the same way.
* **Folder operations** only via `store.ShareDir`, which refuses invalid IDs (`removeShareIf`, `deleteUser`, `shareDirExists`).
* **Upload folders**: `uploadDir(id)` maps any ID not matching `^[a-f0-9]{16,64}$` to a fixed non-existing `.invalid-session` folder.
* **Upload paths** (`uploads.go`): `validateUploadPath` (no leading `\`, `//`, `: " * ? < > |`, control characters, trailing dot/space, Windows device names, and since 0.1.5 the look-alike separators U+2215, U+FF0F and U+FF3C), `cleanRel` (normalise to a relative path), `validateArchivePath` (must already be canonical), `validateNewPath` (`names.go`: ≤ 1024 bytes, segments ≤ 200 bytes, no invisible format characters such as bidi overrides), `safeName` for the stored base name.
* `openDownloadFile` refuses anything that is not a regular file.

Deleting a share (`removeShareIf`): in the transaction the folder is renamed to `shares/.deleting-<random>` (restored if the commit fails) and removed after the commit; leftovers are removed at startup (`New`).

## Downloads

Public routes (`shares.go`):

| Route | Handler |
|---|---|
| `GET /api/shares/{id}` | `readShare` — metadata; without unlock only `{password_protected}` (no name since 0.1.5); the 410 for an expired share has no name either |
| `POST /api/shares/{id}/unlock` | `unlockShare` — bcrypt check, returns a 2 h share token (signed with the `share-unlock` HKDF subkey) bound to the current password hash (`sharePasswordVersion`). A client (address, IPv6 /64) is blocked after 10 failures in 10 minutes, the whole share only after 50 (`hardening.go`). A share of a disabled owner answers like an expired share. |
| `GET/POST /api/shares/{id}/download` | `downloadShare` — the single file, or a ZIP of all files |
| `GET /api/shares/{id}/download/*` | `downloadShareFile` — one file by `full_path` |
| `GET /api/shares/{id}/preview/*` | `previewShareFile` |

The token is sent as `X-Share-Token` or `?token=` (`shareUnlocked`).

### Verified download snapshots and slots

`integrity.go` → `prepareClientDownload` / `prepareDownload`:

0. An invalid or unsatisfiable `Range` header → 416 before any slot is taken. Requests of one client for the same files **share one snapshot** (reference counted), so download managers with parallel range connections and resumed downloads use one snapshot and one set of slots.
1. **Per share**: at most 2 snapshots of one share at a time (`downloadSlotsPerShare`).
2. **Per client**: at most 2 concurrent snapshots per address (`downloadSlotsPerClient`, key `ipBanKey`), waiting up to 5 s.
3. **Global**: 3 slots (`integritySlots`), waiting up to 5 s → else 503 "verified download preparation busy".
4. Total size must fit `snapshotLimit()` = `SENDORA_VERIFIED_DOWNLOAD_MAX_BYTES` (default 16 GiB) → else 413. `DATA_DIR` must have room for the snapshot plus 64 MiB (`freeDiskSpace`) → else **507** before any temporary file is written.
5. Write a private temp file `DATA_DIR/.verified-download-*`: one file → verified copy; several → ZIP.
6. Only after the complete snapshot verified is anything counted or sent.
7. A snapshot may hold its slots for 2 hours (`slotHoldMax`); after that it is closed only when no reader made progress in the last minute, so transfers that keep moving are not cut off.

Then `reserveDownload` (one transaction): increment `download_count` only if the share is active, unexpired and under its limit (else 410), and reserve a `download_mail_outbox` row if the owner should be notified. `downloadResponse` wraps the writer: the first 200/206 header inserts the `downloads` row and promotes the outbox row to `pending`. If the response never starts, `releaseDownloadMail` deletes the reservation. The snapshot is closed and deleted when the handler returns; the slots are released.

`http.ServeContent` serves the snapshot, so Range requests work. Each request (also each Range request) goes through `reserveDownload` and therefore counts against the download limit. A `download_started` audit record is written only for the first request of a download, at most once per share every 5 minutes (`download_log.go`); shares appear in the audit log only as `share#N`.

A chunk of an encrypted file that fails authentication answers **409** "integrity check failed" (single, range and ZIP downloads and previews) and is recorded as `file_decrypt_failed` (row ID only, at most once per file per 10 minutes, `noteDecryptFailure`).

### ZIP creation

`prepareDownload`: `archive/zip` with `Method: zip.Store` (no compression), entry names = `files.full_path` (re-validated with `validateArchivePath`), fixed modification time 1980-01-01 — the archive is byte-for-byte reproducible and its digest covers the whole archive. File name: `safeName(share name) + ".zip"`, or `share.zip`.

### Previews

`previewShareFile`: no snapshot, no counter, no mail.

* Requires `allow_preview` and a share **without** a download limit (403 otherwise).
* Only `previewTypes`: png, jpg/jpeg, webp, gif, mp4, webm, mp3, ogg, wav — never SVG, HTML or PDF.
* The first 512 bytes must match the type's magic number (`previewSniffOK`) → else 415 (409 when the first chunk of an encrypted file fails authentication).
* Headers: real image/media type, `Content-Disposition: inline`, `nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, `no-store`.
* Recorded in the audit log at most once per share every few minutes and only for the first Range request (`preview_log.go`).

## Transfer deadlines and minimum speed

`transfer_deadlines.go`:

| Direction | Mechanism |
|---|---|
| Upload chunk body | `security` wraps `PATCH /api/uploads/*` bodies in `idleRequestBody`: read deadline renewed to 60 s (`transferTimeout`) on every `Read`. |
| Download / preview | `idleResponseWriter`: write deadline renewed to 60 s on every `Write`; no `ReadFrom`, so `io.Copy` goes through `Write` in chunks and a moving transfer has no total time cap. |
| Minimum speed | `rateGuard`: after a 90 s grace (`transferMinGrace`), the average must stay ≥ 16 KiB/s (`transferMinRate`), otherwise `errTransferTooSlow` ends the transfer. |
| Other request bodies | Fixed 30 s read deadline for the whole body (`security`). |

This keeps slow or stalled clients from holding upload locks or the three snapshot slots.

## Guest uploads via invitations

`reverse.go`; the user feature is called "reverse shares" (`allow_reverse_shares`).

| Kind | Create (`createInvite`) | Accept (`acceptInvite`, public `POST /api/reverse-shares/accept {token}`) |
|---|---|---|
| Email / single link | Optional recipient email (mail via `tpl_reverse_invite`, counts against `takeMail`), 1–30 days (default 7). | First accept creates a guest user `guest-<hex>` and stores it in `guest_user_id`; later accepts reuse it until the invite is completed. |
| Open link (`open:true`) | No email; `max_uploads` 1–100. | Each accept creates a fresh guest **and** a single-use child invite (`parent_id`), valid 24 h or until the parent expires. A slot is taken by a completed upload, an upload in progress, or an accept from the last hour. |

The accept answers like a login (refresh cookie + access token, `issueSession`). Guest sessions are restricted by the `auth` middleware to `GET /api/users/me` and `/api/uploads...`, and only while their invite is open. A guest may have one upload session; completing it marks the invite completed, creates a share **owned by the inviter**, and mails the inviter (`notifyInviteCompleted`, template `reverse_completed`). Turning `allow_reverse_shares` off also blocks invitations already sent (`createUpload`, `completeUpload`, `acceptInvite`).

Expired, unused child invites of open links and their guests are removed by `maintain`.

## Encryption of stored files

Since 0.1.2 `stageUploadFile` (`uploads.go`) encrypts a finished upload while it moves from the `.part` file to `DATA_DIR/shares/<share id>/`. It uses `internal/filecrypt`: 64 KiB chunks sealed with AES-256-GCM, a per-file key from HKDF-SHA256 (master key derived from the database key, random 32-byte salt in the file header), the chunk index as nonce. The SHA-256 of the plaintext is computed in the same pass, so there is no second read. The `files.enc` column marks encrypted files; files from before 0.1.2 stay plain.

**File format v2 (0.1.5).** New files carry a random 16-byte file ID in the header (53 bytes instead of 37). The ID is stored in `files.enc_id` and is part of every chunk's additional data (`last-chunk flag || fileID`), so ciphertext copied or renamed over another file, even of equal size, is refused (id mismatch). v1 files (0.1.2–0.1.4, empty `enc_id`) stay readable. An empty file's single chunk is authenticated when opened. An encrypted store refuses uploads when the file key is missing instead of writing plaintext, and a partly written destination is removed on failure. Specification and test vectors: [`docs/FILE-FORMAT.md`](https://github.com/sendora-app/sendora/blob/main/docs/FILE-FORMAT.md). `sendora-db verify-files` checks every stored file offline ([Data model](Data-Model-and-Migrations#the-offline-tool-sendora-db)).

`openStoredFile` (`shares.go`) returns a seekable plaintext reader, so `http.ServeContent`, Range requests, previews and the verified-download snapshots work unchanged. Modified, reordered or truncated files fail authentication and the download is refused with an integrity error. The unencrypted store used by tests (no key) keeps writing plain files.

See [Encryption](Encryption) for the operator view.
