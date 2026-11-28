# Requirements

Each item states its source. "Agreed 2026-11-09" / "Agreed 2026-11-28" = decided by the developer in requirements
review on that date. Items marked OQ-xx are open questions and must not be implemented until resolved.

## 1. Actors

| Actor | Description | Source |
|---|---|---|
| CUSTOMER | Registered customer (email + password). Browses the menu, places and pays for orders (pickup or delivery), tracks status, may cancel only before payment. | Agreed 2026-11-09 |
| STAFF | Business employee. Works the order queue: accepts, rejects, advances and cancels orders. Marks menu items as sold out. No self-registration; created by OWNER. | Agreed 2026-11-09; sold-out agreed 2026-11-28 |
| OWNER | Business owner/admin. Manages menu, categories, prices, availability, delivery zones, business settings, opening hours and staff accounts. Has every STAFF permission. Retries failed refunds. First OWNER account is created by seed/configuration. | Agreed 2026-11-09; queue permissions and refund retry agreed 2026-11-28 (OQ-01, OQ-03) |
| SYSTEM | Automatic transitions: payment confirmation (from the payment provider), payment timeout. | Agreed 2026-11-09 |
| PAYMENT_PROVIDER | External payment service behind a generic adapter. Development uses a fake provider; the real provider is chosen in an ADR. | Agreed 2026-11-09 |
| VISITOR | Anyone without a session. May read the public menu only. | Agreed 2026-11-28 |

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

## 3. Functional requirements

Error statuses below state the intended HTTP status; the response format is decided in an ADR.
Common errors for every authenticated FR: no session → 401; authenticated but wrong role → 403.

### Menu (Phase 1)

| ID | Requirement | Who | Input | Result | Errors | Source |
|---|---|---|---|---|---|---|
| FR-01 | Read the public menu. | VISITOR, CUSTOMER, STAFF, OWNER | — | Non-archived categories, each with its active, non-archived items (name, description, price in agorot, `available`). Ordered per BR-04. Items with `available = false` are returned and shown as sold out. A category with no visible items is not returned. | — | Agreed 2026-11-28 (OQ-10) |
| FR-02 | Create a category. | OWNER | name, sortOrder | Created category (version 1). | Invalid input (BR-08) → 400; duplicate name (BR-09) → 409. | Agreed 2026-11-28 |
| FR-03 | Update a category (name, sortOrder). | OWNER | category id, version, fields | Updated category; version incremented. | Invalid input (BR-08) → 400; unknown or archived id → 404; stale version (BR-10) → 409; duplicate name (BR-09) → 409. | Agreed 2026-11-28 (OQ-07) |
| FR-04 | Archive a category. | OWNER | category id | Category is archived and no longer in FR-01 or FR-09. | Unknown or already archived id → 404; category still has non-archived items → 409. | Agreed 2026-11-28 (OQ-06) |
| FR-05 | Create a menu item. | OWNER | categoryId, name, description (optional), price (agorot), sortOrder, active, available | Created item (version 1). | Invalid input (BR-08) → 400; unknown or archived category → 400. | Agreed 2026-11-28 |
| FR-06 | Update a menu item (all fields of FR-05). | OWNER | item id, version, fields | Updated item; version incremented. Existing orders are not affected (BR-02). | Invalid input (BR-08) → 400; unknown or archived id → 404; unknown or archived target category → 400; stale version (BR-10) → 409. | Agreed 2026-11-28 (OQ-07) |
| FR-07 | Archive a menu item. | OWNER | item id | Item is archived and no longer in FR-01 or FR-09. Past orders keep their snapshot. | Unknown or already archived id → 404. | Agreed 2026-11-28 |
| FR-08 | Mark a menu item sold out / available again. | STAFF | item id, available | `available` is set to the given value (idempotent, no version required); version incremented. No other field can be changed through this operation. | Unknown or archived id → 404. | Agreed 2026-11-28 |
| FR-09 | Read the full menu for management (including inactive items). | OWNER | — | All non-archived categories and items with all fields. | — | Agreed 2026-11-28 |

## 4. Business rules

| ID | Rule | Source |
|---|---|---|
| BR-01 | Prices are integers in agorot (minor units), single currency ILS, VAT included. No floating-point money anywhere. | Agreed 2026-11-28 |
| BR-02 | Order lines store a snapshot of item name and unit price at order time. Later changes or archiving of an item do not change existing orders. | Agreed 2026-11-28 |
| BR-03 | Menu items and categories are never physically deleted; they are archived. | Agreed 2026-11-28 |
| BR-04 | Display order: categories by sortOrder, then id; items inside a category by sortOrder, then id. | Agreed 2026-11-28 |
| BR-05 | A menu item belongs to exactly one category. | Agreed 2026-11-28 |
| BR-06 | `active = false` hides an item from FR-01; `available = false` keeps it visible as sold out and it cannot be ordered. | Agreed 2026-11-28 |
| BR-07 | No business-specific menu content in code: all menu data comes from the database. | Agreed 2026-11-09 (white-label) |
| BR-08 | Validation: name 1–100 characters after trimming (blank is invalid); description up to 500 characters; price an integer from 1 to 1,000,000 agorot (0 is invalid); sortOrder an integer. | Agreed 2026-11-28 (OQ-08) |
| BR-09 | Category names are unique among non-archived categories, case-insensitive, compared after trimming. | Agreed 2026-11-28 (OQ-08) |
| BR-10 | Optimistic locking: categories and menu items carry a version. An update with a stale version is rejected with 409 and changes nothing. | Agreed 2026-11-28 (OQ-07) |

## 5. Out of scope (Phase 1)

| Item | Source |
|---|---|
| Cash or any non-online payment (future extension). | Agreed 2026-11-09 |
| Partial refunds (only full refunds). | Agreed 2026-11-09 |
| Email verification for customer accounts (known limitation). | Agreed 2026-11-09 |
| Maps, geocoding, distance-based delivery fees (zones are a list defined by OWNER). | Agreed 2026-11-09 |
| Third-party couriers (the business delivers itself). | Agreed 2026-11-09 |
| A separate NO_SHOW outcome without refund (no-show is a business CANCELLED with full refund). | Agreed 2026-11-28 (OQ-04) |
| Item options/modifiers (sizes, paid extras) — Phase 2. Phase 1 has a free-text note per order line. | Agreed 2026-11-28 |
| Item images — Phase 2. | Agreed 2026-11-28 |
| An item in several categories. | Agreed 2026-11-28 |
| Restoring archived items or categories (future extension; OWNER re-creates instead). | Agreed 2026-11-28 (OQ-09) |

## 6. Open questions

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
| OQ-06 | Archiving a category with non-archived items? | Forbidden, 409 (FR-04). | 2026-11-28 |
| OQ-07 | Concurrent menu edits? | Optimistic locking with version, 409 (BR-10). | 2026-11-28 |
| OQ-08 | Validation limits and unique category names? | BR-08, BR-09. | 2026-11-28 |
| OQ-09 | Restore archived items or categories? | Not in Phase 1 (out of scope). | 2026-11-28 |
| OQ-10 | Category with no visible items in the public menu? | Hidden (FR-01). | 2026-11-28 |
