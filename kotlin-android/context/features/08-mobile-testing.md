# Feature 08 — Mobile Testing & QA

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02, FEAT-03, FEAT-04, FEAT-05, FEAT-06, FEAT-07
- App: `kotlin-android`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

Complete the test suite for the Android app. The harness (deps, `Setup.kt`, `Helpers.kt`,
`MainSpec.kt`, `AppSpec.kt`, the Hilt test runner) ships with FEAT-01 and every feature ships its
own specs; this feature closes the coverage gaps across FEAT-01–07 and adds the instrumented
Compose UI e2e flows for the critical auth path — wired to the commands recorded in
`context/architecture.md`.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Test layout matches `context/architecture.md` → Test structure: every spec sits at its mirrored path with the stack suffix; nothing test-related lives under the source root; runner config (source sets, setup file, e2e dir, coverage root) points at the test folder.
- [ ] The FEAT-01 harness is intact (JUnit 4, MockK, Turbine, `kotlinx-coroutines-test`,
      Robolectric, Compose UI test, Hilt testing, MockWebServer + `okhttp-tls` in the version
      catalog — add here only what is missing); `app/src/test/kotlin/<package>/`
      mirrors `app/src/main/kotlin/<package>/` and `app/src/androidTest/kotlin/<package>/e2e/`
      exists; `./gradlew testDebugUnitTest` and `./gradlew connectedDebugAndroidTest` run (commands
      in `context/architecture.md`).
- [ ] `Helpers.kt` `setAppContent` mounts a composable in `AppTheme` (theme + localization) on a
      Compose test rule; `Setup.kt` provides the main-dispatcher rule and resets token + session
      state between tests; no real Keystore, network or device I/O in JVM specs.
- [ ] `core/network` envelope parser and `core/security` `TokenStore` are unit-tested (envelope/
      `Failure`/`204`/`meta`/status-mapping; token get/set/clear + undecryptable-data handling).
- [ ] `feature/identity` auth repository, session state, ViewModels and validators are unit-tested
      (token lifecycle, pending-2FA, sign-out; state transitions; accept/reject cases).
- [ ] At least one composable spec per built feature against a fake repository; assertions branch on
      `error.code`, never localized message text.
- [ ] An instrumented e2e covers sign-in → dashboard, sign-out, the unauthenticated auth-gate
      redirect, and a preference (locale/theme) check against a mocked API base.
- [ ] Tokens-only theming, a11y, lint (ktlint, detekt, Android Lint), build, and tests pass.

## Contract

### Consumed API

- None live. Unit/JVM UI specs fake repositories + the network layer; e2e points the API base URL at
  a local HTTPS MockWebServer returning the `{ success, data, meta? }` envelope.

### UI / widgets used

- Test utilities in `Helpers.kt` + `Setup.kt` under `app/src/test/kotlin/<package>/` (`setAppContent` wrapping `AppTheme`
  + localization); `e2e/*` flows under `app/src/androidTest/kotlin/<package>/`; existing feature screens/components as units under test.

## Notes

### Test layout (HARD)

All tests in this feature follow `context/architecture.md` → **Test structure**: `app/src/test/kotlin/<package>/` — `MainSpec.kt`, `AppSpec.kt`, `Setup.kt`, `Helpers.kt`, folders mirroring `app/src/main/kotlin/<package>/` (`*Spec.kt`, never `*Test.kt`); e2e in `app/src/androidTest/kotlin/<package>/e2e/`.

### Scope

#### Unit / JVM UI harness (shipped by FEAT-01 — verify, extend, never duplicate)

