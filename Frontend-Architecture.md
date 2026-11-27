How the Vue 3 single-page app in `web/src` is put together, and the rules to follow when changing it. The same build also contains the platform console of the multi-tenant flavours (`web/platform.html`, `web/src/platform/`).

See also: [Development-Setup](Development-Setup), [Internationalisation](Internationalisation), [Request-Flow](Request-Flow), [Authentication-Internals](Authentication-Internals), [Files-Uploads-and-Downloads](Files-Uploads-and-Downloads).

## Stack in one table

| Item | Value | Source |
|---|---|---|
| Framework | Vue 3.5 (`<script setup>` SFCs), Vue Router 5 | [`web/package.json`](https://github.com/sendora-app/sendora/blob/main/web/package.json) |
| Build | Vite 8 + `@vitejs/plugin-vue` 6, Node 26 in CI; two entry points, `index.html` (the app) and `platform.html` (the platform console) | [`web/vite.config.js`](https://github.com/sendora-app/sendora/blob/main/web/vite.config.js) |
| State | plain `reactive()` / `ref()` modules, no Pinia/Vuex | `api.js`, `state.js`, `i18n/index.js` |
| Other runtime dependencies | none (QR encoder, SHA-256 and i18n are hand-written) | `qr.mjs`, `checksum.js`, `i18n/` |
| Served by | the Go binary (`//go:embed all:web/dist`, `spa()` in `internal/app/server.go`); `platform.html` only on `admin.<base domain>` | [`main.go`](https://github.com/sendora-app/sendora/blob/main/main.go) |
| License | `AGPL-3.0-or-later` (`web/package.json`) | |

No new runtime dependency should be added lightly: the project rule is "no new network calls to third parties" (`CONTRIBUTING.md`), and the CSP only allows `'self'`.

## Directory map

```
web/
  index.html            entry HTML (no inline script; loads /src/main.js as a module)
  platform.html         entry HTML of the platform console (loads /src/platform/main.js)
  public/               copied as-is: favicon.svg, favicon-32.png, apple-touch-icon.png, logo.svg
  scripts/i18n-keys.mjs key extractor -> src/i18n/keys.json
  src/
    main.js             bootstrap
    App.vue             shell: header, language menu, idle warning, footer
    router.js           routes + global guard
    state.js            server bootstrap data, theme, favicon
    api.js              fetch wrapper, session token, refresh
    style.css           global styles and CSS variables
    i18n/               dictionaries, t()/tr()/terr()
    views/              one file per page;  views/admin/ = admin tabs
    platform/           platform console: main.js, PlatformApp.vue
    components/         MfaSecurity.vue, PasswordHints.vue, QrCode.vue, FileTree.vue, StepUpDialog.vue, SessionsCard.vue,
                        StorageForm.vue, PoweredBy.vue, LegalLinks.vue, ...
    *.mjs / *.js        framework-free helpers (most have a *.test.mjs)
    assets/             bundled background images (+ CREDITS.md)
```

## Startup: `main.js`

[`main.js`](https://github.com/sendora-app/sendora/blob/main/web/src/main.js) is a few lines:

```js
setLocaleGetter(dateLocale)
Promise.all([loadBoot().catch(() => {}), refresh()]).then(() => createApp(App).use(router).mount('#app'))
```

The app is mounted only after **both** the public bootstrap data and an attempt to restore the session (refresh cookie → access token) have finished. This is why the router guard can rely on `session.user` and `app.boot` synchronously. A failing `loadBoot()` is swallowed, so the app still mounts with `app.boot === null`.

## `App.vue`

[`App.vue`](https://github.com/sendora-app/sendora/blob/main/web/src/App.vue) holds everything that is on every page:

- Header: full navigation for signed-in non-guest users (Upload, My shares, Admin if `session.user.admin`, Profile, language menu, Sign out); auditors see only Audit log, Access review and Profile; a minimal header otherwise. In the multi-tenant flavours administrators see a banner while the organisation has no storage yet.
- Global dialogs: the step-up re-authentication dialog (`StepUpDialog.vue`, registered with `setStepUpHandler`), terms acceptance (`TermsDialog.vue`), the two-step verification reminder (`mfa-prompt.mjs`, after `mfa_reminder_days`) and the password expiry banner (`password-expiry.mjs`, from 14 days before). Dialogs keep keyboard focus inside (`focus-trap.mjs`); the sign-out warning always shows above the reminder.
- Footer: "Powered by Sendora", a **Source code** link to the source of the running version and the license (`PoweredBy.vue`, `attribution.mjs`; on every page, not configurable), the version label for signed-in users only (from `GET /api/users/me`) and the privacy/terms links (`LegalLinks.vue`).
- Logo (`/api/branding/logo` if `app.boot.has_logo`, else `/logo.svg`) and background (uploaded images rotate by day of month, otherwise the bundled one from `backgrounds.js`), applied through the CSS variable `--shell-bg`.
- `document.title` = optional `pageTitle` from `state.js` + application name.
- Language choice: for a signed-in non-guest user `chooseLanguage()` saves `ui_language` with `PUT /api/users/me` (which may return a new access token); otherwise only `localStorage`.
- Automatic sign-out (see [Idle sign-out](#automatic-sign-out-idlemjs)).
- `<router-view :key="route.fullPath" />`: every navigation, including query changes, re-creates the view component. Views therefore load their data in `onMounted` and do not need route watchers.

## Router and guards: `router.js`

[`router.js`](https://github.com/sendora-app/sendora/blob/main/web/src/router.js) uses HTML5 history mode; the Go `spa()` handler returns `index.html` for unknown non-API paths. All views are lazy-loaded (`() => import(...)`), so each becomes its own chunk under `assets/`.

| Path | View | meta |
|---|---|---|
| `/` | `Upload.vue` | `auth` |
| `/login`, `/setup`, `/register`, `/forgot-password`, `/reset-password/:token`, `/mfa-reset/:token` | public pages (`MfaResetConfirm.vue` confirms an administrator's MFA reset request) | `public` on the email-link pages |
| `/share/:id` | `Share.vue` (recipient page) | `public` |
| `/invite/:token` | `Invite.vue` (reverse share) | — |
| `/shares`, `/profile` | `MyShares.vue`, `Profile.vue` | `auth` |
| `/audit`, `/access-review` | `Audit.vue`, `admin/AccessReview.vue` (also for auditors) | `auth`, `auditor` |
| `/admin/*` | `admin/Admin.vue` with child tabs (`stats`, `users`, `access-review`, `settings`, `branding`, `themes`, `providers`, `emails`, `security`, `languages`, `backups`, `storage`, `keys`, `multitenant`); `/admin/logs` is the same `Audit.vue` | `auth`, `admin` |
| anything else | redirect to `/` | — |

The single `beforeEach` guard, in order:

1. `app.boot.setup_needed` → everything goes to `/setup`.
2. `meta.auth` without `session.user` → `/login?next=<fullPath>`.
3. `meta.auth` and the user has `must_change_password` or `mfa_enroll_required` → `/profile`.
4. `meta.admin` without `session.user.admin` → `/`; `meta.auditor` without `session.user.auditor` → `/`.
5. Auditors may only see `/audit`, `/access-review`, `/profile` and `public` pages; everything else → `/audit`.
6. Guests (`is_guest`) may only see `/`, `/invite/...` and `public` pages.

After sign-in, the `next` target is checked by `safeNext()` (`nav.mjs`) so it stays inside the app.

The guard is **convenience only**. Every API endpoint enforces authentication and admin rights itself (`s.auth`, `s.auditor` and `s.admin` middleware groups in `Router()`, `internal/app/server.go`). Never rely on the router for security.

## Global state: `state.js`

[`state.js`](https://github.com/sendora-app/sendora/blob/main/web/src/state.js) exports:

| Export | Purpose |
|---|---|
| `app` (`reactive`) | `boot` (from `GET /api/bootstrap`), active `theme`, uploaded `backgrounds`, `version` (signed-in users), `capabilities` (from `GET /api/capabilities`) |
| `loadBoot()` | Fetches in parallel `/bootstrap`, `/themes/active`, `/backgrounds`, `/auth/email-languages` and the capabilities; then `loadLanguageList()`, theme, title, favicon, default language |
| `can(id, fallback)` | Whether the server's flavour offers a feature (`capabilities.mjs`); `fallback` applies while the capabilities are unknown. Screens use it instead of flavour checks, e.g. the Keys and Multi-tenant tabs in `Admin.vue` |
| `applyTheme(th)` | Writes theme colours to CSS variables on `<html>` |
| `contrastText(color)` | Picks `#000000` or `#ffffff` for best WCAG contrast against an accent |
| `emailLanguages` | Code → name map for email language pickers |
| `pageTitle` (`ref`) | Per-page title prefix (upload progress, share name) |

Favicon handling: with `boot.has_favicon` all `<link rel=icon>` from `index.html` are removed and `/api/branding/favicon?v=<timestamp>` is added; without it, a previously added custom icon is removed and `/favicon.svg` restored if nothing is left. `loadBoot()` can be called again after a Branding change.

Default language: `boot.default_language` is applied only when the browser has no saved `lang` in `localStorage`.

## API client: `api.js`

[`api.js`](https://github.com/sendora-app/sendora/blob/main/web/src/api.js) is the only place that talks to `/api` (except streaming uploads/downloads and the i18n loader).

- **Token in memory only.** `session = reactive({ token, user, ready })`. The access token is never written to `localStorage`/`sessionStorage`; a page reload restores it through `POST /api/auth/refresh`, which uses the HTTP-only refresh cookie (see [Authentication-Internals](Authentication-Internals)).
- **`refresh()` is de-duplicated**: concurrent callers share one promise (`refreshing ??= fetch(...)`). On failure token and user are cleared and `false` is returned.
- **Idempotency keys**: every POST, PUT, PATCH and DELETE gets one `Idempotency-Key` (a random UUID, `idempotency.mjs`), reused for every retry of that action. When the server reports an unknown commit outcome (`503` with `Sendora-Outcome: unknown`) or that the first attempt is still running (`409` with `Sendora-Idempotency: in-progress`), the request is repeated with the same key up to three times over about a minute. `idempotencyKey: false` opts out.
- **`api(path, opts)`**: JSON-encodes plain objects (not `FormData`, strings, `Blob`, `ArrayBuffer`), adds `Authorization: Bearer`, and on a `401` **while a token exists** calls `refresh()` once and repeats the request. A `401 {code:"stepup_required"}` opens the step-up dialog and repeats the request once after confirmation (`noStepUp: true` skips it); a `403 {code:"terms_required"}` sets `termsState.pending`. Pass `noRetry: true` to skip that where a 401 is an expected answer (sign-in and MFA steps in `Login.vue`, invite acceptance in `Invite.vue`).
- **Errors**: a non-2xx response throws `ApiError` with `status`, `data`, `raw` (original server text) and `message` = translated text (`translateMessage(raw)`). Use `e.raw` for logic, `e.message` for display.
- `fetchBlob()` / `downloadBlob()` download an authenticated file (file name from `Content-Disposition`) via `fetch` and a temporary object URL; `fmtBytes()` (decimal units, 1 KB = 1000 bytes, like the quotas) and `fmtDate()` (locale from the menu language through `setLocaleGetter`).

Apart from the unknown-outcome retries above, there are no automatic retries for network errors in `api()`; the upload code has its own retry loop (below).

## Views

| File | Page |
|---|---|
| `Upload.vue` | Drag-and-drop / picker, uploads through `uploader.js`, share options |
| `MyShares.vue` | Own shares: edit, add files (`uploadAll(..., { share_id })`), QR codes |
| `Share.vue` | Recipient page: password, preview, verified or native download (`download.js`) |
| `Login.vue`, `Register.vue`, `Forgot.vue`, `Reset.vue`, `Setup.vue`, `Invite.vue` | Account flows |
| `Profile.vue` | Own account, password (last changed / expires), MFA (`components/MfaSecurity.vue`), sessions (`SessionsCard.vue`), data export and account deletion (`DataExportCard.vue`) |
| `Audit.vue` | Audit log for auditors and administrators: word search, filters, paging, CSV/JSONL export, chain status (`audit-view.mjs`) |
| `MfaResetConfirm.vue` | Confirms an MFA reset requested by an administrator |
| `admin/Admin.vue` | Tab bar + nested `<router-view />` |
| `admin/*.vue` | `Stats`, `Users` (with `components/UserAccessActions.vue`: disable/enable, sign out everywhere, reset link, MFA reset, erase, rotation exemption), `AccessReview`, `SettingsView`, `Branding`, `Themes`, `Providers`, `Emails`, `Security` (IP bans plus `SecuritySettings.vue`: two-step verification, account password policy, sessions, audit log and forwarding, administrator network restriction), `Languages`, `Backups`, `Storage` (`components/StorageForm.vue`), `Keys` (key status per purpose, rotate, retire, convert legacy files; in the Cluster flavour the tenant's own key, generated in the browser and held in page memory only; logic in `keys.mjs`), `MultiTenant` (conversion wizard, single-tenant flavour only); the "Audit log" tab is `Audit.vue` |
| `platform/PlatformApp.vue` | The platform console (tabs Tenants, Platform settings, Key management, Platform audit log, Administrators, My account; helpers in `platform-console.mjs`, `operator-keys.mjs`, `base-domain.mjs`) |

Components: `QrCode.vue` (SVG QR code + download), `PasswordHints.vue` (live password policy hints, uses `sharepolicy.mjs`), `MfaSecurity.vue` (TOTP, recovery codes, passkeys; uses `mfa.mjs`).

## Framework-free helper modules

Logic that can be tested without a browser lives in `.mjs`/`.js` files with no Vue import. Each has a `*.test.mjs` next to it (see [Testing](Testing)).

| Module | Responsibility |
|---|---|
| `uploader.js` | Resumable chunked upload |
| `upload-selection.js` | Collects dropped/picked files; skips hidden (`.`-prefixed) paths and temp files in folder uploads only |
| `folder-tree.mjs` | Folder tree of the upload and share views, with per-folder totals |
| `checksum.js` | Incremental SHA-256 (`SHA256` class, `checksumBlob`) |
| `download.js` | Verified download, native fallback |
| `transfers.mjs` | Counts running transfers for the idle monitor |
| `idle.mjs` | Inactivity monitor |
| `qr.mjs` | QR encoder (byte mode, ECC M, versions 1–10) returning SVG text |
| `mfa.mjs` | base64url and WebAuthn option/credential conversion, TOTP/recovery input normalisation |
| `stepup.mjs` | Step-up response detection, method choice, request body |
| `mfa-prompt.mjs` | When to show the two-step verification reminder |
| `password-expiry.mjs` | When to show the password expiry banner |
| `audit-view.mjs`, `access-review.mjs` | Audit log query/paging/export parameters; access-review formatting |
| `nav.mjs` | `safeNext()`: keeps the post-login redirect inside the app |
| `idempotency.mjs` | `Idempotency-Key` per mutating request and the unknown-outcome retries |
| `capabilities.mjs` | Feature availability from `GET /api/capabilities` |
| `attribution.mjs` | "Powered by Sendora" and the source link of the footer |
| `keys.mjs`, `operator-keys.mjs` | Admin → Keys (tenant key format and strength, button states, job progress); the platform console's Key management tab |
| `platform-console.mjs`, `base-domain.mjs` | Platform console helpers; base domain as host and port |
| `password-check.mjs` | Live password counter and checklist from the active policy |
| `focus-trap.mjs` | Keyboard focus inside dialogs |
| `contrast.mjs`, `theme-draft.mjs` | Theme editor: WCAG contrast ratios, live draft preview |
| `content-disposition.mjs` | File name from a `Content-Disposition` header (exports, backups) |
| `quota.mjs` | Exact GB ⇄ bytes with `BigInt` |
| `sharepolicy.mjs` | Mirrors the server password policies for instant feedback |
| `dbimport.mjs` | Database import form checks, `waitForRestart()` |
| `theme-bundle.js` | Theme JSON import/export validation |
| `ui-language.mjs` | Runtime translation lookup, import validation (mirrors `internal/app/ui_languages.go`) |
| `backgrounds.js` | Bundled backgrounds; ids must match `bundledBackgroundIDs` in `internal/app/branding_background.go` |

The server is always authoritative; these helpers only give early feedback.

### Uploads: `uploader.js`

`uploadAll(entries, onProgress, signal, onPhase, opts)`:

1. Phase "Calculating checksums…": SHA-256 of every file with `checksumBlob` (8 MiB slices, yields to the event loop between slices).
2. `POST /api/uploads` with `{ files: [{ name, full_path, size, type, sha256 }] }` (plus `share_id` when adding to an existing share) → session `id`. This request is deliberately not aborted, so a cancel can still release the reservation.
3. Phase "Uploading…": for each file, `PATCH /api/uploads/{id}/files/{i}` with `Upload-Offset` and an 8 MiB body (`CHUNK`).
   - `409` → server returns `received`; continue from there.
   - `401` → call `api('/uploads/'+id)` (which refreshes the token) and retry.
   - Network error → wait 1.5 s, ask `GET /api/uploads/{id}` for the server's offset, continue.
   - Any other `ApiError` → abort with that error (session stays resumable).
4. On cancel (`AbortError`) → `DELETE /api/uploads/{id}`; if that fails, the error "Upload cancelled, but reservation cleanup failed." is thrown.

The caller then completes the upload (`POST /api/uploads/{id}/complete`). The whole call is wrapped in `transfers.begin()` so automatic sign-out cannot interrupt it. Server side: [Files-Uploads-and-Downloads](Files-Uploads-and-Downloads).

### Downloads: `download.js`

- `verifiedDownload(url, { name, headers, signal, onProgress })` saves a file only after its SHA-256 matches the server's `X-Checksum-SHA256` and `Repr-Digest: sha-256=:<base64>:` headers and the byte count matches `Content-Length`.
  - With the File System Access API (`showSaveFilePicker` in a secure context) it streams to disk; the picker must be opened **before** the first `await fetch` (user-activation rule). A mismatch calls `writable.abort()`, so no partial file is kept.
  - Without it, data is buffered in memory, limited to `BLOB_LIMIT` = 128 MiB.
- `nativeDownload(url, size)` hands the download to the browser (no verification) and calls `transfers.markNative(size)`.

### Transfer tracking: `transfers.mjs`

`begin()` returns an idempotent `end()`; `isBusy()` is true while any counted transfer runs or until a native-download estimate expires (size ÷ 2 MiB/s, clamped to 1 minute … 6 hours).

## Automatic sign-out: `idle.mjs`

[`idle.mjs`](https://github.com/sendora-app/sendora/blob/main/web/src/idle.mjs) exports `createIdleMonitor()` with injectable clock and storage (that is what `idle.test.mjs` uses). `App.vue` wires it up:

- Limit = `app.boot.idle_logout_minutes` (0 = off); only for signed-in non-guest users.
- Activity events (`pointerdown`, `pointermove`, `keydown`, `wheel`, `scroll`, `touchstart`, window `focus`) call `monitor.activity()`. The last activity time is shared between tabs through `localStorage` key `sendora_last_activity` (in-memory fallback if storage is blocked; writes throttled to 1/s).
- `tick()` runs every 5 s, and every 1 s while the warning is shown.
- Warning dialog 60 s (`WARN_MS`) before the limit. While it is open, passive activity is ignored; only **Stay signed in** (or activity in another tab) dismisses it.
- On timeout: `logout()`, then `/login?next=<path>&idle=<minutes>`.
- While `isBusy()` is true the user counts as active and the session is refreshed every 10 minutes (`REFRESH_EVERY_MS`).

The server enforces an approximation on its own: a refresh token older than the window plus 20 minutes (`idleRefreshGrace`) is refused (`idleExpired` in `internal/app/idle.go`). The frontend monitor provides the warning and the exact timing.

## Styles and theming

- One global stylesheet, [`style.css`](https://github.com/sendora-app/sendora/blob/main/web/src/style.css), imported by `main.js`. Scoped `<style>` blocks are rare (for example `QrCode.vue`).
- Colours are CSS custom properties on `:root`:

  | Variable | Theme key |
  |---|---|
  | `--primary`, `--bg`, `--surface`, `--text`, `--muted`, `--border`, `--danger` | `primary`, `bg`, `surface`, `text`, `muted`, `border`, `danger` |
  | `--primary-text`, `--danger-text` | computed by `contrastText()` |
  | `--radius` | fixed (12px) |

- `applyTheme()` sets or removes these on `document.documentElement.style`. The seven keys are the same list as `themeKeys` in `theme-bundle.js`; the server checks the same set ("all seven theme colors required").
- Use `var(--…)` for every colour in new markup and `color-mix(in srgb, var(--primary) 15%, transparent)` for tints, so custom themes keep working. Hard-coded colours exist only for the Microsoft sign-in button (brand rules) and `.ok`.
- Reuse the existing utility classes: `.card`, `.narrow`, `.row`, `.actions`, `.err`, `.ok`, `.muted`, `.tabs`, `.badge`, `button.secondary|danger|link|small`, `.table-wrap`.

## CSP constraints

`spa()` sends this policy for every frontend file (`spaCSP` in [`internal/app/server.go`](https://github.com/sendora-app/sendora/blob/main/internal/app/server.go)):

```
default-src 'self'; img-src 'self' data: blob:; media-src 'self' blob:;
style-src 'self' 'unsafe-inline'; script-src 'self'; object-src 'none';
base-uri 'none'; frame-ancestors 'none'; form-action 'self'; connect-src 'self'
```

Rules that follow:

- **No inline scripts**, no `eval`/`new Function`, no inline event handler attributes in `index.html`. Vue templates are compiled at build time, so they are fine.
- **No external origins**: no CDN fonts, scripts, images or API calls. `connect-src 'self'` blocks them anyway.
- Inline `style` bindings are allowed (`'unsafe-inline'` for styles exists because Vue binds theme variables and the background).
- Images may be `data:` or `blob:` URLs (previews, object URLs for downloads).
- **No `v-html`**, with one reviewed exception: `components/QrCode.vue` renders the SVG string produced by `qrSvg()` in `qr.mjs`, which is generated locally from the encoded bits, not from server HTML. Any other user- or server-provided text is rendered with `{{ }}` (escaped). Translations are always rendered as text, never as HTML.

The Vite dev server does not send this header; verify CSP-relevant changes with a production build served by the Go binary.

## Adding a new admin screen

1. **Backend**: add the handler and register it inside the admin group (`r.Use(s.admin, s.adminNetwork)`) in `Router()`, `internal/app/server.go`. Add a Go API test (see [Testing](Testing#writing-a-new-api-test)), including a non-admin `403` check, and a row in `routeTable` (`route_access_test.go`). If the feature is not available in every flavour, add it to `internal/capabilities` and hide the tab with `can()`. See [How-To-Extend](How-To-Extend).
2. **View**: create `web/src/views/admin/MyScreen.vue`. Pattern from `Stats.vue`:

   ```vue
   <script setup>
   import { ref, onMounted } from 'vue'
   import { api } from '../../api'
   import { t } from '../../i18n'
   const data = ref(null), err = ref('')
   onMounted(async () => { try { data.value = await api('/my-endpoint') } catch (e) { err.value = e.message } })
   </script>
   <template>
     <div class="card"><h2>{{ t('My screen') }}</h2><p v-if="err" class="err" role="alert">{{ err }}</p>…</div>
   </template>
   ```
3. **Route**: add `{ path: 'my-screen', component: () => import('./views/admin/MyScreen.vue') }` to the `/admin` children in `router.js`. The parent's `meta: { auth: true, admin: true }` covers it.
4. **Tab**: add `<router-link to="/admin/my-screen">{{ t('My screen') }}</router-link>` in `views/admin/Admin.vue`.
5. **Translations**: run `node web/scripts/i18n-keys.mjs`, add every new key to `web/src/i18n/nl.json` (the Dutch completeness test fails otherwise), optionally `de/fr/es`. New server error strings go into `server-messages.json`. See [Internationalisation](Internationalisation#adding-a-translatable-string).
6. **Test**: `node --test web/src/*.test.mjs`, put non-trivial logic in a `.mjs` helper with its own test, then `npm --prefix web run build` and check the screen in a browser against the built binary.
