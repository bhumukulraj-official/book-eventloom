# Pilot specification — EventLoom

Status: **Proposed for client confirmation**. Price: **₹29,000**. Buyer: event organizer. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Small organizers sell event seats through manual payment links and spreadsheets, then reconcile attendees at the door. The buyer is one event organizer; the buyer pays the studio **₹29,000** and pays payment-provider, hosting and transaction fees directly. Today the organizer shares a payment link, records buyer details manually and checks names at entry. The job is to publish one capacity-limited paid event, create provider-hosted checkout, issue a unique QR ticket after verified payment, scan once at entrance and export attendees. The buyer can show paid capacity, ticket status and a check-in list without a marketplace. Success means F1–F4 pass, capacity is not oversold, unpaid tickets are not issued, duplicate check-ins are rejected and the client signs off provider/refund/export rules.

Current cost baseline to confirm before M1: events/tickets per month, manual reconciliation/check-in minutes, payment/provider fees and current ticketing/spreadsheet spend. No numeric revenue, queue-time or no-show improvement is claimed.

### Constraints and assumptions

One organizer, one event, one ticket type, one payment provider, one entrance workflow and one production environment. No reserved seating, resale, multi-organizer marketplace or offline scanning sync. The client supplies payment provider/webhook, capacity/reservation expiry, QR secret/format, duplicate/offline check-in behavior, refund policy and export fields. Check-in requires connectivity; offline mode is not promised.

## 2. FRD-level behavior

### Roles and permissions

- **Organizer/admin:** configures event/capacity/ticket/refund/export settings, views sales/attendees and manages entrance operators.
- **Buyer:** views the published event, starts checkout and receives/accesses only their own ticket after verified payment.
- **Entrance operator:** scans/validates tickets and records one check-in; cannot configure the event, issue unpaid tickets or export the full attendee list unless granted.
- **Worker/service:** verifies payment callbacks, expires reservations, issues tickets and records provider events; cannot approve refunds or override capacity.
- **Anonymous/public:** may view only published event fields and cannot access tickets, attendee data or check-in.

### F1 — Publish one capacity-limited paid event

- **Actor:** Organizer.
- **Input:** title/description, date/time/time zone, venue, capacity, price/currency, sales window and ticket terms.
- **Output:** `Event` in `published` with available capacity and public fields.
- **Validation:** required fields, positive capacity/price, valid sales window/time zone and bounded text; only one event is allowed.
- **Empty state:** no event shows a create/publish action and no checkout.
- **Error state:** invalid capacity/price/date leaves the event unpublished and shows field errors.
- **Permission failure:** buyer/entrance/anonymous cannot create/edit/publish; cross-organizer access is denied.

### F2 — Create provider-hosted checkout and reserve capacity

- **Actor:** Buyer starts; worker creates reservation/checkout.
- **Input:** published event, buyer name/email/phone as approved, quantity one and provider checkout action.
- **Output:** `Reservation` in `reserved`/`payment_pending` with expiry and provider-hosted checkout reference.
- **Validation:** sales window, available capacity and buyer fields; capacity is held transactionally; provider amount/currency matches the event.
- **Empty state:** sold-out/closed event shows no checkout action.
- **Error state:** provider unavailable, expired reservation or capacity race leaves no valid ticket and shows a retry/sold-out state.
- **Permission failure:** buyer cannot set amount, confirm payment or reserve for another buyer; anonymous checkout uses only approved fields.

### F3 — Verify payment and issue unique QR ticket

- **Actor:** Worker verifies/issues; buyer views own ticket.
- **Input:** provider callback/reference, reservation, amount/currency and QR secret/format.
- **Output:** `Ticket` in `paid`/`issued` with unique signed QR payload and buyer/ticket reference.
- **Validation:** callback signature and amount/currency/reservation match; unique provider reference; QR payload is unguessable, scoped to event/ticket and contains no unnecessary PII.
- **Empty state:** no verified payment means no ticket.
- **Error state:** invalid/duplicate callback, mismatch or expired reservation leaves the ticket unissued and records retry/review state; no false paid status.
- **Permission failure:** buyer/entrance cannot mark paid or issue; worker cannot approve refunds; cross-event ticket access is denied.

### F4 — One-time check-in and attendee export

- **Actor:** Entrance operator scans; organizer exports.
- **Input:** QR payload, event/entrance session and optional manual ticket reference; export filter/fields.
- **Output:** `CheckIn` in `checked_in_or_cancelled` with timestamp/operator; attendee CSV/approved export with ticket/status fields.
- **Validation:** QR signature/event/ticket validity, paid/issued status and one successful check-in per ticket; export scope/fields and formula escaping are enforced.
- **Empty state:** no attendees/check-ins produces a true empty list/export state.
- **Error state:** invalid/duplicate/refunded/cancelled ticket shows a clear rejection and does not alter the first check-in; export failure is retryable.
- **Permission failure:** entrance cannot export unless granted; buyer/anonymous cannot scan or read the attendee list; cross-event access is denied.

### State and action rules

`reserved → payment_pending → paid → issued → checked_in_or_cancelled`

- Checkout start: creates `reserved` with expiry and a transactional capacity hold; provider checkout moves to `payment_pending`.
- Verified payment before expiry: `payment_pending → paid`; ticket issuance: `paid → issued` with unique QR. Expired/failed payment releases the hold under EL-02 and issues no ticket.
- Valid first scan: `issued → checked_in_or_cancelled` with `checked_in`; duplicate scan returns the existing result and never a second check-in.
- Refund/cancellation under EL-05: `issued/checked_in → checked_in_or_cancelled` with `cancelled` and the approved admission/refund outcome; capacity treatment follows EL-05.
- Duplicate provider callbacks and ticket/export retries are idempotent. Offline scanning is not supported; a disconnected scan must not be represented as confirmed.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| EL-01 | Payment provider, hosted checkout, credentials, webhook/signature and sandbox | Client organizer + provider | **Open — blocker** | M1; blocks F2/F3 |
| EL-02 | Capacity hold, reservation expiry, release and oversell behavior | Client organizer + Studio lead | **Open — blocker** | M1; blocks F1/F2 |
| EL-03 | QR payload/secret/format, rotation and ticket privacy | Studio lead + Client organizer | **Open — blocker** | M1; blocks F3/F4 |
| EL-04 | Duplicate scan response, entrance permissions and connected-only check-in | Client organizer | **Open — blocker** | M2; blocks F4 |
| EL-05 | Refund/cancellation policy, capacity treatment and provider refund handling | Client organizer | **Open — blocker** | M2; blocks F3/F4 |
| EL-06 | Attendee export fields, buyer consent and retention | Client organizer | **Open — blocker** | M2; blocks F4 |
| EL-07 | Representative event/payment fixtures, acceptance signatory and provider test mode | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| EL-08 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved payment, capacity, QR, check-in, refund, export and acceptance-owner items must be closed before a development prompt is treated as build-ready.
