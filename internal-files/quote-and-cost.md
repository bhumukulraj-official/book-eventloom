# Cost — EventLoom

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹29,000
- Total in paise for payment APIs: 2900000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,800 | 580000 |
| Implement the approved pilot workflow | ₹15,950 | 1595000 |
| Acceptance tests and defect corrections | ₹4,350 | 435000 |
| Deployment instructions and handover | ₹2,900 | 290000 |
| **Total** | **₹29,000** | **2900000** |

## Payment schedule
- Advance, on accepted quote: ₹14,500 (1450000 paise)
- Final, on the agreed review gate: ₹14,500 (1450000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Reserved seating, resale, multi-organizer marketplace, offline scanning sync. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| EL-01 payment provider/hosted checkout/webhook/sandbox | Client organizer + provider | Open — blocker | M1; blocks payment/ticket |
| EL-02 capacity hold/reservation expiry/release/oversell | Client organizer + Studio lead | Open — blocker | M1; blocks event/capacity |
| EL-03 QR payload/secret/format/rotation/privacy | Studio lead + Client organizer | Open — blocker | M1; blocks ticket/check-in |
| EL-04 duplicate scan/entrance permissions/connected-only | Client organizer | Open — blocker | M2; blocks check-in |
| EL-05 refund/cancellation/capacity/provider refund | Client organizer | Open — blocker | M2; blocks payment/check-in |
| EL-06 attendee export fields/consent/retention | Client organizer | Open — blocker | M2; blocks export |
| EL-07 event/payment fixtures, acceptance signatory and test mode | Client owner | Open — blocker | M2/M3; blocks acceptance |
| EL-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
