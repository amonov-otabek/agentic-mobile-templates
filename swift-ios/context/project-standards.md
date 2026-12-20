# Project Standards

Implementation rules for all code. The planned standard for this native iOS
app (foundation for an empty project). Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file and relevant context before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less.
3. **Every change is verifiable** — if it can't be tested or observed, it isn't done.
4. **Clean over clever** — boring, readable views and view models win.
5. **One thing at a time** — never mix refactoring with feature work.
6. **Failures are expected** — handle errors as first-class flow (typed `Failure`s).
7. **Fix root causes** — never patch symptoms or wrap broken code.

## Write the smallest complete change

Adapted from Ponytail by DietrichGebert (MIT) — https://github.com/DietrichGebert/ponytail.

Before writing, list every place the change must reach (callers, tests, fixtures, config,
exports). Then take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for — and name
   what you skipped in one line.
2. Already in this codebase (a helper, component, service, pattern)? Use it the way the
   surrounding code does.
3. The standard library or a platform feature? Use it — unless the project has its own.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Otherwise: the minimum code that works — no wrapper, abstraction, config or "for later"
   code nobody asked for. Deleting beats adding.

Be lazy about the solution, never about the change itself. **Never cut:** validation at trust
boundaries, error handling that prevents data loss, security, accessibility, tests for
non-trivial logic, anything the developer asked for.

A known limit taken on purpose gets one comment where it lives:
`shortcut: <the limit>, <when to upgrade>` (e.g. `// shortcut: no rate limit, add before public
launch`). `kit_check.py --debt` lists them all.

## Swift / SwiftUI

- The **Swift API Design Guidelines** are the baseline; SwiftLint (`.swiftlint.yml`) is the
  enforced ruleset. `swiftlint --strict` must be clean — warnings are failures; a
  `swiftlint:disable` needs a written reason on the same line.
- **Swift 6 language mode, strict concurrency** — the build has zero concurrency diagnostics.
  No `@unchecked Sendable`, `nonisolated(unsafe)` or `@preconcurrency` without a written reason.
- **No force unwrap, `try!` or `as!`** in app code — bind with `if let` / `guard let` or
  provide real defaults. No implicitly unwrapped optionals outside test fixtures.
- **No `Any` / `AnyObject`** in app APIs — use precise types, generics, or enums with
  associated values.
- `swift format` (`.swift-format`) is canonical; run it before committing (CI checks it).
  `.swiftlint.yml` is kept compatible with it (`trailing_comma: mandatory_comma: true`, same
  line length) — where the two disagree, the formatter wins and the SwiftLint rule is configured
  or disabled with a written reason.
- File naming: PascalCase, one primary type per file, the file named after the type; small
  private helpers and extensions of that type may share the file.
- Prefer `struct` and `enum`; a `final class` only where identity is needed (view models,
  the container). Explicit `private` / `private(set)`; nothing is `public` in the app target.
- `async/await` + structured concurrency; no completion handlers and no Combine in new code
  unless a developer approves. A `Task {}` started from a view is tied to the view (`.task`),
  so it is cancelled with it.

## Immutability

- All DTOs, domain models and view state are **value types** (`struct` / `enum`) with `let`
  properties, `Equatable` and `Sendable`.
- Never mutate shared state — the view model assigns a new `state` value. No growing/clearing
  shared arrays in place across types; build a new collection.
- View properties are `let` (or `@State` / `@Bindable` for local UI state only).

## State management discipline (MVVM, `@Observable`)

- One view model owns one screen's (or one feature's) state surface: an `@MainActor`
  `@Observable final class` exposing a single `private(set) var state` of an immutable type
  (an explicit `loading / empty / failed(Failure) / loaded(T)` enum, or a struct holding one).
- Views read `state` and call view-model methods (intents); they never construct
  repositories or perform I/O themselves.
- Side effects (navigation, toasts) are triggered by the view reacting to state
  (`.onChange`) and calling the flow's `Router` — not from inside the view model. View models
  import `Observation` and Foundation, not SwiftUI.
- Dependencies are injected through the initializer from `AppContainer`; never through
  singletons or global state.

## Layered feature rules

- **Presentation (screens/components/view models):** render state, send intents. No
  business logic, no networking, no storage access.
- **Domain (models/protocols/use cases):** pure Swift; depends on nothing concrete.
- **Data (DTOs/remote/repositories):** owns all I/O. Repositories map DTO →
  domain model and errors → `Failure`. All `APIClient`/Keychain/`UserDefaults`/SwiftData
  access lives here (and in `Core/`).
