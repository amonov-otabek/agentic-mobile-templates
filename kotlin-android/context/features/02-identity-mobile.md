# Feature 02 — Identity & Auth (Mobile)

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01 (scaffold: Retrofit/OkHttp API client, secure `TokenStore`, Hilt wiring, nav graph + auth gate, theme, i18n)
- App: `kotlin-android`
- Prototype: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Make sign-in / sign-up and the auth surface work end-to-end against the backend `/api/v1`
identity API on device: token persistence in encrypted storage with rehydration on launch,
the session state feeding the auth gate, email verification, password reset, and a 2FA
challenge — then build the profile/settings and admin screens on top of the same repository/
ViewModel layers.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Sign-up and sign-in work against the live API; the access + refresh pair is persisted in the
      Keystore-encrypted `TokenStore` and rehydrated on launch (session state resolves before the
      nav host draws its first destination).
- [ ] On `requires_two_fa`, the pending token is held in memory (not persisted) and
      `TwoFactorRoute` completes auth (`/2fa/verify` → tokens).
- [ ] The auth gate sends unauthenticated users to `SignInRoute` and keeps authed users
      out of the auth flow; the dashboard is the protected shell home.
- [ ] Email-link verification, forgot → reset, and (settings) change-password flows work.
- [ ] Settings screen edits the profile, lists + revokes sessions (single + all), and runs the full
      2FA cycle: status → setup (QR) → enable (backup codes) → disable.
- [ ] Admin users screen lists (paginated from `meta`), toggles active, assigns a role, and deletes
      — visible only when `user.role == "admin"`; non-admins cannot reach the route.
- [ ] Server field errors (`error.fields`) map onto the right form inputs; assertions branch on
      `error.code`, never localized message text.
- [ ] Sign-out clears the `TokenStore` + session state and the auth gate shows `SignInRoute`.
- [ ] All copy + validation errors localized (en/ru/uz); auth state lives in one session-state
      holder; mutations reload the affected UI state; all I/O flows through repositories +
      Retrofit services (no Retrofit/OkHttp in composables or ViewModels).
