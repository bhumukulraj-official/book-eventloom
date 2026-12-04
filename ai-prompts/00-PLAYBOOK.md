# 00 — Playbook · EventLoom (human guide)

This folder (`ai-prompts/`) is a self-contained prompt suite. Feed the prompts to a coding agent one at a time, in numeric order. Everything an agent needs is in this repo: `README.md`, `docs/`, `internal-files/` and this folder. In every prompt, `_state/` means `ai-prompts/_state/`.

## 1. The product

- **EventLoom** — a bounded pilot for one event organizer to publish **one** capacity-limited paid event, take provider-hosted checkout, issue a unique signed QR ticket only after verified payment, scan it once at the entrance (online only) and export attendees. Budget ₹29,000, proposed, not accepted (`docs/product/SCOPE.md`).
- **Stack:** one Next.js full-stack app + a bounded worker (`npm run worker`) + PostgreSQL (Prisma proposed in `docs/operations/DEPLOYMENT.md`); one provider-hosted payment checkout (provider not chosen: EL-01).
- **Gates:** **M1** scope feasibility (F1 inputs, sample data, access, provider sandbox success) · **M2** reviewable pilot (F1–F4 plus failure handling on staging) · **M3** handover (acceptance tests, repo/export, deployment instructions, restore evidence, named signatory). Payments to the studio are separate from M1–M3.

## 2. Run order

Numeric order, with one exception: **`16` runs before any `20+` prompt** (and after `15`). Run `10` first, always. A prompt marked "fresh chat" must start in a new chat. "Plan" means start in Plan mode, approve, then switch to Agent mode.

| # | Prompt | Mode · fresh chat | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Plan · yes | all docs | `_state/SPEC-LOCK.md` | Did the owners answer the questions? Is every `ASSUMPTION` approved or replaced? |
| 11 | `11-plan.md` | Plan · yes | + SPEC-LOCK | `_state/PLAN.md` | Approve the slices and the dependency list before 12 |
| 12 | `12-scaffold.md` | Agent · yes | + PLAN | tooling, README, `AGENTS.md` | Do `format`, `lint`, `typecheck`, `test` run green on an empty app? |
| 13 | `13-ci-guardrails.md` | Agent · yes | + PLAN | CI, CODEOWNERS, templates | Are branch protection and reviewers set (human task)? |
| 14 | `14-data-model.md` | Agent · yes | + SPEC-LOCK | schema, migrations, seed | Do constraints match EL-02/EL-03 answers? |
| 15 | `15-auth-permissions.md` | Agent · yes | + SPEC-LOCK | auth, roles, scoping | Read every denial test yourself |
| 16 | `16-cross-cutting-foundations.md` | Agent · yes | + PLAN | logger, errors, health, headers, helpers | Is any helper unused by the plan? Remove it |
| 20 | `20-feature-F1.md` | Plan→Agent · yes | + PLAN | F1 = **golden example** | Would you be happy for all later code to look like this? |
| 21 | `21-feature-F2.md` | Plan→Agent · yes | + F1 files | F2 | Is the capacity race test real and deterministic? |
| 22 | `22-feature-F3.md` | Plan→Agent · yes | + F1 files | F3 | Do forged/duplicate callbacks issue nothing? |
| 23 | `23-feature-F4.md` | Plan→Agent · yes | + F1 files | F4 + refund decision + export | Is the duplicate-scan reply what the owner approved (EL-04)? |
| 30 | `30-integration-payment-provider.md` | Plan→Agent · yes | contract | real provider adapter (sandbox) | Is EL-01 closed and sandbox access supplied? |
| 32 | `32-payments.md` | Plan→Agent · yes | contract | payment hardening | Server-side amounts proven? |
| 33 | `33-files-and-storage.md` | Agent · yes | + EL-06 | export storage, retention | Is retention approved by the owner? |
| 35 | `35-background-work.md` | Agent · yes | + PLAN | worker, expiry, retries | Does a crashed worker leave no stuck hold? |
| 38 | `38-ui-states-and-a11y.md` | Agent · yes | + F1 files | UI states pass | Open every screen on a phone |
| 39 | `39-privacy-consent-retention.md` | Agent · yes | + EL-06 | consent, retention, data inventory | Is the notice text approved by the owner? |
| 50–57 | test prompts | see each file | | tests, evidence | **53 runs in a fresh chat, from docs only** |
| 60–63 | review prompts | Plan / read-only | | reports | **62 runs in a fresh chat** |
| 70–73 | ship prompts | Agent / human | | staging, runbooks, handover | Humans do production, DNS, KYC, sign-off |
| 90–93 | utilities | as needed | | | |

Working rules: one stage per chat for long stages; commit after each green stage; use Plan mode for 10, 11, 91 and the review prompts; if the agent drifts, revert the stage and refine the prompt instead of patching on follow-ups; read every changed file before committing.

