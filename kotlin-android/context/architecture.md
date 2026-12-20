# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned foundation
for an empty native Android project; keep it locked once building starts.

## Stack

| Layer                 | Technology                                              | Role               |
| --------------------- | ------------------------------------------------------- | ------------------ |
| Platform              | Native Android (single-activity app, edge-to-edge); `androidx.appcompat` (`AppCompatActivity`, per-app locales) + `androidx.core:core-splashscreen` | app platform |
| Language              | Kotlin 2 (K2 compiler) — null safety, sealed types, coroutines | all source  |
| UI                    | Jetpack Compose + Material 3 (`androidx.compose.material3`), light + dark | UI system |
| Build                 | Gradle Kotlin DSL + version catalog (`gradle/libs.versions.toml`), one `app` module | build, deps |
| State management      | `ViewModel` + `StateFlow` + immutable UI state data classes (unidirectional data flow) | app/UI state |
| Async                 | Kotlin coroutines + `Flow`                              | concurrency        |
| Dependency injection  | Hilt (KSP)                                              | wiring             |
| Navigation            | Navigation Compose, type-safe `@Serializable` routes, one nav graph | routing/deep links |
| HTTP client           | Retrofit + OkHttp (auth interceptor + `Authenticator`)  | API access         |
| Models / serde        | `kotlinx.serialization` (Retrofit kotlinx-serialization converter) | DTOs, routes |
| Secure storage        | AES-GCM with a key held in the Android Keystore; ciphertext in a dedicated DataStore | JWT tokens |
| Local cache (non-secret) | Room (offline cache, only where a feature needs it); DataStore (prefs, flags) | cache, prefs |
| i18n                  | `res/values*/strings.xml` via `stringResource`          | localized strings  |
| Env / config          | build types (product flavors on approval) + `BuildConfig` fields | build-time config |
| Testing               | JUnit 4 + MockK + Turbine + `kotlinx-coroutines-test`; Robolectric + Compose UI test (JVM); Compose UI test instrumented (e2e); Hilt testing (JVM + instrumented); OkHttp MockWebServer (+ `okhttp-tls` for HTTPS in e2e) — all wired by FEAT-01 | tests |
| Lint / format         | ktlint (Gradle plugin `org.jlleitschuh.gradle.ktlint`, config `.editorconfig`) + detekt (plugin `io.gitlab.arturbosch.detekt`, config `config/detekt/detekt.yml`) + Android Lint (`warningsAsErrors`) | lint/format |
| Codegen               | KSP (Hilt, Room) + the serialization compiler plugin — run inside the Gradle build | generated code |

Build tool: **Gradle** through the committed wrapper (`./gradlew`). Every dependency and
plugin version lives in `gradle/libs.versions.toml` (latest stable, pinned there at `/setup`) —
no version literals in `build.gradle.kts`. Generated code (KSP output under `app/build/`) is
never committed and never hand-edited. Min / target / compile SDK are set at `/setup`.

## Commands

| Action | Command |
| --- | --- |
| Resolve deps | `./gradlew :app:dependencies --configuration debugRuntimeClasspath` |
| Run (dev) | `./gradlew installDebug` (device or emulator attached; then launch the app) |
| Lint — style (native gate) | `./gradlew ktlintCheck` |
| Lint — static analysis | `./gradlew detekt` |
| Lint — Android | `./gradlew lintDebug` |
| Format | `./gradlew ktlintFormat` |
| Typecheck | `./gradlew compileDebugKotlin` |
| Unit + JVM UI tests | `./gradlew testDebugUnitTest` (one feature: `--tests "<package-dotted>.feature.identity.*"`, e.g. `com.example.app.feature.identity.*`) |
| E2E / instrumented | `./gradlew connectedDebugAndroidTest` (device or emulator attached) |
| Build APK (debug) | `./gradlew assembleDebug` |
| Build AAB (release) | `./gradlew bundleRelease` |
| Design lint (UI gate 8) | `python3 .claude/skills/feature-build/scripts/design_lint.py` (changed files; `--all` for every UI file) |

Build, `/review` and `/solve` run exactly these — keep them accurate. `./gradlew ktlintCheck
detekt lintDebug` + `./gradlew testDebugUnitTest` + `./gradlew assembleDebug` are the
green-build gate. If product flavors are approved later, the task names gain the flavor
(`testDevDebugUnitTest`) — update this table in the same change.

