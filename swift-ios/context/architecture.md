# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned foundation
for an empty native iOS project; keep it locked once building starts.

## Stack

| Layer                 | Technology                                              | Role               |
| --------------------- | ------------------------------------------------------- | ------------------ |
| Platform              | Native iOS, minimum iOS 17 (iPhone first; iPad layout is a developer decision) | target |
| Language              | Swift 6 language mode — strict concurrency, typed throws | all source        |
| UI                    | SwiftUI, light + dark appearance                        | UI system          |
| Project definition    | XcodeGen (`project.yml`); the `.xcodeproj` is generated | targets, schemes, settings |
| State management      | MVVM — `@Observable` view models on `@MainActor`, immutable view state | app/UI state |
| Concurrency           | `async/await` + structured concurrency, actors          | async work         |
| Navigation            | `NavigationStack` + typed `Route` enum, one `Router` per flow | routing      |
| Dependency injection  | initializer injection, one composition root (`AppContainer`) via SwiftUI `Environment` | wiring |
| HTTP client           | `URLSession` async/await behind one `APIClient` (typed endpoints) | API access |
| Models / serde        | `Codable` DTOs, `Sendable` value types                  | immutable models   |
| Secure storage        | Keychain (Security framework wrapper)                   | JWT tokens         |
| Local cache (non-secret) | `UserDefaults`; SwiftData only where a feature needs an offline cache | prefs, flags |
| i18n                  | String Catalog (`Localizable.xcstrings`)                | localized strings  |
| Env / config          | `.xcconfig` per configuration (Debug / Staging / Release) → `Info.plist` → typed `AppConfig`; URLs are stored as `API_SCHEME` + `API_HOST` (`//` starts a comment in an `.xcconfig`) | build-time config |
| Testing               | Swift Testing (`@Test`, `#expect`) for unit + view-model tests, XCUITest for e2e | tests |
| Lint / format         | SwiftLint (`.swiftlint.yml`), `swift format` (the toolchain formatter, `.swift-format`) — the two configs are kept compatible | lint/format |

Package manager: **Swift Package Manager only**, declared in `project.yml` (`packages:`) —
no CocoaPods, no Carthage. Versions are the latest stable at `/setup`, pinned exactly in
`project.yml`; the resolved `Package.resolved` is committed too (the `.gitignore` lines below keep
`<App>.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved`). `project.yml` is the committed
source of truth: the `.xcodeproj` is generated (`xcodegen generate`) and git-ignored — agents
never hand-edit a `.pbxproj`. The template starts with **no third-party runtime packages**;
everything in the table is the Apple SDK or a command-line tool.

Git cannot re-include a file whose parent directory is ignored, so the `.xcodeproj` is ignored
by its contents, level by level — `.gitignore` carries exactly these lines:

```
*.xcodeproj/*
!*.xcodeproj/project.xcworkspace/
*.xcodeproj/project.xcworkspace/*
!*.xcodeproj/project.xcworkspace/xcshareddata/
*.xcodeproj/project.xcworkspace/xcshareddata/*
!*.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/
*.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/*
!*.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved
```

## Commands

| Action | Command |
| --- | --- |
| Generate the project | `xcodegen generate` |
| Resolve packages | `xcodebuild -resolvePackageDependencies -scheme <App>` |
| Run (dev) | `open <App>.xcodeproj`, then Run the `<App>` scheme (Debug) on the simulator |
| Lint (native gate) | `swiftlint --strict` |
| Format check | `swift format lint --strict --recursive App test` |
| Format (write) | `swift format --in-place --recursive App test` |
| Build (typecheck gate) | `xcodebuild build -scheme <App> -configuration Debug -destination 'platform=iOS Simulator,name=<device>'` |
| Unit + view-model tests | `xcodebuild test -scheme <App> -destination 'platform=iOS Simulator,name=<device>' -only-testing:<App>Tests` |
| E2E (XCUITest) | `xcodebuild test -scheme <App> -destination 'platform=iOS Simulator,name=<device>' -only-testing:<App>UITests` |
| Archive (release) | `xcodebuild archive -scheme <App> -configuration Release -destination 'generic/platform=iOS' -archivePath build/<App>.xcarchive` |
| Design lint (UI gate 8) | `python3 .claude/skills/feature-build/scripts/design_lint.py` (changed files; `--all` for every UI file) |

