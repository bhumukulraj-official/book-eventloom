# 32 — Payments hardening: amounts, reconciliation, no false success · EventLoom

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `30` — the real adapter exists. F2 and F3 are green.
**Attach / @-reference:** `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/product/PILOT_SPEC.md §2 F2, F3`, `docs/product/SCOPE.md` (Go/no-go, Excluded), `docs/operations/DEPLOYMENT.md` (Incident runbook, Monitoring), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S5, §S10`, `_state/SPEC-LOCK.md`
**Anchor:** the F3 payment processor and tests.
**Gate:** EL-01 (closed), EL-05 (refund and cancellation, capacity treatment, provider refund handling). Without EL-05 only the read-only reconciliation part may be built.
**Human inputs needed:** the organizer's decision on what to do with a payment received after a reservation expired (refund by the organizer in the provider dashboard is the proposed manual path).
**Produces:** payment-integrity checks, organizer-visible review queue for unverified or late payments, reconciliation script, tests, audit entries. No protected files.

## Role
You are a senior payments engineer proving that money and tickets can never disagree in EventLoom, and that a failure never looks like success.

## Context
- Go/no-go: "Capacity allocation and webhook retries must not oversell or double-issue. Refund policy requires owner approval" (`SCOPE.md`).
- No ticket without verified payment; unpaid, expired or mismatched payments issue none; provider failure preserves retryable state and visible evidence (`ARCHITECTURE.md`).
- Amounts: `Event.priceMinor` and `currency` are the only source; quantity is 1 (`PILOT_SPEC.md §F2`).
- Refund execution is excluded (`SCOPE.md`); the contract's refund-read scope is for viewing status only. `RefundDecision` records the organizer's decision.
- Incident runbook: payment outage pauses checkout and ticket issue, preserves pending purchases, reconciles idempotently after recovery and verifies no duplicate tickets (`DEPLOYMENT.md`). The docs also ask to pause ticket issue on repeated verification failure.
- Cases: EL-F2-F, EL-F3-F, EL-X2, EL-X3.

## Task
1. A pure `verifyPaymentMatches(reservation, event, providerFacts)` check used by the processor: amount, currency, reservation reference, provider reference uniqueness; table-driven tests for every mismatch.
2. A review queue (organizer-only page and query) listing payments that could not issue: signature rejected after persist (if any), mismatch, expired reservation, unknown reservation, repeated failure, each with a plain reason and the audit trail. No payload content shown.
3. A circuit-breaker setting that pauses checkout start and ticket issue after N repeated verification failures within a window (values from `SPEC-LOCK.md` or a labelled assumption), with a visible organizer banner and manual resume.
4. A one-off reconciliation script (not an endpoint) that, in test mode, compares `ProviderEvent` rows with reservations and prints mismatches without payload data; idempotent.
5. Tests showing amount comes only from the database, a client-supplied amount is ignored, and a failed or late payment never produces a `paid`/`issued` record.

## Process
1. **Explore (read-only):** read the attached docs and the F2/F3 code; list every place amount or status is set.
2. **Plan:** at most 6 bullets (checks, review queue, breaker, risks). Ask about the late-payment path if EL-05 is silent.
3. **Tests first:** failing tests named by case ID: `EL-F2-F ignores a buyer-supplied amount`, `EL-F3-F expired reservation payment lands in review and issues no ticket`, `EL-X3 reconcile script is idempotent`, breaker trips and resumes. Show failures first.
4. **Implement:** minimal change to pass.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded options; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure checks, domain names, comment the why with doc IDs, no generic helpers.
- Standards for this stage: `§S10` (server-side amount, no card data, test mode), `§S5` (never show false success, back-off, alerts without payloads), `§S1` Logging and Errors (no provider payloads), `§S1` Access control (review queue organizer-only).
- Do not build: refund execution through the provider, partial payments, instalments, split settlement, payouts, multi-currency conversion, invoices, tax calculation, a payments dashboard beyond the review queue.
- No new dependencies. Never edit, skip, delete or loosen an existing test.
- Test mode and synthetic data only; no real money.
- Do not change protected files.
- Alerts must carry no attendee or payment payloads.

## Acceptance (done means)
- [ ] Every mismatch kind in `verifyPaymentMatches` has a test (amount, currency, reservation, duplicate reference)
- [ ] Client-supplied amount never affects the charge (EL-F2-F)
- [ ] Expired, mismatched and unknown payments land in the review queue and issue nothing (EL-F3-F)
- [ ] Reconcile script is idempotent and prints no PII (EL-X3)
- [ ] Circuit breaker trips, banner shows, resume works, all audited
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S10 amount source, S5 no false success
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not widen scope or hide a mismatch.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: the mismatch checks, review queue content, breaker thresholds. Propose a Conventional Commit (for example `feat(payments): add mismatch review queue and verification breaker`) and a PR description with the AI tool and model.

## Stop and ask if
EL-05 gives no rule for late or duplicate payments; a requirement would need provider refund execution; reconciliation would need live data.
