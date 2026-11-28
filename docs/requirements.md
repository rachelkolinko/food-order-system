# Requirements

Each item states its source. "Agreed 2026-11-09" / "Agreed 2026-11-28" = decided by the developer in requirements
review on that date. Items marked OQ-xx are open questions and must not be implemented until resolved.

## 1. Actors

| Actor | Description | Source |
|---|---|---|
| CUSTOMER | Registered customer (email + password; self-registration). Browses the menu, places and pays for orders (pickup or delivery), tracks status, may cancel only before payment. Edits own name and phone, changes own password. | Agreed 2026-11-09; profile agreed 2026-11-28 |
| STAFF | Business employee. Works the order queue: accepts, rejects, advances and cancels orders. Marks menu items as sold out. No self-registration; created, deactivated and reactivated by OWNER. Must change the temporary password before working. | Agreed 2026-11-09; sold-out and account rules agreed 2026-11-28 |
| OWNER | Business owner/admin. Manages menu, categories, prices, availability, delivery zones, business settings, opening hours and staff accounts. Has every STAFF permission. Retries failed refunds. Exactly one OWNER in Phase 1, created by seed/configuration; no UI to create another OWNER. | Agreed 2026-11-09; queue permissions and refund retry agreed 2026-11-28 (OQ-01, OQ-03) |
| SYSTEM | Automatic transitions: payment confirmation (from the payment provider), payment timeout. | Agreed 2026-11-09 |
| PAYMENT_PROVIDER | External payment service behind a generic adapter. Development uses a fake provider; the real provider is chosen in an ADR. | Agreed 2026-11-09 |
| VISITOR | Anyone without a session. May read the public menu, register as CUSTOMER and log in. | Agreed 2026-11-28 |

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

### Accounts and authentication (Phase 1)

| ID | Requirement | Who | Input | Result | Errors | Source |
|---|---|---|---|---|---|---|
| FR-10 | Register as a customer. | VISITOR | email, password, full name, phone | CUSTOMER account created. | Invalid input (BR-11..BR-14) → 400; email already used by any account (BR-11) → 409 (known limitation: reveals that the email is registered). | Agreed 2026-11-28 |
| FR-11 | Log in. One login for all roles; the role comes from the account. | VISITOR | email, password | Session established; response includes role and whether a password change is required (BR-17). | Wrong email, wrong password or deactivated account → 401 with one generic message (BR-15); rate limit exceeded (BR-16) → 429. | Agreed 2026-11-28 |
| FR-12 | Log out. | Any authenticated | — | The current session is invalid on the server immediately (BR-18). | — | Agreed 2026-11-28 |
| FR-13 | Read own profile. | Any authenticated | — | email, full name, phone, role. | — | Agreed 2026-11-28 |
| FR-14 | Update own profile. | CUSTOMER | full name, phone | Updated profile. Email cannot be changed in Phase 1. | Invalid input (BR-13, BR-14) → 400. | Agreed 2026-11-28 |
| FR-15 | Change own password. | Any authenticated | current password, new password | Password changed; all other sessions of the account are invalidated; the current session stays valid (BR-19); the password-change requirement (BR-17) is cleared. | Wrong current password → 400; new password invalid (BR-12) → 400. | Agreed 2026-11-28 (OQ-11, OQ-13) |
| FR-16 | Create a staff account. | OWNER | email, full name, phone, temporary password | STAFF account, active, password change required (BR-17). | Invalid input (BR-11..BR-14) → 400; email already used (BR-11) → 409. | Agreed 2026-11-28 |
| FR-17 | List staff accounts. | OWNER | — | All STAFF accounts with email, full name, phone, active flag. | — | Agreed 2026-11-28 |
| FR-18 | Deactivate a staff account. | OWNER | staff id | Account inactive; all its sessions invalidated immediately (BR-18); cannot log in. Not deleted. | Unknown id or not a STAFF account → 404; already inactive → 409. | Agreed 2026-11-28 |
| FR-19 | Reactivate a staff account. | OWNER | staff id | Account active again; can log in. | Unknown id or not a STAFF account → 404; already active → 409. | Agreed 2026-11-28 (OQ-12) |
| FR-20 | Set a temporary password for a staff account. | OWNER | staff id, temporary password | Password replaced; all sessions of that account invalidated (BR-19); password change required (BR-17). | Unknown id or not a STAFF account → 404; invalid password (BR-12) → 400. | Agreed 2026-11-28 (OQ-11, OQ-13) |

### Ordering (Phase 1)

