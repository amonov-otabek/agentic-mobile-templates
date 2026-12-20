# Feature 02 — Identity & Auth (Mobile)

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01 (scaffold: API client, secure storage, providers, route groups, theme, i18n)
- App: `typescript-react-native`
- Prototype: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Make sign-in / sign-up and the auth surface work end-to-end against the backend `/api/v1`
identity API on device: token persistence in secure storage with rehydration on launch,
guarded route groups, email verification, password reset, a 2FA challenge, and the
profile/settings and admin screens.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Sign-up and sign-in work against the live API; the access token is in memory and the
      access + refresh pair is persisted in `expo-secure-store` and rehydrated on launch
      (`loadSession()` in `SessionProvider`; the status is `restoring` until it settles).
- [ ] On `requires_two_fa`, the pending token is stashed in memory and `/two-factor`
      completes auth (`/2fa/verify` → tokens).
- [ ] `(protected)` redirects `anonymous` users to `/sign-in`; `(auth)` redirects authed
      users to `/dashboard`; `index.tsx` routes by status; nothing redirects while `restoring`.
- [ ] Email-link verification, forgot → reset, and (settings) change-password flows work.
- [ ] Settings screen edits profile, lists + revokes sessions (single + all), and runs the
      full 2FA cycle: status → setup (QR) → enable (backup codes) → disable.
- [ ] Admin users screen lists (paginated), toggles active, assigns a role, and deletes —
      visible only to `role === 'admin'`; non-admins cannot reach it.
- [ ] Server field errors (`error.fields`) map onto the right form inputs; assertions branch
      on `error.code`, never message text.