Build, `/review` and `/solve` run exactly these — keep them accurate. `swiftlint --strict` +
`swift format lint --strict` + `xcodebuild build` + the unit-test command are the green-build gate. `<App>` is the scheme and
app target, `<App>Tests` / `<App>UITests` the test targets, `<device>` the simulator name —
`/setup` fills the scheme and the simulator name. Run `xcodegen generate` after every change to
`project.yml` and after adding, moving or deleting a file (the generated project lists files).
Build and test commands need macOS with Xcode: a cloud Linux agent can edit and lint-by-reading
only, and must say so in its report instead of claiming the gates passed.

## Folder structure

One app target, one module (`<App>`); folders are the boundaries, not Swift modules. File names
follow Swift conventions: PascalCase, one primary type per file, the file named after the type
(`AuthRepository.swift`).

```
project.yml                    ← XcodeGen: targets, schemes, configurations, SPM packages
.gitignore, .swiftlint.yml, .swift-format
Config/                        ← Debug.xcconfig / Staging.xcconfig / Release.xcconfig
App/                           ← all app source
├── Main.swift                 ← entry: the `@main` App struct, builds AppContainer
├── RootView.swift             ← root view: theme, router, auth gate
├── AppDelegate.swift          ← only once FEAT-06 needs it (APNs device-token callbacks), attached with @UIApplicationDelegateAdaptor
├── Core/
│   ├── Network/               ← APIClient, Endpoint, envelope types, TokenRefresher (actor), DebugStubProtocol (#if DEBUG, e2e only)
│   ├── Session/               ← SessionStore (@MainActor @Observable: status, user) — read by the root gate, flipped by APIClient
│   ├── Storage/               ← Keychain token store, UserDefaults prefs wrapper
│   ├── Navigation/            ← Route enums, Router, tab shell
│   ├── Error/                 ← Failure type, error → Failure mapping
│   ├── Config/                ← AppConfig (typed Info.plist values), AppContainer
│   ├── Theme/                 ← Tokens.swift, Theme.swift, Typography.swift (the design tokens)
│   └── Localization/          ← locale helpers, formatters
├── Features/<Name>/           ← one folder per feature (see Feature shape)
├── Shared/                    ← cross-feature views, extensions, utils (no feature logic)
└── Resources/                 ← Assets.xcassets (incl. colour sets), Localizable.xcstrings, Info.plist, <App>.entitlements (FEAT-06)

test/                          ← mirrors App/ for unit + view-model tests (see Test structure)
test/e2e/                      ← end-to-end flows only (XCUITest target)
```

### Feature shape (every `Features/<Name>/`)

```
Data/
  DTO/            ← Codable DTOs (API row shapes) + DTO → domain mapping
  Remote/         ← typed Endpoint definitions and the remote data source (uses APIClient)
  Repository/     ← repository implementations (map DTO → domain, errors → Failure)
Domain/
  Model/          ← plain immutable domain types (structs / enums, Sendable)
  Repository/     ← repository protocols
  UseCase/        ← single-purpose business operations (optional, for complex flows)
Presentation/
  <Name>ViewModel.swift  ← @Observable view model(s) + their immutable state
  Screens/        ← route-level views (one per screen)
  Components/     ← feature-local views composed by screens
```

Every file an agent creates must fit this tree; test files follow
**Test structure** below. New top-level folders at the project root or under `App/`
require developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── MainSpec.swift             ← bootstrap: App struct + AppContainer wiring
├── AppSpec.swift              ← root view: theme, router, auth gate
├── Setup.swift                ← setup: self-contained env (fake config, in-memory keychain, URLProtocol stub)
├── Helpers.swift              ← fixtures, fakes, builders
├── Core/                      ← mirrors App/Core: Network/, Navigation/, Storage/, …
├── Features/<Name>/           ← mirrors the feature: Data/, Domain/, Presentation/
├── Shared/                    ← mirrors App/Shared
└── e2e/                       ← <Flow>Spec.swift (end-to-end only, XCUITest target)
```

Source → spec mapping:

```
App/Main.swift                                         → test/MainSpec.swift
App/RootView.swift                                     → test/AppSpec.swift
App/Core/Network/APIClient.swift                       → test/Core/Network/APIClientSpec.swift
App/Features/Identity/Data/Repository/LiveAuthRepository.swift
  → test/Features/Identity/Data/Repository/LiveAuthRepositorySpec.swift
