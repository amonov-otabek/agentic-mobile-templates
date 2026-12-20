# Project Standards

Implementation rules for all code. The planned standard for this native Android
app (foundation for an empty project). Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file and relevant context before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less.
3. **Every change is verifiable** — if it can't be tested or observed, it isn't done.
4. **Clean over clever** — boring, readable composables and ViewModels win.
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

## Kotlin / Android

- **Kotlin coding conventions** are the baseline; ktlint (style), detekt (static analysis)
  and Android Lint are the enforced rulesets. All three must be clean — warnings are failures.
- **Naming:** PascalCase file names matching the class or composable they hold
  (`AuthRepositoryImpl.kt`, `SignInScreen.kt`) — named exceptions: `App.kt`
  (`MainApplication` + `App()`) and the `ui/theme` token files (`Color.kt`, `Type.kt`,
  `Shape.kt`, `Tokens.kt`, `Theme.kt`), which is why ktlint's `filename` rule is disabled; package names all lowercase, no underscores;
  composables PascalCase nouns; functions and properties camelCase; constants
  `UPPER_SNAKE_CASE`. A file's `package` matches its directory.
- **Null safety** — no `!!` to silence the compiler; narrow with `?.`, `?:`, smart casts or
  `requireNotNull` with a message. Avoid `lateinit` unless initialization is provably
  before use (Hilt field injection in `MainActivity` is the accepted case).
- **No `Any` escape hatches** — use precise types, generics, or sealed interfaces; `when`
  over a sealed type is exhaustive, no `else` branch.
- `./gradlew ktlintFormat` is canonical; run it before committing (CI runs `ktlintCheck`).
- Explicit return types on public functions and properties; `internal` / `private` by
  default, `public` only for what another package uses.
- Versions only in `gradle/libs.versions.toml`; no version literals in `build.gradle.kts`.

## Immutability

- All DTOs, domain models, and UI state are **`data class`es with `val` properties** and
  read-only collections (`List`, `Map` — never `MutableList` in a public type).
- Never mutate — produce a new value via `copy()`. No growing/clearing shared lists
  in place; build a new collection.
- `MutableStateFlow` is private to its ViewModel; expose `StateFlow` via `asStateFlow()`.
  Composable parameters are immutable values and lambdas.

## State management discipline (ViewModel + StateFlow)

- One ViewModel owns one screen's state surface; state is a single immutable
  `<Name>UiState` data class (or a sealed `Loading | Empty | Error | Success` type).
- Composables collect state with `collectAsStateWithLifecycle()` and call ViewModel
  functions; they never construct repositories or perform I/O themselves.
- The route-level composable takes the ViewModel (`hiltViewModel()`) and passes plain state
  and lambdas down; composables below it are stateless and never receive a ViewModel.
- One-off effects (navigation, snackbars) are modelled as state the screen consumes and
  acknowledges (`onMessageShown()`), and navigation is a lambda passed from the nav host —
  the ViewModel never holds a `NavController`, `Context` or composable reference.
- Dependencies are constructor-injected with Hilt (`@Inject`, `@HiltViewModel`), never via
  global singletons or service locators. Coroutine dispatchers are injected, not hardcoded.
- Work launches in `viewModelScope`; never `GlobalScope`, never `runBlocking` in app code —
  the one documented exception is the OkHttp `Authenticator` in `core/network` (a synchronous
  callback on an OkHttp thread), which may `runBlocking` the refresh inside its `synchronized`
  single-flight block. The auth interceptor never blocks: it reads `TokenStore`'s in-memory cache.

## Layered feature rules

- **Presentation (screens/components/ViewModels):** render state, send events. No
  business logic in composables, no networking, no storage access.
- **Domain (models/interfaces/use cases):** pure Kotlin; depends on nothing concrete.
- **Data (remote/local/repository):** owns all I/O. Repositories map DTO →
  domain model and exceptions → `Failure`. All Retrofit/OkHttp/Room/DataStore lives here.
- **Dependency direction:** `presentation → domain ← data`. Domain never imports
  `android.*`, `androidx.*`, Retrofit or Room.

