# Feature 01 — Mobile Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none
- App: `typescript-react-native`
- Prototype: pending

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the application skeleton so the team is ready to write feature code: a strict
TypeScript Expo SDK 56 / React Native 0.85 app (iOS + Android, secondary web) that boots
clean, talks to the backend through one typed envelope-aware `fetch` client with bearer
auth, persists tokens in `expo-secure-store`, navigates via Expo Router file-based route
groups with an auth guard, themes light/dark from NativeWind design tokens, and localizes
through i18next (en/ru/uz).

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `pnpm install` succeeds; only one lockfile (`pnpm-lock.yaml`) present; `pnpm start`/
      `ios`/`android`/`web` boot Metro and render the shell.
- [ ] `@/*` and `@/assets/*` aliases resolve via tsconfig; no deep `../../..` chains.
- [ ] `shared/libs/api.ts` prepends `EXPO_PUBLIC_API_URL`, attaches the bearer token, unwraps
      `{ success, data, meta? }`, throws typed `ApiError` on failure, and resolves `204` to
      `undefined`; `getPaginated` returns `{ data, meta }`; a `401` on a bearer request runs one
      single-flight refresh and one retry, a failed refresh sets the session to `anonymous`, and a
      `403` never touches the session.
- [ ] `shared/libs/storage.ts` reads/writes tokens via `expo-secure-store` on native and
      `localStorage` on web; storage failures do not crash; no secrets bundled (only
      `EXPO_PUBLIC_API_URL`).
- [ ] i18next loads `en/ru/uz`, the `expo-localization` detector + `LocaleSwitch` work, and
      every visible string resolves through `t(...)`.
- [ ] Light/dark theme follows the OS (`userInterfaceStyle: automatic`); all visual values
      come from `global.css` tokens compiled to hex by `metro.config.js` (no raw hex/px in JSX).
- [ ] Expo Router mounts `(public)`, `(auth)`, and `(protected)` (Tabs: dashboard, messages,
      notifications, settings, more) groups; `index.tsx` redirects authed→`/dashboard`,
      guest→`/home`.
- [ ] `(protected)/_layout` redirects `anonymous` users to `/sign-in`; `(auth)/_layout`
      keeps authed users out of the auth group; no guard redirects while the session status is
      `restoring`.
- [ ] Providers compose i18n → Query → SessionProvider → toaster once and mount in
      `app/_layout.tsx`; `SessionProvider` runs `loadSession()` and the status leaves `restoring`
      only when it settles.
- [ ] The test harness is wired: `jest-expo` + React Native Testing Library, `jest.config.js`,
      `test` / `test:watch` / `test:coverage` scripts, `test/setup.ts`, `test/helpers.tsx`,
      `test/main.spec.tsx`, `test/app.spec.tsx`; `pnpm test` collects and passes the scaffold specs
      (api client incl. refresh, storage, session store, guards).
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

- None directly. This feature defines the **client** of the backend envelope contract
  (`/api/v1`, `{ success, data, meta? }`) consumed by every later feature; it makes no real
  endpoint calls itself. See `context/api-context.md`.

### UI / components used

- Route shells (`src/app/**`, `src/layout/{AuthLayout,ComingSoon,MoreMenu}`),
  `shared/components/provider/*`, `shared/components/ui/*` primitives,
  `shared/components/widgets/{Icons,LocaleSwitch}`, `shared/hooks/useToast`, tokens in
  `src/global.css`.

## Notes

### Scope

- **Stack & tooling** — Expo SDK ~56 (managed workflow), React Native ~0.85 (Hermes),
  TypeScript 6 (`strict`, `expo/tsconfig.base`), Expo Router 56 (`typedRoutes`,
  `experiments.reactCompiler` on). Path aliases `@/*` → `src/*` and `@/assets/*` →
  `assets/*` (tsconfig). ESLint (`eslint-config-expo`) + Prettier + Husky + lint-staged.
  Package manager: pnpm (`pnpm-lock.yaml` canonical — no second lockfile).
- **Env** — base URL from `EXPO_PUBLIC_API_URL` only (public, inlined at build; default
  `http://localhost:3000`); a physical device needs a LAN IP, Android emulator uses
  `http://10.0.2.2:3000`. No secrets in the client; `.env.example` holds the public var.
- **Typed API client** (`src/shared/libs/api.ts`) — `api.get/getPaginated/post/put/patch/delete`;
  prepends `EXPO_PUBLIC_API_URL` origin (builds the query string by hand, since Hermes'
  `URLSearchParams` is unreliable), attaches the in-memory bearer token
  (`authorization: Bearer <token>`), unwraps the `{ success, data, meta? }` envelope, and
  throws a typed `ApiError(status, code, message, fields?)` on a non-2xx / `false` envelope /
  parse failure. `204` → `data: undefined`. Pagination via `?page&limit` → `getPaginated` →
  `{ data, meta }`.
- **Secure token storage** (`src/shared/libs/storage.ts`) — async `getItem/setItem/removeItem`
  over `expo-secure-store` (Keychain / Keystore) on native, `localStorage` on web; storage
  failures are non-fatal (the in-memory token still drives the session).