- [ ] Tokens-only theming, a11y, lint (ktlint, detekt, Android Lint), build, and tests pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`. Branch on `error.code` / `error.fields`
(messages are i18n-localized server-side).

- **Auth:** `POST /auth/sign-in` (2FA → `requires_two_fa` + `pending_token`, else `tokens`)
  · `POST /auth/sign-up` · `POST /auth/refresh` (`{ refresh_token }` → rotated pair; called only by `TokenRefresher`)
  · `POST /auth/logout` (`{ refresh_token }`).
- **Verify / password:** `POST /auth/verify-email-link` · `POST /auth/forgot-password`
  · `POST /auth/reset-password` · `PATCH /auth/password`.
- **2FA:** `GET /2fa/status` · `POST /2fa/setup` (secret + QR) · `POST /2fa/enable` (backup
  codes) · `POST /2fa/verify` (challenge → tokens) · `DELETE /2fa/disable`.
- **Profile:** `GET /profile/me` · `PATCH /profile/me`.
- **Sessions:** `GET /sessions?limit=50` · `DELETE /sessions/:id` · `DELETE /sessions`.
- **Admin (role-gated):** `GET /admin/users?page&limit` · `GET /admin/users/:id`
  · `PATCH /admin/users/:id/toggle-active` · `PATCH /admin/users/:id/role` (`{ role_id }`)
  · `DELETE /admin/users/:id` · `GET /admin/roles`.

Tokens persisted only in the Keystore-encrypted `TokenStore`; the bearer + single-flight refresh
are owned by the FEAT-01 interceptor + `Authenticator`.

### UI / widgets used

- `feature/identity/presentation/screen/*` (`SignInScreen`, `SignUpScreen`,
  `VerifyEmailScreen`, `ForgotPasswordScreen`, `ResetPasswordScreen`, `TwoFactorScreen`,
  `DashboardScreen`, `SettingsScreen`, `AdminUsersScreen`) and feature-local components
  (forms, `TwoFactorCard`, `SessionsList`, `UsersList`, `RolesPicker`).
- Shared kit (FEAT-01): `AppButton`, `AppTextField`, `AppCard`, the async-state
  scaffold (loading/empty/`Failure`+retry), `Snackbar` feedback; the auth flow + protected
  shell graphs.

## Notes

### Scope

Feature-first layout: `feature/identity/{data,domain,presentation}` per
`context/architecture.md` (data: `@Serializable` DTOs + Retrofit services + repository impls;
domain: models + repository interfaces; presentation: ViewModels + UI state + screens +
components).

#### Auth flow (screens + ViewModels + routes)

- **Sign-in** (`presentation/screen/SignInScreen` + `SignInForm`) — identifier (email/phone)
  + password, `remember_me`, `trust_device`; on `requires_two_fa` the session holder stashes the
  pending token in memory (not persisted) and the screen navigates to `TwoFactorRoute`.
- **Sign-up** (`SignUpScreen` + `SignUpForm`) — first/last name + email + password +
  terms/privacy consent.
- **Verify email** (`VerifyEmailScreen`) — consume an email-link token
  (`/auth/verify-email-link`); the link opens the app through a deep link declared on
  `VerifyEmailRoute` (the link host/scheme is a developer decision).
- **Forgot password** (`ForgotPasswordScreen` + form) — request a reset email.
- **Reset password** (`ResetPasswordScreen` + form) — submit token + new password.
- **Two-factor** (`TwoFactorScreen` + form) — complete the challenge with the in-memory pending
  token (`/2fa/verify` → tokens).
- **Dashboard** (protected shell home, `DashboardScreen`) — greets the current user and signs out
  (clears tokens + state → the auth gate shows `SignInRoute`).

#### Session, token, and state handling

- **Auth repository** (`data/repository/AuthRepositoryImpl`) — sign-in/up/logout/
  verify/forgot/reset via the Retrofit service (never refresh — `POST /auth/refresh` is called
  only by FEAT-01's `core/network/TokenRefresher`); persists the access + refresh pair through the
  `TokenStore`; maps exceptions → `Failure`.
- **Session state** (`core/session/SessionState`, shipped by FEAT-01 — this feature drives it
  from the auth repository; it adds no second holder) —
  one `StateFlow` of immutable state (`status: Unknown | Authenticated | Unauthenticated`, `user`,
  `pendingTwoFa`); hydrates from `TokenStore` on launch (the nav host waits on a non-`Unknown`
  status before drawing a destination — keep the splash screen until then); sign-in / sign-up /
  verify-2FA / sign-out update it. The auth gate in `core/navigation` reads this `status`.
- **ViewModels** — one per screen (`SignInViewModel` + `SignInUiState`, …), each exposing a
  single `StateFlow` of immutable UI state (field values, field errors, submitting, `Failure`).
- **Validators** — plain Kotlin validators in `domain/usecase` for sign-in/up, forgot/reset,
  two-factor, update-profile, change-password, 2FA-enable code. Server field errors
  (`error.fields`) map onto the matching inputs.

#### Profile / settings / admin (screens on the same layers)

- **Settings screen** (`SettingsScreen` in the protected shell) + components: profile edit
  (`PATCH /profile/me`), password change (`PATCH /auth/password`), 2FA setup/enable/disable
  (`GET /2fa/status` → `POST /2fa/setup` (QR) → `POST /2fa/enable` (backup codes) →
  `DELETE /2fa/disable`), active-session list + revoke / revoke-all
  (`GET /sessions`, `DELETE /sessions/:id`, `DELETE /sessions`).
- **Admin users screen** (`AdminUsersScreen`) + components: paginated user list
  (`GET /admin/users`), toggle-active, role assignment (`GET /admin/roles` +
  `PATCH /admin/users/:id/role`), delete. The More row and the route are gated on `user.role == "admin"` (in
  the auth gate); the API enforces it.
- **Out of scope:** OAuth providers, devices/security center, biometric unlock, push
  registration (FEAT-06). The refresh `Authenticator` and its `TokenRefresher` ship complete in
  FEAT-01; this feature never calls `/auth/refresh` itself.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in
`app/src/test/kotlin/<package>/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
