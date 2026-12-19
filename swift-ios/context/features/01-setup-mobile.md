# Feature 01 — Mobile Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none
- App: `swift-ios`
- Prototype: pending

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the application skeleton so the team is ready to write feature code: a native iOS app
(iOS 17+, iPhone first) in Swift 6 language mode with strict concurrency and SwiftUI that boots
clean from a generated Xcode project, talks to the backend through one typed `URLSession`
`APIClient` that unwraps the `{ success, data, meta? }` envelope and attaches a bearer token,
persists JWTs in the Keychain with a single-flight `401` refresh, navigates via
`NavigationStack` with typed routes (auth flow + a protected tab shell) behind one auth gate in
the root view, themes light/dark from design tokens, and localizes through the String Catalog
(en/ru/uz) — all wired through one composition root (`AppContainer`).

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `xcodegen generate` creates `<App>.xcodeproj` from the committed `project.yml` (the
      `.xcodeproj` is git-ignored, no hand-edited `.pbxproj`); Swift packages resolve with one
      committed `Package.resolved`; the `<App>` scheme builds and boots the shell on the iOS 17+
      simulator in Debug.
- [ ] Source follows the `App/` tree (one primary type per PascalCase file); Swift 6 language
      mode builds with zero concurrency diagnostics; `swiftlint --strict` and
      `swift format lint --strict --recursive App test` are clean.
- [ ] `Core/Network` exposes one `APIClient` with typed endpoints; the envelope decoder yields
      `ApiResponse<T>` / `PaginationMeta` on success and a typed `Failure` on
      `{ success:false, error }`; `204` carries no body.
- [ ] `Core/Storage` persists the access + refresh JWT pair in the Keychain; no token
      ever lands in `UserDefaults`, logs, or source; the API base URL comes from `AppConfig`
      (`.xcconfig` → `Info.plist`), not source.
- [ ] `APIClient` attaches `Authorization: Bearer <token>`, performs single-flight refresh
      on `401` (one in-flight refresh held by an actor), retries the original request once, and on
      refresh failure clears tokens and the auth gate shows sign-in.
- [ ] `Localizable.xcstrings` carries en/ru/uz, the language follows the system (per-app language
      setting), and every visible string resolves through the String Catalog.
- [ ] Light/dark both ship from asset-catalog colour sets + tokens; all color/spacing/
      radius/font come from `Core/Theme` (`Tokens.swift`, `Theme.swift`, `Typography.swift`); no
      raw `Color(red:…)` / `.red`-style colours or magic numbers in views.
- [ ] `RootView` mounts the auth flow and the protected tab shell (`TabView`, one
      `NavigationStack` + `Router` per tab); the auth gate shows sign-in to unauthenticated users
      and keeps authed users out of the auth flow.
- [ ] `AppContainer` is built once in `Main.swift` and passed through the SwiftUI `Environment`;
      core dependencies (API client, `TokenStore`, routers, config, auth state) are injected
      through initializers, with no singletons.
- [ ] Tokens-only theming, a11y, SwiftLint, build, and tests pass.

## Contract

### Consumed API

- None directly. This feature defines the **client** of the backend envelope contract
  (`/api/v1`, `{ success, data, meta? }` / `{ success:false, error:{ code, message, fields? } }`)
  consumed by every later feature; it makes no real endpoint calls itself. See
  `context/api-context.md`.

### UI / components used

- `App/RootView.swift` (theme, routers, auth gate), `App/Core/Navigation/*` route definitions,
  the protected tab shell, `App/Core/Theme/*` (`Tokens.swift`, `Theme.swift`,
  `Typography.swift`), and `App/Shared/*` primitives (`AppButton`, `AppTextField`, `AppCard`,
  the async-state view, the toast, the language row).

## Notes

### Scope

#### Structure

- **Stack & tooling** — native iOS 17+, Swift 6 language mode (strict concurrency), SwiftUI,
  MVVM with `@Observable` view models, `NavigationStack`, `URLSession` behind `APIClient`,
  `Codable` DTOs, Keychain, `UserDefaults`, String Catalog, SwiftLint (`.swiftlint.yml`) +
  `swift format` (`.swift-format`). The project is defined in `project.yml` (XcodeGen): the
  `<App>` application target (sources `App`), the `<App>Tests` unit-test target (sources `test`
  excluding `e2e/**`), the `<App>UITests` UI-test target (sources `test/e2e`), the `<App>`
  scheme, and three configurations (Debug / Staging / Release). `<App>.xcodeproj` is generated
  and git-ignored — never hand-edited. Dependencies are Swift packages declared in
  `project.yml` only; the scaffold needs none.
