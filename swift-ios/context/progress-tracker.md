# Progress Tracker

Single source of truth for build state. Every stage that changes state updates this file
before finishing. Sessions resume from this file, not from chat history.

---

## Next

> The single next action. Every stage updates this line as its last step.

- Run `/setup`, then `/prototype design`, then `/prototype 01` → lock → `build FEAT-01`.

---

## Features

Statuses: `todo` · `in-progress` · `done` (derived from the capability checkboxes and open bugs).

| Feature | Title | Status | Capabilities ([x]/total) | Open bugs | Updated |
| ------- | ----- | ------ | ------------------------ | --------- | ------- |
| FEAT-01 | Mobile Setup & Scaffold | todo | 0/11 | 0 | 2026-12-05 |
| FEAT-02 | Identity & Auth (Mobile) | todo | 0/10 | 0 | 2026-12-05 |
| FEAT-03 | Analytics Dashboard (Mobile) | todo | 0/8 | 0 | 2026-12-05 |
| FEAT-04 | Audit Log & Alerts (Mobile) | todo | 0/8 | 0 | 2026-12-05 |
| FEAT-05 | Payments & Invoices (Mobile) | todo | 0/9 | 0 | 2026-12-05 |
| FEAT-06 | Notifications & Push (Mobile) | todo | 0/11 | 0 | 2026-12-05 |
| FEAT-07 | Messages (Mobile) | todo | 0/7 | 0 | 2026-12-05 |
| FEAT-08 | Mobile Testing & QA | todo | 0/8 | 0 | 2026-12-05 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-20: spec review fixes — the test harness moved into FEAT-01 (0/11) and FEAT-06 gained
  the push-unregister capability (0/11); no code exists yet, nothing verified by `/review`.
- 2026-12-05: kit migrated to the build → /review → /solve workflow (`features/`, `bugs.md`).
  Capability counts are as written in the specs, not yet verified by `/review`.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.