| ID | Requirement | Who | Input | Result | Errors | Source |
|---|---|---|---|---|---|---|
| FR-21 | Create an order. | CUSTOMER | idempotency key; fulfillment (PICKUP / DELIVERY); lines [item id, quantity, note]; order note (optional); expected total (agorot); for DELIVERY: zone id, street, house number, floor/apartment (optional), courier note (optional) | Order in AWAITING_PAYMENT (BR-29) with order number (BR-26), line snapshots (BR-02), subtotal, delivery fee, total (BR-24) and payment deadline (BR-29). | Invalid input (BR-21, BR-31) → 400; unknown or archived zone → 400; item not orderable (BR-22) → 409 with the list of items; expected total differs (BR-20) → 409 with the server total; business closed (BR-23) → 409; subtotal below zone minimum (BR-24) → 409; idempotency key reused with a different body (BR-27) → 422. | Agreed 2026-11-28 |
| FR-22 | List own orders. | CUSTOMER | page | Own orders, newest first, ties by id; 20 per page. | — | Agreed 2026-11-28 |
| FR-23 | Read one own order. | CUSTOMER | order id | Order with lines, totals, address snapshot, state and payment deadline. | Order of another customer or unknown id → 404 (BR-28). | Agreed 2026-11-28 |
| FR-24 | Cancel own unpaid order (TR-03). | CUSTOMER | order id | Order CANCELLED. | Order of another customer or unknown id → 404 (BR-28); state is not AWAITING_PAYMENT → 409. | Agreed 2026-11-09 |
| FR-25 | List delivery zones for checkout. | VISITOR, CUSTOMER, STAFF, OWNER | — | Non-archived zones: name, delivery fee, minimum order, estimated delivery time. | — | Agreed 2026-11-28 |
| FR-26 | Create a delivery zone. | OWNER | name, delivery fee, minimum order, estimated delivery time | Created zone (version 1). | Invalid input (BR-30) → 400; duplicate name (BR-30) → 409. | Agreed 2026-11-28 |
| FR-27 | Update a delivery zone. | OWNER | zone id, version, fields | Updated zone; version incremented. Existing orders keep their snapshot (BR-25). | Invalid input (BR-30) → 400; unknown or archived id → 404; stale version (BR-10) → 409; duplicate name (BR-30) → 409. | Agreed 2026-11-28 |
| FR-28 | Archive a delivery zone. | OWNER | zone id | Zone no longer offered in FR-25. Open orders to this zone are not affected (BR-25). | Unknown or already archived id → 404. | Agreed 2026-11-28 |
| FR-29 | Read business availability. | VISITOR, CUSTOMER, STAFF, OWNER | — | Whether the business accepts orders now (BR-23), the weekly schedule and upcoming closed dates. | — | Agreed 2026-11-28 |
| FR-30 | Set the weekly schedule. | OWNER | version; for each weekday: list of time ranges (may be empty = closed) | Schedule replaced; version incremented. | Invalid ranges (BR-23) → 400; stale version (BR-10) → 409. | Agreed 2026-11-28 (OQ-15, OQ-16) |
| FR-31 | Add or remove a closed date. | OWNER | date | Date added to or removed from the closed dates. | Invalid date → 400; adding an existing date or removing a missing one → 409. | Agreed 2026-11-28 |
| FR-32 | Switch "closed now" on or off. | STAFF | closed (true / false) | Flag set to the given value (idempotent, no version). While on, FR-21 is rejected as closed. | — | Agreed 2026-11-28 |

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
| BR-10 | Optimistic locking: categories, menu items, delivery zones and the weekly schedule carry a version. An update with a stale version is rejected with 409 and changes nothing. | Agreed 2026-11-28 (OQ-07, OQ-16) |
| BR-11 | Email is unique across all accounts (CUSTOMER, STAFF, OWNER), compared case-insensitively after trimming. | Agreed 2026-11-28 |
| BR-12 | Password policy: minimum and maximum length only, no composition rules. Exact limits are set in an ADR from the current official guidance (NIST), not from memory. Passwords are never stored or logged in plain text. | Agreed 2026-11-28 |
| BR-13 | Full name: 1–100 characters after trimming. | Agreed 2026-11-28 |
| BR-14 | Phone: Israeli mobile or landline number. Input may contain spaces and hyphens; stored as digits only (e.g. `0501234567`). | Agreed 2026-11-28 (OQ-14) |
| BR-15 | Login failures (unknown email, wrong password, deactivated account) return the same generic error; the response does not reveal which case occurred. | Agreed 2026-11-28 |
| BR-16 | Login attempts are rate limited. No account lockout (lockout would let an attacker lock out real users). Limits are defined in NFR. | Agreed 2026-11-28 |
| BR-17 | A STAFF account with a temporary password (FR-16, FR-20) may only read its profile, change its password and log out until the password is changed; any other operation → 403. | Agreed 2026-11-28 (OQ-11) |
| BR-18 | Logout and staff deactivation take effect on the server immediately, not when a token expires. | Agreed 2026-11-28 |
| BR-19 | A password change (FR-15) invalidates all other sessions of the account; a temporary password set by OWNER (FR-20) invalidates all sessions of that account. | Agreed 2026-11-28 (OQ-13) |
| BR-20 | The cart lives in the browser. The server receives item ids and quantities only, computes every price and the total itself, and ignores any price sent by the client. The client sends the total it showed; if it differs from the server total, the order is not created (409 with the server total). | Agreed 2026-11-28 |
| BR-21 | Order limits: quantity per line 1–99; 1–50 lines per order; line note up to 200 characters; order note up to 500 characters. The same item may appear in several lines (e.g. with different notes). | Agreed 2026-11-28 |
| BR-22 | Every ordered item must be non-archived, active and available, in a non-archived category; otherwise the order is not created and all such items are listed. | Agreed 2026-11-28 |
| BR-23 | Opening hours: a weekly schedule (per weekday zero or more ranges; start < end; same day only, a range may end at 24:00; ranges of a day do not overlap), a list of closed dates, and a "closed now" flag. The business accepts orders when the current time in the business time zone is inside a range, the date is not closed and "closed now" is off. Checked only when the order is created. The business time zone is a business setting, `Asia/Jerusalem` in Phase 1; server clock time zone is never used. | Agreed 2026-11-28 (OQ-15) |
| BR-24 | Totals: subtotal = sum of unit price × quantity; total = subtotal + delivery fee. DELIVERY: the zone minimum is compared with the subtotal (without the fee). PICKUP: no minimum and no fee. | Agreed 2026-11-28 |
| BR-25 | The order stores a snapshot of fulfillment details: zone name, delivery fee, estimated delivery time and the address. Later changes or archiving of the zone do not change the order. | Agreed 2026-11-28 |
| BR-26 | Each order has a short sequential order number for the business, shown to customer and staff, separate from the internal id, never reset. | Agreed 2026-11-28 |
| BR-27 | Order creation is idempotent per customer and idempotency key: the same key with the same body returns the original order and creates nothing; the same key with a different body → 422. | Agreed 2026-11-28 |
| BR-28 | A customer can access only own orders. Ownership is checked in the database query; an order of another customer is reported as not found (404), not forbidden. | Agreed 2026-11-28 |
| BR-29 | A new order starts in AWAITING_PAYMENT with payment deadline = creation time + payment window (business setting). After the deadline TR-02 applies. | Agreed 2026-11-09 |
| BR-30 | Delivery zone fields: name 1–100 characters after trimming, unique among non-archived zones (case-insensitive, after trimming); delivery fee 0–1,000,000 agorot (0 = free delivery); minimum order 0–1,000,000 agorot (0 = no minimum); estimated delivery time 1–300 minutes. | Agreed 2026-11-28 (OQ-17) |
| BR-31 | Address fields: street 1–100 characters; house number 1–10 characters (e.g. "12א"); floor/apartment up to 20 characters (optional); courier note up to 200 characters (optional). Required fields are checked after trimming. | Agreed 2026-11-28 (OQ-17) |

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
| Password reset by email ("forgot password") — Phase 2. Known limitation: a customer who forgets the password cannot recover the account in Phase 1. | Agreed 2026-11-28 |
| Customer account deletion — Phase 2. | Agreed 2026-11-28 |
| Changing the account email. | Agreed 2026-11-28 |
| Account lockout after failed logins (rate limiting is used instead). | Agreed 2026-11-28 |
| More than one OWNER, or a UI to create OWNER accounts. | Agreed 2026-11-28 |
| International phone numbers — Phase 2. | Agreed 2026-11-28 (OQ-14) |
| The same email as both CUSTOMER and STAFF (a staff member who orders uses another email). | Agreed 2026-11-28 |
| Scheduled orders (for a later time or day) — Phase 2. Phase 1 orders are "as soon as possible". | Agreed 2026-11-28 |
| Opening-hour ranges that cross midnight (use two ranges on consecutive days). | Agreed 2026-11-28 (OQ-15) |
| Business time zones other than `Asia/Jerusalem`. | Agreed 2026-11-28 |
| A server-side cart. | Agreed 2026-11-28 |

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
| OQ-11 | Must STAFF change a temporary password before working? | Yes (BR-17). | 2026-11-28 |
| OQ-12 | Can OWNER reactivate a deactivated staff account? | Yes (FR-19). | 2026-11-28 |
| OQ-13 | Do password changes end other sessions? | Yes (BR-19). | 2026-11-28 |
| OQ-14 | Phone format? | Israeli numbers, stored as digits (BR-14). | 2026-11-28 |
| OQ-15 | Opening-hour ranges crossing midnight? | Not allowed; two ranges on consecutive days (BR-23). | 2026-11-28 |
| OQ-16 | Concurrent saves of the weekly schedule? | Version, 409 (BR-10). | 2026-11-28 |
| OQ-17 | Zone and address field limits? | BR-30, BR-31. | 2026-11-28 |
