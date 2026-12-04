# 21 — Feature F2: Provider-hosted checkout and capacity hold · EventLoom

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20` — the F1 golden example exists; `availableCapacity` is a tested pure function.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md §2 F2 and State and action rules`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/architecture/adr/ADR-002-data.md`, `docs/engineering/TESTING_STRATEGY.md` (EL-F2, capacity checks), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S3, §S6, §S10`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files named in `_state/PROGRESS.md` (domain module, route handler, integration test). Imitate their structure and naming.
**Gate:** EL-01 (provider, sandbox), EL-02 (hold, expiry, release, oversell) and G-01 (which buyer fields are collected and how the buyer returns to the ticket). If EL-01 is not closed, an approved ASSUMPTION in `SPEC-LOCK.md` must say "build against a provider-neutral port and a fake; real adapter in `30`". Otherwise stop.
**Human inputs needed:** none for the fake; sandbox credentials only for `30`.
**Produces:** reservation domain module, provider port interface and fake, checkout route, buyer checkout UI with notice and consent, idempotency handling, tests, audit entries. No protected files.

## Role
You are a senior full-stack engineer who makes concurrent last-seat checkout safe and keeps card data out of the app.

## Context
- Actor: buyer starts; the system creates reservation and checkout. Input: published event, buyer name, email and phone **as approved** (G-01), quantity 1, a consent action, an idempotency key.
- Output: `Reservation` in `reserved` then `payment_pending` with `expiresAt` and a provider checkout reference (`PILOT_SPEC.md §F2`). Provider-hosted checkout only: the buyer is redirected; no card data touches EventLoom.
- Validation: sales window open, capacity available, buyer fields valid, amount and currency taken from the `Event` row and matched against the provider session. Buyer can never send the amount or confirm payment (`EL-F2-F`).
- Empty state: sold-out or closed event shows no checkout action. Error state: provider unavailable, expired reservation or capacity race leaves no valid ticket and shows a retry or sold-out state.
- The capacity hold is one database transaction that counts active reservations and issued tickets; never call the provider while holding a lock (`ADR-002`). If the provider call fails, the hold is released or left to expire per EL-02, and the page says so.
- Public checkout can be abused to hold all seats: apply rate limits and a per-buyer active-hold cap (`02-STANDARDS.md §S1` Abuse limits).
- Cases: EL-F2-P, EL-F2-F, EL-X2 (last seat race), EL-X1 (reservation transitions `reserved → payment_pending`, expiry/release), part of EL-X6.

## Task
1. Domain module `reservation`: `startCheckout` (validate, take hold transactionally, create idempotent reservation by idempotency key, set `expiresAt` from the EL-02 setting), `attachProviderCheckout` (`reserved → payment_pending`, version-guarded), `releaseHold` (used by expiry and failure), plus the transition table.
2. Provider port (one interface, `createCheckout(reservation, amountMinor, currency)`) and a **fake** implementing it at the HTTP boundary for tests. The real adapter belongs to `30`.
3. Public checkout route/action and buyer UI: buyer fields, an itemised plain-language notice with an **unticked** consent box (notice text comes from the owner via `SPEC-LOCK.md`; use a clearly marked placeholder if missing), sold-out and closed states, provider-failure retry state, and a redirect to the hosted checkout.
4. Rate limit checkout start; audit each checkout attempt and denial.

## Process
1. **Explore (read-only):** read the attached docs and the F1 anchor files; find the transaction helper, idempotency helper and audit writer.
2. **Plan:** at most 6 bullets (hold query and locking approach, port shape, expiry setting, risks). If a Gate item is open, ask and stop. Choose the most conservative reading otherwise and say so.
3. **Tests first:** failing tests named by case ID. Unit: hold maths, transition table, amount comes from event not input. Integration on real PostgreSQL: `EL-F2-P` valid checkout returns a timed reservation with the event's amount and currency; `EL-F2-F` sold-out, closed, provider-down and a buyer-supplied amount all end with no ticket and a clear state; `EL-X2` N parallel starts for the last seat create exactly one active hold (real transactions, fixed clock, no `sleep`); same idempotency key returns the same reservation; stale version returns 409. Show the failures.
4. **Implement:** minimal change to pass; routes stay thin.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded options; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror the F1 anchor, domain names `reservation`, `hold`, `release`, no generic helpers, comment the why with doc references.
- Standards for this stage: `§S10` (amount from server, hosted checkout, no card data, no card fields in logs), `§S6` (idempotency key, version, 409, transaction, paise), `§S1` Input and Abuse limits (rate limit, per-buyer hold cap, body size), `§S3` Notice and consent (itemised, unticked, consent record), `§S4` (form labels, live-region status).
- Do not build: quantity above 1, multiple ticket types, coupons, seat selection, waitlists, saved cards, embedded card form, refunds, email or SMS confirmation, buyer accounts beyond G-01.
- No new dependencies. Never edit, skip, delete or loosen an existing test.
- Do not log buyer name, email, phone, idempotency keys or provider references in plain form.
- Do not change protected files.

## Acceptance (done means)
- [ ] EL-F2-P: valid checkout creates a time-limited reservation with the event's amount and currency and a held seat, status `payment_pending`
- [ ] EL-F2-F: sold-out, closed, provider outage and client-supplied amount produce no valid ticket and a visible retry or sold-out state
- [ ] EL-X2: concurrent last-seat attempts allow exactly one hold; the others get sold-out
- [ ] Idempotency key replay returns the same reservation; stale version returns 409
- [ ] Consent box is unticked by default and a consent record is stored with notice version
- [ ] Tests at unit and integration levels, named after case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S10 server-side amount, S6 idempotency, S1 abuse limit test, S3 consent record
- [ ] Diff contains only F2 work; no buyer data in logs
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test, widen scope or add a workaround.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: the hold transaction, amount source, rate limits, consent text. Propose a Conventional Commit (for example `feat(checkout): reserve capacity and start hosted checkout`) and a PR description (summary, case IDs, test plan, security and privacy impact, AI tool and model).

## Stop and ask if
EL-01 or EL-02 has neither an answer nor an approved assumption; the hold cannot be proved race-free on the chosen database setup; the notice text or required buyer fields are missing; the hosted checkout needs a card form inside the app.