- **Entry & root** — `App/Main.swift` holds the `@main` App struct and builds `AppContainer`;
  `App/RootView.swift` is the root view (theme injection, routers, auth gate).
- **Config** (`Config/*.xcconfig` + `App/Core/Config/`) — `Debug.xcconfig`, `Staging.xcconfig`
  and `Release.xcconfig` hold the per-configuration `API_BASE_URL` (and similar non-secret
  values), surfaced through `Info.plist` keys and read once into a typed `AppConfig`. The
  API base URL is **never** hardcoded in source; a missing or malformed value fails at launch
  with a clear message, not later in a request.
- **Typed API client** (`App/Core/Network/`) — `APIClient` over `URLSession` async/await (base
  URL from `AppConfig`, timeouts, `os.Logger` request logging without headers or bodies) plus
  an `Endpoint` type that each feature uses to declare its calls. The envelope decoder turns
  every response into `ApiResponse<T>` (`{ data, meta? }`) or maps
  `{ success:false, error:{ code, message, fields? } }` → typed `Failure`; `204` → no body;
  list responses expose `PaginationMeta { page, limit, total, totalPages }`. Envelope/error/
  pagination types are declared once here and reused (never re-declared per feature).
- **Secure token storage** (`App/Core/Storage/`) — a `TokenStore` protocol with a Keychain
  implementation (a small Security-framework wrapper) for the access + refresh JWT pair, plus
  a `UserDefaults` wrapper for non-secret prefs/flags. Tokens never touch `UserDefaults`,
  logs, or source.
- **JWT + refresh** (`App/Core/Network/`) — `APIClient` attaches
  `Authorization: Bearer <access>` to `/api/v1` calls (except documented public ones), and on a
  `401` performs a **single-flight** refresh via the refresh token (an actor holds the one
  in-flight refresh task), retries the original request once, and on refresh failure clears
  `TokenStore` and flips auth state so the root gate shows sign-in. `APIClient` owns all token
  attach/refresh — features never manage tokens by hand.
- **Error layer** (`App/Core/Error/`) — a `Failure` enum (`validation(fields)`, `auth`,
  `forbidden`, `notFound`, `conflict`, `server`, `network`) and the error → `Failure` mapping
  (status table from `api-context.md`).
- **i18n** (`App/Resources/Localizable.xcstrings` + `App/Core/Localization/`) — one String
  Catalog with en, ru and uz; the language follows the system / per-app language setting. An
  in-app language override is a developer decision; the default language row opens the app's
  page in Settings. Every user-facing string resolves through the catalog — no literals in views.
- **Theme / tokens** (`App/Core/Theme/`) — `Tokens.swift` (`ColorToken` backed by asset-catalog
  colour sets, `Spacing`, `Radius`, `AppFont`), `Typography.swift` (the font roles, scaled with
  Dynamic Type) and `Theme.swift` (the semantic roles, injected with `@Environment(\.theme)`).
  Colour literals live only in `App/Resources/Assets.xcassets`; views read `theme.*` — never
  restate a value.
- **Navigation shell** (`App/Core/Navigation/`) — typed `Route` enums and an `@Observable`
  `Router` (owns a `NavigationStack` path) per flow: an auth flow (`signIn`, `signUp`,
  `verifyEmail`, `forgotPassword`, `resetPassword`, `twoFactor`) and a protected `TabView`
  shell hosting the tabs (dashboard, messages, notifications, settings, plus role-gated admin),
  each tab with its own `NavigationStack`. The auth gate in `RootView` reads auth state:
  unauthenticated → the auth flow, authenticated → the shell. The gate is UX-only; the backend
  stays the authz source of truth.
- **Composition root** (`App/Core/Config/AppContainer.swift`) — builds the concrete core
  dependencies once (`APIClient`, `TokenStore`, prefs, `AppConfig`) and hands them to features
  through initializers; passed down via the SwiftUI `Environment`, never via singletons. An
  auth-state holder feeds the root gate; FEAT-02 fills its logic.
- **Shared view kit** (`App/Shared/`) — primitives the features compose: a primary/
  secondary `AppButton`, `AppTextField`, `AppCard`, an async-state view
  (loading skeleton / empty / `Failure` + retry), a toast, the language row. Tokens-only;
  shared views registered in `context/ui-context.md`.
- **Out of scope:** any auth/business logic, real feature data wiring, iPad-specific layout,
  other Apple platforms, tests (FEAT-08).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
