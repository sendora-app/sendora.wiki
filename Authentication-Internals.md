How sign-in, second factors, external providers and sessions work inside the server, with the file and function for each rule.

See also: [Request flow](Request-Flow#auth-middleware) · [Architecture](Architecture#sessions-short-lived-access-tokens-rotating-refresh-tokens) · user docs in [Accounts and authentication](Accounts-and-Authentication)

All code below is in `internal/app/` unless stated otherwise. The SQL behind it lives in the repository adapters (`internal/adapters/sqlite`, `internal/adapters/postgres`, for example `sessions.go` and `users.go`), reached through `s.St.Repos()`.

**Cluster flavour.** Several web replicas serve one tenant, so state that a single process kept in memory is shared through PostgreSQL there: sign-in budgets, address-ban strikes, login lockouts (the `loginLocks` stripe also takes a cluster-wide lock), `mfa_token` single use, step-up confirmations and spent WebAuthn ceremonies (`internal/app/cluster.go`). When the shared state is unavailable, single-use checks refuse (fail closed) and the user starts again.

## Overview

```
POST /api/auth/login ──► password ok? ──no──► 401 "invalid credentials" (+ failure counter)
                              │yes
                     email verified? ──no──► 403 {needs_verification:true}
                              │yes
                     second factor due? ──yes──► 200 {mfa_required, mfa_token, methods}
                              │no                       │
                              │            POST /api/auth/mfa/totp | recovery | webauthn/finish
                              ▼                         ▼
                     sessionResponse: refresh cookie + {access_token, user}
```

## Usernames

| Rule | Code |
|---|---|
| New usernames: 1–64 ASCII letters, digits, `.`, `_`, `-` (`msgInvalidUsername`) | `names.go` → `validUsername`; used by `setup`, `register`, `createUser` |
| Unique regardless of letter case: the user name is sealed and its blind index `users.username_bi` (NFKC, full case folding, HMAC-SHA256 under the tenant's `index` key) has a UNIQUE index | `internal/adapters/sqlite/migrate_lookup.go` → `MigrateLookupIndexes` |
| Login looks the account up by the blind index of the typed name, so matching is case-insensitive | `auth.go` → `login`, `FindLocalByUsername` (`internal/adapters/sqlite/users.go`) |
| Login also accepts an email address if exactly one non-guest account has it (blind index `email_bi`) | `login`, `FindLocalByUniqueEmail` |
| Guests (`is_guest=1`) can never log in with a password | `login` (`is_guest=0` in queries) |
| Accounts created by a sign-in provider get a name derived from the provider (see below); `validUsername` is not applied there | `providers.go` → `resolveExternalUser` |

## Setup code (first run)

`server.go` → `New`: when the `users` table is empty, `setupCode` is `SENDORA_SETUP_CODE` (upper-cased; at least 16 characters, at least 6 distinct, not a repeated or sequential run — otherwise ignored with a log line, `validSetupCode` in `tokens.go`) or a fresh `newSetupCode()` (12 characters from an alphabet without look-alikes, shown as `XXXX-XXXX-XXXX`), printed to the log. A generated code changes on every restart until setup is done.

`auth.go` → `setup`: refuses when any user exists, validates username, compares the code with `subtle.ConstantTimeCompare`, checks the account password policy, then inserts the first (admin) user with `INSERT ... WHERE NOT EXISTS (SELECT 1 FROM users)` (`internal/adapters/sqlite/users.go`) so two parallel setups cannot both win. Failed attempts count towards the address ban and are limited across all addresses (10 per minute).

## Local login and lockout

`auth.go` → `login` (only when local login is enabled: `requireLocalLogin` in `local_login.go`):

1. Look up the account. Unknown account or no local password: compare against `dummyHash` (equal timing), log `login_failed` without the typed name, `rejectLogin` (300 ms delay, 401).
2. Take the stripe lock `s.stripe(&s.loginLocks, userID)` and **reload** the user (aliases share one counter).
3. Locked (`login_locked_until > now`) → dummy compare, 401.
4. bcrypt compare (the database connection is already released). A hash made with a cost below 12 is upgraded after a successful check (`rehashPassword`, `tokens.go`).
5. Update `login_failures`/`login_locked_until` (`RecordLoginAttempt`) with an optimistic condition on `password_hash`, `email`, `must_change_password` (a concurrent credential change makes the update miss → 401).

| Constant | Value | Where |
|---|---|---|
| Failures before lock | 5 | `login`, `mfa.go` → `noteAuthFailure` |
| Lock duration | 15 min | same |
| Counter reset | after the lock expires the next failure counts as 1; success resets | same |

After a correct password: a disabled account is refused (`refuseDisabledSignIn`, `deactivate.go`; also for second factors and providers), and an expired password sets `must_change_password` (`flagExpiredPassword`).

The counter is shared by password, TOTP, recovery code, WebAuthn, the password confirmation in MFA settings (`confirmMFAPassword`), the current password of a profile change and the step-up confirmation; a locked account is refused there too. When a second factor is due, a correct password does **not** reset the counter — only `completeMFALogin` → `clearAuthFailures` does. Administrators can unlock: `POST /api/users/{id}/unlock-login` → `auth_policy.go` → `unlockLogin`. Address-level blocking is separate ([Request flow](Request-Flow#ip-blocking)).

## Account passwords

Hashes: bcrypt cost 12 (`bcryptCost` in `tokens.go`); older hashes are upgraded after a successful login or share unlock.

Every new account password (setup, registration, profile, reset, admin-created user) passes, in order:

1. `account_policy.go` → `requireAccountPassword`: the `account_password_*` settings (min length 8–72, upper/lower/digit/symbol). bcrypt limits passwords to 72 bytes.
2. `password_check.go` → `checkAccountPassword` / `screenAccountPassword`: refused when on the embedded common-password list (`data/common-passwords.txt.gz`), containing the username, the email local part or the application name, or a simple repetition or sequence. With `password_breach_check_online=true`, `passwordBreached` asks the Have I Been Pwned range API with the first 5 hex characters of the SHA-1 (3 s timeout; unreachable = accepted with a log line).
3. `password_rotation.go` → `refusePasswordReuse`: not the current password and not one of the last `account_password_history` (0–24, default 5) hashes in `password_history`. Each comparison is a full bcrypt check, so it runs last. `rememberPasswordTx` stores the replaced hash inside the password-changing transaction and prunes to the newest N.

Password maximum age (`password_rotation.go`): `passwordExpiry` = `users.password_changed_at` + `account_password_max_age_days` (0 = off; 365 on new installations, 0 on upgraded ones). It never applies to guests, accounts without a local password, or `password_rotation_exempt=1`. `flagExpiredPassword` sets `must_change_password` once and records `password_expired`; it runs at sign-in and in the `auth` middleware (`expiredPasswordBlocked`), where a running session is ended (all refresh tokens deleted, 401) so the user signs in again and gets the forced change. `passwordExpiryFields` adds `password_expires_at` / `password_expires_in_days` to the user response; the SPA shows a banner from 14 days before (`web/src/password-expiry.mjs`). The 7-day reminder mail is a maintenance job ([Mail and background jobs](Mail-and-Background-Jobs#the-maintenance-job)).

Self-service changes (`auth.go` → `updateMe`): changing password or email needs `current_password` (a wrong one counts as a failed sign-in). Accounts without a local password (provider-only) instead need a sign-in less than 10 minutes ago (`recentSignIn`, checked against the token's `auth_time`) → else 403 `msgRecentSignIn`.

## Email verification and password reset

| Flow | Code | Notes |
|---|---|---|
| Registration | `register` | Needs `allow_self_registration`, allowed domain (`registration_email_domains`), SMTP configured. Always requires email verification (`verify := true`). A taken email answers like success (no enumeration); a taken username is reported. Accounts are marked `pending_registration=1`. |
| Verify code | `sendVerification`, `verifyEmail` | 8-digit code (constant-time compare), 30 min, max 5 attempts per 30 min (`verification_attempts`), 1 mail/min per user+address. Only a new self-registration (`pending_registration=1`) is signed in (`sessionOrChallenge`); any other account gets a plain confirmation and signs in with its password. |
| Forgot password | `forgotPassword` | Always 200. Only verified, unique, non-guest addresses with a local password; 1/min per user; token valid 1 h (`password_resets`, hash stored); links only from a trusted base URL (`emailBaseURL`). |
| Reset | `resetPassword` | Consumes the token with `DELETE ... RETURNING`, sets the password (screening and history apply), clears lockout, deletes all resets and **all refresh tokens**. A `kind='welcome'` token also marks the email verified. Audited as `password_reset`; the owner gets a `password_changed` notification. |
| Admin reset link | `forceReset` → `sendAdminPasswordReset` (`account_security.go`) | Sets `must_change_password`, ends sessions and mails a one-time reset link (`admin_password_reset`) to the verified address; the administrator never sees it. `PUT /api/users/{id}` refuses a password for another user. |

Unverified self-registrations older than 48 h are deleted by `maintain` ([Mail and background jobs](Mail-and-Background-Jobs#the-maintenance-job)).

## Multi-factor authentication

Policy (`mfa.go`, header comment):

| Setting / column | Values | Meaning |
|---|---|---|
| `mfa_policy` (setting) | `off`, `optional` (default for new installations), `admins`, `privileged` (administrators and auditors), `all` | Corrupt value → `all` (`mfaGlobal`). `off` disables the gate, enrolment and the reminder entirely. A required policy applies only to accounts with a local password. |
| `mfa_reminder_days` | 0–365, default 1 | How long a dismissed "Two-step verification is not set up yet" reminder stays away (kept in the browser, `web/src/mfa-prompt.mjs`); 0 = at the next sign-in. Not shown for `off`, provider accounts or guests. |
| `users.mfa_policy` | `inherit`, `required`, `exempt` | Per-user override; unknown values fail closed to required (`mfaRequired`). |
| `mfa_totp_enabled`, `mfa_webauthn_enabled` | `true`/`false` | Method switches. WebAuthn also needs a usable app URL (`webauthnAvailable`). |

* `mfaGate(u)` — the login needs a second step: not a guest, has a local password, policy not `off`, and has an enabled factor.
* `mfaRequired(u)` / `mfaEnrollRequired(u)` — policy obliges a factor but the user has none. Then the access token gets `mfa_enroll: true` and only enrolment routes work ([Request flow](Request-Flow#auth-middleware)).
* Provider-only accounts and guests are outside Sendora's MFA.

### mfa_token

`mfaToken`: JWT HS256 `{sub, purpose:"mfa", jti, credential, exp: +5 min}`. `parseMFAToken` checks signature, purpose, expiry and that `jti` is not in `mfaUsed` (in-memory `mfaTracker`). After a successful factor, `spendMFAToken` makes the token single use (`mfaUsed.mark`; in the Cluster flavour also a spend shared by every replica, `cluster.go`). The `credential` claim is compared with the reloaded user, so a password change during the 5 minutes kills the token.

### TOTP

`totp.go`: RFC 6238, HMAC-SHA-1, 6 digits, 30 s, ±1 step. `verifyTOTPLogin` stores the matched counter in `user_totp.last_counter` with `WHERE last_counter<?`, so each code works once. Enrolment: `mfaTOTPBegin` (password required, stores an unconfirmed secret) → `mfaTOTPConfirm` (code) → recovery codes created if the user had none.

### Recovery codes

`mfa.go`: 10 codes of 16 symbols from a 32-letter alphabet (80 bits), stored as `sha256("sendora-recovery:" + code)` in `user_recovery_codes`; `verifyRecoveryCode` sets `used_at` atomically. `mfaRecoveryRegenerate` replaces all codes.

### WebAuthn

HTTP wiring in `mfa_webauthn.go`, verification in [`internal/webauthnlite`](https://github.com/sendora-app/sendora/blob/main/internal/webauthnlite/verify.go):

* RP ID and origin come from `APP_URL` / `application_url` via `webauthnlite.RPFromAppURL` (https with a DNS name, or http on localhost).
* Ceremonies are sealed tokens (`wa_ceremony.go`): `.../begin` returns a `challenge_id` that carries kind, user, binding (the mfa_token `jti` for a login), expiry (5 min) and the challenge, encrypted with AES-256-GCM under an HKDF subkey of the server secret (`webauthn-ceremony`). The server keeps no pending ceremonies, so a ceremony begun on one replica finishes on any other. `.../finish` must send the `challenge_id` back; it is spent once (`waCeremonies` keeps spent IDs, at most 4096; the Cluster flavour shares the spend).
* `VerifyAssertion` checks client data type, challenge, origin, RP ID hash, user-presence flag, signature, and returns `ErrCounterRegression` when the signature counter did not increase (treated as failure).
* Registration accepts attestation `none` and `packed` without trust-chain evaluation; max 10 keys per user (`waMaxCredentials`).

### Factor changes

`mfaFactorsChanged`: `mfa_epoch = mfa_epoch + 1` (changes `credentialVersion`, so all access tokens die), delete all refresh tokens, issue a new session for the caller that keeps the original session start. Admin reset is two-step (`account_security.go`): `mfaReset` (`POST /api/users/{id}/mfa/reset`, step-up required) stores a hash in `mfa_reset_requests` and mails a 24-hour single-use confirmation link (`mfa_reset_requested`) to the user's verified address; the factors are removed only when the user confirms (`POST /api/auth/mfa-reset/confirm` → `mfaResetConfirm`), and the user is notified (`mfa_reset_done`). Audited as `mfa_reset_requested` / `mfa_reset_confirmed`. Offline reset: `sendora-db mfa-reset` → `store.ResetUserMFA`.

## External sign-in (OIDC, Entra, Google, GitHub)

`providers.go`. Provider types: `oidc` (issuer URL), `google` (issuer `https://accounts.google.com`), `github` (OAuth2 + GitHub API), `entra` (Microsoft, tenant GUID). Validation: `validProvider`, `normalizeEntra` (`entra.go`).

### Flow

| Step | Code | Detail |
|---|---|---|
| HTTP client | `oidc_client.go` | Discovery, JWKS and token requests use their own client and connection pool: 5 s timeout, at most 3 redirects, loopback, link-local and cloud-metadata addresses refused after DNS resolution (private ranges allowed), no `HTTP_PROXY`/`HTTPS_PROXY`. |
| Start | `oidcStart` | Provider must be enabled. `oauthConfig` requires a trusted base URL (`emailBaseURL`), else 502. Sets cookies `oidc_state` (`<uuid>:<random>`), `oidc_nonce`, `oidc_pkce` (path `/api/auth/oidc`, 10 min, HttpOnly, Lax) and redirects with PKCE S256 (+ nonce for OIDC types). |
| Callback | `oidcCallback` | Checks all three cookies, `state` equality and UUID prefix, clears the cookies, exchanges the code with the PKCE verifier. GitHub: `githubIdentity` (user ID as subject; primary email with its verified flag). Others: ID token verified for the client ID, nonce compared, claims via `oidcIdentity`. |
| Entra checks | `entra.go` → `oidcIdentity` | Issuer equals the configured one, `tid` equals the tenant, `ver` is `2.0`, `oid` is a non-nil UUID. Subject becomes `<tenant>:<oid>`. Entra email claims are ignored. |
| Account | `resolveExternalUser` | See linking rules. |
| Session | `issueSession` then redirect `/?oidc=1` | Only the refresh cookie is set; the SPA then calls `/api/auth/refresh` for an access token. Errors redirect to `/?auth_error=<message>`. |

There is no Sendora MFA step and no password lockout for provider sign-ins. A provider session (method `provider` in `refresh_tokens.auth_method`, or any session of an account without a local password) must sign in at the provider again after `provider_session_max_hours` (default 24, `sessions.go`), so deprovisioning at the identity provider takes effect.

### Account linking rules (`resolveExternalUser`)

Runs under `lockStripe(&s.identityLocks, "external-identities")`.

1. **Existing link** — row in `user_auth_providers` for `(provider_id, provider_user_id = subject)` → that user (guests refused). For Entra, an empty account email is filled once from the UPN as **unverified**.
2. **No link: email is never used to link.** An email is only taken over when the provider is not Entra, `trust_email` is on and the provider says it is verified. If that address already belongs to an account → refuse ("email already has an account; use its existing login").
3. Entra without email: `entraUPNEmail` uses `preferred_username` if it looks like an unused address and is not a B2B `#EXT#` name; stored unverified.
4. `allow_registration` off → "no account linked to this login".
5. Create the user with `password_hash=''` and a username from the provider username, the email local part or `user` (characters outside `[a-zA-Z0-9._-]` removed, numeric suffix until unique), and insert the link — in one transaction.

Links are created **only** here. Users can remove a link (`auth.go` → `unlinkProvider`) but not add one to an existing local account. Guards: the last login method cannot be unlinked; with local login off, an enabled external link must remain, and the last external administrator is protected (`local_login.go` → `refuseLastExternalAdmin`).

Providers set by `SENDORA_PROVIDER_<ID>_*` are `managed=1` and read-only in the admin screen ([Configuration loader](Configuration-Loader#managed-providers)). The type, client ID or issuer of a provider with linked accounts cannot change (`updateProvider`, `applyProviderConfig`).

## Access token

`auth.go` → `accessTokenAt`, HS256 with the HKDF subkey `s.key(keyAccess)` (`tokens.go`; every token kind has its own subkey derived from `Server.Secret`, so tokens from before 0.1.5 no longer verify and everyone signed in again after the upgrade):

| Claim | Meaning |
|---|---|
| `sub` | User ID (string). |
| `purpose` | `access` (other token kinds use `mfa`, `share`, each with its own key). |
| `sid` | Session ID (the refresh-token family's `session_id`). The `auth` middleware refuses the token once that session has no refresh token left (`sessionAlive`), so revoking a session ends its access tokens at once. |
| `amr` | Sign-in method of the session: `password`, `provider` or `invite`. |
| `jti` | Random ID; makes each token unique for the revocation list. |
| `credential` | `credentialVersion(u)` = HMAC-SHA256(`key("credential-version")`, `id:passwordHash:email:mustChange` + `:mfa<epoch>` when epoch ≠ 0) — `security.go`. |
| `auth_time` | Original sign-in time; carried over on refresh. Used by `recentSignIn` checks (`requestAuthTime`). |
| `exp` | now + 15 min. |
| `mfa_enroll` | `true` when MFA is required but not set up; restricts the token to enrolment routes. Decided at issue time, so a stricter policy applies at the next login/refresh. |

Logout (`logout`) puts the access token hash into `revoked_access_tokens` until its expiry and deletes the presented refresh token.

## Refresh tokens

### Issue

`issueSessionSince(w, r, u, start)`: random 32-byte token; its SHA-256 goes into `refresh_tokens(hash, user_id, expires_at = start+30d, issued_at = now, session_started = start, session_id, user_agent, ip, auth_method)` (the IP only while `audit_log_ip` is on; user agent and IP are sealed). A new browser and network sends a `new_signin` notification (`noteSignIn`, `notify_security.go`; only keyed hashes in `user_signin_seen`); `last_login_at` is updated. The `INSERT ... SELECT ... FROM users WHERE id=? AND password_hash=? AND email=? AND must_change_password=? AND disabled_at IS NULL` (`internal/adapters/sqlite/sessions.go`) fails if credentials changed meanwhile (→ "session changed; log in again"). Cookie: `refresh`, path `/api/auth`, HttpOnly, `SameSite=Lax`, `Secure` when HTTPS or the app URL is https.

`sessionStartOf(r)` keeps the original start when a profile or MFA change re-issues the session, so neither the 30-day cap nor `auth_time` restart.

### Rotation (`refresh`)

All in one transaction (settings read before `Begin`):

1. `DELETE FROM refresh_tokens WHERE hash=? AND expires_at>? RETURNING user_id, issued_at, session_started`.
2. Not found → reuse check (below).
3. Session older than 30 days (from `session_started`, else `issued_at`) → end.
4. Guest: invitation must still be open. Provider-only account: must still have an enabled linked provider. Disabled account → end. Provider session older than `provider_session_max_hours` → end. Non-guest: idle check (administrators: the stricter of `idle_logout_minutes` and `admin_idle_logout_minutes`, `effectiveIdleMinutes` in `stepup.go`).
5. Record the old hash in `refresh_spent(hash, user_id, spent_at, expires_at)`.
6. Insert the new token with the same `session_started` and `session_id`; commit; set cookie; answer `{access_token, user}`.

"End" (`end()`) commits the deletion, clears the cookie and answers 401 "session expired".

`auth_time` in the new access token is `session_started`; older rows without it give `auth_time` 0 (no "recent sign-in").

### Reuse detection

If the presented token is not in `refresh_tokens` but is in `refresh_spent`:

| Time since it was rotated | Action |
|---|---|
| < 60 s (`refreshReuseGrace`) | Treated as a race (two tabs, lost response): 401, cookie **not** touched (it may already hold the new token). |
| ≥ 60 s | Token was copied: delete **all** `refresh_tokens` and `refresh_spent` rows of that user, log `session_reuse_detected`, clear cookie, 401. |

Spent rows expire with the session and are removed by `maintain`.

### Idle logout

`idle.go`: setting `idle_logout_minutes` (0–10080, default 60, 0 = off; corrupt value → 60). `idleExpired(minutes, issued_at, now)` is true when the refresh token was last rotated longer ago than the window plus a 20-minute grace (`idleRefreshGrace`; access tokens live 15 minutes, so an active browser rotates more often). The server cannot see individual requests; the browser side (`web/src/idle.mjs`) handles warning and logout in an open tab.

### Sessions list

`sessions.go`: `GET /api/users/me/sessions` lists the caller's sessions (one per `session_id`, with user agent, method, start and last use); `DELETE /api/users/me/sessions/{id}` and `POST /api/users/me/sessions/revoke-others` delete refresh tokens. Administrators sign a user out everywhere with `POST /api/users/{id}/sessions/revoke` (`user_signed_out`). Idle and absolute session ends are audited (`session_expired_idle`, `session_expired`).

## Step-up re-authentication

`stepup.go`. Routes wrapped in `s.stepUp`, or calling `requireStepUp` themselves (deleting or erasing users, role changes, sign-in providers, backup download/delete, import apply, MFA reset requests) and security-setting changes in `putSettings` (`guardSettingsUpdate`) need a sign-in or confirmation not older than `admin_stepup_minutes` (1–60, default 5). Otherwise the server answers 401 `{code:"stepup_required", methods}` and the SPA (`api.js` → `setStepUpHandler`) shows `StepUpDialog.vue`, which posts to `POST /api/auth/step-up` (TOTP code or password) or `/api/auth/step-up/webauthn/begin` + passkey, then retries the request once. Administrators with a factor must use it; without one, the password; provider-only administrators without a factor sign in at the provider again. A confirmation is remembered in memory for that session only (in the Cluster flavour also shared between replicas, `sharedStepUpAt`), never in a token. Wrong attempts count as failed sign-ins.

## Disabled, erased and auditor accounts

| Account state | Effect | Code |
|---|---|---|
| Disabled (`users.disabled_at`) | No sign-in by any method; sessions end and access tokens are refused at once (`sessionStillValid`); share links answer like expired shares; pending uploads and invitations cancelled. | `deactivate.go` |
| Erased (`users.erased_at`) | Shares, files, invites, sessions, factors and password history deleted; account pseudonymised. | `gdpr.go` → `eraseAccount` |
| Auditor (`users.is_auditor`, exclusive with admin) | Read-only: the `auth` middleware allows only `auditorAllowed` routes (own profile, own factors and sessions, data export, terms, `/api/audit*`, `/api/access-review*`). | `audit.go` |
| Terms pending | With `terms_acceptance_required`, only profile, acceptance, data export and deletion work until `POST /api/users/me/terms`. | `terms.go` → `termsBlocked` |

## Administrator network restriction

`admin_allowlist.go` → `adminNetwork` wraps the admin and auditor route groups: with a non-empty `admin_ip_allowlist`, a client address outside the list gets 403 and an `access_denied` record. Saving a list without the caller's address is refused. Recovery: `SENDORA_DISABLE_ADMIN_IP_ALLOWLIST=true`.

### Other session kills

| Event | Effect | Code |
|---|---|---|
| Password or email change (self or admin), password reset | delete refresh tokens, resets, verifications; `credential` changes. An admin email change also marks the address unverified and notifies the old address. | `updateMe`, `updateUser`, `resetPassword` |
| Admin "force reset" | `must_change_password=1`, delete refresh tokens, mail a reset link | `forceReset` |
| Password past its maximum age | `must_change_password=1`, delete refresh tokens, 401 | `expiredPasswordBlocked` |
| MFA factor change/reset | epoch bump + delete refresh tokens | `mfaFactorsChanged`, `mfaResetConfirm` |
| Account disabled / admin sign-out / session revoked | refresh tokens deleted; access tokens refused via `sid` | `disableUser`, `adminRevokeSessions`, `sessions.go` |
| Database import | all sessions, resets, verifications, revocations, bans, MFA reset requests and the stored JWT secret are cleared | `internal/store/import.go` → `clearImportedSecrets` (`sqlite.ClearImportedSecrets`) |
