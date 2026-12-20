# Feature 06 — Notifications & Push (Mobile)

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded shell screen)
- App: `kotlin-android`
- Prototype: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Give authenticated users a notifications screen: read the feed, see the unread count, mark one or
all read, manage delivery preferences, and (mobile-specific) register the device for push — all
through a ViewModel + repositories against the backend notification API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The notifications tab renders behind the auth gate (unauthenticated → `SignInRoute`).
- [ ] The feed paginates, supports an `unread_only` filter, and shows read/unread state.
- [ ] The unread-count tab badge reflects `GET /notifications/unread-count` and updates after
      mark-read / mark-all-read.
- [ ] Mark-read and mark-all-read call their endpoints and refresh the feed + unread count.
- [ ] The preferences form loads current prefs and persists via `PUT`; success/error `Snackbar`;
      optimistic update reverts on error.
- [ ] Push registration requests the `POST_NOTIFICATIONS` permission (Android 13+), obtains a
      device push token, and registers it with the backend; permission-denied is handled
      gracefully (no crash, clear UI state).
- [ ] Sign-out and a failed refresh delete the device registration on the backend and call
      `FirebaseMessaging.deleteToken()`; a rotated token is registered only while authenticated.
- [ ] Loading, error, and empty states render.
- [ ] All HTTP flows through the notification repository + Retrofit service; responses typed via the
      `@Serializable` DTOs / domain models; no Retrofit/OkHttp in composables or ViewModels.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only theming, a11y, lint (ktlint, detekt, Android Lint), build, and tests pass.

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

### UI / widgets used

- `feature/notification/presentation/screen/NotificationsScreen`,
  `presentation/component/{NotificationList,PreferencesForm,PushToggle}`,
  `data/remote/PushService` (Retrofit), `data/remote/PushMessagingService` (FCM).
- Shared `AppCard`, `AppButton`, `Switch`/`Checkbox`, a badge/status chip, the async-state scaffold
  (loading/empty/`Failure`+retry), `Snackbar` feedback; the protected shell tab group.

## Notes

### Scope

Feature-first layout `feature/notification/{data,domain,presentation}`.

- **Notifications screen** — `NotificationsScreen` rendered by the protected shell
  notifications tab (`NotificationsRoute`); composes the feed + preferences sections.
- **Notification feed** (`presentation/component/NotificationList`) — paginated list with an
  unread-only filter; per-item Mark-read and a Mark-all-read action; visual read/unread state via
  theme tokens.
- **Unread count** — exposed by the notification repository as a `Flow`; drives a
  `NavigationBar` tab badge (`BadgedBox`) and refreshes after mark-read.
- **Preferences form** (`presentation/component/PreferencesForm`) — channel/category toggles
  (`Switch`/`Checkbox`); loads current preferences and persists via `PUT` (optimistic update where
  safe, reverting on error).
- **Push registration** (`data/remote/PushService` + `presentation/component/PushToggle`) —
  request the runtime `POST_NOTIFICATIONS` permission (Android 13+) and obtain a device push
  token via Firebase Cloud Messaging (`firebase-messaging`) — the new dependency, the
  Google services Gradle plugin and the project's `google-services.json` require developer
  approval (note it in the build report). `app/google-services.json` is committed (it holds
  identifiers, not secrets; restrict the API key in the Firebase console) so a clean checkout
  still builds — default, changeable at `/setup` to "apply the Google services plugin only when
  the file exists". The FCM receiver is
  `feature/notification/data/remote/PushMessagingService.kt` (a `FirebaseMessagingService`,
  `@AndroidEntryPoint`, declared in the manifest); `PushService` is the Retrofit service for the
  device endpoints. Then register the token with the backend and re-register when the token
  rotates (`onNewToken`) — only while authenticated; on sign-out and on refresh failure the
  repository deletes the device registration on the backend (before tokens are cleared) and
  calls `FirebaseMessaging.deleteToken()`, so the next user of the device never receives the
  previous account's pushes; a notification channel is created before the first
  notification; foreground messages are pushed into the repository's `Flow` (never directly
  into composables).
- **ViewModel** (`presentation/NotificationsViewModel` + `NotificationsUiState`) — paginated feed,
  unread count, preferences load/update functions, mark-read / mark-all-read functions; mutations
  refresh the feed + unread count.
- **Data layer** — `@Serializable` DTOs (`AppNotification`, `NotificationPreferences`,
  `NotificationListQuery`), a
  Retrofit service, and a repository impl mapping DTO → domain + exceptions → `Failure`.
- Loading / error / empty / success states.
- **Out of scope:** rich notification deep links, in-app real-time socket delivery (push covers the
  real-time path on mobile).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in
`app/src/test/kotlin/<package>/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
