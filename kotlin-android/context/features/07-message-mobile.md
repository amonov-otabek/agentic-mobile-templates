# Feature 07 — Messages (Mobile)

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded shell screen)
- App: `kotlin-android`
- Prototype: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Give authenticated users a messages screen: compose a message to a chosen channel and watch its
delivery status in a paginated list — all through a ViewModel + repositories against the
backend message API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The messages tab renders behind the auth gate (unauthenticated → `SignInRoute`).
- [ ] The compose form validates, posts to `POST /messages` with the chosen channel, reloads the
      list, and shows success/error via `Snackbar`; server field errors map onto inputs.
- [ ] The message list paginates and filters by `status` (counts from `meta`) and renders channel +
      delivery-status badges.
- [ ] Loading, error, and empty states render on the form and list.
- [ ] All HTTP flows through the message repository + Retrofit service; responses typed via the
      `@Serializable` DTOs / domain models; no Retrofit/OkHttp in composables or ViewModels.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only theming, a11y, lint (ktlint, detekt, Android Lint), build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/messages`, envelope `{ success, data, meta? }`.

- `GET /messages?page&limit&status` → paginated `Message[]` with `meta`.
- `GET /messages/:id` → `Message`.
- `POST /messages` → `Message` (enqueues `email.jobs` / `sms.jobs` server-side).

### UI / widgets used

- `feature/message/presentation/screen/MessagesScreen`, `presentation/component/{MessageComposeForm,
  MessageList}`.
- Shared `AppCard`, `AppTextField` (incl. a multiline body field), `AppButton`, a
  channel picker (`ExposedDropdownMenuBox`), a badge/status chip, the async-state scaffold
  (loading/empty/`Failure`+retry), `Snackbar` feedback; the protected shell tab group.

## Notes

### Scope

Feature-first layout `feature/message/{data,domain,presentation}`.

- **Messages screen** — `MessagesScreen` rendered by the protected shell messages tab
  (`MessagesRoute`); composes the compose form + message list sections.
- **Compose form** (`presentation/component/MessageComposeForm`) — validated channel
  (`email` | `sms`), recipient, subject/body; the create function enqueues an async delivery job
  server-side.
- **Message list** (`presentation/component/MessageList`) — paginated list, filterable by `status`;
  each row shows channel, recipient, and a delivery-status badge (queued/sent/failed) via semantic
  theme tokens.
- **ViewModel** (`presentation/MessagesViewModel` + `MessagesUiState`) — paginated messages, a
  message detail, and a create-message function (reloads the list).
- **Data layer** — `@Serializable` DTOs (`Message`, `CreateMessageDto`, `MessageListQuery`), a
  Retrofit service, and a repository impl mapping DTO → domain + exceptions → `Failure`.
- Loading / error / empty / success states; server field errors (`error.fields`) map onto inputs;
  timestamps formatted via `java.time` with the current locale.
- **Out of scope:** live status streaming, provider/template configuration (server-side), threaded
  conversations.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in
`app/src/test/kotlin/<package>/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
