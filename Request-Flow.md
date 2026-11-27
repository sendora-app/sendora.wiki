What happens to an HTTP request from the socket to the handler: middleware order, security checks, rate limits, idempotency keys, authentication and the JSON helpers.

See also: [Architecture](Architecture) · [Authentication internals](Authentication-Internals) · [How to extend](How-To-Extend#add-an-api-route)

## Order of processing

```
net/http.Server            ReadHeaderTimeout 10s, IdleTimeout 120s          main.go
  [multi/cluster] TenantHost  host → tenant server or platform console       internal/app/mt_host.go
  chi Router                                                                 internal/app/server.go → Router
    1. middleware.Recoverer   panic → 500
    2. s.security             headers, origin checks, deadlines, bans, slots, rate limits   security.go
    3. s.maintenanceMode      503 for /api/* while a DB import is applied   db_import.go
    4. s.auditMiddleware      audit context; api_mutation / access_denied records   audit.go
    route match:
      public routes           /api/health, /api/health/ready, /api/metrics, /api/bootstrap, /api/capabilities, /api/auth/*, /api/shares/{id}..., ...
        r.With(s.idempotent)  POST /api/setup, POST /api/reverse-shares/accept
      r.Group + s.auth + s.idempotent        signed-in routes
        r.Group + s.auditor + s.adminNetwork   audit log and access review (auditors and admins)
        r.Group + s.admin + s.adminNetwork     administrator routes
          r.With(s.stepUp, s.critical(...))    critical actions: step-up, then an "attempted" audit record
    NotFound → s.spa          embedded frontend, index.html fallback
```

All four global middlewares run for **every** request, including static SPA files. `net/http.Server` also limits request headers to 64 KiB (`MaxHeaderBytes`).

In the multi-tenant and Cluster flavours `TenantHost.ServeHTTP` runs first: `GET /api/health` is answered for any host; the console host goes to the platform console; an unknown host, a tenant being imported or deleted gets a plain 404; a suspended tenant gets 503; a secondary host of a tenant is redirected (GET/HEAD, 308) or refused (421); a locked tenant (tenant-managed key not presented, Cluster) only offers `POST /api/unlock` and otherwise answers 423 (`kek_unlock.go`). Then the tenant's own router above handles the request.

## `auditMiddleware` and `critical`

[`internal/app/audit.go`](https://github.com/sendora-app/sendora/blob/main/internal/app/audit.go). The middleware puts an `auditReq` in the request context. After the handler it records, unless the handler already wrote its own outcome:

* a refused request (401/403) of a **signed-in, verified** user as `access_denied` (category `security`, outcome `denied`); requests with no, expired, revoked or forged tokens are not recorded, so the log cannot be flooded from the internet;
* any other mutating request (POST, PUT, PATCH, DELETE) as `api_mutation` with the route pattern and an outcome from the status code;
* a handler panic as failed (status 500).

`s.critical(action, noun)` wraps critical administrator routes (users and roles, settings, providers, backups, import, MFA reset, password reset, exports): it writes an `outcome=attempted` record **before** the handler runs and answers **503** when that record cannot be stored. Audit and access-review exports are recorded this way before they are served. Records are written synchronously; a failed write is retried once and counted. Details: [Audit log](Audit-Log).

## `security` middleware

[`internal/app/security.go`](https://github.com/sendora-app/sendora/blob/main/internal/app/security.go) → `security`. Steps in source order:

| # | Step | Detail |
|---|---|---|
| 1 | Response headers | `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY`; `Strict-Transport-Security: max-age=15552000` when the request is HTTPS (`requestHTTPS`) or the configured URL is https (`secureCookies`); `Cache-Control: no-store` for `/api/`. |
| 2 | JSON only for auth | `POST /api/auth/*` and `POST /api/setup` with a non-empty `Content-Type` other than `application/json` → **415**. |
| 3 | Cross-origin refusal | For every method except GET/HEAD/OPTIONS: `Sec-Fetch-Site: cross-site` → **403**; an `Origin` header that is not the application origin (`sameOrigin`) → **403**. |
| 4 | Route class | `routeClass(r)` picks a rate-limit bucket (table below). |
| 5 | Body read deadline | If there is a body: `SetReadDeadline(now + 30s)` (`requestBodyTimeout`). For `PATCH /api/uploads/...` and `POST /api/backups/import` (up to 4 GiB) the deadline is the transfer idle timeout (60 s) and the body is wrapped in `idleRequestBody`, which renews the deadline on every read and enforces the minimum speed (see [Files, uploads and downloads](Files-Uploads-and-Downloads#transfer-deadlines-and-minimum-speed)). |
| 6 | IP block | Sensitive classes except `refresh` and `i18n`: a blocked address (`ipBlocked`) → **429** with `Retry-After`. |
| 7 | Failure recorder | For the sign-in steps (`login`, `unlock`, `auth` and `mfa` under `/api/auth/mfa/`) and for `setup`, `profile` and `mfa` under `/api/users/me/mfa/`, a `statusRecorder` wraps the writer. A sign-in step counts one failure for the address (`noteIPFailure`) on a **401/403** answer; the other routes only when the handler flagged a rejected credential check (`markAuthFailure`, `hardening.go`). |
| 8 | Auth slot | Sensitive classes take one of 16 `authSlots` (non-blocking; class `oidc` uses its own pool of 8 `oidcSlots`, so a slow issuer cannot block password logins); none free → **429** "too many concurrent authentication requests". |
| 9 | Rate limit | Sensitive classes: `allowRequest(class+":"+ipBanKey(ip), limit, 1 min)` → **429** with `Retry-After: 60`. |
| 10 | Download limit | Class `download`: separate bucket, 120/min per address → **429**. |

"Sensitive" means a non-empty class other than `download`.

### Content-Security-Policy

`security` does **not** set a CSP. CSPs are set where content is served:

| Response | CSP | Code |
|---|---|---|
| SPA files and `index.html` | `spaCSP` (`script-src 'self'`, `frame-ancestors 'none'`, ...; `style-src` allows `'unsafe-inline'` for Vue style bindings) | `server.go` → `spa` |
| Logo, favicon, backgrounds | `default-src 'none'; style-src 'unsafe-inline'; sandbox` | `admin.go` → `serveImage` |
| Inline previews | `default-src 'none'; sandbox` | `shares.go` → `previewShareFile` |

API responses are JSON with `nosniff`; downloads are `application/octet-stream` with `Content-Disposition: attachment` (`serveOpenDisk`).

### Same origin

`sameOrigin` compares scheme and host of `Origin` with `APP_URL`, else setting `application_url`, else the request's own scheme (`requestHTTPS`) and `Host`. A wrong `application_url` therefore breaks every POST from the browser — which is why `validateGeneralSetting` checks it strictly.

### Route classes and limits

`routeClass` (first match wins; limits are per address and minute):

| Class | Matches | Limit | IP block checked | Failures counted |
|---|---|---|---|---|
| `setup` | `/api/setup` | 60 | yes | only when flagged |
| `accept` | `POST /api/reverse-shares/accept` | 60 | yes | no |
| `unlock` | path ends with `/unlock` | 60 | yes | yes |
| `oidc` | `/api/auth/oidc/*` | 60 | yes | no |
| `mfa` | `POST /api/auth/mfa/*` and `POST /api/users/me/mfa/*` | 30 | yes | `/api/auth/mfa/*`; `/api/users/me/mfa/*` only when flagged |
| `profile` | `PUT /api/users/me` | 60 | yes | only when flagged |
| `refresh` | `POST /api/auth/refresh`, `POST /api/auth/logout` | 240 | no | no |
| `login` | `POST /api/auth/login` | 60 | yes | yes |
| `auth` | other `POST /api/auth/*` | 60 | yes | yes |
| `download` | GET/POST `/api/shares/{id}/download[...]`, `/preview/...` | 120 | no | no |
| `i18n` | `GET /api/i18n/*` | 120 | no | no |

Buckets live in `Server.securityBuckets` (max 4096 keys; `evictBuckets` drops expired, then the soonest-expiring quarter). IPv6 addresses are grouped by /64 (`ipBanKey` in `ipban.go`). In the Cluster flavour `allowN` first charges shared counters in PostgreSQL (`sharedAllowN`, `cluster.go`) so the limit holds across web replicas; the `download`, `i18n`, `refresh` and `profile` budgets stay per replica, and a database failure falls back to the in-memory bucket.

### Client address

`clientip.go` → `clientIP`: the TCP peer, unless the peer is in `SENDORA_TRUSTED_PROXIES`; then the right-most `X-Forwarded-For` entry that is not itself a trusted proxy. `requestHTTPS` trusts `X-Forwarded-Proto` only from a trusted peer.

### IP blocking

`ipban.go` → `noteIPFailure`: 10 failures within 10 minutes (`ipBanThreshold`, `ipBanWindow`) block the address for 30 minutes, doubling per strike up to 24 h; strikes are forgotten after 24 h. Bans are persisted in `ip_bans` and loaded at start (`loadIPBans`); in the Cluster flavour the failure counters are shared between replicas. Off when `ip_ban_enabled=false` or `SENDORA_DISABLE_IP_BANS=true`; `ip_ban_allowlist` exempts addresses.

## `idempotent` middleware

[`internal/app/idempotency.go`](https://github.com/sendora-app/sendora/blob/main/internal/app/idempotency.go) → `idempotent`, on the signed-in group and on `POST /api/setup` and `POST /api/reverse-shares/accept`. Only mutating requests that carry an `Idempotency-Key` header (1–128 visible ASCII characters) are affected; the web app sends one with every mutating request.

* The key is claimed in a transaction of its own before the handler runs; only a clean commit lets the handler run.
* A successful response is stored encrypted (above 64 KiB only as a marker) and replayed for a retry with the same key and the same method, path and canonical body (`Sendora-Idempotency: replayed`); the same key for a different request → **422**; a retry while the first attempt runs → **409** with `Retry-After`.
* A failed request (status ≥ 400) releases the key, so a retry runs again. When a commit outcome is unknown the answer is **503** with `Sendora-Outcome: unknown`, and the web app retries with the same key.
* Chunk uploads (`PATCH /api/uploads/{id}/files/{idx}`) and bodies over 1 MiB run without a key (`Sendora-Idempotency: unsupported`). Keys expire after 24 hours (maintenance job).

## `maintenanceMode`

`internal/app/db_import.go` → `maintenanceMode`: a second `POST /api/backups/import/apply` during an apply → 409; while `maintenance` is set, every `/api/*` except `/api/health` → 503 with `Retry-After: 5`.

## `auth` middleware

[`internal/app/auth.go`](https://github.com/sendora-app/sendora/blob/main/internal/app/auth.go) → `auth`:

1. `Authorization: Bearer <token>` required → else 401.
2. JWT parsed with HS256 only and expiry required.
3. Token hash must not be in `revoked_access_tokens` (logout).
4. User loaded by `sub`; `purpose` must be `access`; `credential` claim must equal `credentialVersion(u)`. Failures in steps 1–4 answer 401 through `unauthenticated` and write no audit record.
5. `auditSetActor`; `sessionStillValid`: a disabled account → 401; a token whose session (`sid`) has no refresh token left → 401 "session ended".
6. Guests (`is_guest=1`): their invitation must still be open and unexpired → else 403 "invite no longer valid"; they may only call `GET /api/users/me` and `/api/uploads...` → else 403 "guest session is upload-only".
7. Auditors: only `auditorAllowed` routes → else 403 "auditor accounts are read-only".
8. `expiredPasswordBlocked`: a local password past `account_password_max_age_days` sets `must_change_password`, ends all sessions and answers 401.
9. `must_change_password`: only `GET`/`PUT /api/users/me` → else 403 "password change required".
10. `mfa_enroll` claim: only the enrolment routes (`mfaEnrollAllowed` in `mfa.go`: `/api/users/me` GET/PUT and `/api/users/me/mfa...`) → else 403 "mfa enrollment required".
11. `termsBlocked`: terms acceptance pending → only profile, acceptance, data export and deletion.
12. `next.ServeHTTP(w, withUser(r, u))`.

The middleware makes 3–4 repository calls per request (revocation, user, session, guest invite), each finished before the handler runs.

## `admin` middleware

`auth.go` → `admin`: `ctxUser(r)` must be non-nil and `Admin`, else 403 "forbidden". It only works inside the `auth` group. `audit.go` → `auditor` accepts auditors **and** administrators (both read the same audit log). Both groups also pass `adminNetwork` (`admin_allowlist.go`): with a non-empty `admin_ip_allowlist`, other client addresses get 403 and an `access_denied` record. `stepup.go` → `stepUp` answers 401 `{code:"stepup_required", methods}` unless the session signed in or confirmed within `admin_stepup_minutes` ([Authentication internals](Authentication-Internals#step-up-re-authentication)).

## Reading the current user

```go
u := s.ctxUser(r)          // *User placed by auth; nil on public routes
if u.IsGuest { ... }
```

`ctxUser` and `withUser` are in `server.go`. The `User` struct (`auth.go`) has private fields `passwordHash`, `mfaEpoch`, `loginFailures`, `loginLockedUntil` that never reach JSON. `MFAEnabled`/`MFARequired`/`MFAEnrollRequired` are only filled by `fillMFA(u)` — call it before returning a user, and never with a transaction open.

## JSON helpers

All in `server.go`:

| Helper | Behaviour |
|---|---|
| `jout(w, code, v)` | Sets `Content-Type: application/json`, writes status, encodes `v`. |
| `jerr(w, code, msg)` | `jout(w, code, {"error": msg})`. The message is shown to users and translated by the frontend — see [How to extend](How-To-Extend#add-a-translatable-server-error-message). |
| `decode(r, &v)` | `json.Decoder` over `http.MaxBytesReader(nil, r.Body, 1 MiB)`. Unknown fields are ignored. |
| `decodeMailRequest(w, r, &v)` (`mail.go`) | 1 MiB, `DisallowUnknownFields`, rejects trailing JSON. Used by templates, themes, languages. |

`putSettings` (`admin.go`) decodes with `UseNumber()` so large quota values are not rounded through `float64`.

## Locks used by handlers

`server.go` has four arrays of 64 mutexes, selected by `lockStripe(&locks, key)` (SHA-256 of the key). Handlers take them through `s.stripe(&locks, key)` (`cluster.go`), which in the Cluster flavour also holds a shared lock of the same name (`ports.Lock`, at most 30 seconds' wait) so the critical section is exclusive across replicas:

| Stripes | Key | Used for |
|---|---|---|
| `uploadLocks` | upload session ID | chunk, complete, abort, stale cleanup; `LockUserUploads` takes all 64 during user deletion. |
| `loginLocks` | user ID | login, MFA steps, password reset, profile/admin user updates. |
| `identityLocks` | `invite:<token>`, `external-identities`, `mail-languages` | invitation accept, external account creation, language creation. |
| `verificationLocks` | email | email verification codes. |

Lock order matters: take the stripe first, then `Begin`. Never wait for a stripe while holding a transaction.
