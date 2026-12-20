# API Context — Consumed Backend Surface

Machine-readable contract for the backend this app **consumes**: the envelope, auth
model, shared conventions, and the living registry of endpoints the app talks to.
`context/api-rules.md` says how to wire the client; this file IS the contract they
share. Keep it consistent with `context/architecture.md` and with the backend
template's own `api-context.md` (the server is the source of truth).

## Response envelope (every endpoint, no exceptions)

The backend returns one envelope for every response; the app parses it once in the
network layer (`core/network`) into typed `@Serializable` results before handing data to
repositories.

```kotlin
// success — parsed into ApiResponse<T>
// { "success": true, "data": <T>, "meta": { ... }? }

// error — parsed into ApiError, then mapped to a Failure
// { "success": false, "error": { "code": "STRING", "message": "STRING", "fields": { "field": ["msg"] }? } }

@Serializable
data class ApiResponse<T>(
    val success: Boolean,
    val data: T,
    val meta: PaginationMeta? = null,
)

@Serializable
data class ApiError(
    val code: String,
    val message: String,
    val fields: Map<String, List<String>>? = null,
)

// error body wrapper — { "success": false, "error": { ... } }
@Serializable
data class ApiErrorResponse(
    val success: Boolean,
    val error: ApiError,
)

@Serializable
data class PaginationMeta(
    val page: Int,
    val limit: Int,
    val total: Int,
    val totalPages: Int,
)
```

All parsing uses the one `Json { ignoreUnknownKeys = true; explicitNulls = false }` instance from
`core/network` — a field the backend adds later must never break the app; snake_case fields
map with `@SerialName`.

The error is an **object** (`{ code, message, fields? }`), not a bare string. The app
keys behavior off `error.code`; `message` is already localized server-side and may be
shown directly (or remapped to a local string by code).

## Auth model

- Mechanism: **JWT bearer**. Login/refresh return an access token (short-lived,
  ~15m) + refresh token (~7d). The access token is sent as
  `Authorization: Bearer <token>` on every authenticated request.
- Storage: both tokens live in the `core/security` `TokenStore`, encrypted with a key held
  in the Android Keystore — never in plain prefs, logs, or source.
- Refresh: an OkHttp `Authenticator` handles `401`, performs a **single-flight** refresh via
  the refresh token (`core/network/TokenRefresher`), retries the original request once, and on
  refresh failure clears tokens and routes to login (auth gating in `core/navigation`).
  It never refreshes for a request that carried no `Authorization` header (the public
  endpoints — sign-in, sign-up, refresh, 2FA verify: their `401` is shown inline, branching on
  `error.code`) or that was already retried; and when the stored access token differs from the
  one on the failed request (another call already refreshed) it retries with the stored token
  instead of refreshing again — a second refresh would burn the rotated refresh token.
- Default posture: treat endpoints as protected unless documented public (auth/health
  /register). The app attaches the token to all `/api/v1` calls except the explicit
  public ones.
- Authorization: roles/permissions come from the authenticated profile; the app gates
  UI, the server enforces access. A `403` means show "not allowed"; a `404` may be the
  server hiding a resource the caller must not know exists.

## Pagination convention

- Request: `?page=1&limit=20` (`page` ≥ 1 default 1; `limit` 1–100 default 20). List
  calls add their own validated filters/sort params.
- Response: items in `data`; `meta: { page, limit, total, totalPages }`. Repositories
  return a typed page object so the UI can drive infinite scroll / pull-to-refresh.

## Validation / error mapping

- The backend validates input and returns `400` with field errors in `error.fields`.
  The app surfaces these per-field on forms (keyed by field name).
- Status → `Failure` mapping (in `core/error`):

| Status | Failure | UI treatment |
| --- | --- | --- |
| 400 | `ValidationFailure(fields)` | inline field errors |
| 401 | `AuthFailure(code)` | authenticated request: refresh once, on failure → login; public auth endpoint (sign-in, 2FA verify…): inline error by `error.code`, no refresh |
| 403 | `ForbiddenFailure` | "not allowed" message |
| 404 | `NotFoundFailure` | empty / not-found state |
| 409 | `ConflictFailure` | conflict message (e.g. duplicate) |
| 5xx / network / timeout | `ServerFailure` / `NetworkFailure` | retry affordance |

## Realtime / background (if used)

- The backend exposes realtime over a JWT-authed socket handshake (same token). If a
  feature needs it, the connection lives in `core/network` and is exposed as a `Flow` that
  repositories and ViewModels collect — never directly into composables. Add the channel here when first consumed.

## Consumed-endpoints registry (living document)

Updated by the build with every endpoint the app starts calling; checked before adding
a new Retrofit service method (reuse > duplicate); audited by `/review`. One row per
`/api/v1` endpoint the app consumes.

| Method | Path | Auth | Feature | Used by (repository / Retrofit service) |
| --- | --- | --- | --- | --- |
| _(empty — first row added by the first feature that calls the API)_ |

## Invariants

1. No API call outside a repository (via a Retrofit service in `data/remote`) — and no consumed
   endpoint missing from this registry.
2. No response handled outside the envelope parser — every payload becomes a typed
   model or a typed `Failure`.
3. Shared API types (envelope, error, pagination) are defined once in the network
   layer and imported — never re-declared per feature.