- **JWT + refresh** (`src/shared/libs/api.ts` + `src/shared/libs/session.ts`) — in-memory access
  token (`setAccessToken` / `getAccessToken` in the client). The client owns refresh: on a `401`
  from a request that carried a bearer it runs one **single-flight** refresh (one shared
  promise; `POST /auth/refresh` with the stored refresh token through a bare `fetch`, never
  through itself), writes the rotated pair through `shared/libs/storage.ts`, and retries the
  request once. Before refreshing it compares the stored access token with the one the failed
  request used and only retries if they differ. A failed refresh clears tokens and sets the
  session status to `anonymous`. A `401` on a request without a bearer (sign-in, sign-up,
  refresh, 2FA verify) never refreshes. A `403` is thrown as a typed forbidden `ApiError` and
  shown in place — it never clears the session. `shared/libs/session.ts` is the Zustand session
  store (`user`, `status: restoring | authenticated | anonymous`, initial `restoring`,
  `setUser`, `setStatus`, `clear`; `createSelectors`); `loadSession()` lives here too and is run
  by `SessionProvider`. FEAT-02 drives the store from sign-in / sign-out; nothing in `shared/`
  imports a feature.
- **i18n** (`src/shared/i18n`) — i18next + react-i18next + `expo-localization` detector;
  `messages/{en,ru,uz}.json`; `routing.ts` locale list; all user-facing strings resolve
  through `t(...)` — no hardcoded copy.
- **Theme / tokens** (`src/global.css`) — Tailwind v4 `@theme inline` mapping NativeWind
  color names to CSS variables; OKLCH token palette with `:root` (light) +
  `@media (prefers-color-scheme: dark)` overrides; `metro.config.js`
  (`withNativewind(..., { hexColors: true })`) compiles `oklch()` → hex at build (RN cannot
  parse `oklch()` at runtime). Light/dark auto via `app.json` `userInterfaceStyle: automatic`.
- **Navigation shell** (`src/app/*`, Expo Router file-based) — root `_layout.tsx` mounts
  `<Providers>` and imports `global.css`; `index.tsx` redirects authed→`/dashboard`,
  guest→`/home`. Three route groups: `(public)` (home), `(auth)` (sign-in/up, forgot/reset,
  verify-email, two-factor), `(protected)` (a `Tabs` navigator with exactly five tabs:
  dashboard, messages, notifications, settings, more). `(protected)/more.tsx` renders
  `src/layout/MoreMenu.tsx`, which lists every other destination as rows: payments, plus the
  role-gated analytics, audit and users. Those screens are route files in `(protected)/`
  registered with `<Tabs.Screen options={{ href: null }} />` — routable, but not in the tab
  bar; later features add their row and route there, never a sixth tab. (Default split — which
  destinations sit in the bar is changeable at `/setup`, the five-tab limit is not.)
- **Auth guard** — group `_layout.tsx` files read the session status: `(protected)/_layout`
  redirects to `/sign-in` only when `anonymous`; `(auth)/_layout` redirects to `/dashboard` only
  when `authenticated`; while `restoring` every guard (and `index.tsx`) renders the splash and
  does not redirect. Guards are UX-only — the backend remains the authz source of truth (a
  `401` whose refresh fails ends the session; a `403` does not).
- **Providers** (`src/shared/components/provider/Providers.tsx`) — compose once in order
  i18n → TanStack Query → `SessionProvider` (`shared/components/provider/SessionProvider.tsx`:
  runs `loadSession()` once; the status stays `restoring` until it settles) → toaster;
  mounted in `app/_layout.tsx`.
- **Shared UI kit** (`src/shared/components/ui/*`) — `Button`, `Text`, `Input`, `Field`,
  `Label`, `Card`, `Checkbox`, `Toaster` primitives (cva variants, tokens-only); widgets
  `Icons` (lucide map) + `LocaleSwitch`; `shared/hooks/useToast`; `shared/libs/{store,utils,validators}`.
- **Test harness** (`test/`) — dev deps `jest-expo`, `jest`, `@testing-library/react-native`
  (its built-in matchers; no separate jest-native package) and `react-test-renderer` pinned to
  the React version; `jest.config.js` (preset `jest-expo`, `roots: ['<rootDir>/test']`,
  `setupFilesAfterEnv: ['<rootDir>/test/setup.ts']`, `moduleNameMapper` for `@/*`,
  `transformIgnorePatterns` for RN/Expo packages); `test`, `test:watch`, `test:coverage`
  scripts. Files: `test/setup.ts` (mocks for `expo-secure-store`, `expo-localization`,
  `expo-router`; resets the in-memory token + session store between tests),
  `test/helpers.tsx` (`renderWithProviders`: i18n + a fresh Query client, retries off),
  `test/main.spec.tsx`, `test/app.spec.tsx` (guards: no redirect while `restoring`), plus the
  mirrored specs for what this feature builds (`shared/libs/api`, `storage`, `session`). From
  here on every feature ships its own specs with its code; FEAT-08 completes coverage and adds
  the e2e flows.
- Out of scope: any auth/business logic, feature data wiring, public marketing site beyond a
  single placeholder `home`, the e2e flows and cross-feature coverage pass (FEAT-08).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