## Folder structure

`<package>` is the application package as a path (e.g. `com/example/app`), fixed at `/setup`.
In a Gradle `--tests` filter the same package is written with dots (`<package-dotted>`, e.g.
`com.example.app`). A file's `package` declaration always matches its directory; no wildcard imports.

```
app/
├── build.gradle.kts               ← the only module build file (build types, BuildConfig fields)
└── src/
    ├── main/
    │   ├── AndroidManifest.xml
    │   ├── kotlin/<package>/
    │   │   ├── MainActivity.kt    ← the single activity: enableEdgeToEdge() + setContent { App root }
    │   │   ├── App.kt             ← `class MainApplication : Application` (@HiltAndroidApp) + root composable `App()`: theme, nav host
    │   │   ├── core/
    │   │   │   ├── network/       ← OkHttp, Retrofit, Json, auth interceptor, Authenticator, TokenRefresher, envelope types
    │   │   │   ├── session/       ← SessionState (interface + StateFlow holder): read by the auth gate, flipped by the Authenticator
    │   │   │   ├── database/      ← Room database, shared DAOs/converters (only when a feature caches)
    │   │   │   ├── datastore/     ← DataStore wrapper for non-secret prefs (theme mode, flags) — the locale override is owned by AppCompat
    │   │   │   ├── security/      ← Keystore-backed cipher + TokenStore (encrypted tokens)
    │   │   │   ├── navigation/    ← Routes.kt (serializable routes), AppNavHost.kt, auth gating
    │   │   │   ├── error/         ← Failure types, AppResult, exception → Failure mapping
    │   │   │   └── config/        ← typed access to BuildConfig (AppConfig)
    │   │   ├── ui/theme/          ← Color.kt, Type.kt, Shape.kt, Tokens.kt, Theme.kt (the design tokens)
    │   │   ├── feature/<name>/    ← one package per feature (see Feature shape)
    │   │   └── shared/            ← cross-feature composables, extensions (no feature logic)
    │   └── res/                   ← values*/strings.xml, font/, drawable/, xml/
    ├── test/kotlin/<package>/     ← unit + JVM UI tests, mirrors main (see Test structure)
    └── androidTest/kotlin/<package>/e2e/   ← end-to-end flows only
gradle/libs.versions.toml          ← every dependency and plugin version
.editorconfig                      ← ktlint config (Compose naming exceptions)
config/detekt/detekt.yml           ← detekt config (Compose naming, theme-file exceptions)
build.gradle.kts, settings.gradle.kts, gradle.properties, gradlew
```

### Feature shape (every `feature/<name>/`)

```
data/
  remote/         ← Retrofit service interface + @Serializable DTOs (API row shapes)
  local/          ← Room entities + DAOs, or DataStore access (optional)
  repository/     ← repository implementations (map DTO → domain, exceptions → Failure)
  <Name>DataModule.kt   ← Hilt module: binds the repository, provides the Retrofit service
domain/
  model/          ← plain immutable domain types (data classes, sealed types)
  repository/     ← repository interfaces
  usecase/        ← single-purpose business operations (optional, for complex flows)
presentation/
  <Name>ViewModel.kt    ← @HiltViewModel; exposes one StateFlow<<Name>UiState>
  <Name>UiState.kt      ← immutable UI state data class (+ its sealed sub-states)
  screen/         ← route-level composables (one per screen)
  component/      ← feature-local composables composed by screens
```

A feature with several screens has one `ViewModel` + `UiState` pair per screen, named after
the screen. Every file an agent creates must fit this tree; test files follow
**Test structure** below. New top-level packages under `<package>/`, and any new Gradle
module, require developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
app/src/test/kotlin/<package>/
├── MainSpec.kt                ← MainActivity / Application wiring only
├── AppSpec.kt                 ← root composable: theme, navigation, localization
├── Setup.kt                   ← setup: main-dispatcher rule, fake config, fakes wiring
├── Helpers.kt                 ← compose test helpers, fixtures, fakes
├── core/                      ← mirrors main core: network/, navigation/, security/, …
├── ui/theme/                  ← mirrors main ui/theme
├── feature/<name>/            ← mirrors the feature: data/, domain/, presentation/
└── shared/                    ← mirrors main shared
app/src/androidTest/kotlin/<package>/e2e/   ← <Flow>Spec.kt (end-to-end only)
```

Source → spec mapping (all under `app/src/`):

```
main/kotlin/<package>/MainActivity.kt                  → test/kotlin/<package>/MainSpec.kt
main/kotlin/<package>/core/network/EnvelopeParser.kt   → test/kotlin/<package>/core/network/EnvelopeParserSpec.kt
main/kotlin/<package>/feature/identity/data/repository/AuthRepositoryImpl.kt
  → test/kotlin/<package>/feature/identity/data/repository/AuthRepositoryImplSpec.kt
