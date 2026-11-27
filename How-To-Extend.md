Step-by-step recipes for common changes, with the files to touch, and the checklist before a pull request.

See also: [Code layout](Code-Layout) · [Architecture](Architecture) · [`CONTRIBUTING.md`](https://github.com/sendora-app/sendora/blob/main/CONTRIBUTING.md)

Three rules apply to every recipe:

1. **No SQL outside the adapters.** Core code calls repositories (`s.St.Repos()...`, interfaces in `internal/ports`); every statement lives in `internal/adapters/sqlite` **and** `internal/adapters/postgres`. `go test ./internal/lint/nosql` fails otherwise. Recipe: [`docs/cluster/REPOSITORY-PATTERN.md`](https://github.com/sendora-app/sendora/blob/main/docs/cluster/REPOSITORY-PATTERN.md).
2. **Single DB connection.** Never call `s.St.Repos()` or a helper that queries (settings, `userByID`, `fillMFA`, `logEvent`, ...) while a transaction from `s.St.Repos().Begin` is open; inside it use the `tx` repositories. See [Architecture](Architecture#the-single-connection-rule).
3. **Additive schema only.** See [Data model and migrations](Data-Model-and-Migrations#migration-pattern-additive-only).

## Add a setting

Full walkthrough: [Configuration loader → Adding a new setting](Configuration-Loader#adding-a-new-setting-end-to-end). Short version:

| # | File | Change |
|---|---|---|
| 1 | `internal/store/store.go` → `defaults` | `{"my_key", "system", "default"}` |
| 2 | `internal/app/settings_validation.go` (`boolSettings`/`intSettings`/`validateGeneralSetting`) or a `validateXxxSetting` wired into `normalizeSetting` (`internal/app/admin.go`) | Validation, fail closed |
| 3 | Handler code | Read with `s.St.Setting*` outside transactions; typed helper with a safe fallback |
| 4 | `internal/app/server.go` → `bootstrap` | Only if needed before login |
| 5 | `web/src/views/admin/*.vue` | Input with `:disabled="m('my_key')"` (managed lock), translated label |
| 6 | wiki [Configuration](Configuration) and `docs/configuration.md` | Row in the `SENDORA_*` table |
| 7 | `internal/app/*_test.go` | Admin API and environment variable tests |

`SENDORA_MY_KEY` and `SENDORA_MY_KEY_FILE` work automatically once the key is seeded.

## Add an API route

1. **Pick the group** in `internal/app/server.go` → `Router`:
   * public — before `r.Group(func(r chi.Router){ r.Use(s.auth) ...})`;
   * signed in — inside the `s.auth, s.idempotent` group (guests are limited by `auth` to `GET /api/users/me` and `/api/uploads...` anyway). A public mutating route that should honour `Idempotency-Key` gets `r.With(s.idempotent)`;
   * auditor (read-only, auditors and admins) — inside the nested `s.auditor, s.adminNetwork` group; also add the path to `auditorAllowed` in `audit.go`, or auditors are refused by the `auth` middleware;
   * admin — inside the nested `s.admin, s.adminNetwork` group. A critical administrator action gets `r.With(s.critical("<action>", "<noun>"))` (an `attempted` audit record is written first; 503 if it cannot be stored), and `s.stepUp` in front of it when it needs re-authentication.
2. **Write the handler** as a `*Server` method in the topic file (`shares.go`, `auth.go`, ...):

   ```go
   func (s *Server) renameThing(w http.ResponseWriter, r *http.Request) {
       u := s.ctxUser(r)                                   // nil on public routes
       var b struct{ Name string `json:"name"` }
       if decode(r, &b) != nil {                           // 1 MiB limit
           jerr(w, 400, "bad request")
           return
       }
       if validateText(b.Name, maxShareNameRunes, true) != nil {
           jerr(w, 400, "name too long or contains invalid characters")
           return
       }
       limit := s.St.SettingInt("some_limit", 10)          // settings BEFORE Begin
       ctx := context.Background()
       tx, err := s.St.Repos().Begin(ctx)
       if err != nil { jerr(w, 500, "database error"); return }
       defer tx.Rollback()
       // ... tx.Things().Rename(ctx, ...) only: repositories of the tx ...
       if err := tx.Commit(); err != nil { jerr(w, 500, "database error"); return }
       s.logEvent(u.ID, u.Username, "thing_renamed", "thing#1", "")   // after commit; synchronous audit record
       jout(w, 200, map[string]any{"ok": true})
   }
   ```

   Use `decodeMailRequest` instead of `decode` when unknown fields must be rejected. A new query means a new port method (`internal/ports`), implemented in both adapters with a contract test in `internal/conformance` (see [Add a database column](#add-a-database-column)).

   **Audit log.** Every mutating request is recorded anyway as `api_mutation` by `auditMiddleware`; call `logEvent` (or `logShare` for shares, which writes `share#N`) when the action deserves its own name. `classifyAction` (`audit.go`) derives category and outcome from the action name. Never put passwords, tokens, link IDs, share or file names or secret setting values in `target` or `detail`. List the new action in [`docs/compliance/AUDIT-EVENTS.md`](https://github.com/sendora-app/sendora/blob/main/docs/compliance/AUDIT-EVENTS.md).
3. **Ownership**: check that the row belongs to `u.ID` in the same query (pattern: `ownedShare`, `ownUpload` answer 404, not 403, for foreign IDs).
4. **Rate-limit class** (`internal/app/security.go` → `routeClass`) — needed for anything an anonymous client can use to guess, flood or send mail:
   * `POST /api/auth/...` routes automatically get class `auth` (60/min, JSON only, 401/403 count towards IP blocking).
   * Otherwise add a `case` **above** broader matches (first match wins), return a new class name and limit, and decide whether failures should count (`signInStep` counts every 401/403; `flagged` counts only what the handler marks with `markAuthFailure`) and whether the IP block applies (it applies to every sensitive class except `refresh` and `i18n`).
   * Signed-in routes rarely need a class; mail-sending ones must use `takeMail` (`mailguard.go`).
5. **Large request bodies**: `security` gives every body a fixed 30 s read deadline; only `PATCH /api/uploads/*` and `POST /api/backups/import` get the renewable idle deadline. Extend that condition if the new route streams large uploads; if it is in a group with `s.idempotent`, also add it to `idempotencyExempt` in `idempotency.go` (the middleware reads bodies up to 1 MiB into memory).
6. **Cluster flavour**: state kept in memory (counters, throttles, "used once" sets) is per replica. Use the existing helpers that are shared across replicas (`allowN`, `s.stripe`, the share-unlock and IP-ban counters in `cluster.go`) instead of a new map, and check the feature in `internal/capabilities` if it cannot work in every flavour.
7. **Frontend**: call it through `api()` in `web/src/api.js` (it adds the `Idempotency-Key`).
8. **Tests**: `internal/app/app_test.go` has `newEnv`, `e.setup()`, `e.mkUser`, `e.do(method, path, token, body)`, `e.want(resp, code, what)`. Test unauthenticated, wrong-owner, guest, auditor and admin access, and add the route to `routeTable` in `route_access_test.go` (the test fails for a route without an access policy).

## Add a database column

1. **SQLite:** an exported `MigrateXxx(db *sql.DB) error` in the domain's file of `internal/adapters/sqlite`:
   * `PRAGMA table_info(<table>)` → scan → `rows.Close()`;
   * if missing: `ALTER TABLE <table> ADD COLUMN <name> <type> NOT NULL DEFAULT <value>` (a default that keeps the old behaviour);
   * optional narrow backfill (`WHERE <col> IS NULL`).
2. Call it from a `func (s *Store) migrateXxx() error` in `internal/store/<topic>.go` and append that to `runSchemaMigrations` in `internal/store/store.go` (or `runSettingsMigrations` when it reads or writes setting values, which are encrypted).
3. **PostgreSQL:** a **new migration version** in `internal/adapters/postgres/schema.go` (tenant or platform sequence); never edit a released version.
4. **Port:** add the field to the record type in `internal/ports` and update the column lists and scans in both adapters together (`userCols` + `scanUserRecord`, `shareCols` + `scanShareRecord`, `provCols` + `scanProvider`).
5. **Encryption:** personal data and secrets are stored encrypted per row. Add such a column to `encryptedColumns` in both adapters' `encrypt.go` and seal/open it in the repository like the existing columns; an equality lookup needs a blind index (see `docs/ENCRYPTION.md`).
6. Check `internal/store/import.go`: imported databases run the same migrations; secrets/sessions in the new column may need clearing in `clearImportedSecrets`. Personal data in the new column must be part of the data export and erasure (`gdpr.go`) and of [`docs/compliance/PERSONAL-DATA.md`](https://github.com/sendora-app/sendora/blob/main/docs/compliance/PERSONAL-DATA.md).
7. Tests: in `internal/store/migration_test.go` style (fresh DB, old DB with the column missing, migration run twice), and a contract test for every new or changed port method in `internal/conformance` (`TestEveryPortMethodHasConformanceCoverage` fails without it). Run it against PostgreSQL too with `SENDORA_TEST_PG_DSN` set.

Never drop, rename or retype a column, and never create tables outside the adapters (the one table created on server start, `verification_attempts` via `MigrateVerificationAttempts` in `app.New`, needs its entry in `externalTables` in `internal/store/import.go`).

## Add a mail event

1. `internal/store/mail_defaults.go`:
   * append the event to `MailEvents`;
   * provide default subject and body for all built-in languages in a dedicated function and dispatch it in `MailDefaults` (like `welcomeMailDefaults`, `securityMailDefaults`, `accountMailDefaults`, `passwordMailDefaults`); `legacyMailDefaults` only covers the original events.
   `migrateMailLocalization` (`seedMailTemplates`) then adds the missing `tpl_<event>_<lang>`, `subj_<event>_<lang>` and `tpl_<event>` for the built-in languages.
2. Custom email languages created earlier have **no** rows for the new event: rendering falls back to English, and `putTemplates` (`internal/app/mail.go`) upserts, so an administrator can still save a translation.
3. New variables: add them to `mailVars` in `mail.go` (otherwise templates using them fail validation).
4. Send it: `s.queueMail(to, "", "tpl_<event>", map[string]any{"EmailLanguage": lang, ...})` for fire-and-forget, or `deliverTemplate` when the caller must know the outcome. Links must use `emailBaseURL(r)` and be skipped when it returns false. Charge user-triggered mail with `takeMail`.
5. Bundle import: `validateMailBundle` (`mail_bundle.go`) requires all events except those in `store.OptionalMailEvents`; add the new event there so bundles exported before it existed still import.
6. Admin UI label: `labels` in `web/src/views/admin/Emails.vue` (translated with `tr`).
7. Docs: [Email and notifications](Email-and-Notifications).

## Add a sign-in provider type

Everything is in `internal/app/providers.go` unless noted.

| # | Where | Change |
|---|---|---|
| 1 | `validProvider` | Accept the new `type` and validate its fields (pattern: `normalizeEntra` in `entra.go`). The error text lists the allowed types. |
| 2 | `oauthConfig` | Endpoints and scopes. OIDC-compatible providers only need an issuer; plain OAuth2 ones set `cfg.Endpoint` and return `op == nil` (like `github`). |
| 3 | `oidcStart` | Nonce is only added for OIDC types (`p.Type != "github"`); extend the condition. |
| 4 | `oidcCallback` | Build an `extIdentity{Sub, Email, EmailVerified, Name, Username}`. `Sub` must be a stable, non-reassignable ID (Entra uses `<tenant>:<oid>`). Only set `EmailVerified` if the provider guarantees it. |
| 5 | `resolveExternalUser` | Usually unchanged. Linking is by subject only; email is only used when `trust_email` is on and verified. |
| 6 | `internal/app/config.go` | `providerFields` if the type needs a new field; `applyProviderConfig` mapping. |
| 7 | Frontend | `web/src/views/admin/Providers.vue` form and icon; login button in `web/src/views/Login.vue`. |
| 8 | Docs | [Accounts and authentication](Accounts-and-Authentication), provider table in `docs/configuration.md`. |
| 9 | Tests | `entra_test.go` shows how identities are tested without network access. |

Do not add network calls to other third parties (CONTRIBUTING rule).

## Add a translatable server error message

The frontend translates `error` texts: `ApiError` (`web/src/api.js`) calls `translateMessage(raw)` (`web/src/i18n/mark.mjs`), and the translator registered in `web/src/i18n/index.js` looks the English text up by **exact match**, then tries the known dynamic patterns.

1. Use a fixed English sentence in `jerr(w, code, "...")`. If it is reused or checked in tests, make it a `msgXxx` constant next to the handler (pattern: `msgRecentSignIn` in `auth_policy.go`, `msgMFA*` in `mfa.go`).
2. Add the exact text to the `static` list in `web/src/i18n/server-messages.json`. Texts built with `fmt.Sprintf` go into `dynamic` with their `%s`/`%d` placeholders: the frontend matches a received message against these patterns, translates the pattern and puts the values back (`translateDynamic` in `web/src/i18n/mark.mjs`). Fixed texts are still simpler.
3. Add the Dutch translation to `web/src/i18n/nl.json` (the test `nl: every key is translated` in `web/src/i18n.test.mjs` fails otherwise). Since 0.2.0 German, French and Spanish are complete too: add those translations as well (a missing one falls back to English). Placeholders must match.
4. The server reads `server-messages.json` from the embedded build (`i18n-keys/server-messages.json`, emitted by `web/vite.config.js`) to know which keys an imported language may contain (`internal/app/ui_languages.go` → `knownUIKeys`).

Keep secrets, addresses, tokens and internal details (hosts, paths, raw driver errors) out of error messages; they are shown to users.

## Checklist before a pull request

- [ ] `go vet ./...` and `go test -race -timeout 40m ./...` pass (the `app` package takes several minutes; tests use `store.Open`, a plaintext fixture store), including `internal/lint/nosql` and `internal/conformance`.
- [ ] New port methods are implemented in both adapters and covered in `internal/conformance`; run it against PostgreSQL with `SENDORA_TEST_PG_DSN` when you touched the PostgreSQL adapter.
- [ ] `node --test web/src/*.test.mjs` passes; after UI text changes `node web/scripts/i18n-keys.mjs` was run and `keys.json` is committed.
- [ ] New or changed behaviour has a test — especially authentication, shares, uploads, quotas, database.
- [ ] No SQL outside `internal/adapters`; no repository call on `s.St.Repos()` while a transaction is open; no disk or network work inside a transaction.
- [ ] Migrations are additive and idempotent; SQLite step added to the sequence in `internal/store/store.go`, new PostgreSQL migration version; imports considered.
- [ ] New settings: default, validation, managed lock in the UI, `docs/configuration.md`.
- [ ] New user-visible server messages are in `server-messages.json` and `nl.json`.
- [ ] Sensitive public routes have a rate-limit class; mail sending is charged with `takeMail`.
- [ ] User docs in `docs/` updated.
- [ ] New routes are in `routeTable` (`route_access_test.go`); new audit actions are in `docs/compliance/AUDIT-EVENTS.md`.
- [ ] No personal data, real hostnames, credentials or tokens in code, tests, docs or logs (use `example.com`). Logs and the audit log never contain passwords, tokens, typed usernames, link IDs or share names; IP addresses only while `audit_log_ip` is on.
- [ ] No new third-party network calls.
- [ ] Every commit carries a DCO sign-off (`git commit -s`); contributions are licensed `AGPL-3.0-or-later` (`CONTRIBUTING.md`).
