# Feature 05 — Payments & Invoices (Mobile)

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded tab screen)
- App: `typescript-react-native`
- Prototype: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

Give authenticated users a payments screen: list payments (filter by status), create a
payment, refund a payment, and list + pay invoices — all through TanStack Query against the
backend payment API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The payments screen (a row on More) renders behind the auth guard (unauthenticated → `/sign-in`).
- [ ] The payment list paginates and filters by `status` (counts from `meta`).
- [ ] Creating a payment validates with Zod, posts to `POST /payments`, invalidates the list,
      and shows success/error via toast; server field errors map onto inputs.
- [ ] Refunding a payment confirms, calls `POST /payments/:id/refund`, and refetches.
- [ ] The invoice list paginates/filters by `status`; Pay calls `PATCH /invoices/:id/pay` and
      refetches.
- [ ] Loading, error, and empty states render on every list/form.
- [ ] All HTTP flows through `api/paymentApi` + `queries/paymentQueries`; responses typed
      via `types/paymentTypes`; no `fetch` in components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`.

- `GET /payments?page&limit&status` → paginated `Payment[]` with `meta`.
- `POST /payments` → `Payment`.
- `POST /payments/:id/refund` (`{ amount }`) → `Payment`.
- `GET /invoices?page&limit&status` → paginated `Invoice[]`.
- `PATCH /invoices/:id/pay` → `Invoice`.

### UI / components used

- `features/payment/components/{PaymentList,PaymentCreateForm,InvoiceList}`,
  `features/payment/pages/PaymentsPage`.
- Shared `Card`, `Input`, `Field`, `Label`, `Button`, `Text`, a badge/status element, a
  confirm modal, an empty/loading state; `shared/hooks/useToast`; `Icons`; `(protected)`
  tab group.

## Notes

### Scope

- **Payments screen** — new `(protected)/payments.tsx` route file, registered with
  `Tabs.Screen` `href: null` and reached from a `MoreMenu` row (icon `Icons.payments`) — not a
  tab; thin: renders `features/payment/pages/PaymentsPage`, which composes the
  payments list, the create form, and the invoices list (sections or a segmented control).
- **Payment list** (`components/PaymentList`) — paginated `FlatList`, filterable by `status`;
  per-row refund action (confirm via a modal/dialog); status badges via semantic tokens.
- **Payment create form** (`components/PaymentCreateForm`) — Zod-validated
  (`validators/createPayment`) amount/currency/description; create mutation.
- **Invoice list** (`components/InvoiceList`) — paginated, filterable by `status`; per-row
  Pay action (confirm).
- **Queries** (`queries/paymentQueries`) — `usePayments`, `useCreatePayment`,
  `useRefundPayment`, `useInvoices`, `usePayInvoice`; mutations invalidate the relevant lists.
  Typed via `types/paymentTypes` (`Payment`, `Invoice`, `CreatePaymentDto`,
  `PaymentListQuery`, `InvoiceListQuery`).
- **API** (`api/paymentApi`) — thin wrappers over `shared/libs/api`.
- Loading / error / empty / success states; server field errors map onto inputs. Amounts are
  never floats: the DTO carries integer minor units or a decimal string — whichever the locked
  contract carries — the Zod schema parses input the same way, there is no `number` arithmetic
  on decimal amounts, and display goes through `Intl.NumberFormat`. Submit / refund / pay are
  disabled while their mutation runs, so a double tap cannot submit twice.
- Out of scope: a real payment-gateway/native-pay integration, checkout/redirect flows,
  webhooks (server-side).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
