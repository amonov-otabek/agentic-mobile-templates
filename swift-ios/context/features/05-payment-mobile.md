# Feature 05 — Payments & Invoices (Mobile)

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded shell screen)
- App: `swift-ios`
- Prototype: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

Give authenticated users a payments screen: list payments (filter by status), create a payment,
refund a payment, and list + pay invoices — all through `@Observable` view models + repositories
against the backend payment API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The payments screen (a row on More) renders behind the auth gate (unauthenticated → sign-in).
- [ ] The payment list paginates and filters by `status` (counts from `meta`).
- [ ] Creating a payment validates the form, posts to `POST /payments`, reloads the list, and
      shows success/error via the toast; server field errors map onto inputs.
- [ ] Refunding a payment confirms via a confirmation dialog, calls `POST /payments/:id/refund`,
      and reloads.
- [ ] The invoice list paginates/filters by `status`; Pay calls `PATCH /invoices/:id/pay` and
      reloads.
- [ ] Loading, error, and empty states render on every list/form.
- [ ] All HTTP flows through the payment repository + typed endpoints; responses typed via the
      `Codable` DTOs / domain models; no `APIClient` in views.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only theming, a11y, SwiftLint, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`.

- `GET /payments?page&limit&status` → paginated `Payment[]` with `meta`.
- `POST /payments` → `Payment`.
- `POST /payments/:id/refund` (`{ amount }`) → `Payment`.
- `GET /invoices?page&limit&status` → paginated `Invoice[]`.
- `PATCH /invoices/:id/pay` → `Invoice`.

### UI / components used

- `Features/Payment/Presentation/Screens/PaymentsScreen`, `Presentation/Components/{PaymentList,
  PaymentCreateForm,InvoiceList}`.
- Shared `AppCard`, `AppTextField`, `AppButton`, a badge/status chip, a
  `.confirmationDialog` confirm, the async-state view (loading/empty/`Failure`+retry), toast
  feedback; the protected tab shell.

## Notes

### Scope

Feature-first layout `App/Features/Payment/{Data,Domain,Presentation}`.

- **Payments screen** — new `PaymentsScreen` added to the protected tab shell as a row on `MoreScreen`, not a new tab (icon +
  localized label); thin route-level view that composes the payments list, the create form
  (a sheet), and the invoices list (sections or a segmented `Picker`).
- **Payment list** (`Presentation/Components/PaymentList`) — paginated list, filterable by `status`;
  per-row refund action (confirm via `.confirmationDialog`, destructive role); status badges via
  semantic theme tokens.
- **Payment create form** (`Presentation/Components/PaymentCreateForm`) — validated amount/currency/
  description; create intent on the view model. The submit button is disabled while the request
  runs, so a double tap cannot create two payments.
- **Invoice list** (`Presentation/Components/InvoiceList`) — paginated, filterable by `status`;
  per-row Pay action (confirm).
- **View model** (`Presentation/PaymentViewModel`) — paginated payments state, create/
  refund intents, paginated invoices state, pay-invoice intent; mutations reload the
  relevant lists.
- **Data layer** — `Codable` DTOs (`PaymentDTO`, `InvoiceDTO`, `CreatePaymentRequest`),
  `PaymentListQuery` / `InvoiceListQuery`, typed endpoints, and a repository implementation
  mapping DTO → domain + errors → `Failure`.
- Loading / error / empty / success states; server field errors (`error.fields`) map onto inputs;
  amounts are `Decimal` in the domain (never `Double`) and formatted with
  `.formatted(.currency(code:))`. The DTO never decodes a `Decimal` straight from a JSON number
  (`JSONDecoder` routes it through `Double`): it decodes integer minor units (`Int`) or a string
  parsed with `Decimal(string:locale:)` — whichever the locked contract carries.
- **Out of scope:** a real payment-gateway / Apple Pay / in-app purchase integration,
  checkout/redirect flows, webhooks (server-side).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
