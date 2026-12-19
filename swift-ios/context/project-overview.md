# Project Overview

A concise, high-level summary of this project. Every agent reads this before any
feature work. This is the **planned foundation for a currently empty project** —
no Swift code exists yet; this document defines the canonical stack and shape we
are building toward. Sibling to the `dart-flutter` mobile template; both consume
the same backend API.

## What we are building

A production-grade **native iOS app in Swift 6 + SwiftUI** (minimum iOS 17, iPhone
first). One app target, feature-first, that talks to the shared backend monolith API over
HTTPS. SwiftUI with token-driven theming, MVVM with `@Observable` view models,
`NavigationStack` with typed routes, a typed `URLSession` `APIClient` for the API,
immutable `Codable` models, and the Keychain for JWT tokens. The project is defined by
XcodeGen (`project.yml`); dependencies come through Swift Package Manager only.

## Goals

1. Ship a hardened mobile foundation: auth (login/register/2FA/refresh), session
   persistence, typed API access, navigation with an auth gate, theming, i18n, and
   error/empty/loading state handling — production-grade from the first commit.
2. Keep features isolated (`App/Features/<Name>/{Data,Domain,Presentation}`) so they
   can be developed, tested, and reasoned about independently inside one app.

## Platforms

| Surface | Tech | Who uses it |
| --- | --- | --- |
| iOS | Swift 6, SwiftUI, iOS 17+ | end users on iPhone (iPad layout is a developer decision) |
| Backend it consumes | the shared monolith API (`/api/v1`) over HTTPS | the app, via `APIClient` (`URLSession`) |

The app is a **client only** — it owns no database and no server. All persistence
beyond local cache/tokens lives behind the backend API.

## Core flows

1. A user authenticates (email/phone + password, OAuth, or 2FA) and the app stores
   the returned JWT access + refresh token pair in the Keychain.
2. Authenticated screens call repositories; `APIClient` attaches the bearer
   token, and on `401` transparently refreshes via the refresh token (single-flight)
   and retries — or the root auth gate shows sign-in if the refresh fails.
3. Screens render off immutable state held in `@Observable` view models; user actions call
   view-model methods → repositories → the API; results replace the state; views update.
4. Navigation runs through `NavigationStack` with typed `Route` enums and one `Router` per
   flow; the root view gates the protected shell on auth state.

## Roles

| Role | Description |
| --- | --- |
| user | standard authenticated account |
| admin | elevated access; admin-only screens shown when the role permits |
| _(guest)_ | unauthenticated; limited to auth + public screens |

Role/permission data comes from the backend on the authenticated profile; the app
gates UI, the API enforces authorization.

## Key constraints

- Tokens live ONLY in the Keychain (never in `UserDefaults`, never in code).
- All user-facing strings localized through the String Catalog
  (`Localizable.xcstrings`) — no hardcoded copy in views.
- The app trusts no response shape — every API payload is decoded through `Codable`
  DTOs; malformed payloads surface as errors, not crashes.
- Every async surface handles loading, empty, error, and success states explicitly.
- Light and dark themes both ship from day one, driven entirely by design tokens.
- Building and testing need macOS with Xcode; `project.yml` is the project's source of
  truth and the `.xcodeproj` is generated.

## In scope (this milestone)

- Feature areas become `context/features/` specs. The first is **01-setup-mobile**
  (XcodeGen project + folder skeleton + core network/theme/navigation/storage + config +
  lint). Auth and domain features follow, mirroring the backend's modules.

## Out of scope

- Backend/server work — that lives in the `backends/*` templates and is consumed,
  not built, here.
- Android, macOS, watchOS, visionOS and app extensions — this milestone is the iOS app only.
