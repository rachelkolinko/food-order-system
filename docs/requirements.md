# Requirements

Each item states its source. "Agreed 2026-11-09" = decided by the developer in requirements review on that date.
Items marked OQ-xx are open questions and must not be implemented until resolved.

## 1. Actors

| Actor | Description | Source |
|---|---|---|
| CUSTOMER | Registered customer (email + password). Browses the menu, places and pays for orders (pickup or delivery), tracks status, may cancel only before payment. | Agreed 2026-11-09 |
| STAFF | Business employee. Works the order queue: accepts, rejects, advances and cancels orders. No self-registration; created by OWNER. | Agreed 2026-11-09 |
| OWNER | Business owner/admin. Manages menu, categories, prices, availability, delivery zones, business settings, opening hours and staff accounts. First OWNER account is created by seed/configuration. | Agreed 2026-11-09 |
| SYSTEM | Automatic transitions: payment confirmation (from the payment provider), payment timeout. | Agreed 2026-11-09 |
| PAYMENT_PROVIDER | External payment service behind a generic adapter. Development uses a fake provider; the real provider is chosen in an ADR. | Agreed 2026-11-09 |

## 2. Order lifecycle

### 2.1 States

| State | Meaning | Terminal |
|---|---|---|
| AWAITING_PAYMENT | Order created, payment not completed yet. Not visible in the staff queue. | No |
| NEW | Payment confirmed. Waiting for the business. | No |
| ACCEPTED | Business accepted the order. | No |
| PREPARING | Order is being prepared. | No |
| READY | Ready for pickup or for dispatch. | No |
| OUT_FOR_DELIVERY | Delivery orders only: courier of the business is on the way. | No |
| COMPLETED | Picked up or delivered. | Yes |
| REJECTED | Business declined a paid order (from NEW). Full refund. | Yes |
| CANCELLED | Cancelled by the customer before payment, or by the business after acceptance (full refund). | Yes |
| EXPIRED | Payment was not completed within the payment window. | Yes |

Fulfillment type is fixed at order creation: PICKUP or DELIVERY.

### 2.2 Allowed transitions

| ID | From | To | Who | Applies to | Conditions / effects | Source |
|---|---|---|---|---|---|---|
| TR-01 | AWAITING_PAYMENT | NEW | SYSTEM | All | Payment confirmed by the provider. | Agreed 2026-11-09 |
| TR-02 | AWAITING_PAYMENT | EXPIRED | SYSTEM | All | Payment window elapsed (business setting, e.g. 15 min). | Agreed 2026-11-09 |
| TR-03 | AWAITING_PAYMENT | CANCELLED | CUSTOMER (owner of the order) | All | Before payment only. No charge, no refund. | Agreed 2026-11-09 |
| TR-04 | NEW | ACCEPTED | STAFF | All | — | Agreed 2026-11-09 |
| TR-05 | NEW | REJECTED | STAFF | All | Reason required. Automatic full refund. | Agreed 2026-11-09 |
| TR-06 | ACCEPTED | PREPARING | STAFF | All | — | Agreed 2026-11-09 |
| TR-07 | PREPARING | READY | STAFF | All | — | Agreed 2026-11-09 |
| TR-08 | READY | COMPLETED | STAFF | PICKUP | Customer picked up the order. | Agreed 2026-11-09 |
| TR-09 | READY | OUT_FOR_DELIVERY | STAFF | DELIVERY | — | Agreed 2026-11-09 |
| TR-10 | OUT_FOR_DELIVERY | COMPLETED | STAFF | DELIVERY | Delivered. | Agreed 2026-11-09 |
| TR-11 | ACCEPTED | CANCELLED | STAFF | All | Reason required. Automatic full refund. | Agreed 2026-11-09 |
| TR-12 | PREPARING | CANCELLED | STAFF | All | Reason required. Automatic full refund. | Agreed 2026-11-09 |

### 2.3 Forbidden transitions (explicit)

- Any transition out of a terminal state (COMPLETED, REJECTED, CANCELLED, EXPIRED).
- Any backward transition (e.g. PREPARING → ACCEPTED).
- Skipping a step (e.g. ACCEPTED → READY, NEW → PREPARING). Source: agreed 2026-11-09.
- CUSTOMER cancelling a paid order (NEW or later). Source: agreed 2026-11-09.
- OUT_FOR_DELIVERY for a PICKUP order; READY → COMPLETED for a DELIVERY order.
- CANCELLED from READY or OUT_FOR_DELIVERY (not agreed; see OQ-04).
- Any transition not listed in 2.2 is forbidden (deny by default).

## 3. Out of scope (Phase 1)

| Item | Source |
|---|---|
| Cash or any non-online payment (future extension). | Agreed 2026-11-09 |
| Partial refunds (only full refunds). | Agreed 2026-11-09 |
| Email verification for customer accounts (known limitation). | Agreed 2026-11-09 |
| Maps, geocoding, distance-based delivery fees (zones are a list defined by OWNER). | Agreed 2026-11-09 |
| Third-party couriers (the business delivers itself). | Agreed 2026-11-09 |

## 4. Open questions

| ID | Question |
|---|---|
| OQ-01 | Does OWNER have all STAFF permissions in the order queue? |
| OQ-02 | Payment failure inside the window: may the customer retry (order stays AWAITING_PAYMENT)? |
| OQ-03 | What happens when an automatic refund fails at the provider (state, visibility, retry)? |
| OQ-04 | May the business cancel from READY or OUT_FOR_DELIVERY (e.g. customer never came)? |
| OQ-05 | Phase assignment (Phase 1 / Phase 2) for each FR — to be set when FRs are written. |
