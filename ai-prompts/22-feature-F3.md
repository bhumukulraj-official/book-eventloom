# 22 — Feature F3: Verify payment and issue a unique QR ticket · EventLoom

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21` — reservations reach `payment_pending`; the provider port and fake exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md §2 F3 and State and action rules`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/architecture/adr/ADR-004-payment-qr.md`, `docs/engineering/TESTING_STRATEGY.md` (EL-F3, replay, QR checks), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S6, §S10`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example files and the F2 reservation module. Imitate their layout and naming.
**Gate:** EL-01 (callback signature and sandbox), EL-03 (QR payload, secret, format, rotation, privacy), EL-05 (what happens to a paid-after-expiry or later-cancelled ticket), G-01 (how the buyer reaches the ticket), G-05 (what `ProviderEvent` stores). If EL-01 is open, an approved ASSUMPTION must say "verify through the provider port and a fake; real signature scheme in `30`".
**Human inputs needed:** none for the fake. A synthetic payload shape modelled on the chosen provider's documentation once EL-01 closes.
**Produces:** callback route (raw body), `ProviderEvent` persistence, payment processor in the worker, ticket module with QR sign and verify, buyer ticket page, tests, audit entries. No protected files.

## Role
You are a senior engineer who treats every payment callback as hostile and issues a ticket only for money that provably arrived.

## Context
- Actor: worker verifies and issues; buyer views own ticket. Input: provider callback and reference, reservation, amount, currency, QR secret and format (`PILOT_SPEC.md §F3`).
- States: `payment_pending → paid` on verified payment before expiry; `paid → issued` with a unique signed QR. Expired or failed payment releases the hold (EL-02) and issues nothing.
- Callback rules (`INTEGRATION_CONTRACT.md`): verify the signature over the raw payload; validate event type, amount, currency and reservation; reject stale and replayed events; persist the unique provider event ID and reference **before acknowledging**; replay returns the existing result and issues no second ticket.
- Failure rules: invalid signature, mismatch, duplicate reference or expired reservation leave no ticket, no false `paid` state and a retry or review record visible to the organizer (`EL-F3-F`). Provider timeouts and rate limits leave a visible unverified state.
- QR payload: signed, unguessable, scoped to event and ticket, no unnecessary buyer data; only the hash (`qrTokenHash`) is stored (`ARCHITECTURE.md`). Rotation is per EL-03.
- Money: amount and currency compared as integer paise and ISO code against the `Event` row.
- Buyer sees only their own ticket; entrance and buyer cannot mark paid or issue; the worker cannot approve refunds.
- Cases: EL-F3-P, EL-F3-F, EL-X3 (callback replay), EL-X4 (QR tamper, cross-event, copied QR groundwork), EL-X1 (reservation and ticket transitions), EL-X6 (no PII in QR).

## Task
1. `POST` callback route: read the **raw body**, verify through the provider port, persist `ProviderEvent` (unique event ID and reference; minimal normalised PII-free fields per G-05) in one transaction, return 2xx quickly; reject bad signatures with a generic response and an audit entry.
2. Payment processor (called by the worker entry): for an unprocessed `ProviderEvent`, validate and move `payment_pending → paid → issued` in one transaction, or record a review state (mismatch, expired, unknown reservation) without issuing; idempotent on replay.
3. Ticket module: opaque ticket number, QR payload sign and verify functions (pure, constant-time compare), `qrTokenHash` storage, per-event key binding.
4. Buyer ticket page showing the QR, status and event details only, following the approved G-01 access model, `Cache-Control: no-store`, `Referrer-Policy: no-referrer`; states: pending, issued, cancelled, not found.

## Process
1. **Explore (read-only):** read the attached docs and the F1/F2 anchors; find the audit writer, transaction helper and provider port.
2. **Plan:** at most 6 bullets (callback to worker handoff, QR format, review states, risks). If a Gate item is open, ask and stop.
3. **Tests first:** failing tests named by case ID with synthetic payloads modelled on the provider's documented shape. Unit: QR sign/verify (valid, tampered, wrong event, wrong secret), transition table. Integration on real PostgreSQL: `EL-F3-P` valid callback for a `payment_pending` reservation issues exactly one ticket with no buyer PII in the payload; `EL-F3-F` bad signature, amount mismatch, currency mismatch, duplicate reference, unknown reservation, expired reservation each issue no ticket and leave no `paid` state; `EL-X3` same event delivered three times yields one `ProviderEvent`, one ticket; buyer and entrance requests to mark paid are denied. Show failures first.
4. **Implement:** minimal code passing the tests.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded options; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror the F1/F2 anchors, domain names, small pure functions for QR and amount checks, comment the why with doc IDs.
- Standards for this stage: `§S1` Inbound webhook (raw body, constant-time compare, atomic de-duplication, quick ack), `§S1` Cryptography (ASVS V9, V11: signed token, CSPRNG, no custom crypto), `§S10` (amount from database, no card data), `§S6` (transaction, unique constraints, 409), `§S1` Logging (no signature or payload in logs).
- Do not build: refund execution, email/SMS delivery of the ticket, PDF tickets, wallet passes, rotating QR codes, ticket transfer or resale, more than one ticket per reservation.
- No new dependencies beyond the QR-generation library named in `_state/PLAN.md`. Stop and ask with name, link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Never trust the browser redirect, a query string or a buyer-supplied value as proof of payment.
- Do not change protected files.

## Acceptance (done means)
- [ ] EL-F3-P: a valid callback issues one unique signed QR ticket; payload holds no buyer PII
- [ ] EL-F3-F: each rejected callback type issues no ticket, leaves no false paid state and records a review/retry state
- [ ] EL-X3: replaying one callback three times gives one `ProviderEvent`, one payment, one ticket
- [ ] EL-X4 groundwork: tampered, cross-event and wrong-secret QR verification fails in unit tests
- [ ] Buyer sees only their own ticket; entrance and buyer cannot mark paid or issue
- [ ] Tests at unit and integration level, named after case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 webhook, S1 crypto, S10 amount match
- [ ] Diff contains only F3 work; no signatures, payloads or QR strings in logs
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test, widen scope or add a workaround.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (QR generator only, from the plan), (5) assumptions, (6) open questions, (7) human review focus: signature verification, atomic persistence before ack, QR format, ticket page access. Propose a Conventional Commit (for example `feat(ticket): verify payment callback and issue signed QR ticket`) and a PR description (summary, case IDs, test plan, security and privacy impact, AI tool and model).

## Stop and ask if
EL-01, EL-03 or EL-05 is unanswered and has no approved assumption; the QR format would need buyer PII; the provider requires something other than raw-body verification; late payment after expiry needs a refund path the docs do not give.
