How interface and email translations work in Sendora, which files and tests are involved, and how to add a translatable string.

See also: [Frontend-Architecture](Frontend-Architecture), [Mail-and-Background-Jobs](Mail-and-Background-Jobs), [Testing](Testing). User-facing documentation: [Translations](Translations).

## Overview

There are two independent translation systems:

| | Interface (menus, buttons, error messages) | Email templates |
|---|---|---|
| Key | the English text itself | mail event + language code |
| Bundled languages | en, nl, de, fr, es (in the frontend bundle) | en, nl, de, fr, es (`MailLanguages` in `internal/store/mail_defaults.go`) |
| Runtime additions | Admin → Languages, JSON import, stored in table `ui_translations` of the (tenant) database | Admin → Email templates, JSON bundle import, stored as settings rows (values encrypted per row like every setting) |
| Lookup | in the browser | in Go when a mail is sent |
| Limit | 32 stored dictionaries | 32 email languages |

A user's interface language (`ui_language`) and email language are separate preferences.

The platform console of the multi-tenant flavours (`web/src/platform/PlatformApp.vue`) uses the same `t()`/`tr()` helpers and bundled dictionaries; the extractor covers it because it scans all of `web/src`. The console's language menu offers the built-in languages (`builtinLanguages`).

## Interface translation

### The English text is the key

```js
t('Upload')                                  // -> 'Uploaden' in Dutch
t('You will be signed out in {n} seconds', { n: 30 })
```

There are no symbolic ids. If no translation exists, the English key is shown. Changing the English wording of a string therefore **creates a new key**: every dictionary that had the old key loses its translation for it (and an old key left in a runtime import file makes that import fail with "unknown translation key").

### Helpers

