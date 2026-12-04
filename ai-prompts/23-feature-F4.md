# 23 — Feature F4: One-time check-in, refund decision and attendee export · EventLoom

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22` — tickets reach `issued` with verifiable QR payloads; operator accounts and the export permission exist (`15`).
**Attach / @-reference:** `docs/product/PILOT_SPEC.md §2 F4 and State and action rules`, `docs/architecture/adr/ADR-004-payment-qr.md`, `docs/engineering/TESTING_STRATEGY.md` (EL-F4, check-in checks), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S3, §S4, §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example files and the F3 ticket module. Imitate their layout and naming.
**Gate:** EL-03 (QR verification and privacy), EL-04 (duplicate-scan response, entrance permissions, connected-only), EL-05 (refund and cancellation, capacity treatment, check-in then cancel), EL-06 (export fields, consent, retention).
**Human inputs needed:** approval of the exact duplicate-scan wording; approved export field list; a real phone or device to confirm camera scanning at staging (`70`).
**Produces:** check-in module, scan route and entrance UI (camera scan with manual-reference fallback), `RefundDecision` module and organizer action, attendee list and CSV export with formula escaping, tests, audit entries. No protected files.

## Role
You are a senior engineer building the entrance flow and the organizer's exit tools so a ticket admits one person once and no false success is ever shown.

## Context
- Actors: entrance operator scans; organizer exports and records refund or cancellation decisions. Input: QR payload, event/entrance session, optional manual ticket reference, export filter and fields (`PILOT_SPEC.md §F4`).
- Valid first scan: `issued → checked_in` with operator and timestamp. Duplicate scan returns the existing result and never a second check-in. Unique successful check-in per ticket is a database constraint (`ADR-002`).
- Rejection reasons the entrance sees: invalid, wrong event, duplicate, refunded, cancelled, not found. A rejection never changes the first check-in.
- Connected only: a scan that did not reach the server is **not** shown as confirmed; no queue, no retry that implies success (`ADR-004`).
- Refund/cancellation (EL-05): an organizer-only `RefundDecision` moves a ticket to cancelled with the approved admission and capacity outcome. Provider refund execution is **not built**; the organizer refunds in the provider's dashboard.
- Export: approved fields only (EL-06), formula escaping for cells beginning `=`, `+`, `-`, `@`, tab or carriage return, scope to the event, entrance cannot export unless granted, export is audited, retry produces no duplicate side effect.
- Manual reference fallback is guessable-risk (G-07): use an unguessable per-ticket code, event-scoped, rate-limited.
- Cases: EL-F4-P, EL-F4-F, EL-X1, EL-X3 (export and scan replay), EL-X4 (copied QR, refund after issue, check-in after cancellation), EL-X6 (formula escaping, minimal PII).

## Task
1. Check-in module: verify QR signature and event, load ticket, decide `accept | duplicate | rejected(reason)`, write the check-in inside one transaction relying on the unique constraint, return the stored first result for duplicates.
2. Scan route/action for the entrance role and the assigned event only, with rate limit and audit of every attempt (accepted, duplicate, rejected, denied).
3. Entrance UI: camera scanner with text states (permission denied, no camera, no connection), manual-reference input, large result panel with text and icon, live-region announcement.
4. `RefundDecision` module and organizer action (record decision, cancel ticket, apply capacity treatment per EL-05); worker and entrance cannot call it.
5. Attendee list and CSV export for the organizer (and entrance when granted): approved fields, pagination cap, formula escaping, audit entry, idempotent re-run. Private storage of export files is hardened in `33`; here the export streams or writes through the storage function `33` will own.

## Process
1. **Explore (read-only):** read the attached docs and the anchors; find the QR verify function, audit writer, permission guards, rate-limit helper.
2. **Plan:** at most 6 bullets (scan decision table, refund effect on capacity, export path, risks). If a Gate item is open, ask and stop.
3. **Tests first:** failing tests named by case ID. Unit: scan decision table for each reason, transition table, CSV escaping for each trigger character, field allow-list. Integration on real PostgreSQL: `EL-F4-P` first scan creates one check-in with operator and time, organizer export lists approved fields only; `EL-F4-F` duplicate, tampered, cross-event, refunded and cancelled tickets are rejected and the first check-in is unchanged, entrance cannot export without the grant, anonymous and cross-event access are denied; `EL-X3` two parallel scans of one ticket produce one check-in; export retry has no extra side effect; `EL-X4` check-in after cancellation is rejected and a refund after issue blocks admission. Show failures first.
4. **Implement:** minimal code passing the tests.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded options; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror the anchors, domain names `checkIn`, `operator`, `refundDecision`, `export`, pure decision functions, comment the why with doc IDs.
- Standards for this stage: `§S1` Access control and CSV injection, `§S1` Abuse limits (scan, manual reference, export), `§S6` (unique constraint, transaction, 409), `§S3` (export minimal fields, consent and retention per EL-06, no PII in logs), `§S4` (scan result by text and icon, live region, camera fallback, 320 px).
- Do not build: offline scanning or sync, scan queues, multiple entrances logic beyond the assigned event, public attendee list, provider refund execution, partial refunds, tickets transfer, QR rotation, email or SMS to attendees, PDF export.
- No new dependencies beyond the browser QR scanner named in `_state/PLAN.md`. Stop and ask with name, link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Never log QR payloads, buyer contact data or export contents.
- Do not change protected files.

## Acceptance (done means)
- [ ] EL-F4-P: first valid scan records exactly one check-in with operator and timestamp; organizer export contains only approved fields
- [ ] EL-F4-F: duplicate, invalid, refunded and cancelled tickets are rejected without changing the first check-in; a disconnected scan is not confirmed; entrance cannot export unless granted; anonymous and cross-event access are denied
- [ ] EL-X3: parallel duplicate scans and export retries create one check-in and no duplicate side effects
- [ ] EL-X4: copied QR second scan, cross-event QR, refund after issue and check-in after cancellation behave as specified
- [ ] EL-X6: formula-escaped cells and no unnecessary PII in logs
- [ ] Tests at unit and integration level, named after case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 access control and CSV injection, S4 scan result states, S6 unique constraint
- [ ] Diff contains only F4 work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test, widen scope or add a workaround.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (scanner only, from the plan), (5) assumptions, (6) open questions, (7) human review focus: scan decision table, unique constraint use, refund effect on admission and capacity, export fields and escaping. Propose a Conventional Commit (for example `feat(checkin): one-time check-in, refund decision and attendee export`) and a PR description (summary, case IDs, test plan, security and privacy impact, AI tool and model).

## Stop and ask if
EL-03, EL-04, EL-05 or EL-06 has no answer and no approved assumption; a checked-in ticket may be cancelled and EL-05 does not say what admission means; the export field list includes data the docs call unnecessary PII; the scanner needs camera permission behaviour that cannot work over the approved host's HTTPS.
