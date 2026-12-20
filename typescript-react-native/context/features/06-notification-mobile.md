# Feature 06 — Notifications & Push (Mobile)

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded tab screen)
- App: `typescript-react-native`
- Prototype: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Give authenticated users a notifications screen: read the feed, see the unread count, mark
one or all read, manage delivery preferences, and (mobile-specific) register the device for
push — all through TanStack Query against the backend notification API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The notifications tab renders behind the auth guard (unauthenticated → `/sign-in`).
- [ ] The feed paginates, supports an `unread_only` filter, and shows read/unread state.
- [ ] The unread-count tab badge reflects `GET /notifications/unread-count` and updates after
      mark-read / mark-all-read.
- [ ] Mark-read and mark-all-read call their endpoints and invalidate the feed + unread count.
- [ ] The preferences form loads current prefs and persists via `PUT`; success/error toast;
      optimistic update reverts on error.
- [ ] Push registration requests permission, obtains an Expo push token, and registers it with
      the backend; permission-denied is handled gracefully (no crash, clear UI state).
- [ ] Sign-out and a failed refresh delete the device registration on the backend; a rotated
      push token is registered only while authenticated.
- [ ] Loading, error, and empty states render.
- [ ] All HTTP flows through `api/notificationApi` + `queries/notificationQueries`; responses
      typed via `types/notificationTypes`; no `fetch` in components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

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

- `features/notification/components/{NotificationList,PreferencesForm,PushToggle}`,
  `features/notification/pages/NotificationsPage`, `features/notification/services/pushService`.
- Shared `Card`, `Text`, `Button`, `Checkbox`, a Switch primitive (add if missing), a
  badge/status element, an empty/loading state; `shared/hooks/useToast`; `Icons`;
  `(protected)` tab group.

## Notes

### Scope

- **Notifications screen** — at
  `(protected)/notifications.tsx` with a thin route that renders
  `features/notification/pages/NotificationsPage` (feed + preferences sections).
- **Notification feed** (`components/NotificationList`) — paginated `FlatList` with an
  unread-only filter; per-item Mark-read and a Mark-all-read action; visual read/unread state.
- **Unread count** — `useUnreadCount` drives a tab badge and refreshes after mark-read.
- **Preferences form** (`components/PreferencesForm`) — channel/category toggles (`Switch`/
  `Checkbox`); loads current preferences and persists via `PUT` (optimistic update where safe).
- **Push registration** (`services/pushService` + `components/PushToggle`) — request
  permission and obtain an Expo push token via `expo-notifications` (confirm Expo SDK 56
  compatibility + add the config plugin in `app.json`; get developer approval for the native
  dep), then register the token with the backend — only while authenticated, and again when it
  rotates. On sign-out (before tokens are cleared) and on a failed refresh the service deletes
  the device registration on the backend, so the next user of the device never receives the
  previous account's pushes; it hooks the session store's transition to `anonymous` — identity
  never imports this feature. Handle a foreground notification listener.
- **Queries** (`queries/notificationQueries`) — `useNotifications`, `useUnreadCount`,
  `usePreferences`, `useUpdatePreferences`, `useMarkRead`, `useMarkAllRead`; mutations
  invalidate the feed + unread count. Typed via `types/notificationTypes` (`AppNotification`,
  `NotificationPreferences`, `NotificationListQuery`).
- **API** (`api/notificationApi`) — thin wrappers over `shared/libs/api`.
- Loading / error / empty / success states.
- Out of scope: rich notification deep links, in-app real-time socket delivery (push covers
  the real-time path on mobile).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
