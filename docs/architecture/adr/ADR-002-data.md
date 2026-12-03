# ADR-002 — PostgreSQL with transactional capacity and idempotent tickets

- **Status:** Accepted
- **Context:** Capacity must not be oversold during concurrent checkouts, payment callbacks can repeat, and a ticket must be checked in once.
- **Decision:** Use PostgreSQL for `Event`, `Reservation`, `Ticket`, `CheckIn`, `ProviderEvent`, `RefundDecision` and `AuditEntry`. Use a transaction/locking strategy for capacity holds, unique provider references, unique ticket QR identifiers and a unique successful check-in per ticket. Store reservation expiry and release state explicitly.
- **Consequences:** Capacity, payment and check-in evidence is consistent under retries. The client must approve expiry/refund/retention. Exact constraints/indexes are set after EL-01 to EL-06 close.
