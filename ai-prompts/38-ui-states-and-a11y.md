# 38 — UI states and accessibility · EventLoom

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `23`, `35`. All four feature screens exist.
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline), `docs/product/PILOT_SPEC.md §2 (Empty, Error and Permission-failure states per feature)`, `docs/architecture/adr/ADR-001-stack.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S4, §S12`, `_state/PLAN.md`
**Anchor:** the F1 organizer form and public event page.
**Gate:** none (wording that depends on EL-04 duplicate-scan text uses the approved SPEC-LOCK value).
**Human inputs needed:** a phone for manual testing; the approved wording for the duplicate-scan message and the buyer notice (owner-owned).
**Produces:** consistent loading, empty, error, permission and connection states on all screens; form accessibility fixes; mobile layouts; tests for state rendering. No protected files.

## Role
You are a front-end engineer making EventLoom's buyer and entrance screens usable on a cheap Android phone at a venue door.

## Context
- Screens: organizer event setup and attendee/export page; public event page; buyer checkout form; buyer ticket page; entrance scanner; organizer review queue and operator management.
- The docs require empty, loading, error and connection states, keyboard-accessible controls and mobile-readable buyer and entrance screens (`PRD.md` Non-functional baseline).
- State sets from the docs: event (no event, draft, open, not started, sold out, closed); reservation (reserved, payment pending, expired, provider unavailable); ticket (pending, issued, cancelled); scan (accepted, duplicate, invalid, wrong event, refunded, cancelled, **not confirmed because disconnected**); export (empty, in progress, failed with retry).
- A disconnected scan must never look confirmed (`ADR-004`); show the connection state before and after each scan.
- Buyer pending state after redirect is a plain page that can be refreshed; no live updates are built (`REALTIME` is `NO`).
- Standards: WCAG 2.2 AA, mobile-first, no layout shift (`02-STANDARDS.md §S4`).
- Cases touched: EL-F1-F, EL-F2-F, EL-F3-F, EL-F4-F user-visible states.

## Task
1. Inventory every screen and its states against the lists above; write the inventory as a short table in the PR description, not in code.
2. Make each missing state real: loading skeletons without layout shift, empty states with the correct next action, error states with text and a retry, permission-denied pages that reveal nothing.
3. Forms: programmatic labels, visible error text per field, errors announced, paste and password managers allowed, 24×24 px minimum targets.
4. Scanner: text-and-icon result panel, large type, high contrast, live-region announcement, camera-denied and offline states, manual fallback focused by keyboard.
5. Responsive at 320 px and 200% zoom; `prefers-reduced-motion` respected; logical focus order and visible focus.
6. Component or page tests asserting the text of each state and the absence of success wording in failure states.

## Process
1. **Explore (read-only):** read the F1 anchor screens and the shared layout; list screens and current states.
2. **Plan:** at most 6 bullets (state inventory gaps, shared components, risks). Ask for missing owner wording.
3. **Tests first:** failing tests: sold-out page shows no checkout button; disconnected scan shows "not confirmed" and no success text; failed payment return page shows no ticket; permission-denied page reveals no event data; field errors are linked to inputs. Show failures first.
4. **Implement:** reuse the anchor's patterns; add shared state components only if three screens need them.
5. **Verify:** format, lint, typecheck, tests, audit; run an axe check on each key screen if the tooling exists (full pass is `56`).
6. **Self-review the diff:** remove unneeded components; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror the F1 anchor, semantic HTML, no div soup, no inline style overrides of the design tokens.
- Standards for this stage: `§S4` (keyboard, contrast, labels, live regions, 24 px targets, 320 px reflow, reduced motion, scan result not colour-only), `§S12` (small bundle, no layout shift), `§S1` Errors (no internals in messages).
- Do not build: a design system, dark mode, translations, animations beyond what states need, a public attendee list, notifications, live-updating dashboards, offline mode.
- No new dependencies unless named in `_state/PLAN.md`; a UI kit is not planned.
- Never edit, skip, delete or loosen an existing test.
- Never render organizer-only data in a permission-denied state.
- Do not change protected files.

## Acceptance (done means)
- [ ] Each screen renders every state listed in Context, covered by a test
- [ ] Disconnected scan and failed payment never show success wording (EL-F4-F, EL-F3-F)
- [ ] Sold-out and closed event show no checkout action (EL-F2-F)
- [ ] Keyboard-only walk of checkout, ticket and scanner works; focus visible
- [ ] 320 px and 200% zoom show no two-dimensional scroll on the public and entrance screens
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S4 axe on key screens, S12 no layout shift in a quick profile
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken an accessibility rule.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs touched, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: scanner result panel, error wording, focus handling. Propose a Conventional Commit (for example `feat(ui): complete loading, empty, error and permission states`) and a PR description including the state inventory and the AI tool and model.

## Stop and ask if
Owner wording for the duplicate-scan reply or buyer notice is missing; a state needs live updates; a design choice would hide a failure behind a success message.