## 3. Traceability (acceptance case → prompt → level)

Case IDs `EL-F1-P … EL-F4-F` come from `docs/engineering/TESTING_STRATEGY.md`. `EL-X1…EL-X8` are IDs given to the unnumbered bullets in that file's "Capacity, payment and check-in checks", "Security and operational checks" and "Release gate" sections.

| Case | Meaning | Feature prompt | Also proved in | Levels |
|---|---|---|---|---|
| EL-F1-P | valid event published | 20 | 52 (J1) | unit, integration, e2e |
| EL-F1-F | invalid input unpublished; non-organizers denied | 20 | 15, 53 | unit, integration |
| EL-F2-P | checkout + timed hold, right amount | 21 | 30, 32, 52 (J1) | unit, integration, e2e |
| EL-F2-F | sold-out/closed/outage/race: no ticket; buyer cannot set amount | 21 | 32, 54, 52 (J2) | integration, e2e |
| EL-F3-P | valid callback issues one signed QR ticket | 22 | 30, 52 (J1) | unit, integration, e2e |
| EL-F3-F | bad signature/mismatch/duplicate/expired: no ticket | 22 | 30, 53, 54, 52 (J2) | unit, integration, e2e |
| EL-F4-P | first scan checks in; organizer exports | 23 | 33, 52 (J1) | integration, e2e |
| EL-F4-F | duplicate/invalid/refunded/cancelled/offline/unauthorised | 23 | 53, 52 (J3) | integration, e2e |
| EL-X1 | every legal and illegal transition | 20–23 (unit) | 50 | unit (+property) |
| EL-X2 | last-seat race, expired holds release | 21 | 35, 54 | integration |
| EL-X3 | callback / ticket / export replay is idempotent | 22, 23 | 30, 54 | integration |
| EL-X4 | QR tamper, cross-event, copied QR, refund after issue, check-in after cancel | 22, 23 | 53 | unit, integration |
| EL-X5 | role boundaries (buyer, entrance, public, worker) | 15 | 53 | integration |
| EL-X6 | no unnecessary PII/secrets in QR, logs, exports; formula escaping; retention | 16, 23 | 33, 39, 53 | unit, integration |
| EL-X7 | staging smoke, restore, representative end-to-end | 70 | 71, 55 | manual + recorded run |
| EL-X8 | release gate: no critical/high open defect, rules approved | 73 | 55, 61, 62 | review |

## 4. Open-decision register

`10` must run first. The owner must answer before any gated prompt runs. Each gated prompt lists its IDs in its **Gate** line; with no answer, the agent records a labelled `ASSUMPTION` in `_state/SPEC-LOCK.md` and stops until you approve it.

| ID | Decision | Owner | Blocks (prompts) |
|---|---|---|---|
| EL-01 | payment provider, hosted checkout, credentials, webhook/signature, sandbox | Client organizer + provider | 21, 22, 30, 32, 70 |
| EL-02 | capacity hold, expiry, release, oversell behaviour | Client organizer + Studio lead | 14, 20, 21, 35, 54 |
| EL-03 | QR payload, secret, format, rotation, ticket privacy | Studio lead + Client organizer | 14, 22, 23 |
| EL-04 | duplicate-scan response, entrance permissions, connected-only | Client organizer | 15, 23, 52, 54 |
| EL-05 | refund/cancellation policy, capacity treatment, provider refund handling | Client organizer | 14, 22, 23, 32, 35 |
| EL-06 | export fields, buyer consent, retention | Client organizer | 14, 23, 33, 35, 39, 71 |
| EL-07 | fixtures, acceptance signatory, provider test mode | Client owner | 30, 52, 55, 57, 70, 73 |
| EL-08 | tax, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | 63, 72, 73 (commercial only) |
| G-01 | buyer ticket access mechanism and required buyer fields | Studio lead + Client organizer | 15, 21, 22, 39 |
| G-02 | auth library, ORM, test runners, queue, host | Studio lead | 11, 12 |
| G-03 | ticket delivery channel (default: on-screen only) | Client organizer | 22 |
| G-04 | state ownership per entity, expired/released state | Studio lead | 14 |
| G-05 | what `ProviderEvent` stores | Studio lead | 14, 22 |
| G-06 | capacity source of truth (DB versus env) | Studio lead + Client organizer | 14 |
| G-07 | operator management scope, manual-reference format | Client organizer | 15, 23 |
| G-08 | refund wording, check-in-then-cancel outcome | Client organizer | 23, 32 |

`10` records every row in `_state/SPEC-LOCK.md`.

## 5. Human-only tasks

Creating the payment-provider account, KYC and live activation; handing over sandbox and live credentials (via secure invite, never chat); choosing and paying for hosting, domain and DNS; provisioning entrance devices; approving refund, capacity and retention policy; writing or approving the buyer notice text; legal and tax review; branch protection and reviewer assignment; production deployment; production smoke test with real money; client sign-off at M3; recording payments received; marking any gate accepted.

