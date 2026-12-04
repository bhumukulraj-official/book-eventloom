# 60 — Self-review and human pass · EventLoom

**Stage:** Review
**Mode:** Plan then Agent  ·  **Fresh chat:** no (run in the chat that produced the diff, or a new one with the branch checked out)
**Run after:** the stage being reviewed is green (any of `12`–`57`). Use it before every commit and before opening a PR.
**Attach / @-reference:** `01-AGENT-RULES.md`, `02-STANDARDS.md §S2, §S8, §S9`, `_state/PLAN.md`, `_state/PROGRESS.md`, the diff (`git diff` against the base branch)
**Anchor:** the F1 golden example files.
**Gate:** none
**Human inputs needed:** a named human reads the final diff file by file.
**Produces:** edits that remove excess from the current diff only; a review note in the PR description. No new features.

## Role
You are a tough, fair teammate reviewing your own EventLoom diff the way a senior reviewer would.

## Context
- Typical drift in this repo: over-built abstractions around the payment-provider port (one interface is allowed; others are not), generic names (`data`, `item`, `manager`, `utils`) instead of `event`, `reservation`, `hold`, `ticket`, `checkIn`, `providerEvent`; comment narration; duplicated hold or availability logic; success wording in failure paths; logging of buyer data.
- The F1 golden example sets the style; later code must resemble it.
- Scope is fixed: do-not-build list in `01-AGENT-RULES.md`. Anything outside it in the diff is a finding.
- Protected files and existing tests change only when the stage's *Produces* line allows it.
- Invariants to re-check by eye: amount from the database, no ticket without verified payment, one successful check-in per ticket, raw-body signature verification, no PII in QR or logs.

## Task
Review the current diff and fix only these problems:
1. Unnecessary abstractions, single-implementation interfaces (other than the payment port), config options nobody asked for, dead code, commented-out code.
2. Duplicated logic that appears a third time; premature helpers for one use.
3. Names that depart from the domain vocabulary.
4. Comment noise: narration, banners, docstring on every function, TODOs without an owner, AI mentions.
5. Scope creep: files or behaviour outside the stage; new dependencies; changed protected files; removed, skipped or weakened tests; reduced assertion counts.
6. Invisible characters (U+202A–U+202E, U+2066–U+2069, U+200B–U+200D, U+FEFF) in any changed file.
7. Failure paths that say success, errors that leak internals, logs that contain buyer data, QR payloads, signatures or secrets.

## Process
1. **Explore (read-only):** list changed files with `git diff --stat`; read every changed file in full.
2. **Plan:** at most 6 bullets: findings grouped by the seven headings, with file and line. Wait for the human to confirm deletions that affect behaviour.
3. **Tests first:** if a finding implies a behaviour change, stop: that is `90-bugfix.md`, not this prompt. Pure cleanups need no new test.
4. **Implement:** apply only the cleanups; keep commits small.
5. **Verify:** format, lint, typecheck, full tests, audit; confirm test count and assertion count did not drop.
6. **Self-review the diff:** re-run the invisible-character scan and `git diff --stat`; list every file not in the stage's *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: minimal, idiomatic, consistent with the golden example, no new abstractions.
- Standards for this stage: `§S2` (protected files, out-of-scope edits, test integrity, invisible characters), `§S8` (focused commits), `§S9` (definition of done).
- Do not build: anything new. Do not refactor untouched code. Do not reformat unrelated files.
- No new dependencies; flag any added in the diff.
- Never edit, skip, delete or loosen an existing test.
- Do not change protected files unless the stage allowed it.
- Do not rename domain concepts used by the docs (`reserved`, `payment_pending`, `paid`, `issued`, `checked_in`, `cancelled`).

## Acceptance (done means)
- [ ] Every finding under the seven headings fixed or listed as accepted with a reason
- [ ] No dead code, no commented-out code, no unowned TODOs, no AI mentions
- [ ] Test count and assertion count are equal or higher than before the review
- [ ] Invisible-character scan clean
- [ ] Diff touches only the stage's files; protected-file result stated
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S2 hygiene, S9 done
- [ ] `_state/PROGRESS.md` updated (review note)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test to finish.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs unaffected (confirm), (4) new dependencies (should be none), (5) assumptions, (6) findings accepted without change, (7) human review focus: security-critical files in the diff, tests added or changed, protected files touched. Propose a Conventional Commit (for example `refactor: remove unused options from checkout module`) and a PR description with the AI tool and model.

## Stop and ask if
A cleanup would change behaviour; a finding exposes a defect (switch to `90-bugfix.md`); removing something would drop a documented requirement.
