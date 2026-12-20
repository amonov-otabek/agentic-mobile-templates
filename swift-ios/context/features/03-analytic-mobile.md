# Feature 03 — Analytics Dashboard (Mobile)

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — this is a guarded shell screen)
- App: `swift-ios`
- Prototype: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Give authenticated (admin) users an analytics overview screen: headline stat cards, a time-series
view of events, and a paginated event list — all read through `@Observable` view models +
repositories against the backend analytic API, rendered with the shared view kit and theme
tokens. The backend dashboard/report/event routes are `admin`-only, so the More row and the route are gated on
`user.role == "admin"` (mirror the identity admin gate); the API enforces it.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The analytics screen (a row on More) renders behind the auth gate (unauthenticated → sign-in) and is visible
      only when `user.role == "admin"` (the backend dashboard/report/event routes are `admin`-only).
- [ ] Stat cards render headline metrics from `GET /analytics/dashboard`.
- [ ] The events chart renders a time series with Swift Charts using only chart/theme
      tokens — no hardcoded colors — and has an accessible summary.
- [ ] The event list paginates via `?page&limit` and reads counts from `meta`
      (`page/limit/total/totalPages`).
- [ ] Loading, error, and empty states render on every panel.
- [ ] Data flows through `AnalyticsViewModel` + the repository + typed endpoints only — no
      `APIClient` in views; responses typed via the `Codable` DTOs / domain models.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only theming, a11y, SwiftLint, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/analytics`, envelope `{ success, data, meta? }`.

- `GET /analytics/dashboard` → `DashboardSummary` (headline metrics).
- `GET /analytics/events?page&limit` → paginated `AnalyticsEvent[]` with `meta`.

### UI / components used

- `Features/Analytic/Presentation/Screens/AnalyticsScreen`, `Presentation/Components/{StatCards,
  EventsChart,EventList}`.
- Shared `AppCard`, the async-state view (loading/empty/`Failure`+retry); Swift Charts
  (system framework, no package); the protected tab shell.

## Notes

### Scope

Feature-first layout `App/Features/Analytic/{Data,Domain,Presentation}`.

- **Analytics screen** — new `AnalyticsScreen` added to the protected tab shell as a row on `MoreScreen` — not a new tab
  (icon + localized label); thin route-level view that composes the
  cards, chart, and list. Gate the More row and the route on `user.role == "admin"` (mirror the identity admin
  gate); the API enforces it.
- **Summary stat cards** (`Presentation/Components/StatCards`) — headline counts from the dashboard
  summary, laid out as `AppCard`s.
- **Events chart** (`Presentation/Components/EventsChart`) — time-series visualization with
  Swift Charts (`import Charts`, part of the iOS SDK — no new dependency); colors come only from
  chart/theme tokens (add chart roles to `Theme` first). Give the chart an accessibility label
  and value summary.
- **Event list** (`Presentation/Components/EventList`) — paginated `List` of
  analytics events (`?page&limit`) loading the next page when the last row appears, or an
  explicit pager driven by `PaginationMeta`.
- **View model** (`Presentation/AnalyticsViewModel`) — dashboard-summary state and
  paginated-events state (immutable, loading/empty/error/success), reading
  through the repository.
- **Data layer** — `Codable` DTOs (`DashboardSummaryDTO`, `AnalyticsEventDTO`), an
  `EventListQuery`, typed endpoints, and a repository implementation mapping DTO → domain +
  errors → `Failure`.
- Every panel handles loading (skeleton/spinner) / error (`Failure` + retry) / empty / success.
- **Out of scope:** emitting analytics events (server-side), CSV export, custom date-range pickers.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
