# Product requirements — EventLoom

Status: proposed for client confirmation. Budget envelope: ₹29,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Small organizers sell event seats through manual payment links and spreadsheets, then reconcile attendees at the door. The buyer is one event organizer; the buyer pays the studio **₹29,000** and pays payment-provider, hosting and transaction fees directly. Today the organizer shares a payment link, records buyer details manually and checks names at entry. The job is to publish one capacity-limited paid event, create provider-hosted checkout, issue a unique QR ticket after verified payment, scan once at entrance and export attendees. The buyer can show paid capacity, ticket status and a check-in list without a marketplace.

## Users and intended result

- **Organizer/admin:** configures event/capacity/ticket/refund/export settings, views sales/attendees and manages entrance operators.
- **Buyer:** views the published event, starts checkout and accesses only their own verified ticket.
- **Entrance operator:** scans/validates tickets and records one check-in; cannot configure the event or export unless granted.
- **Worker/service:** verifies callbacks, expires reservations and issues tickets; cannot approve refunds or override capacity.
- **Anonymous/public:** sees only published event fields. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Publish one paid event with capacity, price, sales window and transactional capacity holds.
2. **F2:** Create provider-hosted checkout and a time-limited reservation with the correct amount/currency.
3. **F3:** Verify payment and issue one unique signed QR ticket; unpaid/expired/mismatched payments issue none.
4. **F4:** Scan tickets once at the entrance while connected and export approved attendee fields.

## Main user journey

The organizer publishes the event. A buyer reserves capacity and pays through provider-hosted checkout. A verified callback issues a unique QR ticket. The entrance operator scans online and duplicate scans are rejected. The organizer exports attendees and records any refund/cancellation decision. Offline scanning is not promised.

Domain lifecycle proposal: `reserved → payment_pending → paid → issued → checked_in_or_cancelled`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove concurrent last-seat checkout cannot oversell, invalid/duplicate callbacks issue no ticket, copied/duplicate QR scans do not duplicate check-in and refund/cancellation updates admission.
- Prove buyer/entrance/public permissions, export fields and connected-only check-in behavior before go-live.
- No reserved seating, resale, multi-organizer marketplace or offline scanning claim. Agree numeric targets using the approved event/provider fixture before acceptance.

## Dependencies and launch constraints

- The client supplies payment provider/webhook, capacity/reservation expiry, QR secret/format, duplicate/offline check-in behavior, refund policy and export fields (`PILOT_SPEC.md` §3).
- One organizer, one event, one ticket type, one payment provider, one entrance workflow and one production environment.
- No reserved seating, resale, multi-organizer marketplace or offline scanning sync.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged organizer/entrance access, transactional capacity guards, signed QR payloads, input limits and audit trails for important writes. UI must expose empty/loading/error/connection states, keyboard-accessible controls and mobile-readable buyer/entrance screens. Baseline workload is one event, not a ticketing marketplace. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. EL-01 through EL-07 are unresolved build/acceptance blockers; EL-08 is a commercial gate.
