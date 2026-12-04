# 52 — End-to-end acceptance journeys · EventLoom

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51`; `38` for stable screens.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PRD.md` (Main user journey), `docs/product/PILOT_SPEC.md §2`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S7`, `_state/PROGRESS.md`
**Anchor:** the e2e smoke test from `12` and the F1 integration test.
**Gate:** EL-04 (duplicate-scan reply text), EL-07 (representative fixture and test mode) for the staging run.
**Human inputs needed:** for the staging run: provider test-mode access and a real phone for the scanner (checked in `70`); local runs use the provider fake.
**Produces:** a small set of browser e2e tests and their fixtures. Existing tests add-only.

## Role
You are a test engineer proving only EventLoom's critical journeys end to end and leaving everything else to lower levels.

## Context
- Main journey (`PRD.md`): organizer publishes; buyer reserves and pays through provider-hosted checkout; a verified callback issues a unique QR ticket; the operator scans online and a duplicate scan is rejected; the organizer exports attendees and records any refund or cancellation.
- Each E2E must carry the case IDs it proves in its name. Cases already proved at unit or integration level are not repeated.
- Locally the provider is the fake at the HTTP boundary and the callback is delivered by the test harness with a correctly signed synthetic payload. Camera scanning is simulated by submitting a scanned payload; the real device check is a staging task.
- No offline scanning is promised; a disconnected scan must not show success (`PRD.md`).

## Task
Write three journeys, no more:
- **J1 happy path** (`EL-F1-P`, `EL-F2-P`, `EL-F3-P`, `EL-F4-P`): organizer creates and publishes the event; a buyer completes checkout through the fake hosted page; the signed callback is delivered; the buyer sees the ticket QR; the operator scans it and sees accepted; scanning again shows duplicate with the original time; the organizer downloads the CSV and finds the attendee with approved fields only.
- **J2 payment failure** (`EL-F2-F`, `EL-F3-F`): the last seat is taken, a second buyer sees sold-out; a forged callback and an amount-mismatch callback leave no ticket and no paid state, and the organizer review queue shows them.
- **J3 entrance failure** (`EL-F4-F`): a refunded then a cancelled ticket is rejected at the entrance; a scan with the server unreachable shows "not confirmed"; an entrance operator without the export grant cannot download the CSV; an anonymous user cannot reach the attendee list.

## Process
1. **Explore (read-only):** read the e2e smoke, test config and the fixtures; confirm which cases are already proved lower.
2. **Plan:** at most 6 bullets (journey steps, data setup, flake risks). Ask if the duplicate-scan wording is missing.
3. **Tests first:** write the three journeys failing against a deliberately broken scratch change (for example, make the duplicate path accept) to prove they can fail, then restore.
4. **Implement:** tests, page-object helpers, fixtures only; no production changes.
5. **Verify:** run e2e twice, plus format, lint, typecheck, audit.
6. **Self-review the diff:** only e2e files.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: readable steps, case IDs in test names, selectors by role and label (not by CSS), no custom retry loops.
- Standards for this stage: `§S7` (small e2e set, determinism, no `sleep`), `§S4` (selectors by role confirm labels exist), `§S2` Test integrity.
- Anti-cheating: no expected values lifted from implementation output, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no deleted tests or lower assertion counts; assert what the user sees.
- Do not build: extra journeys, load tests (`57`), accessibility sweeps (`56`), visual regression.
- No new dependencies beyond the e2e runner named in `_state/PLAN.md`.
- Synthetic buyers and the provider fake only; no real provider credentials or money.
- Do not change protected files.
- Wait on conditions with the runner's built-in assertions, not fixed delays.

## Acceptance (done means)
- [ ] J1, J2, J3 exist, pass twice in a row, and each lists its case IDs in its name
- [ ] Each journey fails when the behaviour it checks is deliberately broken (shown once on a scratch change, then discarded)
- [ ] Only the case IDs above are asserted here; others point to lower levels in comments
- [ ] Format, lint, typecheck, e2e, unit, integration and audit pass
- [ ] Standards checks pass: S7 small e2e set, no `sleep`
- [ ] Diff contains only e2e files and fixtures
- [ ] `_state/PROGRESS.md` updated (EL-F1…EL-F4 e2e column)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not add retries to hide flakiness.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) defects found, (7) human review focus: the callback delivery helper and the scanner simulation. Propose a Conventional Commit (for example `test(e2e): add checkout, payment failure and entrance journeys`) and a PR description with the AI tool and model.

## Stop and ask if
A journey needs a behaviour the docs do not define; the e2e runner cannot start the app and worker in this sandbox; the signed-callback helper would need a real secret.
