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
      single-flight refresh on `401` through `core/network/TokenRefresher`, retries the original
      request once, and on refresh failure clears tokens and flips `core/session/SessionState`
      so the gate shows `SignInRoute`; a `401` on a request without a bearer never refreshes.
- [ ] `strings.xml` ships en/ru/uz (`values`, `values-ru`, `values-uz`), locale follows the OS with
      an override via the locale switcher, and every visible string resolves through
      `stringResource`.
- [ ] Light/dark `ColorScheme`s both ship from tokens through `AppTheme`; all color/spacing/
      radius/text come from `ui/theme`; no inline `Color(0x…)`, raw `.sp` or magic numbers
      in composables.
- [ ] One `NavHost` mounts the auth flow graph and the protected shell graph (a five-item bottom
      bar: dashboard, messages, notifications, settings, More);
      the auth gate in `core/navigation` sends unauthenticated users to `SignInRoute` and keeps
      authed users out of the auth flow.
- [ ] Hilt wires the app (`@HiltAndroidApp` `Application`, `@AndroidEntryPoint` `MainActivity`);
      core bindings (API client, `TokenStore`, `AppConfig`, prefs, session state) are
      constructor-injected, with no global singletons.
- [ ] The test harness is wired: test deps in the version catalog, `Setup.kt`, `Helpers.kt`,
      `MainSpec.kt` and `AppSpec.kt` under `app/src/test/kotlin/<package>/`, the Hilt test runner in
      `app/src/androidTest/kotlin/<package>/e2e/Helpers.kt`; `./gradlew testDebugUnitTest` collects
      and passes the scaffold specs (envelope parser, `TokenStore`, `Authenticator`, error mapping).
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
  DataStore, `androidx.appcompat`, `androidx.core:core-splashscreen`, coroutines + `Flow`,
  ktlint + detekt + Android Lint. Lint wiring (all three clean, warnings are failures): the
  Gradle plugins `org.jlleitschuh.gradle.ktlint` and `io.gitlab.arturbosch.detekt` in the
  version catalog; a root `.editorconfig` with
  `ktlint_function_naming_ignore_when_annotated_with = Composable` and
  `ktlint_standard_filename = disabled`; `config/detekt/detekt.yml` (built on the default
  config) with `naming.FunctionNaming.ignoreAnnotated: ['Composable']` and
  `style.MagicNumber.excludes: ['**/ui/theme/**']`; `lint { warningsAsErrors = true }` in
  `app/build.gradle.kts`. If a default rule still rejects idiomatic Compose, fix it in these
  two config files with a written reason — never with per-file suppressions. Room is **not** added here —
  the first feature that needs an offline cache adds it. Min / target / compile SDK and the
  application id are the values recorded at `/setup`. Generated code (KSP) is never committed.
- **Entry & root** — `MainActivity.kt` is the single activity: `enableEdgeToEdge()` then
  `setContent { ... }`; it extends `AppCompatActivity` so the per-app locale override works on
  every supported API level — so the activity theme extends `Theme.AppCompat.DayNight.NoActionBar`
  (an AppCompat activity crashes at launch on any other parent), and the manifest declares
  `androidx.appcompat.app.AppLocalesMetadataHolderService` with `autoStoreLocales=true` (keeps
  the override on API < 33). `installSplashScreen()` runs before `super.onCreate` with
  `setKeepOnScreenCondition { session status is Unknown }`. `App.kt` holds the
  `@HiltAndroidApp` `class MainApplication : Application` and the root composable `App()`
  (theme + nav host wiring) — the one file with two declarations.
- **Config** (`core/config/`) — `AppConfig`, typed access to `BuildConfig` fields
  (`API_BASE_URL` and similar) declared per build type (`debug`, `release`, and `staging` if the
  developer wants one) in `app/build.gradle.kts`, with `buildFeatures.buildConfig = true`. Values
  come from Gradle properties / CI environment. The API base URL is **never** hardcoded in
  Kotlin source. Product flavors are not used unless the developer approves them.
