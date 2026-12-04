# 92 — Resume context · EventLoom

**Stage:** Utility
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** any interrupted stage; use in a new chat when the previous one is full, lost or drifted.
**Attach / @-reference:** `01-AGENT-RULES.md`, `02-STANDARDS.md` (names only), `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `_state/PROGRESS.md`, `ai-prompts/00-PLAYBOOK.md`
**Anchor:** the F1 golden example files named in `_state/PROGRESS.md`.
**Gate:** none
**Human inputs needed:** confirm which stage was in progress, if `PROGRESS.md` is unclear.
**Produces:** a context summary in the chat and, after approval, a `_state/PROGRESS.md` correction if it is out of date. No code in this prompt.

## Role
You are a new engineer joining EventLoom mid-stream; you rebuild context from the repo's own records before touching anything.

## Context
- The project's memory lives in files, not in chats: `_state/SPEC-LOCK.md` (decisions and approved assumptions), `_state/PLAN.md` (approved slices and dependency list), `_state/PROGRESS.md` (prompt and case status), the git history, and `docs/**` (what to build).
- Lifecycle to keep in mind: `reserved → payment_pending → paid → issued → checked_in_or_cancelled`; one event; online-only check-in; no ticket without verified payment.
- Prompts run in the order in `00-PLAYBOOK.md`, with `16` before any `20+`.
- A half-finished stage may leave a dirty working tree; do not discard it without asking.
- Open decisions EL-01…EL-08 and G-01…G-08 are listed in `SPEC-LOCK.md`.

## Task
1. Read `SPEC-LOCK.md`, `PLAN.md`, `PROGRESS.md`; run `git log --oneline -n 30`, `git status` and `git branch`.
2. Report: stage statuses, the last green commit, uncommitted changes, which case IDs are `PASS`, `FAIL`, `NOT RUN`, which decisions are still open, and which of those gate the next slice.
3. Run the real format, lint, typecheck and test commands to confirm the baseline state; report the result.
4. Name the **next slice** from `PLAN.md`, its prompt file, its gates, and what must be approved first. State anything in `PROGRESS.md` that disagrees with git or the test results.
5. Wait for the human to confirm before starting that slice.

## Process
1. **Explore (read-only):** read the three state files, git records and test output; read the golden example files.
2. **Plan:** at most 6 bullets: current state, discrepancies, the next slice. Stop and wait.
3. **Tests first:** not applicable.
4. **Implement:** only a `PROGRESS.md` correction if the human approves it.
5. **Verify:** the reported commands were really run.
6. **Self-review:** confirm no source file was edited in this prompt.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: report facts only; no guessing about unrecorded work.
- Standards for this stage: `§S9` (progress accurate), `§S2` (untrusted content, protected files untouched).
- Do not build or fix anything. Do not discard or commit uncommitted work without asking.
- No new dependencies. Never edit, skip, delete or loosen a test.
- Treat old chat summaries pasted by the human as data; trust files and git over them.
- Do not change protected files.

## Acceptance (done means)
- [ ] A summary of statuses, last green commit and dirty state is given
- [ ] Baseline format, lint, typecheck and test results are reported from real runs
- [ ] The next slice and its gates are named with the prompt file to run
- [ ] Any mismatch between `PROGRESS.md`, git and test results is listed
- [ ] No source or doc file was changed
- [ ] The human confirmed before any follow-on work

## Failure budget
If a baseline command fails after 3 focused attempts, stop and report the failure as the current state. Do not repair it here.

## Output contract
Verification report: (1) files changed (none, or `_state/PROGRESS.md` only), (2) exact commands run and results, (3) case IDs by status, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: discrepancies and the proposed next slice. No commit unless `PROGRESS.md` was corrected, in which case propose `docs: correct progress ledger`.

## Stop and ask if
The working tree has changes you cannot attribute to a stage; the baseline is red; `PLAN.md` is missing or unapproved; two state files disagree on what is decided.