## Errors

- Repositories convert every exception (`HttpException`, `IOException`,
  `SerializationException`, storage errors) into a typed `Failure` (`core/error`) and
  return it in an `AppResult`. The UI renders `Failure` states.
- Never surface raw exceptions, stack traces, or backend internals to the user.
- No empty `catch`; never catch `CancellationException` without rethrowing it. Expected
  failures (validation, not-found, conflict, offline) are flow, mapped to specific
  `Failure` variants.
- Log diagnostic context (prefixed `[feature/operation]`) — never log tokens or PII. HTTP
  logging is debug-only and redacts the `Authorization` header.

## API consumption

- All requests go through the shared OkHttp client and Retrofit services (`data/remote`).
- Every response is parsed through `@Serializable` DTOs; assert on the
  envelope's `error.code`, not message text (messages are localized server-side).
- The auth interceptor + `Authenticator` own token attach + single-flight refresh;
  features never manage tokens by hand.

## Security

- JWTs live only in the `core/security` `TokenStore`, encrypted with a key held in the
  Android Keystore. Never in plain `SharedPreferences` / DataStore, logs, or source. No
  secrets compiled into the binary — config via `BuildConfig` fields; signing keys and
  keystore passwords never in the repo.
- Validate/clamp anything used in a request (ids, query params) before sending.
- HTTPS only: cleartext traffic stays disabled in every build type (e2e uses an HTTPS
  MockWebServer — FEAT-08). Release builds are minified with R8.
- Respect `FLAG_SECURE` / no-screenshot needs on sensitive screens when scoped.

## Accessibility

- Touch targets ≥ 48×48 dp; `contentDescription` on icon-only controls and meaningful
  images (`null` only for decorative ones); semantics that TalkBack reads correctly.
- Text sizes in `sp` from the type scale and scale with the OS setting — no fixed-height
  containers that clip scaled text.
- Color contrast ≥ 4.5:1 against its background; never use color as the only signal.
- Visible focus/selection states; controls disabled while their async action runs.

## i18n

- All user-facing strings resolve through `res/values*/strings.xml` (`stringResource`,
  `pluralStringResource`) — no literals in composables. Format dates/numbers/currency
  through `java.time` formatters and `NumberFormat` with the current locale, not by hand.

## Testing

- **Where tests live (HARD):** every test file goes in `app/src/test/kotlin/<package>/` (`MainSpec.kt`, `AppSpec.kt`, `Setup.kt`, `Helpers.kt`) + `app/src/androidTest/kotlin/<package>/e2e/`, at the path that
  mirrors its source file — see `context/architecture.md` → **Test structure**. Never beside a
  source file, never inside a module/feature folder. `Setup.kt` keeps the suite
  self-contained: tests run on a clean checkout with no developer `local.properties` values.
- JUnit 4 + `kotlinx-coroutines-test` (`runTest`) for unit specs (ViewModels, repositories,
  mappers) — the harness (deps, `Setup.kt`, `Helpers.kt`, `MainSpec.kt`, `AppSpec.kt`) ships with
  FEAT-01, so every feature writes its specs as it is built; Turbine for `Flow` / `StateFlow` assertions; MockK for mocks (prefer hand-written
  fakes for repositories); Robolectric + Compose UI test for composables on the JVM;
  instrumented Compose UI test for critical e2e flows. File suffix is `Spec.kt`, never `Test.kt`.
- New behavior ships with a happy-path test plus at least one edge/error case
  (e.g. a `Failure` path). Pre-existing tests stay green — a change that breaks them is
  not done.

## Comments, TODOs, dependencies

- Comments explain *why*, where the code can't. No TODO/FIXME/HACK without a linked bug or feature.
- Prefer existing dependencies; a new library or Gradle plugin requires developer approval
  (note it in the build report), goes through the version catalog, and must be maintained.
- Before using any third-party library, load its installed skill if present or verify
  against the installed version's docs — APIs drift, training data goes stale.
- Gradle (via the committed wrapper) is the build tool (see `context/architecture.md`);
  commit `gradle/libs.versions.toml` and the wrapper files.
