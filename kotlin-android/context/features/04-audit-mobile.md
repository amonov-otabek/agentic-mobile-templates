# Feature 04 — Audit Log & Alerts (Mobile)

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded shell screen)
- App: `kotlin-android`
- Prototype: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

Give authenticated (admin) users an audit screen: browse the paginated audit log with filters,
review security alerts by severity/resolution, and resolve open alerts — all through a
ViewModel + repositories against the backend audit API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The audit screen (a row on More) renders behind the auth gate (unauthenticated → `SignInRoute`) and is visible only
      when `user.role == "admin"`.
- [ ] The audit-log list paginates and filters by `userId` / `action` / `entity`.
- [ ] The alert list paginates and filters by `severity` / `resolved`.
- [ ] Resolving an alert calls `PATCH /audit/alerts/:id/resolve`, reloads the alerts list, and
      surfaces success/error via `Snackbar`.
- [ ] Loading, error, and empty states render on both lists.
- [ ] All HTTP flows through the audit repository + Retrofit service; responses typed via the
      `@Serializable` DTOs / domain models; no Retrofit/OkHttp in composables or ViewModels.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only theming, a11y, lint (ktlint, detekt, Android Lint), build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/audit`, envelope `{ success, data, meta? }`.

- `GET /audit?page&limit&userId&action&entity` → paginated `AuditLog[]` with `meta`.
- `GET /audit/alerts?page&limit&severity&resolved` → paginated `SecurityAlert[]`.
- `PATCH /audit/alerts/:id/resolve` → updated `SecurityAlert`.

### UI / widgets used

- `feature/audit/presentation/screen/AuditScreen`, `presentation/component/{AuditLogList,
  AlertList}`.
- Shared `AppCard`, a badge/status chip, the async-state scaffold (loading/empty/`Failure`+retry),
  `Snackbar` feedback; the protected shell tab group.

## Notes

### Scope

Feature-first layout `feature/audit/{data,domain,presentation}`.

- **Audit screen** — new `AuditScreen` added to the protected shell graph as a row on `MoreScreen`, not a bottom-bar item (`AuditRoute`, icon +
  localized label); thin route composable that composes the log list and the alerts list (e.g. a
  `SingleChoiceSegmentedButtonRow` / two sections / tabs).
- **Audit-log list** (`presentation/component/AuditLogList`) — paginated list of log entries with
  filters (`userId`, `action`, `entity`); each row shows actor, action, entity, timestamp
  (formatted via `java.time` with the current locale).
- **Alert list** (`presentation/component/AlertList`) — paginated security alerts with `severity` +
  `resolved` filters and a per-row Resolve action; severity rendered via semantic theme tokens
  (e.g. `colorScheme.error` for high, `AppStatusColors.warning` for medium).
- **ViewModel** (`presentation/AuditViewModel` + `AuditUiState`) — paginated audit logs, paginated
  alerts, and a resolve-alert function (reloads the alerts list).
- **Data layer** — `@Serializable` DTOs (`AuditLog`, `SecurityAlert`, `AuditListQuery`, `AlertListQuery`), a
  Retrofit service, and a repository impl mapping DTO → domain + exceptions → `Failure`.
- Loading / error (`Failure` + retry) / empty states on both lists; resolve gives `Snackbar`
  feedback.
- Gate the More row and the route on `user.role == "admin"` (mirror the identity admin gate).
- **Out of scope:** writing audit entries (server-side), CSV export, alert-rule configuration.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in
`app/src/test/kotlin/<package>/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
