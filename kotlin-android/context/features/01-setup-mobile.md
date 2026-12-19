# Feature 01 — Mobile Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none
- App: `kotlin-android`
- Prototype: pending

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the application skeleton so the team is ready to write feature code: a Kotlin 2
single-activity Jetpack Compose app (native Android, edge-to-edge) that builds clean, talks to the
backend through one typed Retrofit + OkHttp client that unwraps the `{ success, data, meta? }`
envelope and attaches a bearer token, persists JWTs encrypted with an Android Keystore key with a
single-flight `401` refresh `Authenticator`, navigates via Navigation Compose with type-safe routes
(auth flow + a protected shell graph) behind one auth gate, themes light/dark from Material 3
design tokens, and localizes through `strings.xml` (en/ru/uz) — all wired with Hilt.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `./gradlew assembleDebug` succeeds from a clean checkout with the committed wrapper; every
      dependency and plugin version comes from `gradle/libs.versions.toml`; KSP (Hilt) runs inside
      the build; `./gradlew installDebug` boots the shell on a device or emulator.
- [ ] One `app` module; every file's `package` matches its directory under
      `app/src/main/kotlin/<package>/`; no wildcard imports; `./gradlew ktlintCheck detekt lintDebug`
      is clean.
- [ ] `core/network` exposes one configured OkHttp + Retrofit client (`kotlinx.serialization`
      converter); the envelope parser yields `ApiResponse<T>` / `PaginationMeta` on success and a
      typed `Failure` on `{ success:false, error }`; `204` carries no body.
- [ ] `core/security` persists the access + refresh JWT pair encrypted with an Android Keystore
      key; no token ever lands in plain `SharedPreferences` / DataStore, logs, or source; the API
      base URL comes from `core/config` (`BuildConfig`), not source.
- [ ] The auth interceptor attaches `Authorization: Bearer <token>`; the `Authenticator` performs
      single-flight refresh on `401`, retries the original request once, and on refresh failure
      clears tokens and routes to `SignInRoute`.
- [ ] `strings.xml` ships en/ru/uz (`values`, `values-ru`, `values-uz`), locale follows the OS with
      an override via the locale switcher, and every visible string resolves through
      `stringResource`.
- [ ] Light/dark `ColorScheme`s both ship from tokens through `AppTheme`; all color/spacing/
      radius/text come from `ui/theme`; no inline `Color(0x…)`, raw `.sp` or magic numbers
      in composables.
- [ ] One `NavHost` mounts the auth flow graph and the protected shell graph (bottom-nav tabs);
      the auth gate in `core/navigation` sends unauthenticated users to `SignInRoute` and keeps
      authed users out of the auth flow.
- [ ] Hilt wires the app (`@HiltAndroidApp` `Application`, `@AndroidEntryPoint` `MainActivity`);
      core bindings (API client, `TokenStore`, `AppConfig`, prefs, session state) are
      constructor-injected, with no global singletons.
- [ ] Tokens-only theming, a11y, lint (ktlint, detekt, Android Lint), build, and tests pass.

## Contract

### Consumed API

- None directly. This feature defines the **client** of the backend envelope contract
  (`/api/v1`, `{ success, data, meta? }` / `{ success:false, error:{ code, message, fields? } }`)
  consumed by every later feature; it makes no real endpoint calls itself. See
  `context/api-context.md`.

### UI / widgets used

- `App.kt` (root composable: `AppTheme` + `AppNavHost`), `core/navigation/*` (`Routes.kt`,
  `AppNavHost.kt`), the protected shell scaffold with its `NavigationBar`, `ui/theme/*`
  (`Color.kt`, `Type.kt`, `Shape.kt`, `Tokens.kt`, `Theme.kt`), and `shared/*` primitives
  (`AppButton`, `AppTextField`, `AppCard`, the async-state scaffold, the locale switcher).

## Notes

### Scope

Paths below are under `app/src/main/kotlin/<package>/` unless they start with `app/` or `gradle/`.

#### Structure

- **Stack & tooling** — Kotlin 2 (K2), Jetpack Compose + Material 3, Gradle Kotlin DSL with a
  version catalog (`gradle/libs.versions.toml`, latest stable versions pinned at `/setup`), one
  `app` module, Hilt (KSP), Navigation Compose, Retrofit + OkHttp + `kotlinx.serialization`,
  DataStore, coroutines + `Flow`, ktlint + detekt + Android Lint. Room is **not** added here —
  the first feature that needs an offline cache adds it. Min / target / compile SDK and the
  application id are the values recorded at `/setup`. Generated code (KSP) is never committed.
- **Entry & root** — `MainActivity.kt` is the single activity: `enableEdgeToEdge()` then
  `setContent { ... }`; it extends `AppCompatActivity` so the per-app locale override works on
  every supported API level. `App.kt` holds the `@HiltAndroidApp` `Application` class and the
  root composable (theme + nav host wiring).