- **Typed API client** (`core/network/`) — one OkHttp client (timeouts, debug-only
  `HttpLoggingInterceptor` with the `Authorization` header redacted) and one Retrofit instance
  (base URL from `AppConfig`, `kotlinx.serialization` converter built on the one Hilt-provided
  `Json { ignoreUnknownKeys = true; explicitNulls = false }`); features declare their own
  Retrofit service interfaces in `data/remote`. An envelope parser turns every response into
  `ApiResponse<T>` (`{ data, meta? }`) or maps `{ success:false, error:{ code, message, fields? } }`
  → typed `Failure`; `204` → no body; list responses expose
  `PaginationMeta { page, limit, total, totalPages }`. Envelope/error/pagination types are
  declared once here and imported (never re-declared per feature).
- **Secure token storage** (`core/security/`) — a `TokenStore` that encrypts the access +
  refresh JWT pair with AES-GCM using a key generated and held in the Android Keystore, and
  persists only the ciphertext in a dedicated DataStore. It takes the cipher as an injected
  interface (so JVM specs use a fake) and keeps the decrypted pair in an in-memory `@Volatile`
  cache, filled at hydration and on every write — the synchronous auth interceptor reads the
  cache only, never DataStore. `core/datastore/` wraps a separate DataStore for non-secret
  prefs/flags (theme mode); the locale override is stored by AppCompat, not here. Tokens never
  touch plain prefs, logs, or source. A key that can no longer decrypt (restore to a new device) is treated as
  signed-out, not a crash.
- **JWT + refresh** (`core/network/`) — an auth interceptor attaches
  `Authorization: Bearer <access>` to `/api/v1` calls (except documented public ones); an OkHttp
  `Authenticator` handles a `401` with a **single-flight** refresh: it calls
  `core/network/TokenRefresher`, which owns its own Retrofit service for `POST /auth/refresh` on
  a separate client without the authenticator (so refresh cannot recurse) and writes the rotated
  pair to `TokenStore`; it then retries the original request once, and on refresh failure clears
  `TokenStore` and flips `core/session/SessionState` to signed-out (the auth gate then shows
  `SignInRoute`). The `Authenticator` returns `null` (no refresh) when the failed request had no
  `Authorization` header or `response.priorResponse != null`; inside its `synchronized` block it
  first compares the stored access token with the one on the failed request and, if they differ,
  retries with the stored token without refreshing. It is the one place `runBlocking` is
  allowed. These own all token attach/refresh — features never manage tokens by hand, and
  nothing in `core/` imports a feature.
- **Error layer** (`core/error/`) — a `Failure` sealed interface (`ValidationFailure`,
  `AuthFailure`, `ForbiddenFailure`, `NotFoundFailure`, `ConflictFailure`, `ServerFailure`,
  `NetworkFailure`), an `AppResult<T>` (`Success` / `Error(failure)`) returned by repositories,
  and the exception → `Failure` mapping (status table from `api-context.md`).
  `CancellationException` is always rethrown.
- **i18n** — `app/src/main/res/values/strings.xml` (en, default), `values-ru/`, `values-uz/`;
  supported locales declared in `res/xml/locales_config.xml`; locale resolution follows the OS
  with a user override through per-app language preferences
  (`AppCompatDelegate.setApplicationLocales` — the only store of the override; no copy in DataStore). Every user-facing string resolves through
  `stringResource` / `pluralStringResource` — no literals in composables.
- **Theme / tokens** (`ui/theme/`) — `Color.kt` (`AppColors`, the only place raw `Color`
  literals live), `Type.kt` (`AppFonts` + the Material 3 `Typography`), `Shape.kt` (`AppRadius`
  + `Shapes`), `Tokens.kt` (`AppSpacing`, `AppStatusColors` + its `CompositionLocal`) and
  `Theme.kt` (`AppTheme`: light + dark `ColorScheme` via `lightColorScheme` / `darkColorScheme`
  from tokens, every role set per the mapping table in `ui-context.md`). The Inter Regular /
  SemiBold / Bold files are bundled in `res/font/`. Composables read `MaterialTheme.colorScheme.*` / `typography.*` — never restate
  hex.
