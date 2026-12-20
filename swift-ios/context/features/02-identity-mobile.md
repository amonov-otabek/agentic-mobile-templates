# Feature 02 — Identity & Auth (Mobile)

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01 (scaffold: `APIClient`, Keychain `TokenStore`, `AppContainer`, navigation shell + auth gate, theme, i18n)
- App: `swift-ios`
- Prototype: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Make sign-in / sign-up and the auth surface work end-to-end against the backend `/api/v1`
identity API on device: token persistence in the Keychain with rehydration on launch,
the auth-state view model feeding the root auth gate, email verification, password reset, and a
2FA challenge — then build the profile/settings and admin screens on top of the same repository/
view-model layers.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Sign-up and sign-in work against the live API; the access + refresh pair is persisted in
      the Keychain and rehydrated on launch (auth state resolves before the root gate shows
      either flow — no flash of the wrong screen).
- [ ] On `requires_two_fa`, the pending token is held in memory (not persisted) and the
      `twoFactor` route completes auth (`/2fa/verify` → tokens).
- [ ] The root auth gate shows sign-in to unauthenticated users and keeps authed users
      out of the auth flow; the dashboard is the protected shell home.
- [ ] Email-link verification, forgot → reset, and (settings) change-password flows work.
- [ ] Settings screen edits the profile, lists + revokes sessions (single + all), and runs the full
      2FA cycle: status → setup (QR) → enable (backup codes) → disable.
- [ ] Admin users screen lists (paginated from `meta`), toggles active, assigns a role, and deletes
      — visible only when `user.role == "admin"`; non-admins cannot reach the route.
- [ ] Server field errors (`error.fields`) map onto the right form inputs; assertions branch on
      `error.code`, never localized message text.
- [ ] Sign-out clears the Keychain + the auth state and the root gate returns to sign-in.
- [ ] All copy + validation errors localized (en/ru/uz); auth state lives in one `@Observable`
      view model; mutations reload the affected state; all I/O flows through repositories +
      typed endpoints (no `APIClient` or `URLSession` in views).
- [ ] Tokens-only theming, a11y, SwiftLint, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`. Branch on `error.code` / `error.fields`
(messages are i18n-localized server-side).

- **Auth:** `POST /auth/sign-in` (2FA → `requires_two_fa` + `pending_token`, else `tokens`)
  · `POST /auth/sign-up` · `POST /auth/refresh` (`{ refresh_token }` → rotated pair)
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

Tokens persisted only in the Keychain; the bearer + single-flight refresh are owned
by the FEAT-01 `APIClient`.

### UI / components used

- `Features/Identity/Presentation/Screens/*` (`SignInScreen`, `SignUpScreen`,
  `VerifyEmailScreen`, `ForgotPasswordScreen`, `ResetPasswordScreen`, `TwoFactorScreen`,
  `DashboardScreen`, `SettingsScreen`, `AdminUsersScreen`) and feature-local components
  (forms, `TwoFactorCard`, `SessionsList`, `UsersList`, `RolesPicker`).
- Shared kit (FEAT-01): `AppButton`, `AppTextField`, `AppCard`, the async-state
  view (loading/empty/`Failure`+retry), toast feedback; the auth flow + protected
  tab shell routes.

## Notes

### Scope

Feature-first layout: `App/Features/Identity/{Data,Domain,Presentation}` per
`context/architecture.md` (Data: `Codable` DTOs + typed endpoints + repository implementations;
Domain: models + repository protocols; Presentation: `@Observable` view models + screens +
components).

#### Auth flow (screens + view models + routes)

- **Sign-in** (`Presentation/Screens/SignInScreen` + `SignInForm`) — identifier (email/phone)
  + password, `remember_me`, `trust_device`; on `requires_two_fa` the view model stashes the
  pending token in memory (not persisted) and the auth `Router` pushes `twoFactor`.
- **Sign-up** (`SignUpScreen` + `SignUpForm`) — first/last name + email + password +
  terms/privacy consent.
- **Verify email** (`VerifyEmailScreen`) — consume an email-link token (`/auth/verify-email-link`).
  How the link opens the app (universal link or custom URL scheme) is a developer decision.
- **Forgot password** (`ForgotPasswordScreen` + form) — request a reset email.
- **Reset password** (`ResetPasswordScreen` + form) — submit token + new password.
- **Two-factor** (`TwoFactorScreen` + form) — complete the challenge with the in-memory pending
  token (`/2fa/verify` → tokens).
- **Dashboard** (protected shell home, `DashboardScreen`) — greets the current user
  and signs out (clears tokens + state → the root gate returns to sign-in).

#### Session, token, and state handling

- **Auth repository** (`Data/Repository/LiveAuthRepository`, protocol in
  `Domain/Repository/AuthRepository`) — sign-in/up/logout/
  verify/forgot/reset and session hydration via typed endpoints (never refresh —
  `POST /auth/refresh` is called only by FEAT-01's `Core/Network/TokenRefresher`); persists the access + refresh pair through the
  `TokenStore` (Keychain); maps errors → `Failure` (`throws(Failure)`).
- **Auth-state view model** (`Presentation/AuthViewModel`, `@MainActor @Observable`) — exposes
  sign-in / sign-up / verify-2FA / sign-out intents and holds `pendingTwoFa`; the session
  itself (`status: unknown | authenticated | unauthenticated`, `user`) lives in FEAT-01's
  `Core/Session/SessionStore`, which this view model updates through the auth repository.
  Hydration on launch goes through `AuthRepository` (the repository reads `TokenStore` — the
  view model never touches the Keychain); the root view shows a launch placeholder while
  `unknown`. The root auth gate reads `SessionStore.status`. Built once in `AppContainer`,
  shared through the `Environment`.
- **Validators** — plain Swift validation (pure functions in `Domain/UseCase` or a small
  shared helper) for sign-in/up, forgot/reset, two-factor, update-profile, change-password,
  2FA-enable code. Server field errors (`error.fields`) map onto the matching inputs.
- Password and one-time-code fields set the matching `textContentType`
  (`.username`, `.password`, `.newPassword`, `.oneTimeCode`) so AutoFill works.

#### Profile / settings / admin (screens on the same layers)

- **Settings screen** (`SettingsScreen` in the protected shell) + components: profile edit
  (`PATCH /profile/me`), password change (`PATCH /auth/password`), 2FA setup/enable/disable
  (`GET /2fa/status` → `POST /2fa/setup` (QR) → `POST /2fa/enable` (backup codes) →
  `DELETE /2fa/disable`), active-session list + revoke / revoke-all
  (`GET /sessions`, `DELETE /sessions/:id`, `DELETE /sessions`).
- **Admin users screen** (`AdminUsersScreen`) + components: paginated user list (`GET /admin/users`),
  toggle-active, role assignment (`GET /admin/roles` + `PATCH /admin/users/:id/role`), delete.
  The More row and the route are gated on `user.role == "admin"` (in `MoreScreen`); the API enforces it.
- **Out of scope:** OAuth providers, Sign in with Apple, passkeys, Face ID / Touch ID unlock,
  devices/security center, push registration (FEAT-06). The single-flight refresh and its
  `TokenRefresher` ship complete in FEAT-01; this feature never calls `/auth/refresh` itself.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
