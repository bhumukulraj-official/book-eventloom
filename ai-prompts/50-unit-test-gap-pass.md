# 50 — Unit test gap pass · EventLoom

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `23`, `35` (features and worker exist and are green).
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md §2 State and action rules`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S7`, `_state/PROGRESS.md`
**Anchor:** the F1 unit tests.
**Gate:** none
**Human inputs needed:** none
**Produces:** new unit tests and, if needed, tiny testability changes to production code (injection points only). Existing tests are never edited.

## Role
You are a test engineer finding logic in EventLoom that no test proves yet and covering it with fast, honest unit tests.

## Context
- Unit level is for pure logic: state transitions, hold maths, availability, amount and currency matching, QR sign and verify, scan decision table, CSV escaping, validators, retention decisions, back-off calculation, money and time helpers.
- State machine: `reserved → payment_pending → paid → issued → checked_in_or_cancelled`; reject invalid transitions and stale versions (`ARCHITECTURE.md`). Include expiry/release, refund/cancellation, duplicate scan.
- Cases at this level: EL-X1 (all transitions), EL-F1-F validators, EL-F3-F amount/signature checks, EL-X4 QR tamper and cross-event, EL-X6 CSV escaping.
- Determinism: injected clock and ID source; no network, no database.
- Coverage is a map of gaps, not a target.

## Task
1. Run the unit suite with coverage; list uncovered branches in domain modules (`event`, `reservation`, `ticket`, `checkIn`, `refundDecision`, `provider` normalisation, money, time, retention).
2. Write a transition matrix test that enumerates every (state, action) pair and asserts legal or illegal, with property-based tests if the stack supports them (random action sequences never reach an illegal state and never allow two successful check-ins).
3. Fill every uncovered domain branch with a behaviour test named after its case ID or rule.
4. Table-driven tests for validators (boundary values: capacity 0 and 1, price 0 and 1 paise, window equal start/end, time zone invalid, text length limits, phone formats), amount matching, CSV escaping triggers (`=`, `+`, `-`, `@`, tab, CR), scan decision table.
5. Report any branch that cannot be tested without changing production code and propose the smallest seam.

## Process
1. **Explore (read-only):** run coverage, read the domain modules and their tests, note naming of the F1 anchor tests.
2. **Plan:** at most 6 bullets (gaps found, matrix design, seams). Ask if a rule is ambiguous in the docs.
3. **Tests first:** all work here is tests. Show a new test failing by temporarily asserting the wrong expectation only if you need to prove it can fail, then restore. Do not write implementation changes beyond seams.
4. **Implement:** add tests; add a seam only if no other way.
5. **Verify:** format, lint, typecheck, full unit run, audit.
6. **Self-review the diff:** only test files plus listed seams; no production behaviour change.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: tests state behaviour and embed case IDs, arrange-act-assert, small fixture builders.
- Standards for this stage: `§S7` (pyramid, determinism, state machine, property tests), `§S2` Test integrity.
- Anti-cheating: no expected values copied from the implementation's output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or lowered assertion counts. Assert behaviour, not internals. Failure messages must be readable.
- Do not build: new features, refactors, new test frameworks.
- No new dependencies unless `_state/PLAN.md` names a property-testing library.
- Do not change protected files; existing tests are add-only.
- A found defect becomes a failing test plus a report; fixing it is `90-bugfix.md`.

## Acceptance (done means)
- [ ] EL-X1: a matrix test covers every state-action pair, plus property tests if available
- [ ] Every domain branch is covered or listed with a reason
- [ ] Boundary tests exist for each validator rule in F1 and F2
- [ ] Tests assert behaviour and carry case IDs; no `skip`/`only`/`xfail`
- [ ] Format, lint, typecheck, unit run and audit pass; coverage report attached
- [ ] Standards checks pass: S7 determinism (no `sleep`, injected clock)
- [ ] Diff contains only test files and listed seams
- [ ] `_state/PROGRESS.md` updated (EL-X1 and unit-level rows)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Never make a failing test pass by weakening it.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results incl. coverage summary, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) defects found, (7) human review focus: the transition matrix and any production seam. Propose a Conventional Commit (for example `test: cover state transitions and validators`) and a PR description with the AI tool and model.

## Stop and ask if
A test reveals a doc contradiction; a branch is untestable without a design change; a failing test exposes a defect (report it, do not fix it here).
