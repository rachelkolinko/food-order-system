# Requirements

Each item states its source. "Agreed 2026-11-09" / "Agreed 2026-11-28" = decided by the developer in requirements
review on that date. Items marked OQ-xx are open questions and must not be implemented until resolved.

## 1. Actors

| Actor | Description | Source |
|---|---|---|
| CUSTOMER | Registered customer (email + password). Browses the menu, places and pays for orders (pickup or delivery), tracks status, may cancel only before payment. | Agreed 2026-11-09 |
| STAFF | Business employee. Works the order queue: accepts, rejects, advances and cancels orders. No self-registration; created by OWNER. | Agreed 2026-11-09 |
| OWNER | Business owner/admin. Manages menu, categories, prices, availability, delivery zones, business settings, opening hours and staff accounts. Has every STAFF permission in the order queue. Retries failed refunds. First OWNER account is created by seed/configuration. | Agreed 2026-11-09; queue permissions and refund retry agreed 2026-11-28 (OQ-01, OQ-03) |
| SYSTEM | Automatic transitions: payment confirmation (from the payment provider), payment timeout. | Agreed 2026-11-09 |
| PAYMENT_PROVIDER | External payment service behind a generic adapter. Development uses a fake provider; the real provider is chosen in an ADR. | Agreed 2026-11-09 |

Role hierarchy: OWNER includes all STAFF permissions (role inheritance, not a duplicated permission list).
Source: agreed 2026-11-28 (OQ-01).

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

"STAFF" in the Who column means STAFF or OWNER (see role hierarchy in section 1).

| ID | From | To | Who | Applies to | Conditions / effects | Source |
|---|---|---|---|---|---|---|
| TR-01 | AWAITING_PAYMENT | NEW | SYSTEM | All | A payment attempt succeeded at the provider. | Agreed 2026-11-09 |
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
| TR-13 | READY | CANCELLED | STAFF | All | Reason required (e.g. customer did not come). Automatic full refund. | Agreed 2026-11-28 (OQ-04) |
| TR-14 | OUT_FOR_DELIVERY | CANCELLED | STAFF | DELIVERY | Reason required (e.g. customer unreachable). Automatic full refund. | Agreed 2026-11-28 (OQ-04) |

### 2.3 Forbidden transitions (explicit)

- Any transition out of a terminal state (COMPLETED, REJECTED, CANCELLED, EXPIRED).
- Any backward transition (e.g. PREPARING → ACCEPTED).
- Skipping a step (e.g. ACCEPTED → READY, NEW → PREPARING). Source: agreed 2026-11-09.
- CUSTOMER cancelling a paid order (NEW or later). Source: agreed 2026-11-09.
- OUT_FOR_DELIVERY for a PICKUP order; READY → COMPLETED for a DELIVERY order.
- A failed payment attempt or a failed refund never changes the order state (see 2.4, 2.5).
- Any transition not listed in 2.2 is forbidden (deny by default).

### 2.4 Payment attempts

- An order in AWAITING_PAYMENT may have several payment attempts. Each attempt is a separate record with its own
  status (PENDING / SUCCEEDED / FAILED).
- A failed attempt leaves the order in AWAITING_PAYMENT; the customer may retry while the payment window is open.
- Only one succeeded attempt moves the order to NEW (TR-01).
- Source: agreed 2026-11-28 (OQ-02).

### 2.5 Refunds

- REJECTED and business CANCELLED (TR-05, TR-11..TR-14) create a full refund through the payment provider.
- The refund has its own status, separate from the order state: PENDING / SUCCEEDED / FAILED.
- The order state does not change when a refund fails (the order really was rejected/cancelled).
- Failed refunds are visible to OWNER, who can retry them.
- Source: agreed 2026-11-28 (OQ-03).

## 3. Out of scope (Phase 1)

| Item | Source |
|---|---|
| Cash or any non-online payment (future extension). | Agreed 2026-11-09 |
| Partial refunds (only full refunds). | Agreed 2026-11-09 |
| Email verification for customer accounts (known limitation). | Agreed 2026-11-09 |
| Maps, geocoding, distance-based delivery fees (zones are a list defined by OWNER). | Agreed 2026-11-09 |
| Third-party couriers (the business delivers itself). | Agreed 2026-11-09 |
| A separate NO_SHOW outcome without refund (no-show is a business CANCELLED with full refund). | Agreed 2026-11-28 (OQ-04) |

## 4. Open questions

| ID | Question |
|---|---|
| OQ-05 | Phase assignment (Phase 1 / Phase 2) for each FR — to be set when FRs are written. |

### Resolved

| ID | Question | Resolution | Date |
|---|---|---|---|
| OQ-01 | Does OWNER have all STAFF permissions in the order queue? | Yes, by role inheritance. | 2026-11-28 |
| OQ-02 | Payment failure inside the window: may the customer retry? | Yes; separate attempt records, order stays AWAITING_PAYMENT. | 2026-11-28 |
| OQ-03 | What happens when an automatic refund fails? | Order state unchanged; refund status FAILED; OWNER sees and retries. | 2026-11-28 |
| OQ-04 | May the business cancel from READY or OUT_FOR_DELIVERY? | Yes (TR-13, TR-14), reason required, full refund. | 2026-11-28 |