## 6. Operating the agent safely

- Use a sandbox or dev container. Never auto-accept destructive commands. No production credentials and no real attendee or payment data in any session.
- Keep `.env*` out of agent context (`.cursorignore` or equivalent, created in `12`).
- Read every file in each diff before you commit. Record the AI tool and model in the PR description (never in code).
- Protected files change only when a prompt's **Produces** line says so (list in `01-AGENT-RULES.md`).

## 7. Skipped prompts

| Prompt | Reason |
|---|---|
| `34-llm-features.md` | Skipped — `LLM` is `NO`: no model call anywhere in the docs |
| `36-realtime-or-live-updates.md` | Skipped — `REALTIME` is `NO`: no live-update requirement; the buyer's pending state is a plain page refresh (covered in 38) |

## 8. Risk flags (from docs)

PAYMENTS YES · INBOUND_WEBHOOK YES · PERSONAL_DATA YES · SENSITIVE_DATA YES (payment references; treat as financial) · SCHEDULER YES · PUBLIC_UI YES · FILE_UPLOAD NO · EXTERNAL_FETCH NO (provider base URL is fixed config) · LLM NO · MINORS OPEN (docs silent) · MULTI_TENANT NO (single event; keep business/event scope checks) · REALTIME NO · PDF_OR_DOCX_EXPORT NO (CSV only) · EXTERNAL_API_EXPOSED NO.

## 9. Known doc gaps and standards conflicts

| ID | Gap or conflict | How the prompts handle it |
|---|---|---|
| G-01 | Buyer ticket access: "secure ticket capability **or** authenticated access" (ADR-003) is left open; required buyer fields "as approved" | `10` asks; default ASSUMPTION: unguessable per-ticket link, minimal fields name + email (+ phone only if approved). Blocks 15, 22 |
| G-02 | Auth library, ORM (Prisma only "proposed"), test runner, queue technology, host not chosen | `10` records choices; `11` lists them; default is a DB-backed polling worker, no broker |
| G-03 | No channel is named for delivering the ticket to the buyer; email/SMS connectors are not in scope | Default: ticket shown in-app via the buyer link. Prompts forbid building email/SMS/WhatsApp |
| G-04 | State names: `checked_in_or_cancelled` is one combined state; no explicit `expired`/`released` state although ADR-002 requires explicit expiry/release | `10` fixes the state per entity (Reservation vs Ticket vs CheckIn); `14` encodes it; ADR-005 if it deviates |
| G-05 | `ProviderEvent` stores only a payload hash, but the worker needs amount/currency/reference to process after the callback is persisted | `14` stores a minimal normalised, PII-free subset; raw payloads are never stored |
| G-06 | `EVENT_CAPACITY`, `RESERVATION_HOLD_SECONDS` appear as env vars and `Event.capacity` is a DB field: two sources of truth | Default: the database `Event` row is the source of truth; env holds only defaults. Owner confirms |
| G-07 | "Organizer manages entrance operators" has no feature ID or case; ticket manual-reference fallback has no format | `15` builds minimal operator add/disable and event assignment only; manual reference must be unguessable, rate-limited and event-scoped |
| G-08 | Refund: "provider refund execution" is excluded but the contract mentions refund-read scopes; a checked-in ticket may be cancelled | Refunds are recorded decisions only. EL-05 decides the check-in-then-cancel result |
| C-01 | Baseline requires a consent record and notice at checkout; the docs mention consent only for export (EL-06) | Baseline wins: F2 shows an itemised notice with an unticked consent action; owner approves text. Reported, not hidden |
| C-02 | Baseline says display times in `Asia/Kolkata`; docs give `Event.timeZone` | Docs win: display in the event's time zone |
| C-03 | Request note names Razorpay; the contract is provider-neutral; the baseline's header names are Razorpay-specific | Provider-neutral port; `docs/architecture/INTEGRATION_CONTRACT.md` stays authoritative; real header names come from the chosen provider's docs in `30` |
| C-04 | Docs give no health path, SLA or numeric performance target | `16` adds health endpoints; baseline defaults in `02-STANDARDS.md §S12` apply |

## 10. For the client's counsel (not legal advice)

DPDP Act 2023 and Rules 2025 applicability and dates (the baseline states commencement of core obligations on 13 May 2027: confirm); buyer notice and consent wording; whether attendee phone is needed at all; erasure versus keeping payment and ticket records; breach-notification duties; whether any workshop attendee may be a minor (parental consent); GST/tax on ticket sales and on the studio invoice (EL-08); refund and cancellation terms shown to buyers; payment-provider terms and PCI scope confirmation with the provider (hosted checkout only); retention periods for exports and backups; IP and warranty terms.
