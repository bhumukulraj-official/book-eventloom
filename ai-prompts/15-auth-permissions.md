# 15 — Auth and permissions · EventLoom

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** yes (write the denial tests in a separate fresh chat if you can; a human must review them)
**Run after:** `12`, `13`, `14` — schema exists with an event, operator and buyer-capable tables.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md §2 Roles and permissions`, `docs/architecture/adr/ADR-003-auth.md`, `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S2, §S4`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** EL-04 (entrance permissions, export grant), G-01 (buyer ticket access mechanism), G-07 (operator management scope).
**Human inputs needed:** the organizer's first account bootstrap method (one-off script is proposed); approval of the buyer access model.
**Produces:** auth setup, session handling, CSRF, login rate limit, role and event-scope guard functions, operator add/disable, denial-path tests. Protected files touched: none besides new auth config.

## Role
You are a security-minded senior engineer wiring one maintained auth mechanism and a deny-by-default permission layer for a single-event ticketing app.

## Context
- Roles (`PILOT_SPEC.md §2`): **Organizer/admin** configures the event and refund/export settings, views sales and attendees, manages entrance operators. **Buyer** views the published event, starts checkout, reaches only their own ticket after verified payment. **Entrance operator** scans and records one check-in; cannot configure the event, issue unpaid tickets, or export unless granted. **Worker/service** verifies callbacks, expires reservations, issues tickets; cannot approve refunds or override capacity. **Anonymous** sees only published event fields.
- `ADR-003`: one maintained authentication mechanism, secure sessions, event-scoped authorization; operators check in only for the assigned event; buyer uses a secure ticket capability or authenticated access (open: G-01). Public attendee lists and cross-event access are not built.
- The client owns operator provisioning and offboarding, so disabling an operator must end their sessions immediately.
- Case IDs this stage underpins: EL-F1-F (non-organizers cannot edit), EL-F4-F (entrance cannot export unless granted), EL-X5 (role boundaries).

## Task
Build, with the library named in `_state/PLAN.md`:
1. Organizer and entrance-operator login with Argon2id (or bcrypt) hashes, login rate limit, `HttpOnly`+`Secure`+`SameSite` cookies, session rotation on login, server-side logout, CSRF protection on cookie-authenticated mutations.
2. A single server-side permission module: `requireRole(...)` and `requireEventAccess(...)` style guards used by every route, server action and worker entry. Deny by default. Worker identity is a service principal with only issue/verify/expire powers.
3. Buyer access per the approved G-01 decision: either an unguessable per-ticket capability (high entropy, no PII, event-scoped, `Cache-Control: no-store`) or authenticated buyer access. Cross-ticket access returns 404, not 403 (do not confirm existence).
4. Minimal operator management for the organizer: add, disable, assign to the single event, grant or revoke the export permission (EL-04). Nothing more.
5. A first-organizer bootstrap that is a one-off script, not a public endpoint.
6. Denial-path tests for every role against every forbidden action named above.

## Process
1. **Explore (read-only):** read the attached docs; inspect the scaffold for existing route layout and error shape.
2. **Plan:** at most 6 bullets (auth library, session store, guard module, buyer model, risks). Ask if EL-04 or G-01 lacks an answer.
3. **Tests first:** write failing tests from the docs: for each role and each forbidden action expect 401/403/404 and an `AuditEntry` for the denied attempt; wrong password rate limit; disabled operator session rejected; CSRF-missing mutation rejected. Show failure for the right reason.
4. **Implement:** the smallest change that passes; keep guards plain functions.
5. **Verify:** format, lint, typecheck, unit, integration tests, audit.
6. **Self-review the diff:** remove unused roles and options. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: guard functions named by domain role, no auth logic inside UI components, no `any` in session types.
- Standards for this stage: `§S1` Access control and Authentication and sessions (ASVS V6, V7, V8 at L2), `§S1` Abuse limits, `§S1` Logging (denied attempts logged without personal data), `§S4` (login form usable with paste and password managers, error text announced).
- Do not build: social login, buyer accounts beyond G-01, role hierarchies beyond the five roles, multi-organizer support, SSO, password-reset email (no email connector exists), self-registration.
- No new dependencies beyond the auth library in `_state/PLAN.md`.
- Never edit, skip, delete or loosen an existing test.
- Never log passwords, session IDs or capability tokens.
- Do not change protected files unless listed in *Produces*.

## Acceptance (done means)
- [ ] Every role-by-forbidden-action pair in the Context has a test (EL-F1-F, EL-F4-F, EL-X5), written from the docs
- [ ] Anonymous requests to organizer, entrance and ticket routes are denied; public event route returns published fields only
- [ ] Entrance operator cannot export unless the permission is granted; the grant and revoke are tested
- [ ] Disabled operator's existing session fails on the next request
- [ ] Login rate limit and CSRF tests pass
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks pass: S1 access control denial tests, S1 session rules
- [ ] Diff contains only this stage's work
- [ ] No secrets or session values in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a denial test or widen scope.

## Output contract
Verification report: (1) files changed, (2) exact commands and results, (3) case IDs covered (EL-F1-F, EL-F4-F, EL-X5 partially), (4) new dependencies (auth library only, from the plan), (5) assumptions, (6) open questions, (7) human review focus: the permission module, session and cookie settings, denial tests. Propose a Conventional Commit (for example `feat(auth): add organizer and operator sessions with event-scoped guards`) and a PR description (summary, case IDs, test plan, security impact, AI tool and model).

## Stop and ask if
G-01 or EL-04 is unanswered; the chosen auth library cannot meet the session rules; a requirement would need email or SMS; a route cannot be scoped to the single event.
