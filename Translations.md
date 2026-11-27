How to translate Sendora's interface and emails at runtime with JSON files, including the 11 ready-made languages in `custom-translations/`.

- [Two separate kinds of translation](#two-separate-kinds-of-translation)
- [Ready-made languages](#ready-made-languages)
- [Importing a ready-made language](#importing-a-ready-made-language)
- [Translating the interface](#translating-the-interface)
- [Translating the emails](#translating-the-emails)
- [File formats](#file-formats)
- [Making your own language](#making-your-own-language)
- [Limits and rules](#limits-and-rules)
- [API reference](#api-reference)

## Two separate kinds of translation

Sendora has two independent translation systems. Both work at runtime without rebuilding, and both are stored in the database (and so in backups).

| | Interface (menus, buttons, messages) | Emails |
|---|---|---|
| Admin screen | **Admin → Languages** | **Admin → Email templates** |
| Built-in languages | English, Dutch, German, French, Spanish | English, Dutch, German, French, Spanish |
| File name | `sendora-ui-<code>.json` | `sendora-email-<code>.json` |
| What a user chooses | Menu language (language selector, profile) | Email language (profile; sender's choice for external recipients) |
| Fallback | stored text → built-in text → English | requested language → English |

Adding an interface language does not add an email language, and the other way round. For a complete new language, import both files.

## Ready-made languages

The repository folder [`custom-translations/`](https://github.com/sendora-app/sendora/tree/main/custom-translations) contains ready-to-import files. **Nothing in it is bundled in the app**: import a file to add or replace a language.

| Folder | Code | Language | Interface file | Email file |
|---|---|---|---|---|
| [`de/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/de) | `de` | Deutsch (an alternative to the built-in German) | partial | — (built in) |
| [`fr/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/fr) | `fr` | Français (an alternative to the built-in French) | partial | — (built in) |
| [`es/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/es) | `es` | Español (an alternative to the built-in Spanish) | partial | — (built in) |
| [`it/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/it) | `it` | Italiano | partial | the 8 original events |
| [`pt-br/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/pt-br) | `pt-br` | Português (Brasil) | partial | the 8 original events |
| [`pl/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/pl) | `pl` | Polski | partial | the 8 original events |
| [`ja/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/ja) | `ja` | 日本語 (Japanese) | partial | the 8 original events |
| [`fy/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/fy) | `fy` | Frysk (West Frisian) | partial | the 8 original events |
| [`eo/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/eo) | `eo` | Esperanto | partial | the 8 original events |
| [`en-pirate/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/en-pirate) | `en-pirate` | Pirate English (just for fun) | partial | the 8 original events |
| [`tlh/`](https://github.com/sendora-app/sendora/tree/main/custom-translations/tlh) | `tlh` | tlhIngan Hol (Klingon, just for fun) | partial | the 8 original events |

Notes:

- **Coverage:** the interface files do not cover every text of 0.3.0; among others the texts added in 0.3.0 (for example Admin → Keys and the platform console's key management) are missing. Missing texts fall back to the built-in text or English. The email files contain the eight original events; the optional events (welcome and account-security mails) keep their English text until you translate them in Admin → Email templates.
- **`de`, `fr`, `es`:** the built-in dictionaries are partial; untranslated texts fall back to English. Importing these files stores overrides for the built-in language. Their emails are already built in, so there is no email file.
- English and Dutch (`nl`) are built in with complete dictionaries; there is no file for Dutch.
- An automated test checks that every file in the folder only uses known texts and keeps all placeholders.
- **Quality:** these translations are machine-assisted (Klingon and Pirate English are playful examples) and have **not been reviewed by native speakers**. Review them before production use.
- They contain no personal or deployment-specific data and are released under the project's license.

## Importing a ready-made language

Download the file(s) from the folder, then:

**Interface**

1. Go to **Admin → Languages**.
2. For a new language: under *Add a language*, click **Import JSON**. For an existing row (for example `de`): click **Import JSON** on that row.
3. Check the **Import preview** (it shows how many texts differ from the built-in text and will be stored).
4. Click **Confirm import**. If the language already has stored texts, confirm that they will be replaced.

**Email**

1. Go to **Admin → Email templates**.
2. Click **Upload translation JSON** and choose `sendora-email-<code>.json`.
3. Review the preview (language, new or replaced, all texts).
4. Click **Confirm import** and confirm.

The new language appears immediately: interface languages in every language menu (including the sign-in page), email languages in the email-language choices.

## Translating the interface

Buttons, labels and messages are translated through JSON dictionaries in which **the English text is the key**. Administrators can translate a new language or correct texts of a built-in language under **Admin → Languages**.

### Step by step

1. **Get a file.**
   - Existing language: click **Download JSON** on its row. The file lists every translatable text with its current text (built-in text plus stored overrides). It is assembled in the browser.
   - New language: under *Add a language*, enter a **Language code** (for example `pt-br`) and a **Language name** (for example `Português (Brasil)`), then click **Download template**. Every value starts as the English text.
2. **Translate the values offline** in a UTF-8 text editor.
   - Never change the keys (the English texts).
   - Keep every placeholder: `{n}`, `{name}`, `{year}` and similar, and `%s`, `%d`, `%q`, `%v`, `%w`. They may move within the sentence but must all be present, the same number of times.
   - Line breaks and tabs inside a value are allowed.
3. **Import the file** with **Import JSON** (on the row, or under *Add a language*).
   - The file is checked in the browser and again on the server.
   - The preview shows how many texts differ from the built-in text; only those are stored (texts identical to the built-in or English text are dropped).
   - **Confirm import** replaces the stored dictionary of that language atomically.

When importing under *Add a language*, a code and name typed in the form take precedence over those in the file. When importing on an existing row, the row's code is used.

### How texts are looked up

For every text, Sendora uses the first one that exists and is not empty:

1. the stored (imported) text,
2. the built-in text from the app,
3. the English text.

So a partial file is fine: missing or empty texts fall back.

### Built-in languages versus custom languages

| Action | Built-in code (`en`, `nl`, `de`, `fr`, `es`) | Custom code (for example `it`) |
|---|---|---|
| Import | Stores per-key **overrides** on top of the bundled translation. The name in the file is ignored; the built-in name is kept. | Creates or replaces the language. |
| Remove button | **Reset to default**: removes all overrides. | **Delete**: removes the language. Its users switch back to English. |
| Counts toward the 32-language limit | No | Yes |

Imports and deletions are recorded in the [audit log](Audit-Log) (language code and number of texts only). Texts are always shown as plain text, never as HTML.

## Translating the emails

Email texts are edited per language and per event under **Admin → Email templates**: add a language, translate the seventeen events in the editor (or export, translate offline and import JSON), preview and send yourself a test. Placeholders look like `{{.Code}}`, `{{.URL}}` or `{{.ShareName}}` and must be kept exactly.

The full guide, including all variables, limits and the import rules, is in [Email and Notifications → Email templates and languages](Email-and-Notifications#email-templates-and-languages).

## File formats

### Interface file

```json
{
  "code": "ja",
  "name": "日本語",
  "translations": {
    "Save": "保存",
    "At least {n} characters": "{n} 文字以上"
  }
}
```

- `code`: the language code (see [limits](#limits-and-rules)).
- `name`: the name shown in language menus.
- `translations`: object of `"English text": "translated text"`. Unknown keys are rejected; missing keys fall back.

### Email file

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

- `format` must be `sendora-email-templates` and `version` must be `1`.
- `templates` must contain `share_created`, `share_downloaded`, `share_expiring`, `password_reset`, `verify_email`, `reverse_invite` and `reverse_completed`; `welcome` and the nine account-security events are optional and keep their current text when missing. (The example above is shortened.)
- Each event has a `subject` and a `body`. Keep `{{.Variable}}` placeholders unchanged.

## Making your own language

1. **Interface:** in Admin → Languages, either **Download template** for a new code, or **Download JSON** of an existing language you want to start from.
2. **Email:** in Admin → Email templates, select a language and click **Download translation JSON**.
3. Translate the **values** only: never the keys, event names or placeholders.
4. Set the new `code` and `name` (interface file) or `language` and `name` (email file).
5. Import both files as described in [Importing a ready-made language](#importing-a-ready-made-language).
6. Optionally make it the default for visitors: set **Default language** in Admin → Settings (or `SENDORA_DEFAULT_LANGUAGE`, see [Configuration](Configuration#general)).

## Limits and rules

### Language codes (interface and email)

- Lower case: 2–3 letters, then up to two hyphen-separated subtags of 2–8 letters or digits.
- At most 24 bytes.
- Examples: `it`, `pt-br`, `zh-hant`, `en-pirate`.

### Interface translations

| Limit | Value |
|---|---|
| Custom languages | at most **32** (overrides of built-in languages do not count) |
| Language name | 1–80 bytes, no control characters, no leading/trailing spaces |
| Texts per file | at most **3000** |
| Length of one text | at most **2000 bytes** |
| File size | at most **1 MiB** |

Only known texts are accepted (interface texts and server messages shown to users). Unknown keys, mismatched placeholders and control characters (other than line breaks and tabs) are rejected, and then **nothing** is stored.

### Email translations

| Limit | Value |
|---|---|
| Email languages | at most **32** in total, including the five built-in ones |
| Language name | 1–80 bytes, no control characters |
| Subject | at most 500 bytes, one line |
| Body | at most 64 KiB |
| Import file | 768 KiB in the interface (1 MiB via the API) |

Email languages cannot be deleted or renamed in the interface.

## API reference

**Interface languages**

| Method and path | Access | Purpose |
|---|---|---|
| `GET /api/ui-languages` | admin | List languages, limit and number of known texts |
| `GET /api/ui-languages/{code}/export` | admin | Stored texts of one language (overrides only) |
| `POST /api/ui-languages` | admin | Import `{code, name, translations}`; replaces the stored dictionary |
| `DELETE /api/ui-languages/{code}` | admin | Delete a custom language, or reset a built-in one |
| `GET /api/i18n/languages` | public | Codes and names of stored languages (cached 60 s) |
| `GET /api/i18n/{code}` | public | Stored texts of one language (cached 60 s, ETag-validated) |

Built-in texts live in the frontend bundle, so a complete download is assembled in the browser from the bundled texts plus the stored overrides.

**Email languages:** see [Email and Notifications → API reference](Email-and-Notifications#api-reference).

For developers adding new texts to the code (the list of known texts is generated at build time; run `node web/scripts/i18n-keys.mjs` after adding a `t('…')` string), see [Internationalisation](Internationalisation).