- **Config** (`core/config/`) — `AppConfig`, typed access to `BuildConfig` fields
  (`API_BASE_URL` and similar) declared per build type (`debug`, `release`, and `staging` if the
  developer wants one) in `app/build.gradle.kts`, with `buildFeatures.buildConfig = true`. Values
  come from Gradle properties / CI environment. The API base URL is **never** hardcoded in
  Kotlin source. Product flavors are not used unless the developer approves them.
- **Typed API client** (`core/network/`) — one OkHttp client (timeouts, debug-only
  `HttpLoggingInterceptor` with the `Authorization` header redacted) and one Retrofit instance
  (base URL from `AppConfig`, `kotlinx.serialization` converter); features declare their own
  Retrofit service interfaces in `data/remote`. An envelope parser turns every response into
  `ApiResponse<T>` (`{ data, meta? }`) or maps `{ success:false, error:{ code, message, fields? } }`
  → typed `Failure`; `204` → no body; list responses expose
  `PaginationMeta { page, limit, total, totalPages }`. Envelope/error/pagination types are
  declared once here and imported (never re-declared per feature).
- **Secure token storage** (`core/security/`) — a `TokenStore` that encrypts the access +
  refresh JWT pair with AES-GCM using a key generated and held in the Android Keystore, and
  persists only the ciphertext in a dedicated DataStore. `core/datastore/` wraps a separate
  DataStore for non-secret prefs/flags (locale, theme mode). Tokens never touch plain prefs,
  logs, or source. A key that can no longer decrypt (restore to a new device) is treated as
  signed-out, not a crash.
- **JWT + refresh** (`core/network/`) — an auth interceptor attaches
  `Authorization: Bearer <access>` to `/api/v1` calls (except documented public ones); an OkHttp
  `Authenticator` handles a `401` with a **single-flight** refresh via the refresh token (a
  separate client without the authenticator, so refresh cannot recurse), retries the original
  request once, and on refresh failure clears `TokenStore` and flips session state to signed-out
  (the auth gate then shows `SignInRoute`). These two own all token attach/refresh — features
  never manage tokens by hand.
- **Error layer** (`core/error/`) — a `Failure` sealed interface (`ValidationFailure`,
  `AuthFailure`, `ForbiddenFailure`, `NotFoundFailure`, `ConflictFailure`, `ServerFailure`,
  `NetworkFailure`), an `AppResult<T>` (`Success` / `Error(failure)`) returned by repositories,
  and the exception → `Failure` mapping (status table from `api-context.md`).
  `CancellationException` is always rethrown.
- **i18n** — `app/src/main/res/values/strings.xml` (en, default), `values-ru/`, `values-uz/`;
  supported locales declared in `res/xml/locales_config.xml`; locale resolution follows the OS
  with a user override through per-app language preferences
  (`AppCompatDelegate.setApplicationLocales`). Every user-facing string resolves through
  `stringResource` / `pluralStringResource` — no literals in composables.
- **Theme / tokens** (`ui/theme/`) — `Color.kt` (`AppColors`, the only place raw `Color`
  literals live), `Type.kt` (`AppFonts` + the Material 3 `Typography`), `Shape.kt` (`AppRadius`
  + `Shapes`), `Tokens.kt` (`AppSpacing`, `AppStatusColors` + its `CompositionLocal`) and
  `Theme.kt` (`AppTheme`: light + dark `ColorScheme` via `lightColorScheme` / `darkColorScheme`
  from tokens). Composables read `MaterialTheme.colorScheme.*` / `typography.*` — never restate
  hex.
- **Navigation shell** (`core/navigation/`) — `Routes.kt` declares the `@Serializable` route
  types; `AppNavHost.kt` holds the one `NavHost` with: an auth flow graph (`SignInRoute`,
  `SignUpRoute`, `VerifyEmailRoute`, `ForgotPasswordRoute`, `ResetPasswordRoute`,
  `TwoFactorRoute`), a protected shell graph hosting the bottom-nav tabs (dashboard, messages,
  notifications, settings, plus role-gated admin) in a `Scaffold` + `NavigationBar`, and the
  single auth gate reading session state: unauthenticated → `SignInRoute`, authed-in-auth-flow →
  the shell home. The gate is UX-only; the backend stays the authz source of truth.
- **Hilt wiring** — `@Module`s next to what they provide (`core/network`, `core/security`,
  `core/datastore`, `core/config`) expose the OkHttp/Retrofit client, `TokenStore`, prefs,
  `AppConfig` and coroutine dispatchers, so features inject through constructors, never via
  global singletons. A session-state holder (a `StateFlow`) feeds the auth gate; FEAT-02 fills
  its logic.
- **Shared component kit** (`shared/`) — primitives the features compose: a primary/
  secondary `AppButton`, `AppTextField`, `AppCard`, an async-state scaffold
  (loading skeleton / empty / `Failure` + retry), a locale switcher. Tokens-only, stateless,
  each takes a `modifier`; shared composables registered in `context/ui-context.md`.
- **Out of scope:** any auth/business logic, real feature data wiring, Room, product flavors,
  release signing, tests (FEAT-08).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in
`app/src/test/kotlin/<package>/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