- **Dependency direction:** `Presentation → Domain ← Data`. Domain never imports
  SwiftUI or uses `URLSession`.

## Errors

- Repositories convert every error (`URLError`, `DecodingError`, Keychain status codes)
  into a typed `Failure` (`Core/Error`) and declare it: `throws(Failure)`. The UI renders
  `Failure` states.
- Never surface raw errors, stack traces, or backend internals to the user.
- No empty `catch`, no `try?` that hides a failure the user should see; expected failures
  (validation, not-found, conflict, offline) are flow, mapped to specific `Failure` cases.
  `CancellationError` is not a failure — a cancelled task leaves state untouched. Because
  repositories are `throws(Failure)`, cancellation travels as `Failure.cancelled`
  (`URLError.cancelled` / `CancellationError` → `.cancelled`); view models ignore `.cancelled`
  and keep the previous state — it never renders as an error.
- Log diagnostic context with `os.Logger` (prefixed `[feature/operation]`) — never log
  tokens or PII.

## API consumption

- All requests go through the shared `APIClient` and the feature's typed endpoints in
  `Data/Remote`.
- Every response is decoded through `Codable` DTOs; assert on the
  envelope's `error.code`, not message text (messages are localized server-side).
- `APIClient` owns token attach + single-flight refresh; features never
  manage tokens by hand.

## Security

- JWTs live only in the Keychain (`kSecClassGenericPassword`,
  `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`, not synchronizable). Keychain items
  survive an uninstall, so on the first launch after install (a `UserDefaults` flag is absent)
  `TokenStore.clear()` runs before hydration. Never in `UserDefaults`, logs, or
  source. No secrets compiled into the binary or committed in an `.xcconfig` — an `.xcconfig`
  holds non-secret config only.
- App Transport Security stays on: HTTPS only, no `NSAllowsArbitraryLoads`, no local-network
  exception (e2e stubs the network in-process — FEAT-08).
- Validate/clamp anything used in a request (ids, query params) before sending.
- Hide sensitive content in the app switcher / screen capture on sensitive screens when scoped.

## Accessibility

- Touch targets ≥ 44×44 pt; `accessibilityLabel` on icon-only controls; images
  have labels where meaningful, decorative ones are hidden from VoiceOver.
- Text scales with Dynamic Type — no fixed-height containers that clip scaled text.
- Color contrast ≥ 4.5:1 against its background; never use color as the only signal.
- Visible focus/selection states; controls disabled while their async action runs.

## i18n

- All user-facing strings resolve through the String Catalog
  (`App/Resources/Localizable.xcstrings`) — no string literals in views beyond localization
  keys. Format dates/numbers/currency through `FormatStyle` (`.formatted(...)`), not by hand.

## Testing

- **Where tests live (HARD):** every test file goes in `test/` (`MainSpec.swift`, `AppSpec.swift`, `Setup.swift`, `Helpers.swift`) + `test/e2e/`, at the path that
  mirrors its source file — see `context/architecture.md` → **Test structure**. Never beside a
  source file, never inside a module/feature folder. `setup` keeps the suite
  self-contained: tests run on a clean checkout with no developer config or secrets.
- Swift Testing (`@Test`, `#expect`) for unit tests (view models, repositories, mappers);
  hand-written fakes from `test/Helpers.swift` (no mocking library); XCUITest for critical
  e2e flows. The harness (`project.yml` test targets, `Setup.swift`, `Helpers.swift`,
  `MainSpec.swift`, `AppSpec.swift`) ships with FEAT-01, so every feature writes its specs as
  it is built.
- New behavior ships with a happy-path test plus at least one edge/error case
  (e.g. a `Failure` path). Pre-existing tests stay green — a change that breaks them is
  not done.

## Comments, TODOs, dependencies

- Comments explain *why*, where the code can't. No TODO/FIXME/HACK without a linked bug or feature.
- Prefer the Apple SDK and existing dependencies; a new Swift package requires developer
  approval (note it in the build report), must be maintained and must build under Swift 6
  strict concurrency.
- Before using any third-party package, load its installed skill if present or verify
  against the installed version's docs — APIs drift, training data goes stale.
- Swift Package Manager is the package manager (see `context/architecture.md`); packages are
  declared in `project.yml` and `Package.resolved` is committed.
