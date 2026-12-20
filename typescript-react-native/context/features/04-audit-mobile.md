# Feature 04 — Audit Log & Alerts (Mobile)

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded tab screen)
- App: `typescript-react-native`
- Prototype: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

Give authenticated (admin) users an audit screen: browse the paginated audit log with
filters, review security alerts by severity/resolution, and resolve open alerts — all through
TanStack Query against the backend audit API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The audit screen (a row on More) renders behind the auth guard (unauthenticated → `/sign-in`) and is
      visible only to `role === 'admin'`.
- [ ] The audit-log list paginates and filters by `userId` / `action` / `entity`.
- [ ] The alert list paginates and filters by `severity` / `resolved`.
- [ ] Resolving an alert calls `PATCH /audit/alerts/:id/resolve`, invalidates the alerts
      query, and surfaces success/error via toast.
- [ ] Loading, error, and empty states render on both lists.
- [ ] All HTTP flows through `api/auditApi` + `queries/auditQueries`; responses typed via
      `types/auditTypes`; no `fetch` in components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/audit`, envelope `{ success, data, meta? }`.

- `GET /audit?page&limit&userId&action&entity` → paginated `AuditLog[]` with `meta`.
- `GET /audit/alerts?page&limit&severity&resolved` → paginated `SecurityAlert[]`.
- `PATCH /audit/alerts/:id/resolve` → updated `SecurityAlert`.

### UI / components used

- `features/audit/components/{AuditLogList,AlertList}`,
  `features/audit/pages/AuditPage`.
- Shared `Card`, `Text`, `Button`, a badge/status element, an empty/loading state;
  `shared/hooks/useToast`; `Icons`; `(protected)` tab group.

## Notes

### Scope

- **Audit screen** — new `(protected)/audit.tsx` route file, registered with `Tabs.Screen`
  `href: null` and reached from a `MoreMenu` row (icon `Icons.audit`) — not a tab; thin: renders `features/audit/pages/AuditPage`, which composes the log
  list and the alerts list (e.g. a segmented control / two sections).
- **Audit-log list** (`components/AuditLogList`) — paginated `FlatList` of log entries with
  filters (`userId`, `action`, `entity`); each row shows actor, action, entity, timestamp.
- **Alert list** (`components/AlertList`) — paginated security alerts with `severity` +
  `resolved` filters and a per-row Resolve action (severity rendered via semantic tokens —
  e.g. `text-destructive` for high).
- **Queries** (`queries/auditQueries`) — `useAuditLogs`, `useAlerts`, `useResolveAlert`
  (mutation invalidates the alerts list); typed via `types/auditTypes` (`AuditLog`,
  `SecurityAlert`, `AuditListQuery`, `AlertListQuery`).
- **API** (`api/auditApi`) — thin wrappers over `shared/libs/api`.
- Loading / error / empty states on both lists; resolve gives toast feedback.
- Gate the More row and the screen on `role === 'admin'` (mirror the identity admin gate).
- Out of scope: writing audit entries (server-side), CSV export, alert-rule configuration.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