- [ ] Sign-out calls `/auth/logout`, clears secure storage + the store, and returns to `/home`.
- [ ] All copy + validation errors localized (en/ru/uz); auth state lives in the Zustand
      session store (`shared/libs/session.ts`); mutations invalidate the relevant query keys.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`. Branch on `error.code` / `error.fields`
(messages are i18n-localized server-side).

- **Auth:** `POST /auth/sign-in` (2FA → `requires_two_fa` + `pending_token`, else `tokens`)
  · `POST /auth/sign-up` · `POST /auth/refresh` (`{ refresh_token }` → rotated pair; called only by `shared/libs/api.ts`)
  · `POST /auth/logout` (`{ refresh_token }`).
- **Verify / password:** `POST /auth/verify-email-link` · `POST /auth/forgot-password`
  · `POST /auth/reset-password` · `PATCH /auth/password`.
- **2FA:** `GET /2fa/status` · `POST /2fa/setup` (secret + QR) · `POST /2fa/enable`
  (backup codes) · `POST /2fa/verify` (challenge → `AuthResponse`) · `DELETE /2fa/disable`.
- **Profile:** `GET /profile/me` · `PATCH /profile/me`.
- **Sessions:** `GET /sessions?limit=50` · `DELETE /sessions/:id` · `DELETE /sessions`.
- **Admin (role-gated):** `GET /admin/users?page&limit` · `GET /admin/users/:id`
  · `PATCH /admin/users/:id/toggle-active` · `PATCH /admin/users/:id/role` (`{ role_id }`)
  · `DELETE /admin/users/:id` · `GET /admin/roles`.

### UI / components used

- To build: `features/identity/components/*` (`SignInForm`, `SignUpForm`,
  `TwoFactorForm`, `ForgotPasswordForm`, `ResetPasswordForm`, `VerifyEmailView`);
  `layout/AuthLayout`.
- To build: `SettingsForm`/`PasswordForm`/`TwoFactorCard`/`SessionsList`,
  `UsersList`/`RolesPicker` under `features/identity/components/*`.
- Shared primitives: `Button`, `Input`, `Field`, `Label`, `Card`, `Text`, `Checkbox`,
  `Toaster`; `shared/hooks/useToast`; `Icons`; `(auth)` / `(protected)` route groups.

## Notes

### Scope

#### Auth screens and flows

- **Auth screens** (`(auth)` group → `features/identity/pages/*` rendered inside `AuthLayout`):
  - `SignInPage` / `SignInForm` — identifier (email/phone) + password, `remember_me`,
    `trust_device`; on `requires_two_fa` the service stashes the pending token in memory and
    the screen routes to `/two-factor`.
  - `SignUpPage` / `SignUpForm` — first/last name + email + password + terms/privacy
    consent.
  - `VerifyEmailPage` / `VerifyEmailView` — consume an email-link token
    (`/auth/verify-email-link`).
  - `ForgotPasswordPage` / `ForgotPasswordForm` — request a reset email.
  - `ResetPasswordPage` / `ResetPasswordForm` — submit token + new password.
  - `TwoFactorPage` / `TwoFactorForm` — complete the challenge with the in-memory
    pending token.
- **Dashboard screen** (`(protected)/dashboard`) — greets the current user (`useMe`) and
  signs out (`useSignOut` → `router.replace('/home')`).
- **Session / token handling** (`services/authService.ts`) — after sign-in / sign-up / 2FA
  verify, persist access + refresh in `expo-secure-store` via `shared/libs/storage.ts`, set the
  in-memory bearer and update the session store; in-memory pending-2FA token across the
  sign-in → two-factor navigation; `signOut()` calls `/auth/logout` then clears tokens and sets
  the status to `anonymous`. Hydration (`loadSession()`) and refresh are FEAT-01's
  (`shared/libs/session.ts`, `shared/libs/api.ts`) — this service never calls `/auth/refresh`.
- **Client auth state** — FEAT-01's session store (`shared/libs/session.ts`, Zustand +
  `createSelectors`): `user`, `status` (`restoring | authenticated | anonymous`), `setUser`,
  `setStatus`, `clear`; selector hooks (`useSessionStore.use.status()`). This feature adds no
  second store. Route guards in the group `_layout.tsx` files read `status` and never redirect
  while `restoring`.
- **Validators** (`validators/*.ts`, Zod, one file per input surface: `signIn.ts`, `signUp.ts`,
  `forgotPassword.ts`, `resetPassword.ts`, `twoFactor.ts`, `updateProfile.ts`,
  `changePassword.ts`, `twoFaEnable.ts`); server field errors (`error.fields`) map onto inputs.
- **Data layers** (consumed by every screen in this feature):
  - `queries/authQueries.ts` — `useMe`, `useSignIn`, `useSignUp`, `useSignOut`,
    `useVerifyTwoFactor`, `useForgotPassword`, `useResetPassword`, `useVerifyEmail`.
  - `queries/settingsQueries.ts` — `useUpdateProfile`, `useChangePassword`, `useSessions`,
    `useRevokeSession`, `useRevokeAllSessions`, `useTwoFaStatus`, `useSetupTwoFa`,
    `useEnableTwoFa`, `useDisableTwoFa`.
  - `queries/adminQueries.ts` — `useAdminUsers` (paginated), `useRoles`,
    `useToggleUserStatus`, `useAssignRole`, `useDeleteUser`.
  - `api/{authApi,profileApi,sessionApi,twofaApi,adminApi}.ts` thin wrappers over the typed client.

#### Settings and admin screens

- **Settings screen** (`(protected)/settings`) →
  `features/identity/pages/SettingsPage` + components: profile edit (`useUpdateProfile`),
  password change (`useChangePassword`), 2FA setup/enable/disable (`useTwoFaStatus` →
  `useSetupTwoFa` (QR) → `useEnableTwoFa` (backup codes) → `useDisableTwoFa`), active-session
  list + revoke / revoke-all (`useSessions` / `useRevokeSession` / `useRevokeAllSessions`).
- **Admin users screen** (`(protected)/users`) →
  `features/identity/pages/UsersPage` + components: paginated user list (`useAdminUsers`),
  toggle-active (`useToggleUserStatus`), role assignment (`useRoles` + `useAssignRole`),
  delete (`useDeleteUser`). Not a tab: a row on `MoreMenu` + a `href: null` route, both gated on
  `PublicUser.role === 'admin'`.
- Out of scope: OAuth providers, devices/security center, push registration (FEAT-06). The
  single-flight refresh on `401` is not a follow-up — it ships complete in FEAT-01's
  `shared/libs/api.ts`.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
