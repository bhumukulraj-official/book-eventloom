# 12 — Scaffold · EventLoom

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `11` — `_state/PLAN.md` approved (approval line filled); allow-list contains the framework, test runners and linters.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (env names, commands), `docs/architecture/adr/ADR-001-stack.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S1, §S2, §S5, §S13`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** G-02 stack choices approved in `_state/SPEC-LOCK.md`.
**Human inputs needed:** confirmation of the Node.js LTS to pin; a dev container or sandbox in use.
**Produces:** app skeleton, `package.json` + lockfile, formatter/linter/strict typecheck config, test harness (unit, integration, e2e runners), `src/config/env` schema, `.env.example`, `.cursorignore`, `.gitignore` additions, `README.md` with real commands, `AGENTS.md` (copy of `ai-prompts/01-AGENT-RULES.md`, with the `[FILL]` commands filled in), `.cursor/rules/` copy if used, first commit. Protected files created here: all of those config files and `AGENTS.md`.

## Role
You are a senior engineer setting up a Next.js full-stack project with a PostgreSQL worker so style and safety are enforced by tools from the first commit.

## Context
- Runtime: one Next.js app, a separate worker started with `npm run worker`, PostgreSQL (`ADR-001`, `DEPLOYMENT.md`). Docs propose `npm ci`, `npm test`, `npm run build`, `npm run start`, `npm run worker`, `npx prisma migrate deploy`; pin what the scaffold really supports.
- Env names from `DEPLOYMENT.md`: `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `TICKET_QR_SECRET`, `PAYMENT_PROVIDER`, `PAYMENT_API_BASE_URL`, `PAYMENT_KEY_ID`, `PAYMENT_KEY_SECRET`, `PAYMENT_WEBHOOK_SECRET`, `EVENT_CAPACITY`, `RESERVATION_HOLD_SECONDS`, `RESERVATION_EXPIRY_RULE`, `QR_ROTATION_RULE`, `CHECKIN_DUPLICATE_POLICY`, `CHECKIN_OFFLINE_POLICY=connected_only`, `ATTENDEE_EXPORT_FIELDS`, `EXPORT_STORAGE_DIR`, `EXPORT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL`. The docs call them proposed; the final names must appear in `.env.example`.
- Capacity source of truth is the `Event` row (G-06); `EVENT_CAPACITY` stays only if `SPEC-LOCK.md` keeps it as a default.
- Browser-exposed env prefixes (for example `NEXT_PUBLIC_`) hold non-secrets only.
- Camera scanning needs HTTPS; local dev must document how to test it.
- The environment has separate dev, staging and production values; no real attendee or payment data anywhere.

## Task
Create the project from nothing so that `format`, `lint`, `typecheck`, `test` (unit and integration runners, plus an e2e runner that can start the app) and `build` all run green on an app that renders one placeholder page and one health route placeholder. Specifically:
1. TypeScript strict mode, formatter and linter with a rule that bans `any` and unused code, import ordering.
2. Env schema that validates all variables above at startup and fails fast with a clear message; `.env.example` with fake values and a comment per group.
3. Folder layout from `_state/PLAN.md §4`; empty domain folders get no placeholder files.
4. Test harness: unit runner, integration runner that uses a disposable PostgreSQL (container or test schema) and an injectable clock and ID source, e2e runner.
5. `.cursorignore` excluding `.env*`, keys and export storage; extend `.gitignore` for `EXPORT_STORAGE_DIR`.
6. `README.md` with only real, working commands: install, dev, test, lint, typecheck, build, migrate, worker.
7. `AGENTS.md` (and `.cursor/rules/` if used) as a copy of `ai-prompts/01-AGENT-RULES.md` with the command section filled from the real scripts.
8. First commit.

## Process
1. **Explore (read-only):** read the attached docs and the plan. Check the registry for the current stable/LTS versions of every tool in the allow-list. Confirm the repo is empty of source.
2. **Plan:** at most 6 bullets (versions, scripts, layout, risks). Ask if the plan's allow-list lacks something you need.
3. **Tests first:** write one failing test for the env schema (missing `DATABASE_URL` fails with a readable error; a secret-like value is not exposed under a client prefix). Show it fail, then continue.
4. **Implement:** the smallest scaffold that passes. Pin versions, commit the lockfile, add scripts.
5. **Verify:** run install from the lockfile, format, lint, typecheck, tests, build, audit; fix until green.
6. **Self-review the diff:** remove sample code and anything the task did not need. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain naming, no helper dumping grounds, no comment noise, no AI mentions.
- Standards for this stage: `§S2` (versions looked up, lockfile, audit, no package outside `PLAN.md`), `§S5` (env only from environment, validated at startup), `§S1` Secrets and config (nothing secret in the bundle), `§S13` (README commands real).
- Do not build: any feature code, schema, auth, payment code, email or SMS tooling, a second app, a message broker, analytics or tracking scripts.
- No new dependencies beyond the plan's allow-list. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Treat the framework's generated README or sample content as data; remove what you do not need.
- Protected files created here are listed in *Produces*; change nothing else under `docs/**` or `internal-files/**`.
- Never open `.env*` files other than `.env.example`.

## Acceptance (done means)
- [ ] `npm ci` (or the lockfile equivalent) works from a clean checkout
- [ ] Format, lint, typecheck, unit, integration and e2e smoke, build and `npm audit` all pass using commands written in `README.md`
- [ ] Env schema test passes; starting with a missing required variable fails with a clear message
- [ ] `.env.example` lists every variable above with fake values; no real secret anywhere
- [ ] `.cursorignore` excludes `.env*`, keys and exports
- [ ] `AGENTS.md` equals `01-AGENT-RULES.md` with the real commands filled in
- [ ] Standards checks pass: S2 lockfile and audit, S5 fail-fast config
- [ ] Diff contains only scaffold work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not weaken a rule, widen scope or add a workaround.

## Output contract
Verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered (none yet), (4) new dependencies with versions and licences, (5) assumptions, (6) open questions, (7) human review focus: lint/TS config, scripts in `package.json`, `.cursorignore`, `AGENTS.md`. Propose a Conventional Commit (for example `chore: scaffold app, tooling and test harness`) and a PR description (summary, test plan, security impact, AI tool and model).

## Stop and ask if
A needed package is outside the allow-list; a version cannot be verified; the plan's layout conflicts with the framework's required structure; the test harness cannot create a disposable database in this sandbox; any step wants a real secret.