- Version catalog + `app/build.gradle.kts`: `testImplementation` JUnit 4, MockK, Turbine,
  `kotlinx-coroutines-test`, Robolectric, Compose UI test (`ui-test-junit4`, with
  `ui-test-manifest` as `debugImplementation`), MockWebServer, `hilt-android-testing` (+
  `kspTest`); `androidTestImplementation` Compose UI test, the AndroidX test runner,
  `hilt-android-testing` (+ `kspAndroidTest`), MockWebServer, `okhttp-tls`.
  `testOptions.unitTests.isIncludeAndroidResources = true` for Robolectric;
  `testInstrumentationRunner` = the Hilt test runner; `MainSpec.kt` / `AppSpec.kt` run with
  `@Config(application = HiltTestApplication::class)`.
- `Setup.kt` — a `MainDispatcherRule` (sets `Dispatchers.Main` to a test dispatcher), a fake
  `AppConfig`, an in-memory fake `TokenStore`, and MockWebServer start/stop wiring. No assertions.
- `Helpers.kt` — a `setAppContent { ... }` helper that wraps a composable under test in
  `AppTheme`, plus fixtures (envelope JSON builders, sample domain models) and fake repositories
  (hand-written fakes first; MockK where a fake is not worth it). No assertions.
- Reset secure storage + session state between tests via the fakes (no real Android Keystore
  calls in JVM specs — Robolectric does not provide one).

#### What to test

- `core/network` envelope parser — `{ success:true, data, meta? }` → `ApiResponse<T>` /
  `PaginationMeta`; `{ success:false, error:{ code, message, fields? } }` → typed `Failure`;
  `204` no-body; status → `Failure` mapping (against MockWebServer).
- `core/network` auth — bearer attach; `401` → one refresh for concurrent requests
  (single-flight) → one retry; refresh failure clears tokens (against MockWebServer).
- `core/security` `TokenStore` — get/set/clear of the access + refresh pair and
  undecryptable-data behavior (with a fake cipher; the real Keystore path is covered by e2e).
- `core/error` mapping — `HttpException` / `IOException` / `SerializationException` → the right
  `Failure` variant; `CancellationException` is rethrown.
- `core/session` `SessionState` + `feature/identity` — the auth repository (token persist/clear, session hydration,
  pending-2FA lifecycle, sign-out calling logout then clearing), session state
  transitions (`Unknown → Authenticated/Unauthenticated`) and ViewModel state with Turbine +
  `runTest`; validators (accept/reject cases).
- One representative composable per built feature against a fake repository (Robolectric +
  Compose UI test): identity `SignInForm` / `SignUpForm` (validation, submitted values,
  `error.fields` surfacing on inputs); then a list/form composable per feature as FEAT-03–07 land.

#### E2E (instrumented, to add)

- `app/src/androidTest/kotlin/<package>/e2e/` driven by `./gradlew connectedDebugAndroidTest`
  (device or emulator attached). Critical flows, one `<Flow>Spec.kt` each:
  - sign-in happy path → lands on the dashboard shell tab; sign-out → returns to `SignInRoute`.
  - unauthenticated launch → the auth gate lands on `SignInRoute`.
  - locale switch persists; theme follows the OS.
- The backend is mocked/stubbed: the e2e `Helpers.kt` holds the Hilt test runner and a Hilt test
  module that points the API base URL at an **HTTPS** MockWebServer (`useHttps` with an
  `okhttp-tls` `HeldCertificate`; the same test module supplies an OkHttp client that trusts
  it) — cleartext stays disabled, so a plain `http://localhost` server would be blocked.
  Default, changeable at `/setup` to a debug-only `network_security_config` that permits
  cleartext for `localhost` / `10.0.2.2` (then add `app/src/debug/` to the folder tree). The
  server returns the `{ success, data, meta? }` envelope — assert on rendered envelope-shaped data, never on backend
  internals.

#### Out of scope (by design)

- Visual-regression / screenshot diffing, load/perf testing (Macrobenchmark, baseline profiles),
  on-device cloud test farms.
- CI wiring is noted as a follow-up (run `./gradlew ktlintCheck detekt lintDebug testDebugUnitTest`
  on PR) but not built here.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in
`app/src/test/kotlin/<package>/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
