How Sendora sends email: SMTP setup, public registration, mail limits, the welcome email, editable templates in several languages, and what download notifications really mean.

- [Overview: which emails Sendora sends](#overview-which-emails-sendora-sends)
- [SMTP setup](#smtp-setup)
- [Public registration](#public-registration)
- [Mail limits](#mail-limits)
- [Welcome email for new users](#welcome-email-for-new-users)
- [Email templates and languages](#email-templates-and-languages)
- [Download, translate offline and import JSON](#download-translate-offline-and-import-json)
- [Which language a recipient gets](#which-language-a-recipient-gets)
- [Download notification semantics](#download-notification-semantics)
- [API reference](#api-reference)

## Overview: which emails Sendora sends

There are seventeen editable mail events plus a fixed test email (nine of them were added in 0.1.5 for account security):

| Event key | Screen name | Sent to | When |
|---|---|---|---|
| `share_created` | File delivery | Each recipient entered on a new share | A share is created with recipients |
| `share_downloaded` | Download starts | Share owner | A download of the owner's share starts (at most one mail per share per minute) |
| `share_expiring` | Expiry warning | Share owner | `expiry_warning_days` before expiry, once per share |
| `password_reset` | Password reset | The account | "Forgot password" (link valid 1 hour) |
| `verify_email` | Verification | The account | Public registration or email change (eight-digit code since 0.1.5, valid 30 minutes) |
| `reverse_invite` | Upload invitation | Invited guest | An upload invitation is sent by email |
| `reverse_completed` | Completed invited upload | Inviter | A guest finished an invited upload |
| `welcome` | Welcome email | New user | An administrator creates a user and ticks *Send welcome email* |
| `admin_password_reset` | Password reset link requested by an administrator | The account (verified address) | An administrator chooses *Send password reset link* / *Force reset*; one-time link the administrator never sees |
| `account_email_changed_notice` | Email address changed by an administrator (sent to the old address) | The **previous** address | An administrator changed the account's email address |
| `mfa_reset_requested` | Two-step verification reset: confirmation link | The account (verified address) | An administrator requests an MFA reset; 24-hour, single-use confirmation link |
| `mfa_reset_done` | Two-step verification reset: completed | The account | The user confirmed the MFA reset |
| `password_changed` | Password changed (to the user) | The account (verified address) | The password was changed, also through a reset link |
| `mfa_factor_changed` | Two-step verification method added or removed (to the user) | The account (verified address) | A second factor was added or removed |
| `recovery_codes_regenerated` | Recovery codes regenerated (to the user) | The account (verified address) | New recovery codes were generated |
| `new_signin` | Sign-in from a new browser or network (to the user) | The account (verified address) | Sign-in from a browser family and network not seen in the last 30 days (`notify_new_signin`, on by default) |
| `password_expiry_warning` | Password expires soon (to the user, 7 days before) | The account (verified address) | 7 days before a local password expires (`account_password_max_age_days`), once |
| — | Test email | The signed-in administrator | *Send test email to me* in Admin → Settings (not editable; sent in the administrator's own language) |

All mail is plain text (UTF-8, quoted-printable). Each message carries a `Message-ID` on the sender's domain and `Auto-Submitted: auto-generated`, which helps with spam filters.

**Links in email need a public URL.** Emails containing links (shares, invitations, password reset, welcome, expiry warnings) are only built from the configured public URL: `APP_URL` or the `application_url` setting, which must be `https://` (plain `http://` only for `localhost`/loopback). Without one, such emails are skipped rather than sent with an untrustworthy link. Set `APP_URL` first; see [Configuration](Configuration#server-environment-variables). In [multi-tenant mode](Multi-Tenant) `APP_URL` is ignored: links use the organisation's primary domain.

## SMTP setup

SMTP is configured under **Admin → Settings → Email (SMTP)**, or through `SENDORA_SMTP_*` variables (then the fields are read-only; see [Configuration](Configuration#smtp)). In multi-tenant mode each organisation configures its own SMTP server; an organisation without one uses the platform's default SMTP server (`SENDORA_PLATFORM_SMTP_*` or the platform console), see [Multi-tenant](Multi-Tenant#configuration).

1. **Host and port.** Enter the server your provider gives you. Default port: **587**.
2. **Security mode.** Use the mode your provider specifies:

   | Mode | Meaning | Typical port |
   |---|---|---|
   | `starttls` (default) | Plain connection that **must** upgrade to TLS; fails if the upgrade fails | 587 |
   | `tls` | Implicit TLS from the first byte | 465 |
   | `none` | No encryption. Only for an intentionally trusted mail transport (for example a relay on the same host), never across an untrusted network | 25 |

   TLS 1.2 or newer is required and the server certificate is verified against the host name.
3. **Username and password.** Used only to sign in to the SMTP server. Leave the username empty for a relay without authentication. Leaving the password field blank when saving **keeps** the stored password.
4. **From address.** The sender of every message, for example `Sendora <files@example.com>`. If empty, the SMTP username is used as sender (it must then be a valid address).
5. **Reply-To address (optional).** One address, optionally with a name. It is added to every message, so replies go there instead of to the From address. Leave empty to reply to the sender.
6. Click **Save**, then **Send test email to me** (it saves first). The test goes to the email address on your own profile.

### From address versus SMTP user

- The **From address** is what recipients see; the **SMTP username** is only the login. They may differ.
- **Gmail / Google Workspace:** Gmail only accepts a From address that is the account itself or a verified *Send mail as* alias of that account. Any other From address is silently replaced with the account address. Use an app password for the SMTP password, `smtp.gmail.com`, port 587 with `starttls` (or 465 with `tls`).
- Configure **SPF, DKIM and DMARC** for the sender domain as appropriate, or messages may land in spam.

### SMTP password protection

- The stored SMTP password is only ever sent to the server it was entered for. Changing the SMTP **server, port, user or security mode** in the screen requires typing the password again.
- The same applies to a login provider's client secret when its type, client ID or issuer changes.
- The password is never returned by the API; the screen only shows that one is set.

### Test email errors

*Send test email to me* reports only a short reason:

- could not connect to the SMTP server (check server and port),
- SMTP sign-in failed (check username and password),
- secure connection failed (check security mode and port),
- or a generic failure.

The technical details are only in the server log, so the button cannot be used to probe internal hosts.

> Passing the configuration check or the test does not prove that every message is delivered. Check your relay's delivery reports and spam filters, and monitor the server log, not only HTTP health.

## Public registration

**Allow self registration** in Admin → Settings is **off by default**. When enabled, visitors can create their own account.

### Requirements

The *Create account* option only appears when **all** of these hold:

- *Allow self registration* is on,
- local sign-in is enabled (`local_login_enabled`, or `SENDORA_FORCE_LOCAL_LOGIN=true`),
- SMTP is configured (host, valid port, valid sender, valid security mode).

If SMTP is missing or invalid at the moment of sign-up, the request fails with HTTP 503. The admin screen warns when self registration is on but SMTP is not configured.

### How sign-up works

1. The visitor enters a username, a valid email address and a password. The password must satisfy the [account password policy](Configuration#accounts-and-registration) (default: at least 8 characters, at most 72 bytes).
2. If `registration_email_domains` is set, the address must be in one of those exact domains (subdomains are not included).
3. Sendora emails an **eight-digit code**. Public sign-up **always** requires email verification, regardless of the legacy `require_email_verification` setting.
4. The new user must enter the code before they can sign in. Codes expire after **30 minutes**. Verification attempts are limited (5 per 30 minutes) and a new code can be requested at most once per minute.
5. Registrations that are never verified are deleted automatically after **48 hours**, so they cannot squat on usernames or addresses.

Privacy: a username that is already taken is reported (usernames are visible to share recipients anyway). An email address that already has an account gets the same answer as a successful registration, so sign-up cannot be used to find out who has an account.

### Usernames are not case-sensitive

`Admin`, `admin` and `ADMIN` are the same account for signing in and for uniqueness; the capitalisation typed at creation is kept for display. Since 0.3.0 user names and email addresses are found through keyed blind indexes over the Unicode-normalised, case-folded value, so matching is case-insensitive for every alphabet, not only A–Z.

### Before you open registration

- Configure a canonical HTTPS `APP_URL`.
- Send a real test email and confirm delivery through your relay and spam filters.
- Configure SPF/DKIM/DMARC for the sender domain.
- Review registration and invitation policies.

Local first-run setup and accounts created by administrators do not depend on public sign-up or SMTP. Password reset links expire after **one hour** and require a trusted application URL.

### What public access means

- **Public share links** allow unauthenticated downloads, limited by the share's password, expiry and download limit. They are **bearer links**: anyone who receives an unprotected link can download its files. Use share passwords and expiry where appropriate.
- They are not anonymous upload access. **Guest uploads require an upload invitation** (reverse share).
- New share links use a readable, cryptographically random identifier: five English words and two seven-digit number blocks, for example `/share/tiger-bike-chest-3485217-river-2765290-cloud`. This gives at least 86 bits of randomness; the words never come from the file name, username or share title. Older hexadecimal share links and stored file paths keep working unchanged.

More in [Sharing and Transfers](Sharing-and-Transfers) and [Accounts and Authentication](Accounts-and-Authentication).

## Mail limits

To stop accounts (including self-registered ones) from turning your mail domain into a spam relay, user-triggered mail is limited per hour:

| Limit | Value |
|---|---|
| Per signed-in user | **100** recipient emails per hour |
| Whole instance | **500** recipient emails per hour |

- These limits count share notifications (one per recipient), email upload invitations and welcome emails (charged to the administrator who creates the user).
- Over the limit, creating the share or invitation is refused with HTTP 429 and `Retry-After: 3600`; a welcome email is skipped with a message.
- Download notifications are limited separately: at most **one per share per minute**.
- Share notifications, invitations, verification codes and expiry warnings go through a small in-memory queue (not persistent, no retries). If that queue is full, a message is dropped and a line is written to the log. Password reset and welcome emails are sent directly.

## Welcome email for new users

When an administrator creates a user (**Admin → Users → New user**) with an email address, the form offers **Send welcome email**. It is on by default when outgoing email works.

**What the email contains:**

- the **username**,
- the **sign-in link**,
- a **one-time link to choose their own password**, valid for **7 days**.

It **never** contains the password the administrator typed. That password keeps working until the user picks their own.

**What happens:**

- The user is **always created**, even when the email cannot be sent. The screen then says why: the account cannot receive a welcome email, no email address, local sign-in disabled, SMTP not configured, public URL (`APP_URL`) not set, hourly sending limit reached, or delivery failed.
- **Resend welcome email** in the user's edit form creates a fresh link and invalidates earlier unused welcome links.
- Using the link:
  - verifies the email address (the mailbox owner received it),
  - clears "must change password",
  - signs out the user's other sessions,
  - applies the account password policy to the new password.
- Links are built only from the configured public URL (`APP_URL` / `application_url`) or a loopback host, never from the request's `Host` header. On a public deployment, set `APP_URL` first.
- The mail is sent in the new user's email language and counts against the creating administrator's hourly limit.
- The text is the editable template event **Welcome**, with variables `ApplicationName`, `RecipientName`, `Username`, `LoginURL`, `SetPasswordURL`, `ExpiresDays`.
- Links and message contents are never logged; the audit log only records `welcome=sent|skipped|failed`. Resending the welcome email needs a verified address.

## Email templates and languages

Email texts are managed under **Admin → Email templates**. This is one shared, administrator-managed configuration: there are no personal templates and no automatic machine translation.

### Built-in languages

**English (`en`, default), Dutch (`nl`), German (`de`), French (`fr`) and Spanish (`es`).**

- All seventeen events ship with a translated subject and body in all five languages.
- An automated test checks that no event or language is missing and that translations use the same variables as the English text.
- Upgrades only **add** missing templates; templates an administrator has changed are never overwritten.

Ready-made email files for more languages (Italian, Portuguese (Brazil), Polish, Japanese, Frisian, Esperanto and two fun ones) are available, see [Translations](Translations).

### Template variables

Templates are plain text with simple `{{.Variable}}` placeholders. Allowed variables:

| Variable | Filled in for |
|---|---|
| `ApplicationName` | every event (the `application_name` setting) |
| `RecipientName` | `share_created`, `reverse_invite`, `welcome` |
| `SenderName` | `share_created`, `reverse_invite`, `reverse_completed` |
| `URL` | `share_created`, `share_expiring`, `password_reset`, `reverse_invite`, `reverse_completed` |
| `Message` | `share_created`, `reverse_invite` (the sender's personal message) |
| `Expires` | `share_created`, `share_expiring` (date `YYYY-MM-DD`) |
| `ShareName` | `share_created`, `share_downloaded`, `share_expiring`, `reverse_completed` |
| `Code` | `verify_email` |
| `FileNames`, `FileName` | `share_downloaded` (comma-separated file paths) |
| `DownloadCount`, `StartedAt` | `share_downloaded` |
| `Username`, `LoginURL`, `SetPasswordURL`, `ExpiresDays` | `welcome`; `Username`, `ExpiresDays`, `Expires` and `URL` also in `password_expiry_warning` |
| `Time`, `Browser` | the security notifications (for example `new_signin`) |

A variable that is not filled in for an event renders as empty text.

### Rules and limits for templates

- Only plain text and the listed `{{.Variable}}` placeholders. **Not supported:** HTML mail, loops, functions, conditions, template definitions.
- Subjects: at most **500 bytes**, one line (no line breaks).
- Bodies: at most **64 KiB**. A rendered message may be at most **128 KiB**.
- Invalid edits are rejected before any of the requested changes is saved.
- A stored template that is invalid (for example, legacy syntax) is not executed; English is used instead.

### Adding a language and translating

1. Enter a **Language code** (for example `it`, `pt-br` or `zh-hant`) and a human-readable **Language name**, then click **Add email language**.
2. Select the new target language and one of the seventeen mail events (see the [overview](#overview-which-emails-sendora-sends)).
3. Select a **source language**. Its subject and body appear read-only beside the editable translation. **Copy source to translation** asks for confirmation and only changes the current event. Then translate the text yourself.
4. **Keep placeholders exactly**, including spelling and braces, such as `{{.Code}}`, `{{.URL}}` and `{{.ShareName}}`. Translate the surrounding text, never the variable names. Keep verification codes and reset links in their events so recipients can complete their actions.
5. Click **Save**, **Save and preview**, or **Save and send test to my email**. Preview and test save the current translation first; the test goes only to the signed-in administrator.
6. Repeat for all events.

**Good to know:**

- New languages start with empty subjects and bodies. Empty or unavailable parts fall back to **English** independently (subject and body separately); nothing is translated automatically.
- A new language is selectable immediately, so recipients may receive English until its translations are complete.
- Languages and edits are stored in the database and included in backups.
- There is **no way to delete or rename** an email language in the interface.
- At most **32** email languages in total (including the five built-in ones).
- **Language codes:** lower case; 2–3 letters, followed by up to two hyphen-separated subtags of 2–8 letters or digits; at most 24 bytes (`it`, `pt-br`, `zh-hant`).
- **Language names:** not empty, at most 80 bytes of UTF-8, no control characters.

Email languages are separate from interface (menu) languages. Interface texts are translated under Admin → Languages, see [Translations](Translations).

## Download, translate offline and import JSON

You can move a whole language as one JSON file, for example to send it to a translator.

### Export

1. Select an existing language and click **Download translation JSON**.
2. The file `sendora-email-<code>.json` contains all **saved** subject/body pairs. Unsaved changes in the editor are not exported.
3. Review the content before sharing it, then edit it in a UTF-8 text editor. No external translation service is contacted.

### File format

```json
{
  "format": "sendora-email-templates",
  "version": 1,
  "language": "it",
  "name": "Italiano",
  "templates": {
    "verify_email": {
      "subject": "Verifica il tuo indirizzo email",
      "body": "Il tuo codice è {{.Code}}"
    }
  }
}
```

This example is shortened to one event. A real import **must contain these event keys**: `share_created`, `share_downloaded`, `share_expiring`, `password_reset`, `verify_email`, `reverse_invite` and `reverse_completed`. The events added later (`welcome` and the nine account-security events such as `new_signin` and `password_expiry_warning`) are optional; missing ones keep their current text.

- Keep `format`, `version`, the event keys, the `subject`/`body` field names and all placeholders unchanged.
- To create another language, change `language` and `name` and translate every subject and body.
- Keep valid JSON escaping (for example `\n` for line breaks inside a body).
- Empty strings keep the English fallback.
- Files exported by an older version without the optional events still import; those events then keep their current text.

### Import

1. Click **Upload translation JSON** and choose the file (at most **768 KiB** in the interface; API requests are capped at 1 MiB).
2. Sendora validates the file **without changing anything** and shows the language and all texts in it (the events added later, such as the welcome email and the 0.1.5 security mails, are optional in a file; missing ones keep their current text). It also says whether the language is new or will be replaced.
3. Click **Confirm import** and confirm. The import is atomic: it creates the new language, or replaces all templates in the file for the existing language.

Rules:

- The display name of an existing language is kept; import is not a way to rename.
- Other languages are not touched.
- Rejected: wrong format or version, unknown fields or events, missing events, unsafe templates, line breaks in subjects, invalid language codes, and adding a language beyond the limit of 32.

## Which language a recipient gets

- **Email language and menu language are separate** profile preferences.
- If the recipient address belongs to exactly one ordinary (non-guest) account, that account's **email language** is used.
- Otherwise (external recipients) the language chosen by the sender is used: the *Email language* field when creating a share with recipients or sending an invitation. If none is given, English.
- Missing translations fall back to English.
- Download notifications and expiry warnings use the owner's email language.
- The administrator's test email uses the language of the signed-in account.

## Download notification semantics

The share owner receives a **Download starts** email when a download of their share starts (if the owner has an email address and SMTP is configured).

**What is counted and reported:**

- Download history is visible only to the share owner.
- **Every served download request is counted, including Range/resume requests.** Retries can therefore use up several units of a download limit.
- A notification records the **start of serving**, not a completed transfer, and not proof that the recipient saved, opened or read the file.
- At most **one notification per share per minute**; further downloads in that minute are counted but do not trigger another email.

**Delivery:**

- Notifications go through a persistent queue that survives restarts, with at most **1,000** pending jobs.
- If the queue is full, the download is **refused before serving** with HTTP 503 and `Retry-After`.
- A mail is sent only after the worker's claim on the job has been committed to the database; an unknown commit outcome is logged and counted in `sendora_commit_outcome_unknown_total`, and the job is retried later.
- Delivery is attempted at most **three times**, with retry delays of 30 and 60 seconds. After that the job is marked failed; only the newest 1,000 failed jobs are kept.
- Delivery is **at-least-once**: a crash after the SMTP server accepted the mail but before Sendora recorded it can cause a duplicate. Successful delivery is not guaranteed.
- Other template mail does **not** have this persistent retry behaviour.

Monitor the server log and your relay's delivery, not only HTTP health.

## API reference

| Method and path | Access | Purpose |
|---|---|---|
| `GET /api/auth/email-languages` | public | List email languages as `{code, name, built_in}` |
| `POST /api/email-languages` | admin | Add a language: `{"code": "it", "name": "Italiano"}` |
| `GET /api/email-templates` | admin | All templates |
| `PUT /api/email-templates` | admin | Update templates; keys are `subj_<event>_<code>` and `tpl_<event>_<code>`. Unknown language keys are rejected |
| `POST /api/email-templates/preview` | admin | Render a template (optionally send it to yourself) |
| `POST /api/email-templates/test` | admin | Send the test email to yourself |
| `GET /api/email-templates/export?language=en` | admin | Download a language as JSON |
| `POST /api/email-templates/import` | admin | `{"bundle": <exported object>, "apply": false}` validates and previews; `"apply": true` imports; replacing an existing language also needs `"overwrite": true` |

Implementation details: [Mail and Background Jobs](Mail-and-Background-Jobs).