```

1. **One location only.** Every test file lives under `app/src/test/kotlin/<package>/` (end-to-end: `app/src/androidTest/kotlin/<package>/e2e/`) — the source sets Gradle requires — never next to a source file, never inside `src/main`, never in a second test folder or a per-feature test source set.
2. **Fixed root files — nothing else at the root.** `MainSpec.kt` covers bootstrap only: `MainActivity` / `Application` (Hilt) wiring. `AppSpec.kt` covers the root composable only: theme, navigation, localization wiring. `Setup.kt` is the setup file: the main-dispatcher rule, fake `AppConfig`, fake secure storage, MockWebServer wiring — no assertions, no device needed. `Helpers.kt` holds compose test helpers (`setAppContent`), fixtures and fakes — no assertions. Besides these four, the root holds only mirrored folders; `e2e/` sits in the `androidTest` source set.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same package, same file name, plus the `Spec` suffix (`AuthRepositoryImpl.kt` → `AuthRepositoryImplSpec.kt`, class `AuthRepositoryImplSpec`) — never `Test.kt`. Gradle finds test classes by their JUnit annotations, not by name, so the suffix needs no runner config. The one named exception (rule 2): `App.kt` holds two declarations — `MainSpec.kt` covers `MainActivity.kt` + `MainApplication` (in `App.kt`), `AppSpec.kt` covers the root composable `App()` (in `App.kt`); these are the only two specs not named after their source file.
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in the same change.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the file that owns it — never in a "global" / "misc" / "utils" spec.
6. **Specs import only source code and the helpers file** (`Setup.kt` / `Helpers.kt`) — never another spec, never a fixture defined inside another spec.
7. **End-to-end tests** live only in `app/src/androidTest/kotlin/<package>/e2e/`, named `<Flow>Spec.kt`. Unit/JVM UI specs never go there; the e2e folder may hold one `Helpers.kt` of its own (Hilt test runner, MockWebServer routes, launch fixtures).
8. **Runner config follows the folder.** `./gradlew testDebugUnitTest` runs `src/test`; `./gradlew connectedDebugAndroidTest` runs `src/androidTest`; coverage, when enabled, measures `src/main`. Robolectric needs `testOptions.unitTests.isIncludeAndroidResources = true`. Generated code (KSP output) gets no spec. If the Gradle config disagrees with this section, fix the config in the same change.
9. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`, `e2e/`) are identical across all stacks, so a developer moving between a TS and a Python API finds the same layout. Documented exception for this stack: Gradle fixes the test source sets, so the tree lives at `app/src/test/kotlin/<package>/` (e2e at `app/src/androidTest/kotlin/<package>/e2e/`) instead of one root `test/` folder, and the root files use Kotlin's PascalCase (`MainSpec.kt`, `AppSpec.kt`, `Setup.kt`, `Helpers.kt`). A change to this rule is applied to every template at once.
10. **Legacy layout is drift, not precedent.** If existing code or a feature spec places tests elsewhere (e.g. a feature's own test source set, `*Test.kt` files, or unit specs under `androidTest`), new and modified tests still follow this section; moving the old ones is its own change — surface the drift to the developer, never silently mass-move files.

## Boundary rules (HARD)

1. **Composables render; ViewModels hold logic.** Composables read state and send events
   only — no API calls, no business logic, no Retrofit / Room / DataStore inside a composable.
2. **Repositories own all data access.** Every API/storage call goes through a
   repository; presentation never touches Retrofit, OkHttp, Room, DataStore or `TokenStore`
   directly.
3. **No raw DTOs in the UI.** Data-layer DTOs and Room entities map to domain models;
   composables bind to domain models / UI state, never to raw JSON or response DTOs.
4. **Models are immutable.** All DTOs, domain models and UI state are `data class`es with
   `val` properties and read-only collections; never mutate — produce a new value with
   `copy()` (`MutableStateFlow.update { it.copy(...) }`).
5. **Tokens-only theming.** Every color, text style, spacing, and radius comes from
   `ui/theme` (`MaterialTheme` + `Tokens.kt`). No inline `Color(0x…)`, no magic numbers.
6. **Features do not import each other's internals.** Cross-feature reuse goes
   through `shared/` or a domain interface — not by reaching into another feature's
   `data`/`presentation`. The one exception: `core/navigation/AppNavHost.kt` imports each
   feature's `presentation/screen` to mount it. `core/` never imports a feature for anything
   else: token refresh (`core/network/TokenRefresher`) and session state
   (`core/session/SessionState`) live in `core/` and features call them.
7. **One direction of dependency:** `presentation → domain ← data`. Domain depends on
   nothing concrete (no Android, Retrofit or Room imports); data implements domain
   interfaces; Hilt binds them.

## Cross-cutting invariants

- **Config via `BuildConfig`** (typed in `core/config`), set per build type in
  `app/build.gradle.kts`; the API base URL is never hardcoded in source.
- **Tokens encrypted at rest only** — `core/security` `TokenStore`, AES-GCM with a key held
  in the Android Keystore; never plain `SharedPreferences` / DataStore, never logs.
- **Auth interceptor** attaches the bearer token (read from `TokenStore`'s in-memory cache);
  an OkHttp `Authenticator` performs single-flight refresh on `401` through
  `core/network/TokenRefresher` (its own Retrofit service on a client without the
  authenticator), retrying the original request once; a failed refresh clears tokens and flips
  `core/session/SessionState` to signed-out. The `Authenticator` gives up (`null`) when the
  failed request carried no `Authorization` header (public endpoints: sign-in, sign-up,
  refresh, 2FA verify — their `401` is an inline `AuthFailure`) or was already retried
  (`response.priorResponse != null`); when the stored access token differs from the one on the
  failed request it retries with the stored token without refreshing.
- **One `Json`** — `Json { ignoreUnknownKeys = true; explicitNulls = false }`, provided once by
  Hilt from `core/network`; snake_case API fields map with `@SerialName`.
- **Response envelope (consumed):** the app parses the backend envelope —
  - success: `{ success: true, data, meta? }`
  - error: `{ success: false, error: { code, message, fields? } }`
  - lists: `data` is the items array; `meta: { page, limit, total, totalPages }`.
  See `context/api-context.md` for the contract.
- **All errors become typed `Failure`s** at the repository boundary; the UI renders
  `Failure` states, never raw exceptions or stack traces. `CancellationException` is
  always rethrown.
- **Every user-facing string** is localized via `strings.xml` + `stringResource` — no
  literals in composables.
- **Lifecycle-aware collection** — composables collect state with
  `collectAsStateWithLifecycle()`; work runs in `viewModelScope`, never `GlobalScope`.

## Decisions log

Locked decisions agents must not re-litigate.

- **Native Android only, Compose + Material 3** — no XML layouts, no Fragments; one
  activity, edge-to-edge. iOS is a separate template.
- **Single `app` module with feature packages** — package boundaries plus the boundary
  rules keep features apart; multi-module is introduced only when a developer approves it.
- **ViewModel + `StateFlow` (UDF) over an MVI framework** — one immutable UI state per
  screen, events in, state out; no extra state library.
- **Hilt over manual DI / Koin** — compile-time checked graph, first-party ViewModel and
  test support.
- **Navigation Compose with type-safe routes** — serializable route types, one nav graph,
  auth gating in one place (`core/navigation`), deep links declared on the routes.
- **Retrofit + OkHttp + `kotlinx.serialization` over Ktor / Moshi / Gson** — interceptors
  and `Authenticator` for auth/refresh, typed services, one Kotlin-native serializer for
  DTOs and routes.
- **Keystore-encrypted tokens, DataStore for prefs, Room only for offline cache** — secrets
  never sit in plain storage; Room is added by the first feature that needs an offline cache.
- **Clean-ish layering (`data`/`domain`/`presentation`)** — feature-first packages with
  a one-way dependency rule; not full DDD, just enough to keep UI off the network.
- **Version catalog + build types** — versions only in `gradle/libs.versions.toml`;
  environments are build types with `BuildConfig` fields; product flavors need approval.
- **Tests in the Gradle source sets, `Spec.kt` suffix** — `src/test` mirrors `src/main`;
  e2e in `src/androidTest/.../e2e/`; never `Test.kt`.
