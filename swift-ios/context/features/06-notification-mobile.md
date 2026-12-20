# Feature 06 — Notifications & Push (Mobile)

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded shell screen)
- App: `swift-ios`
- Prototype: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Give authenticated users a notifications screen: read the feed, see the unread count, mark one or
all read, manage delivery preferences, and (mobile-specific) register the device for push — all
through `@Observable` view models + repositories against the backend notification API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The notifications tab renders behind the auth gate (unauthenticated → sign-in).
- [ ] The feed paginates, supports an `unread_only` filter, and shows read/unread state.
- [ ] The unread-count tab badge reflects `GET /notifications/unread-count` and updates after
      mark-read / mark-all-read.
- [ ] Mark-read and mark-all-read call their endpoints and reload the feed + unread count.
- [ ] The preferences form loads current prefs and persists via `PUT`; success/error toast;
      optimistic update reverts on error.
- [ ] Push registration requests permission, obtains the APNs device token, and registers it with
      the backend; permission-denied is handled gracefully (no crash, clear UI state).
- [ ] Sign-out and a failed refresh delete the device registration on the backend and call
      `unregisterForRemoteNotifications()`; the token is registered only while authenticated.
- [ ] Loading, error, and empty states render.
- [ ] All HTTP flows through the notification repository + typed endpoints; responses typed via
      the `Codable` DTOs / domain models; no `APIClient` in views.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only theming, a11y, SwiftLint, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/notifications`, envelope `{ success, data, meta? }`.

- `GET /notifications?page&limit&unread_only` → paginated `AppNotification[]` with `meta`.
- `GET /notifications/unread-count` → `{ unread }`.
- `GET /notifications/preferences` → `NotificationPreferences`.
- `PUT /notifications/preferences` → `NotificationPreferences`.
- `PATCH /notifications/:id/read` → `AppNotification`.
- `PATCH /notifications/read-all` → `{ updated }`.
- Push token registration endpoint (confirm exact path with the backend, e.g.
  `POST /notifications/devices` / `POST /devices` with `{ push_token, platform }`) and its
  delete counterpart for sign-out (e.g. `DELETE /notifications/devices/:token`).

### UI / components used

- `Features/Notification/Presentation/Screens/NotificationsScreen`,
  `Presentation/Components/{NotificationList,PreferencesForm,PushToggle}`,
  `Data/Remote/PushService`.
- Shared `AppCard`, `AppButton`, `Toggle`, a badge/status chip, the async-state view
  (loading/empty/`Failure`+retry), toast feedback; the protected tab shell.

## Notes

### Scope

Feature-first layout `App/Features/Notification/{Data,Domain,Presentation}`.

- **Notifications screen** — `NotificationsScreen` rendered by the protected tab shell's
  notifications tab; composes the feed + preferences sections.
- **Notification feed** (`Presentation/Components/NotificationList`) — paginated list with an
  unread-only filter; per-item Mark-read and a Mark-all-read action; visual read/unread state via
  theme tokens.
- **Unread count** — unread-count state drives the tab's `.badge(_:)` and reloads
  after mark-read.
- **Preferences form** (`Presentation/Components/PreferencesForm`) — channel/category toggles
  (`Toggle`); loads current preferences and persists via `PUT` (optimistic update where
  safe, reverting on error).
- **Push registration** (`Data/Remote/PushService` + `Presentation/Components/PushToggle`) —
  request permission with `UNUserNotificationCenter`, register with APNs
  (`registerForRemoteNotifications()`), and receive the device token in an app delegate attached
  with `@UIApplicationDelegateAdaptor` — Apple frameworks only, no package. The Push
  Notifications capability (the `aps-environment` entitlement, declared in `project.yml`) and
  the APNs key on the backend require developer approval (note it in the build report). Files:
  `App/AppDelegate.swift` (the delegate) and `App/Resources/<App>.entitlements`
  (`aps-environment` = `development` for Debug, `production` for Staging and Release, set per
  configuration in `project.yml`). Then register the hex-encoded token with the backend — only
  while authenticated, re-sent on each launch; on sign-out and on refresh failure the
  repository deletes the device registration on the backend (before tokens are cleared) and
  calls `unregisterForRemoteNotifications()`, so the next user of the device never receives
  the previous account's pushes; a foreground notification is routed into
  view-model state (never directly into views). Ask for permission from the push toggle, not
  at first launch.
- **View model** (`Presentation/NotificationViewModel`) — paginated feed state, unread
  count, preferences load/update intents, mark-read / mark-all-read intents; mutations reload the
  feed + unread count.
- **Data layer** — `Codable` DTOs (`AppNotificationDTO`, `NotificationPreferencesDTO`),
  `NotificationListQuery`, typed endpoints, and a repository implementation mapping DTO → domain +
  errors → `Failure`.
- Loading / error / empty / success states.
- **Out of scope:** rich notification deep links, notification service / content extensions,
  in-app real-time socket delivery (push covers the real-time path on mobile).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
