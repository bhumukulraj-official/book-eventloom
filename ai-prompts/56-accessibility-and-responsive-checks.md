# 56 — Accessibility and responsive checks · EventLoom

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `38`, `52`.
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline), `01-AGENT-RULES.md`, `02-STANDARDS.md §S4, §S12`, `docs/engineering/TEST_EVIDENCE.md` (if present), `_state/PROGRESS.md`
**Anchor:** the `38` state tests.
**Gate:** none
**Human inputs needed:** a human performs the manual keyboard pass and a real-phone pass, and signs the evidence rows.
**Produces:** automated axe checks in the test suite, an accessibility section in `docs/engineering/TEST_EVIDENCE.md`, and minimal fixes for defects found (fixes follow the Failure budget rule and are listed separately).

## Role
You are an accessibility engineer verifying EventLoom's key screens against WCAG 2.2 AA with tools and a manual pass, and recording the numbers.

## Context
- Key screens: public event page, buyer checkout form, buyer ticket page, entrance scanner (including camera-denied, offline and result states), organizer event setup, attendee and export page, review queue, operator management, login.
- Standards (`02-STANDARDS.md §S4`): keyboard-only operation, visible focus, contrast 4.5:1 and 3:1, labelled fields, error text announced, 24×24 px targets, 320 px and 200% zoom reflow, reduced motion, scan result not colour-only, paste allowed in login.
- Entrance staff use phones at a venue door, in poor light, one-handed; buyers use low-end Android on slow networks (`§S4`, `§S12`).
- The docs require keyboard-accessible controls and mobile-readable buyer and entrance screens (`PRD.md`).

## Task
1. Add an automated axe-core check to the e2e or component suite for every key screen in every documented state (empty, error, success, permission denied, disconnected).
2. Run the checks, list violations by screen, rule and selector, and fix only genuine violations with minimal changes.
3. Manual keyboard-only pass for J1 and J3 (checkout, ticket, scan with the manual fallback, export), recording each step and result.
4. Reflow check at 320 px and 200% zoom on public event, checkout, ticket and scanner screens; contrast check on the scan result panel in all statuses; reduced-motion check.
5. Record in `docs/engineering/TEST_EVIDENCE.md` the tool, version, command, screens, violation counts before and after, and the manual results, with the reviewer field left for a human.

## Process
1. **Explore (read-only):** read the screens and the `38` tests; list screens and states.
2. **Plan:** at most 6 bullets (axe coverage, manual steps, fix policy). Ask if a design choice conflicts with a rule.
3. **Tests first:** write the axe tests; run them; show current violations as failures.
4. **Implement:** minimal fixes that pass; no redesigns.
5. **Verify:** axe suite, format, lint, typecheck, tests, audit; repeat the manual pass after fixes.
6. **Self-review the diff:** list fixes separately from test additions; no unrelated styling.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML first, ARIA only when needed, no new design tokens.
- Standards for this stage: `§S4` all items, `§S12` (no layout shift, mobile bundles), `§S7` Naming and evidence.
- Anti-cheating: no disabling axe rules, no `aria-hidden` to silence checks, no excluding screens, no `skip`/`only`, no deleted tests; every suppression needs a written reason and a human sign-off.
- Do not build: new screens, a design overhaul, translations.
- No new dependencies beyond the axe integration named in `_state/PLAN.md`.
- Never edit, skip, delete or loosen an existing test.
- Do not change protected files; `docs/engineering/TEST_EVIDENCE.md` is created or extended by this stage.

## Acceptance (done means)
- [ ] axe reports zero serious or critical violations on every key screen in every documented state, or each remaining one is listed with a reason and owner
- [ ] Manual keyboard-only pass recorded for checkout, ticket, scan with fallback, export
- [ ] 320 px and 200% zoom pass recorded for the four public and entrance screens
- [ ] Scan result states distinguishable without colour; announced through a live region
- [ ] Evidence rows added with commands, versions and numbers; reviewer left to a human
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S4 each bullet
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not silence a rule to pass.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs touched (EL-F2-F, EL-F4-F user-visible states), (4) new dependencies (axe tooling only, from the plan), (5) assumptions, (6) open questions, (7) human review focus: scanner states, contrast and manual-pass sign-off. Propose a Conventional Commit (for example `test(a11y): add axe checks and fix key-screen violations`) and a PR description with the AI tool and model.

## Stop and ask if
A fix would change a documented behaviour; a violation comes from a third-party scanner component; the manual pass cannot be done in the sandbox (hand it to the human).
