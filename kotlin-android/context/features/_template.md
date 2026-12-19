# Feature NN — <Title>

<!-- Copy this file to NN-<module>.md (e.g. 03-billing.md), zero-padded NN matching FEAT-NN.
     Write the Goal and the capabilities (all [ ]), then build it or run /review NN. -->

- Feature ID: FEAT-NN
- Status: todo
- Depends on: FEAT-MM | none
- App: `kotlin-android`
- Prototype: pending
- Out of scope: anything ambiguous you explicitly do NOT want built (and which feature owns it)

## Goal

One or two sentences: who can do what when this feature is done.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Screen or component (`<Name>Route`) — what proves it works
- [ ] Loading, empty, error and success states
- [ ] Translated in every supported locale; works light and dark, from 360 px wide

## Screens & flows

<!-- Written by /prototype NN lock. Leave empty. -->

## Contract

API endpoints used (from `context/api-context.md`), routes, shared components.

## Notes

Rules and edge cases: role visibility, feature flags, validation, what must never
happen.

## Implementation home

Feature folder and route files, per `context/architecture.md` (and the mirrored specs in `app/src/test/kotlin/<package>/`).

## Check log

<!-- Written by /review. Leave empty. -->
