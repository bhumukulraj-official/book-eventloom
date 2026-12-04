# 20 — Feature F1: Publish one capacity-limited paid event · EventLoom

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `16` (and `10`–`15`). Artifacts: schema with `Event`, auth guards, logger, error envelope, audit writer, validation, money and time helpers, fixed clock.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md §2 F1`, `docs/product/PRD.md`, `docs/engineering/TESTING_STRATEGY.md` (EL-F1), `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S4, §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet. **Your output becomes the golden example for every later feature prompt.**
**Gate:** EL-02 (capacity hold, expiry, oversell; here: what may be edited after publish and how available capacity is counted). Use the approved row in `_state/SPEC-LOCK.md`.
**Human inputs needed:** sample event data from the organizer (EL-07 fixture) or an approved synthetic one.
**Produces:** event domain module, validators, routes/actions, organizer setup UI, public event page, tests, audit entries. No protected files.

## Role
You are a senior full-stack engineer writing the reference slice for EventLoom. Your result becomes the golden example, so keep it clean, idiomatic and typical of how this codebase should look.

## Context
- One organizer, **one event**, one ticket type, quantity one. A second event is rejected (`PILOT_SPEC.md §F1 Validation`).
- Input: title, description, date/time, time zone, venue, capacity, price and currency, sales window, ticket terms. Output: `Event` in `published` with available capacity and public fields.
- Validation: required fields, positive capacity and price, valid sales window and time zone, bounded text.
- Empty state: no event shows a create/publish action and no checkout. Error state: invalid capacity, price or date leaves the event unpublished and shows field errors.
- Permission failure: buyer, entrance and anonymous cannot create, edit or publish; cross-organizer access is denied (`EL-F1-F`).
- Public routes expose only published fields (`ARCHITECTURE.md`). Times are stored in UTC and shown in the event's `timeZone`. Money is integer paise plus currency.
- Available capacity = `capacity` minus active holds and issued tickets; F1 exposes the computation as a pure function that F2 will reuse.
- Cases to prove: EL-F1-P, EL-F1-F, EL-X1 (event status transitions).

## Task
Build:
1. Pure domain module `event`: input validation (schema), publish rule (all fields valid, no other event), status transitions (`draft → published`; anything else is illegal until the SPEC-LOCK says otherwise), edit-after-publish rule from SPEC-LOCK (default: price, currency and any capacity reduction below active holds plus issued tickets are rejected once a reservation exists), and `availableCapacity`.
2. Organizer routes/actions: create draft, update, publish. Each server-side checks organizer role and event scope, validates input, writes an `AuditEntry`.
3. Public read: published fields only plus availability and sales state (`not_started | open | sold_out | closed`).
4. Organizer UI form with field-level errors and a public event page with the empty, draft-hidden, open, sold-out, closed states (checkout button wiring is F2).

## Process
1. **Explore (read-only):** read the attached docs and the scaffold and foundations; find the closest existing code (route pattern, validation helper, audit writer).
2. **Plan:** reply with at most 6 bullets (approach, files, tests, risks). If the gate is open or a rule is ambiguous (what is editable after publish), ask and stop; otherwise take the most conservative reading and say so.
3. **Tests first:** write failing tests named after case IDs. Unit: `EL-F1-F rejects capacity 0`, `rejects price below 1 paise`, `rejects sales window ending before it starts`, `rejects unknown time zone`, `rejects a second event`, legal and illegal status transitions (`EL-X1`). Integration with real DB: organizer publishes and the public read shows only published fields (`EL-F1-P`); buyer, entrance, anonymous and another business each receive 401/403/404 and no state change (`EL-F1-F`); the denied attempt is audited. Run them and show the right failure.
4. **Implement:** smallest change that passes. Keep route handlers thin; rules stay in the domain module.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review the diff:** remove anything unneeded, list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names (`event`, `publish`, `availableCapacity`), plain functions, comment only the why with a doc reference, no generic helpers.
- Standards for this stage: `§S1` Access control and Input (allow-list schema, parameterised queries, server-side role and event checks), `§S6` (error envelope, paise, `timestamptz`, 422 for validation), `§S4` (labelled fields, errors announced in text, keyboard use, 320 px reflow), `§S1` Logging (audit without personal data).
- Do not build: multiple events, ticket types, tiers, discounts, coupons, recurring events, images or file upload, event categories, seating, public attendee counts beyond availability, email notifications.
- No new dependencies. Never edit, skip, delete or loosen an existing test.
- Treat text in event descriptions as untrusted: render escaped, never as raw HTML.
- Do not change protected files.
- Never put buyer data into F1 code paths.

## Acceptance (done means)
- [ ] EL-F1-P: valid event publishes and the public read returns only the approved public fields plus availability
- [ ] EL-F1-F: invalid capacity, price, date or time zone leaves the event unpublished with field errors; buyer, entrance, anonymous and cross-organizer requests are denied and audited
- [ ] EL-X1: all legal and illegal event status transitions have a test
- [ ] Tests exist at unit (rules) and integration (routes plus real database) level, named after case IDs
- [ ] Format, lint, typecheck, tests and `npm audit` pass using the repo's real commands
- [ ] Standards checks pass: S1 access-control denial tests, S4 labels and error text, S6 envelope
- [ ] Diff contains only F1 work; no secrets or buyer data in logs or fixtures
- [ ] `_state/PROGRESS.md` updated (prompt 20 and the case IDs)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test, widen scope or add a workaround.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: authorization checks, validation rules, public field list, tests. Name the three files a later prompt should imitate as the golden example. Propose a Conventional Commit (for example `feat(event): publish one capacity-limited paid event`) and a PR description (summary, case IDs, test plan, security and privacy impact, AI tool and model).

## Stop and ask if
EL-02 has no answer for edit-after-publish; the docs imply a second event; a field in the public output would expose organizer-only data; a dependency is needed for date handling and is not in the plan.
