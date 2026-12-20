# Feature 04 — Audit Log & Alerts (Mobile)

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded shell screen)
- App: `swift-ios`
- Prototype: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

Give authenticated (admin) users an audit screen: browse the paginated audit log with filters,
review security alerts by severity/resolution, and resolve open alerts — all through
`@Observable` view models + repositories against the backend audit API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The audit screen (a row on More) renders behind the auth gate (unauthenticated → sign-in) and is visible only
      when `user.role == "admin"`.
- [ ] The audit-log list paginates and filters by `userId` / `action` / `entity`.
- [ ] The alert list paginates and filters by `severity` / `resolved`.
- [ ] Resolving an alert calls `PATCH /audit/alerts/:id/resolve`, reloads the alerts state, and
      surfaces success/error via the toast.
- [ ] Loading, error, and empty states render on both lists.
- [ ] All HTTP flows through the audit repository + typed endpoints; responses typed via the
      `Codable` DTOs / domain models; no `APIClient` in views.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only theming, a11y, SwiftLint, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/audit`, envelope `{ success, data, meta? }`.

- `GET /audit?page&limit&userId&action&entity` → paginated `AuditLog[]` with `meta`.
- `GET /audit/alerts?page&limit&severity&resolved` → paginated `SecurityAlert[]`.
- `PATCH /audit/alerts/:id/resolve` → updated `SecurityAlert`.

### UI / components used

- `Features/Audit/Presentation/Screens/AuditScreen`, `Presentation/Components/{AuditLogList,
  AlertList}`.
- Shared `AppCard`, a badge/status chip, the async-state view (loading/empty/`Failure`+retry),
  toast feedback; the protected tab shell.

## Notes

### Scope

Feature-first layout `App/Features/Audit/{Data,Domain,Presentation}`.

- **Audit screen** — new `AuditScreen` added to the protected tab shell as a row on `MoreScreen`, not a new tab (icon + localized
  label); thin route-level view that composes the log list and the alerts list (e.g. a
  segmented `Picker` / two sections).
- **Audit-log list** (`Presentation/Components/AuditLogList`) — paginated list of log entries with
  filters (`userId`, `action`, `entity`); each row shows actor, action, entity, timestamp
  (formatted via `Date.FormatStyle`).
- **Alert list** (`Presentation/Components/AlertList`) — paginated security alerts with `severity` +
  `resolved` filters and a per-row Resolve action; severity rendered via semantic theme tokens
  (e.g. `theme.error` for high, `theme.warning` for medium) plus a text label — never colour alone.
- **View model** (`Presentation/AuditViewModel`) — paginated audit-logs state, an
  alerts state, and a resolve-alert intent (reloads the alerts list).
- **Data layer** — `Codable` DTOs (`AuditLogDTO`, `SecurityAlertDTO`), `AuditListQuery` /
  `AlertListQuery`, typed endpoints, and a repository implementation mapping DTO → domain +
  errors → `Failure`.
- Loading / error (`Failure` + retry) / empty states on both lists; resolve gives toast
  feedback.
- Gate the More row and the route on `user.role == "admin"` (mirror the identity admin gate).
- **Out of scope:** writing audit entries (server-side), CSV export, alert-rule configuration.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