```

1. **One location only.** Every test file lives under `test/` at the project root (end-to-end: `test/e2e/`) — never next to a source file, never inside a module/feature folder, never in a second test folder (no `<App>Tests/`, no `<App>UITests/` folders).
2. **Fixed root files — nothing else at the root.** `MainSpec.swift` covers bootstrap only: `AppContainer` wiring, built through its initializer with fakes (`AppContainer(config:tokenStore:session:)`) — the unit-test bundle is hosted by the app, so `Main.swift` detects a test host (`ProcessInfo.processInfo.environment["XCTestConfigurationFilePath"] != nil`) and shows an empty view without building the live container; no spec ever runs against the real Keychain, config or network. `AppSpec.swift` covers the root view only: theme, router, auth gate. `Setup.swift` is the setup file: fake `AppConfig`, in-memory keychain, `URLProtocol` stub registration — no assertions, no simulator settings needed. `Helpers.swift` holds fixtures, fakes and builders — no assertions. Besides these four, the root holds only mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same folder names, same file name, plus the `Spec.swift` suffix (`AuthViewModel.swift` → `AuthViewModelSpec.swift`) — never `Tests.swift`. Xcode discovers tests by `@Test` / `XCTestCase`, not by file name, so the suffix is free to follow the kit.
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in the same change.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the file that owns it — never in a "global" / "misc" / "utils" spec.
6. **Specs import only source code and the helpers file** — `@testable import <App>` plus what `Helpers.swift` / `Setup.swift` declare; never a type or a fixture defined inside another spec.
7. **End-to-end tests** live only in `test/e2e/`, named `<Flow>Spec.swift` (an `XCTestCase` using `XCUIApplication` — XCUITest does not run under Swift Testing). Unit/integration specs never go there; the e2e folder may hold one `Helpers.swift` of its own (launch arguments, mock-API fixtures).
8. **Runner config follows the folder.** In `project.yml` the unit-test target (`<App>Tests`) takes `test` with `excludes: ["e2e/**"]`, the UI-test target (`<App>UITests`) takes `test/e2e`, and coverage measures the `<App>` target (`App/`). Files with no behaviour (a protocol, a `Route` enum, catalogs in `Resources/`) get no spec. If the config disagrees with this section, fix the config in the same change.
9. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`, `e2e/`) are identical across all stacks, so a developer moving between a TS and a Python API finds the same layout. A change to this rule is applied to every template at once.
10. **Legacy layout is drift, not precedent.** If existing code or a feature spec places tests elsewhere (e.g. an `<App>Tests/` folder or `*Tests.swift` files), new and modified tests still follow this section; moving the old ones is its own change — surface the drift to the developer, never silently mass-move files.

## Boundary rules (HARD)

1. **Views render; view models hold logic.** Views read state and send intents
   only — no API calls, no business logic, no `URLSession` or `APIClient` inside a view.
2. **Repositories own all data access.** Every API/storage call goes through a
   repository; presentation never touches `APIClient`, the Keychain, `UserDefaults` or
   SwiftData directly.
3. **No raw DTOs in the UI.** Data-layer DTOs map to domain models; views bind
   to domain models / view state, never to raw JSON or response DTOs.
4. **Models are immutable.** DTOs, domain models and view state are `struct` / `enum`
   value types with `let` properties, `Equatable` and `Sendable`; never mutate shared state —
   the view model replaces its `state` with a new value.
5. **Tokens-only theming.** Every color, font, spacing, and radius comes from
   `Core/Theme` (`Tokens.swift`, `Theme.swift`, `Typography.swift`, backed by asset-catalog
   colour sets). No inline colour, no magic numbers.
6. **Features do not import each other's internals.** Cross-feature reuse goes
   through `Shared/` or a domain protocol — not by reaching into another feature's
   `Data`/`Presentation`. `Core/` never depends on a feature: token refresh
   (`Core/Network/TokenRefresher`) and session state (`Core/Session/SessionStore`) live in `Core/`.
