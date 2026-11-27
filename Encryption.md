# Encryption

Sendora encrypts data at rest in two layers: the database and the shared files. Both use one external key that you provide; the key is never stored in the data directory.

| What | How | Since |
|---|---|---|
| Database (accounts, share metadata, settings, secrets, logs) | SQLCipher 4.20.0, AES-256-CBC with HMAC-SHA512 per page | first release |
| Database backups | Same SQLCipher format, same key | first release |
| Shared files | Chunked AES-256-GCM, separate key per file, derived from the database key; format v2 (file bound to its database row) | 0.1.2 (v2: 0.1.5) |
| Shared files in an object store (S3, Azure Blob, GCS) | The same encrypted format, encrypted **before** upload; random object names (`files/<32 hex>`). See [Storage backends](Storage-Backends) | 0.2.0 |
| Tenant databases (multi-tenant mode) | SQLCipher with a per-tenant key derived from the master key (HKDF-SHA256); file keys follow from it. See [Multi-tenant](Multi-Tenant#key-derivation) | 0.2.0 |
| Upload staging, temporary download snapshots, branding images, files uploaded before 0.1.2 | Not encrypted | |

Not covered by Sendora: [end-to-end encryption](#what-this-protects-and-what-it-does-not). The server holds the key.

## The key

`SENDORA_DB_KEY_FILE` points to a file with exactly **32 random bytes** (for example `head -c 32 /dev/urandom > db.key`). The file must be a regular file, not world-accessible or group-writable, and owned by root or the user running Sendora. The key is never logged and never written into a connection string.

- **Generate it randomly.** The key is used as it is, as an encryption key, and not stretched like a password. Sendora checks the length (32 bytes) but cannot tell a random key from a weak one, so never type one in or reuse a password.
- **Keep it apart from the data.** A copy of the data volume together with the key file is a copy of everything. In Docker use a secret, in Kubernetes a `Secret` mounted read-only.
- **Keep a backup of it** somewhere safe, away from the host: without it neither the database nor the stored files can be recovered, and nobody can help you recover them.
- **Wrong key?** With a wrong or missing key Sendora stops with `database cannot be read with supplied key` (0.1.3 and older reported `required SQLCipher 4.20.0 engine unavailable`) and never touches the database: it is only opened read-only to test the key. Putting the right key back is enough.
- **Do not change it.** There is no key-rotation tool yet; a different key makes existing encrypted files unreadable (see [Backups, moving and keys](#backups-moving-and-keys)).

## Database: SQLCipher 4.20.0

The whole database file is encrypted with SQLCipher. The parameters are the SQLCipher 4 defaults, and Sendora's tests check them against the running engine:

| Setting | Value |
|---|---|
| Cipher | AES-256-CBC, random IV per page |
| Page integrity | HMAC-SHA512 on every page (a modified page is detected) |
| Page size | 4096 bytes |
| Key | the 32 byte key file, used directly as a raw key (no key derivation; it is not a password) |
| Salt | random per database file, stored in its first 16 bytes; the file has no readable header |
| Crypto library | OpenSSL |

The file is therefore not recognisable as an SQLite database. This includes accounts, password hashes, MFA secrets, share metadata, settings (SMTP password, OIDC client secrets) and the event log. Sendora refuses to start if the SQLCipher engine is missing and never falls back to plain SQLite, and it refuses to overwrite an existing plaintext, empty or unreadable database. Backups made in the admin interface are encrypted with the same key.

## Shared files: chunked AES-256-GCM

Files stored for a share are encrypted too, in a way that adds almost no cost to an upload:

- During an upload the chunks are collected as before. When the upload is finished, the file is encrypted **while it is copied to its final place**, so there is no extra pass over the data. The SHA-256 integrity check is computed in that same pass.
- Each file gets its own random key, derived (HKDF-SHA256) from a master key that is itself derived from the database key and a random per-file salt.
- Data is split in 64 KiB chunks, each sealed with AES-256-GCM using hardware AES where the CPU has it. Every chunk is authenticated, and the position of the chunk and "this is the last chunk" are part of the authentication, so modified, reordered or truncated files are detected and refused.
- Downloads and previews are decrypted on the fly. Seeking still works, so video/audio scrubbing and resumed downloads keep working.

### What this protects, and what it does not

Protects against: someone who gets a copy of the data volume, a disk, a snapshot or a backup, but not the key.

Does not protect against: someone who can read the key file or the running process, or a compromised administrator account.

Short-lived plaintext exists on the server by design:

- upload chunks in the upload folder until the upload is completed;
- the temporary snapshot made while preparing a verified download or ZIP (deleted right after use).

## How it works in detail

### Keys

```
SENDORA_DB_KEY_FILE            32 random bytes, read once at start-up
  |
  +-- as is --------------------------> SQLCipher raw key: the database file
  |
  +-- HKDF-SHA256, info "sendora share file encryption v1"
        |
        file master key              32 bytes, kept in memory only, never stored
          |
          +-- per file: HKDF-SHA256(master, salt = the file's own 32 random bytes,
                                    info "sendora share file key")
                |
                file key             used only for this one file (AES-256-GCM)
```

Because every file has its own random salt, every file has its own key. Compromising or guessing one file key says nothing about the others, and the same key never encrypts two files, so the nonces below can never repeat across files.

### The stored file

An encrypted share file on disk looks like this (format **version 2**, written since 0.1.5):

| Bytes | Content |
|---|---|
| 0-3 | Magic `SNDF` |
| 4 | Format version (`2`) |
| 5-36 | Random salt for this file (32 bytes) |
| 37-52 | Random file ID (16 bytes), also stored in the database (`files.enc_id`) |
| 53 and on | Chunks, one after the other |

Files written by 0.1.2 to 0.1.4 use **format version 1**: the same layout without the file ID (header 37 bytes). They stay readable; new files are always version 2.

Each chunk holds up to **65,536 bytes** of file data followed by a **16-byte** GCM authentication tag. Only the last chunk may be shorter, and an empty file is a single empty chunk (which is authenticated like any other since 0.1.5). The stored size is therefore always `53 + file size + 16 x number of chunks` (37 for version 1), which Sendora checks against the size recorded in the database before it opens a file.

The normative specification, with test vectors and an independent Python check, is [`docs/FILE-FORMAT.md`](https://github.com/sendora-app/sendora/blob/main/docs/FILE-FORMAT.md).

Every chunk is sealed with AES-256-GCM:

- **Nonce** (12 bytes): four zero bytes followed by the chunk number as a big-endian 64-bit integer.
- **Additional authenticated data**: one byte, `1` for the last chunk and `0` for every other chunk, followed (version 2) by the 16-byte file ID.

This makes the file tamper-evident as a whole, not only per chunk. Changing any byte fails that chunk's tag. Swapping or reordering chunks fails because the chunk number is part of the nonce. Cutting off the end fails because the new last chunk was sealed as "not last". Appending data fails because the old last chunk was sealed as "last". A file made with another key fails every tag. And because every chunk carries the file ID, a file whose header ID differs from its database row is refused: ciphertext copied or renamed over another file (even one of the same size) is no longer accepted.

### Writing: what happens at upload

1. While you upload, the data arrives in resumable pieces and is collected as plain `.part` files in the upload folder. This stays plain on purpose: it must support resuming at any offset, and it is short-lived.
2. When the upload is completed, Sendora makes **one pass** over each `.part` file. It reads 64 KiB at a time (looking one chunk ahead to know which chunk is the last), seals the chunk, and writes it through a 256 KiB buffer into the final file in the share's folder. The final file is created exclusively (it must not exist yet) with mode `0600`.
3. In the same pass the **SHA-256 of the plain data** is computed. It is compared with the checksum your browser calculated before uploading, and stored in the database for later download checks.
4. The database row for the file records `enc = 1`, the file ID (`enc_id`), the plain size and the plain SHA-256. If the file key is missing, the upload is refused instead of being stored in plain text, and a partly written file is removed. The `.part` files are removed once the share has been committed.

This is why adding a file is not a heavy step: there is no extra read or write compared to before. The work added is AES-GCM, which uses the processor's AES instructions on current CPUs and runs at gigabytes per second, far faster than the disk or the network.

### Reading: what happens at download and preview

1. For an encrypted file Sendora opens the file, checks the stored size against the database, reads the header and derives the file key.
2. A reader presents the file as plain, seekable data. When a part of the file is asked for (a normal download, an HTTP `Range` request, a video scrub, a resumed download), only the chunks that contain those bytes are read and decrypted, one at a time. Seeking to the middle of a 4 GB video costs one 64 KiB chunk, not the whole file.
3. If a tag does not verify, the read fails and the download is answered with **409 "integrity check failed"** (single, range and ZIP downloads and previews), recorded in the [audit log](Audit-Log) as `file_decrypt_failed` (at most once per file per 10 minutes). Sendora never serves data that failed authentication.
4. Verified downloads and ZIP downloads decrypt while copying into a temporary snapshot, and compare the plain SHA-256 with the stored value before anything is sent. The snapshot is plain, lives in the data directory only for the duration of the download and is deleted afterwards.

### What stays visible

- The file name is part of the name on disk: `<number>_<original name>` for files of the first upload, `<random prefix>_<original name>` for files added to the share later. The folder name is the share's link ID. File names and the share structure are also in the database, which is encrypted separately.
- The stored size reveals the plain size to within a few bytes. There is no padding.
- Modification times and the number of files in a share are visible to anyone who can read the volume.

### What is not covered

- Files uploaded before version 0.1.2 stay as they are (`enc = 0`) until they expire or are removed.
- The `.part` files during an upload and the temporary download snapshots are plain.
- Branding and background images are plain.
- There is no per-user key and no end-to-end encryption: the server holds the key, so whoever controls the running server or the key file can read the files.

## Verify it yourself

You do not have to trust this page. On the server (or in the volume):

```sh
# Shared files: an encrypted file starts with "SNDF" and a version byte, then random bytes.
head -c 16 data/shares/<share id>/<file> | xxd

# The database: it must NOT start with "SQLite format 3".
head -c 16 data/sendora.db | xxd

# A readable document or image shows its normal signature instead (PK for docx/xlsx, PNG, %PDF ...).
# Files uploaded before 0.1.2 still show it; new uploads must not.

# Full check of the database with the offline tool (see Upgrades and backups):
sendora-db verify -source data/sendora.db -key-file /path/to/db.key

# Full check of every stored share file (header, size, file ID, every chunk tag, SHA-256)
# and a list of orphan files; since 0.1.5:
sendora-db verify-files -source data/sendora.db -key-file /path/to/db.key -data-dir data
```

`verify-files` prints only problems by default (`-all` lists every row), `-json` writes JSON Lines (one object per row, then a summary), and it prints no keys, plaintext or names unless `-names` is given. Its exit status is non-zero on any problem. At startup Sendora logs the key fingerprint and format, for example `file encryption active fp=... format=2 sqlcipher=...`.

A share file that opens with a normal signature is either from before 0.1.2 or, if it is new, a bug: please [report it](https://github.com/sendora-app/sendora/security/policy).

## How this is tested

The behaviour described here is covered by automated tests that run on every change (`go test ./...`):

| Test | What it checks |
|---|---|
| `internal/filecrypt` | Test vectors (`testdata/vectors.json`, regenerated independently by `docs/tools/verify_vectors.py`), fuzz and property tests for the reader. Round trip for sizes around the chunk boundaries (0, 1, 65535, 65536, 65537 bytes and more), seeking, wrong key, modified byte, truncation and a wrong recorded size are all refused, and two encryptions of the same data differ. |
| `internal/app` encryption tests | With the real encrypted store: new uploads are ciphertext on disk (header, size, mode `0600`, no plaintext), the database records `enc`, the plain size and the plain SHA-256; downloads, `Range` requests, ZIP downloads and previews return the exact original bytes; appended files are encrypted; a flipped bit, a truncated or extended file, a removed header or a plain file swapped in is never served; files from before 0.1.2 still download; no upload part or download snapshot is left behind. |
| `internal/store` | The database parameters in the table above are asserted against the engine; the database has no plain header, shows none of its content, is not opened with a missing or wrong key, and is never initialised or overwritten silently. Backups are encrypted and verified. |

An independent review has not been done: see [Security notes](Security-Notes). The cryptography itself is not custom: AES-256-GCM, HKDF-SHA256 and SHA-256 come from the Go standard library, and the database engine is SQLCipher with OpenSSL. What is Sendora's own is how they are combined (the file format above), so that is the part a reviewer should look at first.

## Backups, moving and keys

Database backups do not contain the share files, and the files are encrypted with a key derived from the database key. To restore or move an instance, copy the share folders **and keep the same `SENDORA_DB_KEY_FILE`**. The database import re-encrypts the database with the key of the server it runs on, but it cannot re-encrypt the files: if you import into a server with a different key, files uploaded since 0.1.2 become unreadable (older plain files are not affected). Rotating the key has the same effect.

## Existing installations

Files uploaded before 0.1.2 stay readable and are not changed. Only new uploads are encrypted. The database records per file whether it is encrypted, so old and new files can live side by side.

## Notes for operators

- Changing the key makes existing encrypted files unreadable. Do not rotate it without a migration (there is no tool for that yet).
- The file key follows the database key; there is no separate file-key setting.
- Administrators cannot open other users' shares from the interface, but anyone with access to the host and the key can read the data.
- Branding images (logo, favicon, backgrounds) are not encrypted.
- Encrypted files cannot be read by a version without file encryption. After the first encrypted upload, going back to such a version means restoring a backup.
