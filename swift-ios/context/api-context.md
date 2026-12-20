# API Context — Consumed Backend Surface

Machine-readable contract for the backend this app **consumes**: the envelope, auth
model, shared conventions, and the living registry of endpoints the app talks to.
`context/api-rules.md` says how to wire the client; this file IS the contract they
share. Keep it consistent with `context/architecture.md` and with the backend
template's own `api-context.md` (the server is the source of truth).

## Response envelope (every endpoint, no exceptions)

The backend returns one envelope for every response; the app decodes it once in the
network layer (`Core/Network`) into typed `Codable` results before handing data to
repositories.

```swift
// success — decoded into ApiResponse<T>
// { "success": true, "data": <T>, "meta": { ... }? }

// error — decoded into ApiError, then mapped to a Failure
// { "success": false, "error": { "code": "STRING", "message": "STRING", "fields": { "field": ["msg"] }? } }

struct ApiResponse<T: Decodable & Sendable>: Decodable, Sendable {
    let data: T
    let meta: PaginationMeta?
}

struct ApiError: Decodable, Equatable, Sendable {
    let code: String
    let message: String
    let fields: [String: [String]]?
}

struct PaginationMeta: Decodable, Equatable, Sendable {
    let page: Int
    let limit: Int
    let total: Int
    let totalPages: Int
}
```

JSON keys are mapped with explicit `CodingKeys` in each DTO (the API mixes `snake_case`
fields with a camelCase `meta`) — no global key-decoding strategy.

The error is an **object** (`{ code, message, fields? }`), not a bare string. The app
keys behavior off `error.code`; `message` is already localized server-side and may be
shown directly (or remapped to a local string by code).

## Auth model

- Mechanism: **JWT bearer**. Login/refresh return an access token (short-lived,
  ~15m) + refresh token (~7d). The access token is sent as
  `Authorization: Bearer <token>` on every authenticated request.
- Storage: both tokens live in the Keychain (`Core/Storage`) — never in
  `UserDefaults`, logs, or source.
- Refresh: `APIClient` catches `401`, performs a **single-flight** refresh via
  the refresh token (`Core/Network/TokenRefresher`, one in-flight refresh held by an actor),
  retries the original request once, and on refresh failure clears tokens and the root auth
  gate shows sign-in. It never refreshes for an endpoint with `requiresAuth == false` (the
  public endpoints — sign-in, sign-up, refresh, 2FA verify: their `401` is shown inline,
  branching on `error.code`); and when the stored access token differs from the one the failed
  request used (another call already refreshed) it retries with the stored token instead of
  refreshing again — a second refresh would burn the rotated refresh token.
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
- Status → `Failure` mapping (in `Core/Error`):

| Status | `Failure` case | UI treatment |
| --- | --- | --- |
| 400 | `.validation(fields)` | inline field errors |
| 401 | `.auth(code)` | authenticated request: refresh once, on failure → login; public auth endpoint (sign-in, 2FA verify…): inline error by `error.code`, no refresh |
| cancelled request | `.cancelled` | ignored — state stays as it was |
| 403 | `.forbidden` | "not allowed" message |
| 404 | `.notFound` | empty / not-found state |
| 409 | `.conflict` | conflict message (e.g. duplicate) |
| 5xx / network / timeout | `.server` / `.network` | retry affordance |

## Realtime / background (if used)

- The backend exposes realtime over a JWT-authed socket handshake (same token). If a
  feature needs it, the connection lives in `Core/Network` (`URLSessionWebSocketTask`) and
  pushes into view-model state — never directly into views. Add the channel here when first consumed.

## Consumed-endpoints registry (living document)

Updated by the build with every endpoint the app starts calling; checked before adding
a new endpoint definition (reuse > duplicate); audited by `/review`. One row per
`/api/v1` endpoint the app consumes.

| Method | Path | Auth | Feature | Used by (repository / remote) |
| --- | --- | --- | --- | --- |
| _(empty — first row added by the first feature that calls the API)_ |

## Invariants

1. No API call outside a repository (via the feature's `Data/Remote` endpoints) — and no consumed
   endpoint missing from this registry.
2. No response handled outside the envelope decoder — every payload becomes a typed
   model or a typed `Failure`.
3. Shared API types (envelope, error, pagination) are defined once in the network
   layer and imported — never re-declared per feature.
