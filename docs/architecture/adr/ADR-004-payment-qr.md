# ADR-004 — Verified payment, signed QR and connected one-time check-in

- **Status:** Accepted
- **Context:** Payment callbacks can be forged or repeated, QR payloads can be copied, and entrance connectivity may be imperfect. Offline sync is excluded.
- **Decision:** Verify provider callback signatures over the required payload and persist unique provider references before acknowledging. Issue tickets only after verified payment and before reservation expiry. Use a signed, unguessable QR payload scoped to event/ticket with minimal PII. Check-in is an online transactional operation with a unique ticket constraint; duplicate scans return the existing result. Refund/cancellation is a separate organizer decision that updates admission state.
- **Consequences:** Unpaid/duplicate tickets are rejected and provider outages leave visible state. The organizer handles refunds and entrance connectivity. Offline scanning, resale or rotating QR needs new scope and security review.
