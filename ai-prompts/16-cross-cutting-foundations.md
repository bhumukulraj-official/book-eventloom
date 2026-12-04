# 16 — Cross-cutting foundations · EventLoom

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `12`, `13`, `14`, `15`. **Must run before any `20+` feature prompt.**
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md` (Monitoring, Environment), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S5, §S6`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** none
**Human inputs needed:** none
**Produces:** logger with redaction, request ID, error envelope, health endpoints, security headers/CSP, rate-limit helper, validation helpers, money and time helpers, clock and ID source, idempotency-key helper, version-guard helper, audit-entry writer, transaction helper. No feature logic.

## Role
You are a senior engineer building the small shared base that every EventLoom feature will use, and nothing more.

## Context
- Every important write needs an `AuditEntry(actor, action, resource, timestamp, outcome)` with redacted buyer and provider fields (`ARCHITECTURE.md`).
- Logs go to stdout as JSON; alerts carry no attendee or payment payloads (`DEPLOYMENT.md` Monitoring).
- Error envelope (`code`, `message`, optional `details`) and status codes 400/422/401/403/404/409/429 (`02-STANDARDS.md §S6`).
- Reservations have a `version` field: a stale write returns 409 (`ARCHITECTURE.md`: "Reject invalid transitions and stale versions").
- Checkout start accepts an idempotency key; provider callbacks and exports are idempotent by provider event ID and request key.
- The docs name no health path; the handover asks for one (`DEPLOYMENT.md` last paragraph). Staging health must reveal DB reachability and worker backlog age without secrets.
- Time and IDs must be injectable for deterministic tests (`02-STANDARDS.md §S7`).
- Case IDs underpinned: EL-X6 (no PII or secrets in logs and exports), EL-X3 (idempotency).

## Task
Build, each with unit tests:
1. Structured JSON logger with request ID and a redaction list covering buyer name/email/phone, QR payloads and tokens, signatures, `Authorization`, cookies, `PAYMENT_*` and `*_SECRET` values, and raw provider bodies.
2. Request-ID middleware; one error envelope and mapper (validation → 422, stale version → 409, rate limit → 429, unexpected → generic 500 with no internals).
3. `/health/live` and `/health/ready` (DB check, worker heartbeat age if `35` has run; otherwise report not-yet-configured).
4. Security headers: HSTS, CSP (no inline scripts unless nonce-based), `X-Content-Type-Options`, `Referrer-Policy`, frame restrictions; explicit CORS allow-list; `no-store` helper for ticket pages.
5. Rate-limit helper (in-process or database-backed, as `PLAN.md` says) with per-key counters, used later by checkout, login, ticket lookup, manual-reference check-in, export and webhook endpoints.
6. Validation helpers on the chosen schema library: bounded strings, E.164 phone, email, paise integer, currency code, time zone name.
7. Money helpers (paise only, no floats), time helpers (UTC storage, event-time-zone display), `Clock` and `IdSource` interfaces with real and fixed test implementations.
8. Idempotency-key helper and a version-guard helper that returns a typed conflict.
9. `appendAudit(...)` that redacts by construction, and a `withTransaction(...)` helper.

## Process
1. **Explore (read-only):** read the attached docs and the scaffold; note existing error and route patterns.
2. **Plan:** at most 6 bullets (modules, redaction approach, rate-limit store). Ask only if the plan lacks a choice.
3. **Tests first:** write failing tests: a log line containing an email, a signature and a card-like string is redacted; a thrown SQL error returns a generic 500 envelope; stale version returns 409; fixed clock and ID source produce stable output; health route reports DB down as not ready.
4. **Implement:** smallest code passing the tests.
5. **Verify:** run format, lint, typecheck, tests, audit.
6. **Self-review the diff:** delete every helper no later slice in `_state/PLAN.md` uses. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, domain names, no `utils`/`helpers` dumping files, comment only the why.
- Standards for this stage: `§S1` Logging and Errors (redaction, generic errors, request ID), `§S1` Transport and headers, `§S1` Abuse limits, `§S5` (JSON logs, health, timeouts, graceful shutdown hook), `§S6` (envelope, idempotency, versions, money, time).
- Do not build: feature routes, a metrics platform, tracing vendors, analytics, feature flags, a DI framework, a generic repository layer.
- No new dependencies unless named in `_state/PLAN.md`. Stop and ask with name, link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Logger must default to dropping unknown object fields in request and response logs rather than printing them.
- Do not change protected files unless listed in *Produces*.

## Acceptance (done means)
- [ ] Redaction tests prove buyer contact data, QR payloads, signatures, cookies and `*_SECRET` values never appear in log output (EL-X6 groundwork)
- [ ] Error envelope tests cover 400/422, 401, 403, 404, 409, 429 and a generic 500
- [ ] Health endpoints return correct readiness when the DB is up and down
- [ ] Security header test asserts the full set and that ticket pages use `no-store`
- [ ] Idempotency-key and version-guard tests cover replay and stale cases
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks pass: S1 logging, S5 health, S6 envelope
- [ ] Every helper is imported by at least one later planned slice
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a test or widen scope.

## Output contract
Verification report: (1) files changed, (2) exact commands and results, (3) case IDs covered (EL-X3, EL-X6 groundwork), (4) new dependencies (none unless planned), (5) assumptions, (6) open questions, (7) human review focus: redaction list, CSP, rate-limit store, health output. Propose a Conventional Commit (for example `feat: add logging, error envelope, health and security headers`) and a PR description with the AI tool and model.

## Stop and ask if
A helper would need a dependency not in the plan; the chosen host cannot set headers as required; the rate-limit store choice affects the multi-process worker and `PLAN.md` is silent.