| Helper | File | Use |
|---|---|---|
| `t(key, vars)` | [`web/src/i18n/index.js`](https://github.com/sendora-app/sendora/blob/main/web/src/i18n/index.js) | Translate now. Use in templates and Vue code. `{name}` placeholders are replaced from `vars`. |
| `tr(key)` | [`web/src/i18n/mark.mjs`](https://github.com/sendora-app/sendora/blob/main/web/src/i18n/mark.mjs) | No-op marker: returns the key unchanged. Use for strings stored now and translated later with `t(value)` (labels in data arrays, phase texts, error keys returned by helpers). |
| `terr(key)` | `mark.mjs` | `new Error(<translated key>)`: an error whose message is translated at throw time. Use in helper modules. |
| `translateMessage(s)` | `mark.mjs` | Used by `ApiError` in `api.js` to translate server error strings. |

`mark.mjs` has no Vue dependency, so helper modules and Node tests can import it. Until `i18n/index.js` calls `setTranslator(key => t(key))`, the translator is the identity function (messages stay English in Node tests).

Lookup order in `t()` (`lookup()` in [`web/src/ui-language.mjs`](https://github.com/sendora-app/sendora/blob/main/web/src/ui-language.mjs)): runtime override for the active language → bundled dictionary → the key. Empty strings are skipped.

Interpolation (`interpolate()`) is a plain `replaceAll('{name}', value)`. There is no plural handling; existing texts use forms like `file(s)`.

### Active language

`lang` (in `i18n/index.js`) is chosen at load time: saved `localStorage.lang` if bundled or syntactically valid → browser language if bundled → `en`. Afterwards:

- `loadBoot()` applies `boot.default_language` only when nothing is saved (`web/src/state.js`).
- `App.vue` applies `session.user.ui_language` after sign-in.
- `loadLanguageList()` fetches `GET /api/i18n/languages`, adds custom languages to the menu and loads the override dictionary of the active language from `GET /api/i18n/{code}`. A language that disappeared falls back to `en`.
- Dates use `dateLocale()` (`en-GB`, `nl-NL`, `de-DE`, `fr-FR`, `es-ES`, otherwise the code itself).

### `keys.json`: the list of known texts

[`web/scripts/i18n-keys.mjs`](https://github.com/sendora-app/sendora/blob/main/web/scripts/i18n-keys.mjs) scans `web/src/**/*.{vue,js,mjs}` (skipping `assets/` and `*.test.mjs`) for

```
t('…')  t("…")  t(`…` without ${})  tr('…')  terr('…')
```

and writes the sorted list to `web/src/i18n/keys.json`.

```sh
node web/scripts/i18n-keys.mjs           # rewrite keys.json
node web/scripts/i18n-keys.mjs --check   # exit 1 if keys.json is out of date
```

Limits of the extractor:

- Only **literal** first arguments are found. `t(variable)` or `t(\`${x}\`)` is invisible: mark the literal where it is defined with `tr('…')`.
- The call must be named exactly `t`, `tr` or `terr` and must not be a property access (`foo.t(...)` is ignored).

`keys.json` is used by three consumers:

1. `i18n.test.mjs` (must equal the extractor output).
2. `views/admin/Languages.vue` (export templates, client-side import check).
3. The server: `vite.config.js` copies `keys.json` and `server-messages.json` into `web/dist/i18n-keys/`; `knownUIKeys()` in [`internal/app/ui_languages.go`](https://github.com/sendora-app/sendora/blob/main/internal/app/ui_languages.go) reads them from the embedded build once (`sync.Once`). The Go code deliberately keeps no copy of the keys. If the files are missing (for example a test server without them) the language endpoints answer `503 translation key list unavailable`.

### `server-messages.json`: Go error strings

Go handlers return English errors with `jerr(w, code, "message")` (`internal/app/server.go`) → `{"error": "message"}`. `ApiError` in `web/src/api.js` translates `data.error` with `translateMessage()`, i.e. an **exact** lookup with the full message as key.

[`web/src/i18n/server-messages.json`](https://github.com/sendora-app/sendora/blob/main/web/src/i18n/server-messages.json) is maintained **by hand** (no generator, no Go test that compares it with the code):

| Section | Content | Used by |
|---|---|---|
| `static` | fixed messages, e.g. `"storage quota exceeded"` | Dutch completeness test, Languages.vue, server key check |
| `dynamic` | `fmt` format strings, e.g. `"password must be at least %d characters"` | Languages.vue and the server key check (so translators may supply them); the custom-translations test |
| `alreadyTranslated` | subset of `static`; informational only | not read by any code |

Messages with values arrive filled in (`password must be at least 12 characters`). The translator first tries an exact match; if that fails, `translateDynamic` in [`web/src/i18n/mark.mjs`](https://github.com/sendora-app/sendora/blob/main/web/src/i18n/mark.mjs) matches the message against the `dynamic` patterns, translates the pattern and puts the values back per verb type (`%s`, `%d`, …) in their original order, so a translation may reorder them. Tested in `web/src/dynamic-messages.test.mjs`.

Server-side placeholder syntax `%s %d %q %v %w` is treated like `{name}` by the import checks (`uiPlaceholderPattern` in `ui_languages.go`, `PLACEHOLDER` in `ui-language.mjs`): a translation must contain the same multiset of placeholders.

### Bundled dictionaries

| File | Content |
|---|---|
| `web/src/i18n/nl.json` | Dutch, **complete** (enforced by test) |
| `web/src/i18n/de.json`, `fr.json`, `es.json` | complete since 0.2.0 (every key and server message); a missing text would fall back to English |
| `web/src/i18n/languages-admin.json` | texts of the Languages admin screen, per language (`{ "nl": {...}, "de": {...} }`), merged over the language file by `merge()` in `i18n/index.js` |
| `web/src/i18n/keys.json` | generated, see above |
| `web/src/i18n/server-messages.json` | hand-maintained, see above |

The bundled language list is defined twice and must stay in sync: `builtinLanguages` in `i18n/index.js` and `BuiltinUILanguages` in `internal/store/ui_languages.go`.

### Tests: `web/src/i18n.test.mjs`

Run with `node --test web/src/*.test.mjs`:

| Test | Checks |
|---|---|
| `keys.json matches the keys found in the sources` | you ran the extractor |
| `nl: every key is translated` | every key in `keys.json` **and** `server-messages.json` → `static` has a non-empty Dutch text in `nl.json` + `languages-admin.json` → `nl` |
| `<lang>: placeholders match the English text` | for nl, de, fr, es every `{name}` placeholder set equals the key's |
| `custom-translations examples are valid` | see [custom-translations](#the-custom-translations-folder) |

`dynamic` server messages are not part of the Dutch completeness check.

### Runtime languages (Admin → Languages)

Endpoints (registered in `Router()`, `internal/app/server.go`):

| Method and path | Access | Handler |
|---|---|---|
| `GET /api/ui-languages` | admin | `listUILanguages` (built-ins plus stored, key counts) |
| `GET /api/ui-languages/{code}/export` | admin | `exportUILanguage` (stored overrides only) |
| `POST /api/ui-languages` | admin | `importUILanguage` (replaces the stored dictionary atomically) |
| `DELETE /api/ui-languages/{code}` | admin | `deleteUILanguage` (custom language removed; built-in reset to bundled) |
| `GET /api/i18n/languages` | public, `max-age=60` | `publicUILanguages` (code and name only) |
| `GET /api/i18n/{code}` | public, ETag, `max-age=60, must-revalidate` | `publicUIDictionary` |

File format:

```json
{ "code": "pt-br", "name": "Português (Brasil)", "translations": { "Upload": "Enviar" } }
```

Validation, implemented twice (server authoritative, browser for early feedback):

| Rule | Server (`internal/app/ui_languages.go`, `internal/store/ui_languages.go`) | Browser (`web/src/ui-language.mjs`) |
|---|---|---|
| Body size | 1 MiB (`uiMaxBodyBytes`; 413 "file too large") | `LIMITS.fileBytes` |
| Code syntax | `^[a-z]{2,3}(-[a-z0-9]{2,8}){0,2}$`, max 24 chars (`ValidUICodeSyntax` = `ValidMailCode`) | `CODE_PATTERN` |
| Name | 1–80 bytes, trimmed, no control or format characters; ignored for built-in codes (built-in name used) | `validName` |
| Keys | at most 3000 (`uiMaxKeys`); every key must be in `keys.json` ∪ `static` ∪ `dynamic` | same set in `Languages.vue` |
| Value | at most 2000 bytes, valid UTF-8, no control characters except `\n` `\t`, no format characters except ZWNJ/ZWJ | `validValue` |
| Placeholders | same multiset of `{name}` / `%s %d %q %v %w` | `samePlaceholders` |
| Languages | at most 32 stored dictionaries (`MaxUILanguages`; 409 "too many languages") | `LIMITS.languages` |

Values are only ever rendered as text (no `v-html`), so a translation cannot inject markup. Imports and deletions are written to the audit log with counts only (`ui_language_imported`, `ui_language_deleted`).

The browser builds complete export files itself (`buildExport()`: every known key with its current text = override → bundled → key) because built-in texts exist only in the frontend bundle. Before upload, `stripRedundant()` removes entries equal to the bundled text.

## Email templates

- Events: `share_created`, `share_downloaded`, `share_expiring`, `password_reset`, `verify_email`, `reverse_invite`, `reverse_completed`, `welcome`, and since 0.1.5 `admin_password_reset`, `account_email_changed_notice`, `mfa_reset_requested`, `mfa_reset_done`, `password_changed`, `mfa_factor_changed`, `recovery_codes_regenerated`, `new_signin`, `password_expiry_warning` (`MailEvents`, `internal/store/mail_defaults.go`; defaults for en/nl/de/fr/es in `mail_security_defaults.go`, `mail_account_defaults.go`, `mail_password_defaults.go`).
- Defaults per built-in language: `MailDefaults()` in `internal/store/mail_defaults.go`; the administrator test mail text: `TestMailText()`. Upgrades add missing rows and never overwrite templates an administrator changed (`migrateMailLocalization`, tested in `internal/store/mail_defaults_test.go`).
- Storage: settings rows `subj_<event>_<code>` and `tpl_<event>_<code>` (group `email_templates`, values sealed); languages in table `mail_languages`. The SQL is in the database adapters (`internal/adapters/sqlite/mail.go` and its PostgreSQL counterpart).
- Templates allow only simple `{{.Variable}}` actions, subject ≤ 500 bytes and one line, body ≤ 64 KiB (`validateMailTemplate` in `internal/app/mail.go`).
- Custom languages: `POST /api/email-languages` (`createMailLanguage`, `internal/app/mail_languages.go`) creates empty rows for every event; limit 32 ("maximum 32 email languages").

JSON bundle (`internal/app/mail_bundle.go`):

```json
{ "format": "sendora-email-templates", "version": 1, "language": "ja", "name": "日本語",
  "templates": { "share_created": { "subject": "…", "body": "…{{.ShareName}}…" } } }
```

- Export: `GET /api/email-templates/export?language=<code>`.
- Import: `POST /api/email-templates/import` with `{ bundle, apply, overwrite }`. `apply: false` only validates and returns the bundle (preview); `apply: true` writes; replacing an existing language needs `overwrite: true` (otherwise 409).
- Events in `store.OptionalMailEvents` (`welcome` and every event added since) may be missing, so files exported before those events existed still import and keep the current texts; all other events are required.

## The custom-translations folder

[`custom-translations/`](https://github.com/sendora-app/sendora/tree/main/custom-translations) holds ready-to-import example files, not bundled into the app:

```
custom-translations/<code>/sendora-ui-<code>.json      interface
custom-translations/<code>/sendora-email-<code>.json   email
```

The test `custom-translations examples are valid` in `i18n.test.mjs` checks, for every sub-folder that has a `sendora-ui-<code>.json`: `code` equals the folder name, every key is known (`keys.json` + `static` + `dynamic`) and `{name}` placeholders match. It does **not** check email bundles, value lengths or `%`-placeholders; the server does that on import. When you rename an English text, update or remove the old key in these files, or the test fails.

## Adding a translatable string

### In the frontend

1. Write the English text in a call the extractor can see:
   - template / component code: `{{ t('Download all files') }}`
   - stored for later: `name: tr('Misty lake')`, displayed with `t(item.name)`
   - error in a helper module: `throw terr('Download size mismatch')`
   - placeholders: `t('{n} files selected', { n })`
2. `node web/scripts/i18n-keys.mjs` (updates `keys.json`).
3. Add the Dutch text to `web/src/i18n/nl.json` (or to `languages-admin.json` → `nl` for the Languages screen). Optionally `de.json`, `fr.json`, `es.json`.
4. `node --test web/src/*.test.mjs`.
5. Commit `keys.json` together with the source change.

### In a Go error message

1. Prefer a fixed string: `jerr(w, 400, "share name is too long")`. Keep it a lower-case English sentence, as the existing messages are.
2. Add it to `server-messages.json` → `static` (keep the list sorted where it is sorted).
3. Add the Dutch translation to `web/src/i18n/nl.json` (required by the completeness test).
4. If the message must contain a value (`fmt.Sprintf`), add the format string to `dynamic`; it is translated through the pattern matching described above.
5. Run the Node tests and the Go test of the handler; rebuild `web/dist` so the server's embedded key list includes the new message.
6. If frontend logic reacts to the message, compare `e.raw` (untranslated), never `e.message`.