7. **One direction of dependency:** `Presentation → Domain ← Data`. Domain depends on
   nothing concrete (no SwiftUI, no `URLSession`); Data implements Domain protocols; only
   `AppContainer` knows the concrete types.

## Cross-cutting invariants

- **Config via `.xcconfig`** (one per configuration, surfaced through `Info.plist` and
  typed in `Core/Config/AppConfig`); the API base URL is never hardcoded in source.
- **Tokens in the Keychain only** — the `Core/Storage` wrapper; never `UserDefaults`,
  never logs.
- **`APIClient` owns auth**: it attaches the bearer token and performs single-flight refresh
  on `401` through `Core/Network/TokenRefresher` (an actor holding the one in-flight refresh;
  it calls `POST /auth/refresh` on a bare `URLSession`, never through the `401` path), retrying
  the original request once; a failed refresh clears tokens and flips
  `Core/Session/SessionStore` so the root auth gate shows sign-in. An `Endpoint` carries
  `requiresAuth`: a `401` on a `requiresAuth == false` endpoint (sign-in, sign-up, refresh, 2FA
  verify) never refreshes — it maps to `.auth(code)` shown inline. Before refreshing, the actor
  compares the token the failed request used with the stored one and just retries when they
  differ. `Core/` never imports a feature.
- **Response envelope (consumed):** the app parses the backend envelope —
  - success: `{ success: true, data, meta? }`
  - error: `{ success: false, error: { code, message, fields? } }`
  - lists: `data` is the items array; `meta: { page, limit, total, totalPages }`.
  See `context/api-context.md` for the contract.
- **All errors become typed `Failure`s** at the repository boundary; the UI renders
  `Failure` states, never raw errors or stack traces.
- **Every user-facing string** is localized via the String Catalog — no string literals in
  views beyond localization keys.
- **Strict concurrency stays on.** UI state is `@MainActor`; shared mutable state lives in an
  actor. `@unchecked Sendable`, `nonisolated(unsafe)` and `@preconcurrency` need a written reason.
- **One composition root.** `AppContainer` builds every concrete dependency once and is passed
  through the SwiftUI `Environment`; no singletons (`static let shared`), no DI framework.

## Decisions log

Locked decisions agents must not re-litigate.

- **Native iOS only, SwiftUI, minimum iOS 17, Swift 6 language mode** — iPhone first; an
  iPad layout is a developer decision. iOS 17 gives `@Observable`, String Catalogs and
  SwiftData without back-ports. No UIKit screens unless a developer approves a specific gap.
- **XcodeGen `project.yml` over a committed `.xcodeproj`** — a readable, mergeable project
  definition; the `.xcodeproj` is generated and git-ignored, and nobody hand-edits a `.pbxproj`.
- **Swift Package Manager only** — dependencies are declared in `project.yml`; no CocoaPods
  or Carthage.
- **MVVM with `@Observable` view models over TCA / Combine** — `@MainActor` view models,
  immutable view state, unidirectional flow, `async/await` + structured concurrency; no
  Combine in new code unless a developer approves (one state model across features).
- **`NavigationStack` with a typed `Route` enum and one `Router` per flow** — typed
  destinations, programmatic paths, and auth gating in one place (the root view).
- **Initializer injection through `AppContainer` over a DI framework** — compile-checked,
  testable with plain fakes, nothing to learn.
- **`URLSession` behind one `APIClient` over a networking library** — typed endpoints,
  `Codable` DTOs, bearer token, single-flight refresh on `401` in an actor, retry once.
- **Keychain for tokens, `UserDefaults` for non-secret prefs, SwiftData only for an offline
  cache a feature needs** — the backend stays the source of truth.
- **String Catalog (`Localizable.xcstrings`) for i18n; `.xcconfig` per configuration
  (Debug / Staging / Release) for config.**
- **SwiftLint + `swift format`; Swift Testing for unit and view-model tests, XCUITest for
  end-to-end** — tests live under root `test/` with the `Spec.swift` suffix, following the
  kit's layout instead of Xcode's default `<App>Tests/` folders.
- **Clean-ish layering (`Data`/`Domain`/`Presentation`)** — feature-first folders with
  a one-way dependency rule; not full DDD, just enough to keep UI off the network.
