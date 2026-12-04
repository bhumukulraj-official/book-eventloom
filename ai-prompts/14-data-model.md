# 14 — Data model · EventLoom

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `12`, `13`; `_state/SPEC-LOCK.md` has answers or approved assumptions for the Gate IDs.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Conceptual data model, State flow), `docs/architecture/adr/ADR-002-data.md`, `ADR-004-payment-qr.md`, `docs/product/PILOT_SPEC.md §2`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S3, §S6`, `_state/SPEC-LOCK.md` (state ownership table), `_state/PLAN.md`
**Anchor:** none yet
**Gate:** EL-02 (hold, expiry, release), EL-03 (QR hash storage), EL-05 (cancellation and capacity treatment), EL-06 (retention fields), G-04 (state ownership), G-05 (what `ProviderEvent` stores), G-06 (capacity source of truth). Without answers, use the labelled assumptions in `SPEC-LOCK.md`; otherwise stop.
**Human inputs needed:** approval of the migration design before it is applied to staging.
**Produces:** schema, first migration (and reversal), indexes, constraints, synthetic seed script, tests for constraints. No applied migration is edited later; new changes are new migrations.

## Role
You are a senior backend engineer who encodes the ticketing invariants in PostgreSQL so a bug in code cannot oversell or double-issue.

## Context
- Entities (`ARCHITECTURE.md`): `Event(id, businessId, title, description, startsAt, timeZone, venue, capacity, priceMinor, currency, salesWindow, status)`, `Reservation(id, eventId, buyerRef, quantity, status, expiresAt, providerCheckoutRef, version)`, `Ticket(id, eventId, reservationId, ticketNumber, qrTokenHash, status, issuedAt)`, `CheckIn(id, ticketId, eventId, operatorId, status, checkedInAt)`, `ProviderEvent(id, businessId, providerEventId, providerReference, payloadHash, processedAt)`, `RefundDecision(id, ticketId, status, reason, actor, createdAt)`, `AuditEntry(actor, action, resource, timestamp, outcome)`.
- All entities carry stable IDs, business scope and created/updated timestamps. Money is integer paise plus currency.
- Uniqueness and guards required by the docs: capacity holds transactional; unique provider event ID and payment reference; unique ticket number and QR identifier; **unique successful check-in per ticket**; explicit reservation expiry and release state (`ADR-002`).
- Lifecycle `reserved → payment_pending → paid → issued → checked_in_or_cancelled`; the combined last state is split by the SPEC-LOCK state ownership table (G-04).
- Only one event may exist (`PILOT_SPEC.md §F1 Validation`). Quantity is always 1.
- `ProviderEvent` has only a payload hash in the docs, but the worker needs amount, currency, reference and type to process (G-05): store a minimal normalised PII-free subset, never the raw payload.
- Minimal PII: buyer name, email and optional phone live with the reservation or a buyer record, whichever `SPEC-LOCK.md` fixes, with consent fields per `02-STANDARDS.md §S3`.

## Task
Create the schema and first migration so that these are enforced by the database:
1. `capacity > 0`, `priceMinor > 0`, valid currency code, `quantity = 1`, sales window start before end.
2. At most one event (singleton constraint or equivalent).
3. Reservation status values and explicit `expiresAt`, `releasedAt` (or equivalent), `version`; index on `(eventId, status, expiresAt)` for the hold count and expiry sweep.
4. `ProviderEvent`: unique `providerEventId`; unique `providerReference` per kind; no raw payload column.
5. `Ticket`: unique `ticketNumber`, unique `qrTokenHash`, unique `reservationId` (one ticket per reservation), non-sequential public identifier.
6. `CheckIn`: unique successful check-in per ticket (partial unique index on `ticketId` where status is successful).
7. `RefundDecision`, `AuditEntry` (append-only: no update or delete grants in the app role if the host allows), buyer consent fields.
8. Foreign keys indexed; `timestamptz`; migration is reversible; a synthetic seed script creating one event, a few buyers and tickets with obviously fake names and emails.
9. Tests that prove each constraint rejects a violating insert on a real database.

## Process
1. **Explore (read-only):** read the attached docs and `SPEC-LOCK.md`; inspect the scaffold's ORM config and test harness.
2. **Plan:** at most 6 bullets: table list, how holds are counted, what is a constraint versus code, risks. Ask if any Gate answer is missing.
3. **Tests first:** write failing constraint tests: second event rejected, second successful check-in rejected, duplicate provider event rejected, duplicate `qrTokenHash` rejected, capacity ≤ 0 rejected. Show they fail for the right reason.
4. **Implement:** the schema and migration.
5. **Verify:** apply and revert the migration on a disposable database, run format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove columns no feature uses. List every file outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, no generic `data` columns, plain schema file.
- Standards for this stage: `§S6` (constraints mirror invariants, timestamptz, paise, opaque IDs, reversible migrations), `§S1` Data protection (no card data, no secret columns, no raw provider payload), `§S3` (consent and retention fields, minimal PII), `§S5` (expand then contract).
- Do not build: multi-event or multi-organizer tables, seat maps, resale or transfer tables, refund execution tables, offline sync tables, message-queue tables beyond what `35` needs.
- No new dependencies. Never edit an applied migration.
- Never edit, skip, delete or loosen an existing test.
- Seeds hold synthetic data only; never copy a real attendee or provider payload.
- Protected files: applied migrations are untouchable once merged; this stage creates the first.
- Store no QR payload in plaintext; only `qrTokenHash`.

## Acceptance (done means)
- [ ] Constraint tests for the nine items above fail before and pass after, each named after the invariant (for example `EL-X3 rejects a second provider event with the same id`)
- [ ] Migration applies and reverses cleanly on a disposable database
- [ ] Hold-count and expiry-sweep queries use the index (record the `EXPLAIN` output)
- [ ] Seed script runs and contains only synthetic data
- [ ] Format, lint, typecheck, tests, audit pass with the real commands
- [ ] Standards checks pass: S6 constraints, S3 consent fields, S1 no raw payload
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loosen a constraint or test.

## Output contract
Verification report: (1) files changed, (2) exact commands and results, (3) case IDs covered (EL-X1, EL-X3 groundwork), (4) new dependencies (none), (5) assumptions (cite SPEC-LOCK rows), (6) open questions, (7) human review focus: constraints versus invariants table, migration reversal, seed data. Propose a Conventional Commit (for example `feat(db): add event, reservation, ticket and check-in schema`) and a PR description with the AI tool and model.

## Stop and ask if
EL-02, EL-03, EL-05 or EL-06 has neither an answer nor an approved assumption; the docs and SPEC-LOCK disagree on a state name; the host database cannot enforce a partial unique index; a column would store raw provider payload, card data or a secret.
