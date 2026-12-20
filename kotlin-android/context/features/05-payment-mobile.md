# Feature 05 — Payments & Invoices (Mobile)

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded shell screen)
- App: `kotlin-android`
- Prototype: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

Give authenticated users a payments screen: list payments (filter by status), create a payment,
refund a payment, and list + pay invoices — all through a ViewModel + repositories against
the backend payment API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The payments screen (a row on More) renders behind the auth gate (unauthenticated → `SignInRoute`).
- [ ] The payment list paginates and filters by `status` (counts from `meta`).
- [ ] Creating a payment validates the form, posts to `POST /payments`, reloads the list, and
      shows success/error via `Snackbar`; server field errors map onto inputs.
- [ ] Refunding a payment confirms via dialog, calls `POST /payments/:id/refund`, and refetches.
- [ ] The invoice list paginates/filters by `status`; Pay calls `PATCH /invoices/:id/pay` and
      refetches.
- [ ] Loading, error, and empty states render on every list/form.
- [ ] All HTTP flows through the payment repository + Retrofit service; responses typed via the
      `@Serializable` DTOs / domain models; no Retrofit/OkHttp in composables or ViewModels.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only theming, a11y, lint (ktlint, detekt, Android Lint), build, and tests pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`.

- `GET /payments?page&limit&status` → paginated `Payment[]` with `meta`.
- `POST /payments` → `Payment`.
- `POST /payments/:id/refund` (`{ amount }`) → `Payment`.
- `GET /invoices?page&limit&status` → paginated `Invoice[]`.
- `PATCH /invoices/:id/pay` → `Invoice`.

### UI / widgets used

- `feature/payment/presentation/screen/PaymentsScreen`, `presentation/component/{PaymentList,
  PaymentCreateForm,InvoiceList}`.
- Shared `AppCard`, `AppTextField`, `AppButton`, a badge/status chip, an `AlertDialog`
  confirm, the async-state scaffold (loading/empty/`Failure`+retry), `Snackbar` feedback; the
  protected shell tab group.

## Notes

### Scope

Feature-first layout `feature/payment/{data,domain,presentation}`.

- **Payments screen** — new `PaymentsScreen` added to the protected shell graph as a row on `MoreScreen`, not a bottom-bar item (`PaymentsRoute`,
  icon + localized label); thin route composable that composes the payments list, the create
  form, and the invoices list (sections or a `SingleChoiceSegmentedButtonRow`).
- **Payment list** (`presentation/component/PaymentList`) — paginated list, filterable by `status`;
  per-row refund action (confirm via an `AlertDialog`); status badges via semantic theme tokens.
- **Payment create form** (`presentation/component/PaymentCreateForm`) — validated amount/currency/
  description (validators in `domain/usecase`); create function on the ViewModel.
- **Invoice list** (`presentation/component/InvoiceList`) — paginated, filterable by `status`;
  per-row Pay action (confirm).
- **ViewModel** (`presentation/PaymentsViewModel` + `PaymentsUiState`) — paginated payments, create/
  refund functions, paginated invoices, pay-invoice function; mutations reload the
  relevant lists. A double tap never submits twice (actions disabled while running).
- **Data layer** — `@Serializable` DTOs (`Payment`, `Invoice`, `CreatePaymentDto`, `PaymentListQuery`,
  `InvoiceListQuery`), a
  Retrofit service, and a repository impl mapping DTO → domain + exceptions → `Failure`.
- Loading / error / empty / success states; server field errors (`error.fields`) map onto inputs;
  amounts are never `Float`/`Double` (minor units or `BigDecimal`) and are formatted with
  `NumberFormat` for the current locale.
- **Out of scope:** a real payment-gateway / Google Pay integration, checkout/redirect flows,
  webhooks (server-side).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in
`app/src/test/kotlin/<package>/` (§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