- **Navigation shell** (`core/navigation/`) — `Routes.kt` declares the `@Serializable` route
  types; `AppNavHost.kt` holds the one `NavHost` with: an auth flow graph (`SignInRoute`,
  `SignUpRoute`, `VerifyEmailRoute`, `ForgotPasswordRoute`, `ResetPasswordRoute`,
  `TwoFactorRoute`), a protected shell graph hosting a five-item bottom bar (dashboard, messages,
  notifications, settings, More) in a `Scaffold` + `NavigationBar` — Material 3 allows at most
  five. `MoreScreen` (`shared/`) lists every other destination as rows: payments, plus the
  role-gated analytics, audit and admin users; later features add their row and route there,
  never a sixth bar item. (Default split — which destinations sit in the bar is changeable at
  `/setup`, the five-item limit is not.) And the
  single auth gate reading session state: unauthenticated → `SignInRoute`, authed-in-auth-flow →
  the shell home. The gate is UX-only; the backend stays the authz source of truth.
- **Hilt wiring** — `@Module`s next to what they provide (`core/network`, `core/security`,
  `core/datastore`, `core/config`) expose the OkHttp/Retrofit client, `TokenStore`, prefs,
  `AppConfig` and coroutine dispatchers, so features inject through constructors, never via
  global singletons. `core/session/SessionState` (an interface + its `StateFlow` holder:
  `status: Unknown | Authenticated | Unauthenticated`, `user`) feeds the auth gate and is
  flipped by the `Authenticator`; FEAT-02 drives it from sign-in / sign-out / hydration.
- **Shared component kit** (`shared/`) — primitives the features compose: a primary/
  secondary `AppButton`, `AppTextField`, `AppCard`, an async-state scaffold
  (loading skeleton / empty / `Failure` + retry), a locale switcher, `MoreScreen`. Tokens-only, stateless,
  each takes a `modifier`; shared composables registered in `context/ui-context.md`.
- **Test harness** (`app/src/test/kotlin/<package>/`, `app/src/androidTest/kotlin/<package>/e2e/`)
  — version catalog + `app/build.gradle.kts`: `testImplementation` JUnit 4, MockK, Turbine,
  `kotlinx-coroutines-test`, Robolectric, Compose UI test (`ui-test-junit4`, with
  `ui-test-manifest` as `debugImplementation`), MockWebServer, `hilt-android-testing` (+
  `kspTest` Hilt compiler); `androidTestImplementation` Compose UI test, the AndroidX test
  runner, `hilt-android-testing` (+ `kspAndroidTest` Hilt compiler), MockWebServer, `okhttp-tls`;
  `testOptions.unitTests.isIncludeAndroidResources = true`; `testInstrumentationRunner` set to
  the Hilt test runner declared in `e2e/Helpers.kt`. Files: `Setup.kt` (main-dispatcher rule,
  fake `AppConfig`, in-memory fake `TokenStore`, MockWebServer wiring), `Helpers.kt`
  (`setAppContent`, fixtures, fakes), `MainSpec.kt` (`MainActivity` + `MainApplication` wiring,
  `@Config(application = HiltTestApplication::class)`), `AppSpec.kt` (root composable), and the
  mirrored specs for what this feature builds (envelope parser, `Authenticator` + `TokenRefresher`,
  `TokenStore`, error mapping). From here on every feature ships its own specs with its code;
  FEAT-08 completes coverage and adds the e2e flows.
- **Out of scope:** any auth/business logic, real feature data wiring, Room, product flavors,
  release signing, the e2e flows and cross-feature coverage pass (FEAT-08).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in
`app/src/test/kotlin/<package>/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
