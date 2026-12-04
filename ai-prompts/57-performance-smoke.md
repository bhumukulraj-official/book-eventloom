# 57 — Performance smoke · EventLoom

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `35`, `38`, `51`.
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline: "one event, not a ticketing marketplace"; no SLA sold), `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S12, §S6`, `_state/PROGRESS.md`
**Anchor:** the `51` integration fixtures.
**Gate:** EL-07 (representative event size and expected attendee count). Without it, size the test as a labelled assumption: one event, a few hundred attendees.
**Human inputs needed:** the expected number of buyers and entrance operators from the organizer.
**Produces:** query-plan notes, a small load-smoke script under `scripts/perf/` (not run in CI by default), and a performance section in `docs/engineering/TEST_EVIDENCE.md`; minimal index or query fixes if needed (reported separately).

## Role
You are a performance-minded engineer proving a one-event ticketing pilot is fast enough on a phone and cannot be flattened by a burst at the door or at on-sale time.

## Context
- Workload is one event, not a marketplace; availability, response-time and recovery SLAs are not sold (`PRD.md`). Targets come from the baseline defaults: public page LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a throttled mid-range mobile profile; API p95 under 500 ms on staging for pilot-sized data (`02-STANDARDS.md §S12`).
- Hot paths: the capacity hold query (count active reservations and tickets under a lock), reservation expiry sweep, ticket lookup by `qrTokenHash`, scan, attendee list with pagination, the callback handler.
- Moments of burst: on-sale (many checkouts, last-seat contention) and doors-open (many scans).
- Numeric targets are agreed with the approved fixture before acceptance (`PRD.md`); record what you measured, do not invent a pass threshold beyond the defaults.
- Cases: supports EL-X2 and EL-F4-P at realistic size; EL-X7 evidence.

## Task
1. Seed a synthetic pilot-sized dataset (event capacity from EL-07, tickets and check-ins to match) in a disposable database.
2. Run `EXPLAIN (ANALYZE)` for the hot queries above; record plans; confirm index use; flag sequential scans or N+1 patterns in the attendee list and review queue.
3. Load smoke: a script that fires a burst of concurrent checkout starts at the last seats and a queue of scans against staging or local with the provider fake; record p50, p95, error rate and that no oversell or double check-in occurred.
4. Web vitals: run a throttled mobile profile (slow network, mid-range CPU) on public event, checkout, ticket and scanner pages; record LCP, INP, CLS and bundle sizes.
5. Write the results with commands, versions, dataset sizes and numbers into `docs/engineering/TEST_EVIDENCE.md`.

## Process
1. **Explore (read-only):** read the hot-path code and migrations; list indexes.
2. **Plan:** at most 6 bullets (dataset size, tools, thresholds). Ask for expected sizes if EL-07 lacks them.
3. **Tests first:** write failing checks for what you can assert: a test that the hold query uses an index at the seeded size; a query-count test for the attendee list (no N+1). Show them fail on a scratch regression, then restore.
4. **Implement:** the script and checks; add an index or query fix only when a measurement justifies it, as a separate, reported change with a new migration.
5. **Verify:** run the checks and the smoke twice; format, lint, typecheck, tests, audit.
6. **Self-review the diff:** keep the script small; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain script, no framework, comments only for the why.
- Standards for this stage: `§S12` (vitals, p95, EXPLAIN, pilot-sized load, simplest mechanism), `§S6` (indexes on foreign keys and hot lookups, hard pagination limits, no N+1), `§S5` (timeouts).
- Do not build: autoscaling, caching layers, CDNs, queues, a performance dashboard, scale beyond one event.
- No new dependencies unless `_state/PLAN.md` names a load-test tool; prefer a plain script.
- Never edit, skip, delete or loosen an existing test.
- Run load only against local, a disposable database or staging with the provider fake; never against production, never against the real provider.
- Do not change protected files; any index change is a new migration, never an edit to an applied one.

## Acceptance (done means)
- [ ] `EXPLAIN` evidence recorded for each hot query with index use confirmed or a fix applied
- [ ] Load smoke recorded: counts, p50, p95, error rate, no oversell, no double check-in
- [ ] LCP, INP, CLS and bundle sizes recorded for four pages on a throttled mobile profile, compared to the defaults
- [ ] Attendee list paginated with a hard cap and no N+1
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S12 numbers, S6 pagination and indexes
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not tune the test to pass.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs touched, (4) new dependencies (none unless planned), (5) assumptions (dataset sizes), (6) findings and fixes made, (7) human review focus: any new index or migration. Propose a Conventional Commit (for example `perf: add hot-query plans and pilot-sized load smoke`) and a PR description with the AI tool and model.

## Stop and ask if
A measurement misses the defaults by a wide margin and the fix needs design change; load would hit a real provider or production; a new index requires editing an applied migration.
