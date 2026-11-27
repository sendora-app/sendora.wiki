How to share files with Sendora, collect files from others, and what Sendora guarantees about the integrity of uploads and downloads.

This page is for users and administrators. For the code behind it see [Files-Uploads-and-Downloads](Files-Uploads-and-Downloads). Every administrator setting mentioned here can also be set from the environment; see [Configuration](Configuration).

**Contents**

- [Shares and links](#shares-and-links)
- [Share passwords](#share-passwords)
- [Expiry](#expiry)
- [Download limits](#download-limits)
- [Editing a share](#editing-a-share)
- [Previews and gallery view](#previews-and-gallery-view)
- [QR codes](#qr-codes)
- [Reverse shares and open upload links](#reverse-shares-and-open-upload-links)
- [Audit log](#audit-log)
- [Uploads](#uploads)
- [Downloads](#downloads)
- [Capacity and failure behaviour](#capacity-and-failure-behaviour)
- [Minimum transfer speed](#minimum-transfer-speed)
- [What the checksums do and do not prove](#what-the-checksums-do-and-do-not-prove)

---

## Shares and links

A **share** is a set of one or more files with its own link. To create one:

1. Choose files or a folder (or drag them onto the page).
2. Optionally set a name, a description, a password, an expiry, a download limit, and up to **20 recipient email addresses** with a message and the email language.
3. Upload. When the upload is complete and verified, Sendora shows the link (and a QR code) and emails the recipients, if any.

Limits on text fields: share name 200 characters, description 2,000, message 10,000. Since 0.3.0 share names, descriptions, link IDs, password hashes, file names, paths and checksums and invitation recipients and messages are encrypted per row in the database (see [Encryption](Encryption)). Names may not contain invisible formatting or text-direction override characters (zero-width joiners are allowed).

Your shares are listed under **My shares**, with their download history. Only the uploader can see, edit, extend or delete a share and read its download history. Administrators have no access to other users' shares (there is no "All shares" page since 0.1.2); anyone who has the link (and password, if set) can still open the public share page. If an account is deleted, its shares lose their owner and nobody can manage them; they expire and are cleaned up like any other share.

The share owner receives an email when a share is downloaded (at most one notification per share per minute; further downloads are still counted). See [Email-and-Notifications](Email-and-Notifications).

**Treat a share link like a key.** Anyone who has the link can download, unless the share has a password. Expiry cannot take back a copy that was already downloaded.

## Share passwords

A share can be protected with a password. Distribute the password through a separate channel from the link.

Administrators can set a **share password policy** in Admin → Settings:

| Setting | Key | Default |
| --- | --- | --- |
| Require a password on every share | `require_share_password` | off |
| Minimum length (1–72) | `share_password_min_length` | 8 |
| Require upper-case / lower-case / digit / symbol | `share_password_require_upper`, `_lower`, `_digit`, `_symbol` | off |

- The server enforces the policy when a share is created. Existing shares keep their passwords.
- Guest uploads through an upload invitation are exempt.
- The 72-byte limit of bcrypt always applies.

How a protected share behaves:

- Before the password is entered, visitors see nothing about the share, not even its name (since 0.1.5; the page shows a neutral title). The 410 answer for an expired share has no name either.
- After unlocking, the browser gets a token that is valid for **2 hours** and tied to the current password. It also appears as `?token=` in download and preview links, because browsers cannot send headers for media elements and file downloads. The token never leaves the site (`Referrer-Policy: no-referrer`). If query strings in your reverse proxy's logs matter to you, configure the proxy not to log them.
- Changing or removing the password invalidates links already unlocked in other browsers.
- Wrong share passwords count towards the per-address blocking of repeated failures (see [Security-Notes](Security-Notes#blocking-repeated-failed-sign-ins)). In addition, one client (address, IPv6 /64) is blocked for a share after **10** wrong passwords in 10 minutes, and the whole share only after **50**, so one guessing client cannot lock out the other recipients.
- Unlock tokens are signed with their own key; after the upgrade to 0.1.5 recipients enter the password again.

## Expiry

| Setting | Key | Default |
| --- | --- | --- |
| Default expiry (days, 1–3650) | `default_expiry_time` | 7 |
| Maximum expiry (days, 0–3650; `0` = no maximum) | `max_expiry_time` | 30 |
| Warn the owner before expiry (days) | `expiry_warning_days` | 2 |
| Automatically delete files of expired shares | `auto_clean_files` | on |
| Delete expired files after (days) | `clean_files_days` | 7 |

- A new share uses the default expiry unless the uploader chooses another; a longer value is reduced to the maximum.
- **Change expiry later**: only the owner can set a new absolute expiry date or *never expires* on an existing share, shortening or extending it; an administrator cannot change other users' shares. Non-administrators stay bound by the maximum; *never expires* is only available to them when there is no maximum. (An administrator is exempt from the maximum on their own shares only.)
- The owner can also **expire a share now**.
- An expired share can be reactivated by setting a new expiry, but only while its files still exist. Files already removed by clean-up are not restored.

## Download limits

- A share can allow a limited number of downloads. When the limit is reached, the share is marked expired.
- Raising or removing the limit reactivates a share that expired only because of its limit (not one that expired by date or by hand).
- Shares with a download limit have no previews and no gallery thumbnails, because those would bypass the limit.

## Editing a share

In **My shares → Edit** only the owner can change (administrators cannot open or edit other users' shares):

- name and description,
- download limit,
- the share password: set one on an unprotected share, change it, or remove it (unless the policy requires a password).

**Add and remove files** in an existing share:

- Only the owner can add and remove files, never an administrator.
- Added files use the normal resumable upload and checksum process, count towards the owner's quota, and count towards the maximum share size together with the files already in the share.
- A name that already exists in the share is renamed automatically: `photo.jpg` becomes `photo (2).jpg`.
- The last file of a share cannot be removed; delete the share instead.
- Removing a file frees its storage. Download-history rows for it remain but may show no file name. Downloads already in progress keep their own copy and finish normally.

## Previews and gallery view

**Previews** let visitors view files in the browser without downloading:

| Kind | Formats |
| --- | --- |
| Images | PNG, JPEG, WebP, GIF |
| Video | MP4, WebM |
| Audio | MP3, OGG, WAV |

- The type is chosen by file extension and verified against the content.
- SVG, HTML and PDF are **never** shown inline.
- Preview responses carry a sandboxing Content-Security-Policy.
- Previews are not checksum-verified and do not count as downloads.
- Previews are unavailable for shares with a download limit, and when switched off in Admin → Settings (`allow_preview`, on by default).

**Gallery view**: the public share page can switch between a **List** and a **Grid**. The choice is remembered in the browser. Grid thumbnails are the full-size images from the preview function, loaded lazily (no smaller thumbnails are generated), so they are unavailable when previews are off or the share has a download limit. Test gallery and preview behaviour with the browsers your users have.

The browser tab title shows upload progress during an upload and the share name on a share page.

## QR codes

Share links and open upload links can be shown as a QR code, for example to hand a link to a phone.

- The QR code is generated in the browser by a built-in encoder. No external service or library is involved.
- Links up to **213 bytes** are supported.
- A QR code is just the link in another form: treat it as sensitive as the link itself.

## Reverse shares and open upload links

A **reverse share** lets someone without an account upload files **to you**. It is enabled by default and can be switched off in Admin → Settings (`allow_reverse_shares`). Switching it off also stops invitations that were already sent.

There are two kinds of upload invitation:

| Kind | Who can use it | Limits |
| --- | --- | --- |
| **Personal invitation** | One person; Sendora can email the link to them (with your message, in the chosen language) | One upload |
| **Open upload link** | Anyone who has the link | A maximum number of uploads (1–100) |

Both expire after a number of days you choose (1–30, default 7).

How it works:

1. Create the invitation in Sendora. For a personal invitation, enter the recipient's name, email address and an optional message. For an open link, set the maximum number of uploads; open links do not take an email address.
2. The visitor opens the link and **accepts** it. Accepting is a deliberate button press, so link scanners that only fetch the link cannot use it up.
3. The visitor gets an isolated, single-use guest session and uploads their files.
4. The upload becomes a normal share **owned by you**. Only you get its link (by email and under My shares). The guest never receives the link, so an invitation cannot be used to publish files under your domain.

Details:

- Guest uploads count against **your** storage quota.
- A guest can run only one upload at a time, and cannot set a share password or recipients.
- On an open link, a visitor who accepts but never starts uploading releases the slot after **one hour**. The upload limit is checked again when uploading starts.
- Owners can see how many uploads an open link has received and **revoke** it. Revoking also stops uploads that were accepted but not completed; completed uploads are untouched.
- Expired, unused guest invitations and guest accounts are removed automatically.
- Personal invitations count towards the email limit (100 emails per user per hour).
- **Anyone holding an open link can upload until its limit or expiry.** Share it deliberately.

## Audit log

Since 0.1.5 the activity log is replaced by an always-on, tamper-evident [audit log](Audit-Log), read by administrators (Admin → **Audit log**) and auditors.

For shares this means:

- Share events (created, edited, expiry changed, expired, deleted, downloads, previews, integrity failures) name the share **only by number** (`share#N`), never by name, link ID or file name. Since 0.3.0 the actor, target and detail of every audit record are also encrypted in the database. An administrator can see when shares are created, changed or downloaded and by whom, but not what they are called or what they contain.
- `download_started` is recorded for the first request of a download, at most once per share every 5 minutes. A modified chunk in an encrypted file is recorded as `file_decrypt_failed` (at most once per file per 10 minutes).
- The recipient's IP address is stored in download records and audit records only while `audit_log_ip` is on (default off); the owner's download history never shows addresses.
- A disabled account's share links answer like expired shares.

---

## Uploads

### What gets uploaded when you choose a folder

When you select or drop a **folder**, Sendora skips:

- files whose name starts with a dot, and anything under a folder whose name starts with a dot,
- file names starting with `~` (any extension),
- `*.tmp` and `*.temp` files (any case),
- `Thumbs.db` and `desktop.ini` (any case).

Files you select or drop **individually** are always uploaded, even if their names match these rules. Browsers do not reveal the operating system's "hidden" attribute, so this is filtering by name and path, not detection of every hidden file. `.bak` files and generic `.lock` files are not skipped unless another rule matches.

### How an upload works

1. The browser computes a **SHA-256 checksum** of each file before uploading and sends it as the expected value.
2. Files are sent in **8 MiB chunks**. After a network interruption the browser retries and asks the server where to continue (resumable upload).
3. When all chunks have arrived, the server checks the exact sizes and computes the checksum of the received bytes before publishing the share.
4. On a **checksum mismatch** the server answers HTTP 409 and does **not** publish the share.
5. A second chunk for the same upload while one is still being received gets `409` with `busy: true` and `Retry-After`; the browser waits and retries. A slow chunk no longer blocks other users.

Mutating API requests accept an `Idempotency-Key` header (since 0.3.0; the web app sends one with every such request): a retry of a completed request gets the stored response instead of, for example, creating a share twice. Keys expire after 24 hours.

Resuming works while the page stays open and the selected files are still available to the browser. It is not a persistent upload manager that survives arbitrary page reloads.

API clients may leave out the expected checksums. The server then only records its own baseline checksum, which does not prove that the bytes it received match the client's original file. Files stored by older versions get their baseline on their first integrity-aware download.

### Upload limits

| Limit | Value |
| --- | --- |
| Files per upload | 5,000 |
| Chunk size (server maximum) | 64 MiB (the browser uses 8 MiB) |
| Active uploads per user | 16 (guests: 1) |
| Maximum share size (`max_share_size`) | **2,048 MiB** by default (labelled MB in the interface); `0` = no share-size limit |
| Share size versus download limit | A share larger than the per-download snapshot limit (`SENDORA_VERIFIED_DOWNLOAD_MAX_BYTES`, default 16 GiB) is refused with HTTP 413, because it could never be downloaded |
| Storage quota | The owner's quota, see [Accounts-and-Authentication](Accounts-and-Authentication#storage-quotas) |

The maximum share size is a per-share limit, separate from the user's storage quota (default 10 GB, stored plus reserved bytes). Neither is a bandwidth limit. Since 0.3.0 the interface shows sizes in decimal units (1 KB = 1000 bytes); the `max_share_size` setting itself still counts in units of 1,048,576 bytes.

Unfinished upload sessions older than **24 hours** are removed automatically.

### File and folder names

Upload paths are rejected if they contain:

- Windows drive or alternate-stream prefixes (`C:`, `file:stream`),
- UNC or rooted backslash paths,
- reserved device names (`CON`, `NUL`, ...),
- control characters or characters Windows does not allow,
- a path component ending in a dot or a space,
- invisible formatting or text-direction override characters,
- a path segment longer than 200 bytes,
- the look-alike separators U+2215, U+FF0F and U+FF3C (since 0.1.5),
- a path that would be both a file and a folder (also when appending files to a share).

Relative folder paths with backslashes and Unicode names are supported. Older absolute or `..` paths are turned into relative paths; the result must still be a safe archive path.

## Downloads

### What the server does

1. Before serving, the server copies the file(s) into a private temporary **snapshot** and checks the source bytes against their recorded checksum while copying.
2. A single file is served as that file. A share with several files is served as an **uncompressed ZIP** that keeps the folder structure.
3. The response carries the SHA-256 of the **exact complete response** (the file or the whole ZIP, including ZIP metadata, not just the individual files) in the headers `X-Checksum-SHA256` and `Repr-Digest`.

ZIP creation re-checks every stored path, including those from older versions. If a path is unsafe for an archive, the ZIP is refused with HTTP 409 instead of renaming entries or changing stored records. Downloading an individual file does not involve ZIP paths.

### Verified downloads in the browser

The browser hashes the download as it arrives and reports success only when both the byte count and the checksum match.

| Browser situation | Behaviour |
| --- | --- |
| Supports the File System Access API, secure context (HTTPS) | Written straight to disk; the file is committed only after verification. Cancel or mismatch aborts the write. |
| Other browsers | Kept in memory and saved after verification, up to **128 MiB** |
| Larger files in other browsers | Need a supported browser over HTTPS, or an explicitly chosen **unverified native download** |

The interface never turns a failed verification into a success.

### Native (unverified) download

- Uses the browser's normal saving. The browser does **not** verify it, although the server still prepares and checks its snapshot, with the same size limit.
- Range requests (resume) are supported. They carry the digest of the complete file, so a partial response alone cannot be verified. Browser-verified downloads need a complete HTTP 200 response.

## Capacity and failure behaviour

**Snapshot slots**

- At most **three** downloads are prepared or served at the same time.
- One client address (for IPv6: one /64 prefix) can hold at most **two** of them. A person can download two files at once, but one slow client can never block all downloads.
- A further download waits up to **5 seconds** for a slot and then fails with HTTP 503.
- A slot is held until serving has finished, for at most 2 hours unless the transfer keeps moving. At most 2 snapshots of one share exist at a time; parallel range connections from one client share one snapshot.

**Snapshot size**

- `SENDORA_VERIFIED_DOWNLOAD_MAX_BYTES` limits one snapshot; default **16 GiB**. ZIP overhead counts against the limit.
- With three slots, snapshots can use up to about **48 GiB** of extra disk space at the default, on top of the stored files, upload staging and backups.
- Snapshots cost extra disk I/O, temporary space and preparation time before the download starts. They live in the data directory as `.verified-download-*`, are removed after serving, and leftovers from a crash are removed at the next start.

**Time limits**

- Ordinary API request bodies must arrive within **30 seconds**.
- Upload chunks instead renew a **60-second** read deadline whenever data arrives, so long uploads work but a stalled one does not hang forever.
- File, ZIP and backup downloads renew a **60-second** write deadline per write; a stalled download is ended so its snapshot and slot are released.
- These are transport deadlines, not a fair-use policy. Configure deadlines and limits in your reverse proxy as well (see [Hardening-Guide](Hardening-Guide)).

**Error codes**

| HTTP status | Meaning |
| --- | --- |
| 409 | Source checksum or size mismatch, unsafe ZIP path, or "integrity check failed" (a modified chunk in an encrypted file, also for range, ZIP and preview requests) |
| 416 | Invalid or unsatisfiable `Range` (no slot is taken) |
| 507 | Not enough room in the data directory for the snapshot plus a 64 MiB margin |
| 404 | A file is missing |
| 413 | The download would exceed the snapshot limit |
| 503 | No slot free, storage unavailable or preparation failed, or the file is still encrypted under an old key (a file written by 0.2 that an administrator has not re-encrypted yet, see [Upgrades-and-Backups](Upgrades-and-Backups#upgrading-to-030)) |
| 410 | The share has expired or its download limit is reached |

A failure never results in unchecked bytes being served.

## Minimum transfer speed

Uploads and downloads must average at least **16 KiB/s** (128 kbit/s) after the first **90 seconds**, otherwise the connection is closed. This stops a client that trickles bytes from holding a slot or lock for hours. Any normal connection is far faster. Downloads requested with POST are rate limited like ordinary downloads.

## What the checksums do and do not prove

SHA-256 detects mismatches and accidental corruption between the uploader's browser, the server's disk and the downloader's browser.

It is **not**:

- malware scanning,
- proof of who created a file,
- end-to-end encryption,
- protection against a compromised server that replaces both the file and its checksum,
- proof that the recipient later opened the saved file.

HTTPS remains necessary.
