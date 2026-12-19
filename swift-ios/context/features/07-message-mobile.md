# Feature 07 — Messages (Mobile)

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded shell screen)
- App: `swift-ios`
- Prototype: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Give authenticated users a messages screen: compose a message to a chosen channel and watch its
delivery status in a paginated list — all through `@Observable` view models + repositories
against the backend message API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The messages tab renders behind the auth gate (unauthenticated → sign-in).
- [ ] The compose form validates, posts to `POST /messages` with the chosen channel, reloads the
      list, and shows success/error via the toast; server field errors map onto inputs.
- [ ] The message list paginates and filters by `status` (counts from `meta`) and renders channel +
      delivery-status badges.
- [ ] Loading, error, and empty states render on the form and list.
- [ ] All HTTP flows through the message repository + typed endpoints; responses typed via the
      `Codable` DTOs / domain models; no `APIClient` in views.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only theming, a11y, SwiftLint, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/messages`, envelope `{ success, data, meta? }`.

- `GET /messages?page&limit&status` → paginated `Message[]` with `meta`.
- `GET /messages/:id` → `Message`.
- `POST /messages` → `Message` (enqueues `email.jobs` / `sms.jobs` server-side).

### UI / components used

- `Features/Message/Presentation/Screens/MessagesScreen`, `Presentation/Components/{MessageComposeForm,
  MessageList}`.
- Shared `AppCard`, `AppTextField` (incl. a multiline body field), `AppButton`, a
  channel `Picker`, a badge/status chip, the async-state view
  (loading/empty/`Failure`+retry), toast feedback; the protected tab shell.

## Notes

### Scope

Feature-first layout `App/Features/Message/{Data,Domain,Presentation}`.

- **Messages screen** — `MessagesScreen` rendered by the protected tab shell's messages tab;
  composes the compose form + message list sections.
- **Compose form** (`Presentation/Components/MessageComposeForm`) — validated channel
  (`email` | `sms`), recipient, subject/body; the create intent enqueues an async delivery job
  server-side.
- **Message list** (`Presentation/Components/MessageList`) — paginated list, filterable by `status`;
  each row shows channel, recipient, and a delivery-status badge (queued/sent/failed) via semantic
  theme tokens.
- **View model** (`Presentation/MessageViewModel`) — paginated messages state, a detail
  state, and a create-message intent (reloads the list).
- **Data layer** — `Codable` DTOs (`MessageDTO`, `CreateMessageRequest`), `MessageListQuery`,
  typed endpoints, and a repository implementation mapping DTO → domain + errors → `Failure`.
- Loading / error / empty / success states; server field errors (`error.fields`) map onto inputs;
  timestamps formatted via `Date.FormatStyle`.
- **Out of scope:** live status streaming, provider/template configuration (server-side), threaded
  conversations.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
