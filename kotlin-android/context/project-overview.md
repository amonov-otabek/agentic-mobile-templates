# Project Overview

A concise, high-level summary of this project. Every agent reads this before any
feature work. This is the **planned foundation for a currently empty project** —
no Android code exists yet; this document defines the canonical stack and shape we
are building toward. Sibling to the `dart-flutter` mobile template; both consume
the same backend API.

## What we are building

A production-grade **native Android app in Kotlin 2 + Jetpack Compose**. A
single-activity, feature-first app that talks to the shared backend monolith API over
HTTPS. Material 3 design, `ViewModel` + `StateFlow` for state, Navigation Compose with
type-safe routes, Hilt for dependency injection, a typed Retrofit + OkHttp client with
`kotlinx.serialization` models, and Keystore-encrypted storage for JWT tokens.

## Goals

1. Ship a hardened mobile foundation: auth (login/register/2FA/refresh), session
   persistence, typed API access, navigation with route guards, theming, i18n, and
   error/empty/loading state handling — production-grade from the first commit.
2. Keep features isolated (`feature/<name>/{data,domain,presentation}`) so they
   can be developed, tested, and reasoned about independently inside one app.

## Platforms

| Surface | Tech | Who uses it |
| --- | --- | --- |
| Android | Kotlin 2, Jetpack Compose, Material 3 | end users on Android phones/tablets |
| Backend it consumes | the shared monolith API (`/api/v1`) over HTTPS | the app, via Retrofit/OkHttp |

The app is a **client only** — it owns no server. All persistence
beyond local cache/tokens lives behind the backend API.

## Core flows

1. A user authenticates (email/phone + password, OAuth, or 2FA) and the app stores
   the returned JWT access + refresh token pair encrypted with an Android Keystore key.
2. Authenticated screens call repositories; an OkHttp interceptor attaches the bearer
   token, and on `401` an `Authenticator` transparently refreshes via the refresh token
   (single-flight) and retries — or routes to login if the refresh fails.
3. Screens render off immutable UI state exposed as `StateFlow` by ViewModels; user actions
   call ViewModel functions → repositories → the API; results update state; composables
   recompose.
4. Navigation runs through one Navigation Compose graph with type-safe routes; auth gating
   in one place keeps protected routes behind auth state and deep-links into the right screen.

## Roles

| Role | Description |
| --- | --- |
| user | standard authenticated account |
| admin | elevated access; admin-only screens shown when the role permits |
| _(guest)_ | unauthenticated; limited to auth + public screens |

Role/permission data comes from the backend on the authenticated profile; the app
gates UI, the API enforces authorization.

## Key constraints

- Tokens live ONLY encrypted under an Android Keystore key (never in plain
  `SharedPreferences` / DataStore, never in code).
- All user-facing strings localized through `strings.xml` / `stringResource` — no
  hardcoded copy in composables.
- The app trusts no response shape — every API payload is parsed through
  `kotlinx.serialization` DTOs; malformed payloads surface as errors, not crashes.
- Every async surface handles loading, empty, error, and success states explicitly.
- Light and dark themes both ship from day one, driven entirely by design tokens.

## In scope (this milestone)

- Feature areas become `context/features/` specs. The first is **01-setup-mobile**
  (Gradle project + package skeleton + core network/theme/navigation/security + config +
  lint). Auth and domain features follow, mirroring the backend's modules.

## Out of scope

- Backend/server work — that lives in the `backends/*` templates and is consumed,
  not built, here.
- iOS, and other Android form factors (Wear OS, TV, Auto) — this milestone is Android
  phones and tablets only.
