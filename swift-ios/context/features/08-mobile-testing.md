# Feature 08 — Mobile Testing & QA

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02, FEAT-03, FEAT-04, FEAT-05, FEAT-06, FEAT-07
- App: `swift-ios`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

Complete the test suite for the iOS app. The harness (the two test targets, `Setup.swift`,
`Helpers.swift`, `MainSpec.swift`, `AppSpec.swift`, `e2e/LaunchSpec.swift`) ships with FEAT-01
and every feature ships its own Swift Testing specs; this feature closes the coverage gaps
across FEAT-01–07 and adds the XCUITest e2e flows for the critical auth path — wired to the
commands recorded in `context/architecture.md`.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Test layout matches `context/architecture.md` → Test structure: every spec sits at its mirrored path with the stack suffix; nothing test-related lives under the source root; runner config (globs, setup file, e2e dir, coverage root) points at the test folder.
- [ ] The FEAT-01 harness is intact: `project.yml` declares the `<App>Tests` unit-test target (`test`, `excludes: ["e2e/**"]`) and
      the `<App>UITests` UI-test target (`test/e2e`); `test/` mirrors `App/`; both
      `xcodebuild test … -only-testing:` commands run (commands in `context/architecture.md`).
- [ ] `test/Setup.swift` provides the self-contained environment (fake `AppConfig`, in-memory
      keychain, `URLProtocol` stub) and `test/Helpers.swift` the fixtures, fakes and builders; token
      + auth state are fresh per test; no real network or Keychain I/O in unit tests.
- [ ] `Core/Network` envelope decoder and `Core/Storage` `TokenStore` are unit-tested (envelope/
      `Failure`/`204`/`meta`/status-mapping; token get/set/clear + storage-error handling).
- [ ] `Features/Identity` auth repository, auth view model, and validators are unit-tested (token
      lifecycle, pending-2FA, sign-out; state transitions; accept/reject cases).
- [ ] At least one view-model spec per built feature against fake repositories; assertions branch
      on `error.code`, never localized message text.
- [ ] An XCUITest e2e covers sign-in → dashboard, sign-out, the unauthenticated auth-gate
      redirect, and a preference (language/appearance) check against a mocked API base.
- [ ] Tokens-only theming, a11y, SwiftLint, build, and tests pass.

## Contract

### Consumed API

- None live. Unit tests fake repositories or stub the network layer with `URLProtocol`; e2e
  launches the Debug app with `-uiTestStubs`, which serves the `{ success, data, meta? }`
  envelope in-process — no local server.

### UI / components used

- Test utilities in `test/Helpers.swift` + `test/Setup.swift` (fake `AppContainer` parts,
  fixtures, the `URLProtocol` stub); `test/e2e/*` flows; existing feature view models and
  screens as units under test.

## Notes

### Test layout (HARD)

All tests in this feature follow `context/architecture.md` → **Test structure**: `test/` — `MainSpec.swift`, `AppSpec.swift`, `Setup.swift`, `Helpers.swift`, folders mirroring `App/` (`*Spec.swift`); e2e in `test/e2e/`.

### Scope

#### Unit / view-model harness (shipped by FEAT-01 — verify, extend, never duplicate)

- `project.yml`: the `<App>Tests` target (`bundle.unit-test`, hosted by the app, sources `test`
  with `excludes: ["e2e/**"]`) and the `<App>UITests` target (`bundle.ui-testing`, sources
  `test/e2e`), both in the `<App>` scheme's test action; coverage gathered for the `<App>`
  target. No test dependency is added — Swift Testing and XCTest ship with Xcode. Mirror
  `App/` under `test/`; e2e lives under `test/e2e/`.
- `test/Helpers.swift` — fixtures and builders (JSON envelope bodies, domain models), a fake
  `TokenStore` and hand-written fake repositories conforming to the domain protocols (no
  mocking library). `test/Setup.swift` holds the shared setup: a fake `AppConfig`, the in-memory
  keychain, and the `URLProtocol` stub with the `URLSessionConfiguration` that registers it —
  no assertions in either file.
- Each test builds its own dependencies (a fresh fake store, a fresh view model) — no shared
  mutable state between tests, since Swift Testing runs tests in parallel by default; the suites
  that share the `URLProtocol` stub's handler are marked `.serialized`.
- Specs use `@testable import <App>`, `@Test` functions in a `@Suite` struct named after the
  file (`APIClientSpec`), and `#expect` / `#require`; view-model specs are `@MainActor`.

#### What to test

- `Core/Network` envelope decoder — `{ success:true, data, meta? }` → `ApiResponse<T>` /
  `PaginationMeta`; `{ success:false, error:{ code, message, fields? } }` → typed `Failure`;
  `204` no-body; status → `Failure` mapping (against the `URLProtocol` stub).
- `Core/Network` refresh — two concurrent `401`s trigger exactly one refresh call; the original
  requests are retried once; a failed refresh clears the store.
- `Core/Storage` `TokenStore` — get/set/clear of the access + refresh pair and storage-error
  behavior (against the in-memory keychain).
- `Core/Error` mapping — `URLError`/`DecodingError`/storage errors → the right `Failure` case.
- `Features/Identity` — the auth repository (token persist/clear, session hydration,
  pending-2FA lifecycle, sign-out calling logout then clearing) and the auth view-model state
  transitions (`unknown → authenticated/unauthenticated`); form validators (accept/reject cases).
- One representative view model per built feature against a fake repository:
  identity sign-in / sign-up (validation, submitted request, `error.fields` surfacing on
  inputs); then a list/form view model per feature as FEAT-03–07 land.

#### E2E (XCUITest, to add)

- `test/e2e/` driven by the E2E command in `context/architecture.md`; each flow is an
  `XCTestCase` in `<Flow>Spec.swift` using `XCUIApplication`. Elements are found by
  `accessibilityIdentifier`, never by localized text. Critical flows:
  - sign-in happy path → lands on the dashboard tab; sign-out → returns to sign-in.
  - unauthenticated launch → the auth gate shows sign-in.
  - launching with another language (`-AppleLanguages` launch argument) shows that language;
    appearance follows the system.
- The backend is mocked/stubbed in-process: every flow launches with the `-uiTestStubs
  -resetState` launch arguments, so the Debug app installs FEAT-01's
  `Core/Network/DebugStubProtocol` (a `URLProtocol` serving fixture `{ success, data, meta? }`
  envelopes, compiled only under `#if DEBUG`) and starts from an empty Keychain. A local HTTP
  mock server is not used: ATS blocks plain `http://localhost` and the kit allows no ATS
  exception. `DebugStubProtocol` is the one documented piece of test support under `App/`.
  Default, changeable at `/setup` to a local HTTPS mock server. Assert on rendered
  envelope-shaped data, never on backend internals.

#### Out of scope (by design)

- Visual-regression / snapshot diffing, load/perf testing, on-device cloud test farms.
- CI wiring is noted as a follow-up (run `swiftlint --strict` / format-check / the unit-test
  command on a macOS runner on PR) but not built here.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
