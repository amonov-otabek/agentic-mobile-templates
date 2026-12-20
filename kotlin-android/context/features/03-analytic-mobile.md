# Feature 03 — Analytics Dashboard (Mobile)

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — this is a guarded shell screen)
- App: `kotlin-android`
- Prototype: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Give authenticated (admin) users an analytics overview screen: headline stat cards, a time-series
view of events, and a paginated event list — all read through a ViewModel + repositories
against the backend analytic API, rendered with the shared component kit and theme tokens. The
backend dashboard/report/event routes are `admin`-only, so the More row and the route are gated on
`user.role == "admin"` (mirror the identity admin gate); the API enforces it.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The analytics screen (a row on More) renders behind the auth gate (unauthenticated → `SignInRoute`) and is visible
      only when `user.role == "admin"` (the backend dashboard/report/event routes are `admin`-only).
- [ ] Stat cards render headline metrics from `GET /analytics/dashboard`.
- [ ] The events chart renders a time series (or a summarized list fallback) using only chart/theme
      tokens — no hardcoded colors.
- [ ] The event list paginates via `?page&limit` and reads counts from `meta`
      (`page/limit/total/totalPages`).
- [ ] Loading, error, and empty states render on every panel.
- [ ] Data flows through `AnalyticsViewModel` + the repository + Retrofit service only — no
      Retrofit/OkHttp in composables; responses typed via the `@Serializable` DTOs / domain models.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only theming, a11y, lint (ktlint, detekt, Android Lint), build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/analytics`, envelope `{ success, data, meta? }`.

- `GET /analytics/dashboard` → `DashboardSummary` (headline metrics).
- `GET /analytics/events?page&limit` → paginated `AnalyticsEvent[]` with `meta`.

### UI / widgets used

- `feature/analytic/presentation/screen/AnalyticsScreen`, `presentation/component/{StatCards,
  EventsChart,EventList}`.
- Shared `AppCard`, the async-state scaffold (loading/empty/`Failure`+retry); an approved chart
  dep (pending); the protected shell tab group.

## Notes

### Scope

Feature-first layout `feature/analytic/{data,domain,presentation}`.

- **Analytics screen** — new `AnalyticsScreen` added to the protected shell graph as a row on `MoreScreen` — not a bottom-bar item
  (`AnalyticsRoute`, icon + localized label); thin route composable that renders the analytics
  page composed of the cards, chart, and list. Gate the More row and the route on `user.role == "admin"`
  (mirror the identity admin gate); the API enforces it.
- **Summary stat cards** (`presentation/component/StatCards`) — headline counts from the dashboard
  summary, laid out as `AppCard`s.
- **Events chart** (`presentation/component/EventsChart`) — time-series visualization using an
  approved Compose chart library (e.g. Vico) or a small `Canvas` drawing — a new dependency
  requires developer approval (note it in the build report); colors come only from chart/theme
  tokens (extend `AppStatusColors` or add chart tokens in `ui/theme`). Falls back to a summarized
  list if a chart dep is not approved.
- **Event list** (`presentation/component/EventList`) — paginated `LazyColumn` of
  analytics events (`?page&limit`) with load-more on reaching the end or an explicit
  pager driven by `PaginationMeta`. Paging 3 is not added unless the developer approves it.
- **ViewModel** (`presentation/AnalyticsViewModel` + `AnalyticsUiState`) — the dashboard summary
  and the paginated events in one immutable UI state (loading/empty/error/success per panel),
  reading through the repository.
- **Data layer** — `@Serializable` DTOs (`DashboardSummary`, `AnalyticsEvent`, `EventListQuery`), a
  Retrofit service, and a repository impl mapping DTO → domain + exceptions → `Failure`.
- Every panel handles loading (skeleton/spinner) / error (`Failure` + retry) / empty / success.
- **Out of scope:** emitting analytics events (server-side), CSV export, custom date-range pickers.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in
`app/src/test/kotlin/<package>/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
