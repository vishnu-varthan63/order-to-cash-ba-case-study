# Agile Product Backlog & User Stories (Jira-Ready)
**Project:** OmniCart Retail Order-to-Cash (O2C) Process Optimization  
**CSV Companion:** [backlog_jira_import.csv](./backlog_jira_import.csv)  
**Total Epics:** 5 | **Total User Stories:** 28 (`US-01` – `US-28`) | **Total Story Points:** 102

---

## Backlog Summary by Epic
| Epic | Linked FRs | Stories | Total Points |
| :--- | :--- | :--- | :---: |
| **Epic 1:** Checkout Validation & Real-Time Inventory Lock | `FR-01`, `FR-02` | `US-01` – `US-05` | 16 |
| **Epic 2:** Automated Rule Engine & Exception Queue | `FR-03` – `FR-06` | `US-06` – `US-12` | 29 |
| **Epic 3:** OMS-to-WMS Sync & Warehouse Fulfillment | `FR-07`, `FR-08` | `US-13` – `US-17` | 19 |
| **Epic 4:** Automated GST Invoicing | `FR-09`, `FR-10` | `US-18` – `US-21` | 12 |
| **Epic 5:** Order Tracking Portal, Self-Cancellation & SLA Alerts | `FR-11` – `FR-14` | `US-22` – `US-28` | 26 |

---

## Epic 1: Checkout Validation & Real-Time Inventory Lock (`FR-01`, `FR-02`)

### `US-01` | Real-Time SKU Stock Validation at Checkout *(5 pts | Must Have)*
**As a** shopper, **I want** the system to verify and reserve available SKU stock when I enter checkout, **so that** my order is not cancelled later due to overselling.
- **Given** a shopper clicks "Proceed to Checkout" with 2 units of `SKU-A` and ATP stock is `>= 2`
- **When** the OMS reservation API executes
- **Then** 2 units are atomically moved from `available` to `reserved` for 15 minutes and checkout proceeds to payment; if ATP `< 2`, an out-of-stock prompt blocks payment.

### `US-02` | Automatic 15-Minute Inventory Lock Expiry *(3 pts | Must Have)*
**As a** Retail Ops Lead, **I want** unpaid checkout inventory locks to expire after 15 minutes, **so that** abandoned carts do not block legitimate buyers.
- **Given** an inventory reservation has `status = ACTIVE` and `expires_at < NOW()` without payment capture
- **When** the background lock-release job runs (every 60s)
- **Then** the reservation status changes to `EXPIRED` and the reserved quantity is returned to ATP stock.

### `US-03` | Serviceable PIN Code Verification *(3 pts | Must Have)*
**As a** shopper, **I want** immediate feedback on whether my delivery PIN code is serviceable before paying, **so that** I don't pay for an undeliverable order.
- **Given** a shopper enters a 6-digit PIN code at checkout
- **When** the PIN is checked against the active courier lane table
- **Then** unserviceable PINs disable the "Pay Now" CTA and display a clear non-serviceable message.

### `US-04` | Duplicate Checkout Submission Guard (Idempotency) *(3 pts | Must Have)*
**As a** customer, **I want** repeated clicks or network retries during payment not to create duplicate orders, **so that** I am never charged twice.
- **Given** a checkout session generates a unique `idempotency_key`
- **When** two identical order-creation requests arrive with the same `idempotency_key`
- **Then** the second request returns the existing `order_id` without creating a new order or second charge.

### `US-05` | Dynamic Cart Price & Stock Refresh *(2 pts | Should Have)*
**As a** shopper, **I want** my cart to refresh latest stock and pricing right before reservation, **so that** stale browser tabs don't cause checkout errors.
- **Given** a cart has been idle for `> 10` minutes
- **When** the shopper clicks "Proceed to Checkout"
- **Then** cart prices and stock are re-fetched and any price/stock delta is highlighted prior to payment.

---

## Epic 2: Automated Rule Engine & Exception Queue (`FR-03` – `FR-06`)

### `US-06` | Auto-Approve Standard Prepaid Orders *(5 pts | Must Have)*
**As an** Operations Manager, **I want** low-risk prepaid orders to be auto-approved immediately, **so that** Ops teams stop wasting time manually checking normal orders.
- **Given** a captured prepaid order has valid PIN, value `< ₹25,000`, and fraud score `< 40`
- **When** the Rule Engine evaluates the order
- **Then** the order moves directly to `READY_FOR_WMS` within 5 seconds with zero human intervention.

### `US-07` | High-Risk Order Routing to Exception Queue *(5 pts | Must Have)*
**As a** Risk Analyst, **I want** high-risk fraud or high-value COD orders routed automatically to an Exception Queue, **so that** manual review focuses only on risky transactions.
- **Given** an order has fraud score `>= 40` OR COD value `>= ₹10,000`
- **When** the Rule Engine evaluates the order
- **Then** status is set to `EXCEPTION_HOLD` with `reason_code` (`FRAUD_RISK` or `HIGH_COD`) and appears in the Exception Queue.

### `US-08` | B2B Credit Limit Validation *(5 pts | Must Have)*
**As a** Finance Controller, **I want** B2B credit-term orders validated automatically against remaining account credit, **so that** over-limit orders are held before dispatch.
- **Given** a B2B customer places a Net-30 order of `₹1,20,000` and remaining credit is `₹80,000`
- **When** the credit check runs
- **Then** the order routes to `EXCEPTION_HOLD` with `reason_code = CREDIT_LIMIT` and notifies Finance.

### `US-09` | Exception Queue Dashboard Filters & SLA Sorting *(3 pts | Must Have)*
**As an** Ops Reviewer, **I want** the Exception Queue sorted by SLA urgency with reason/payment filters, **so that** near-breach orders are reviewed first.
- **Given** an authenticated reviewer opens the Exception Queue
- **When** applying filters (`reason_code`, `payment_mode`)
- **Then** matching `EXCEPTION_HOLD` orders render sorted by shortest remaining SLA time first.

### `US-10` | Mandatory Remark on Exception Approve / Reject *(3 pts | Must Have)*
**As an** Audit Lead, **I want** reviewers to enter a mandatory reason and remark before approving or rejecting an exception, **so that** every override is accountable.
- **Given** a reviewer clicks "Approve" or "Reject" on an exception order
- **When** the remark field has `< 10` characters
- **Then** submission is blocked with a validation prompt until a valid remark is provided.

### `US-11` | Automated Refund Trigger on Exception Rejection *(5 pts | Must Have)*
**As a** Finance Lead, **I want** rejecting a prepaid exception order to automatically trigger a gateway refund, **so that** refunds are never forgotten in spreadsheets.
- **Given** an Ops/Finance reviewer rejects a prepaid order in `EXCEPTION_HOLD`
- **When** rejection is confirmed
- **Then** order transitions to `CANCELLED_REFUND_INITIATED`, stock lock releases, and the refund API call is logged.

### `US-12` | Immutable Order Audit Trail Log *(3 pts | Could Have)*
**As a** Compliance Officer, **I want** an uneditable log of every order status transition and manual decision, **so that** internal audits have full traceability.
- **Given** any automated rule or user action updates an order state
- **When** the state change commits
- **Then** an append-only audit entry records `actor_id`, `timestamp_utc`, `old_state`, `new_state`, and `remark`.

---

## Epic 3: OMS-to-WMS Sync & Warehouse Fulfillment (`FR-07`, `FR-08`)

### `US-13` | Event-Driven Order Push to Warehouse Pick Queue *(5 pts | Must Have)*
**As a** Warehouse Supervisor, **I want** approved orders pushed instantly to WMS via webhook, **so that** we eliminate 8-hour batch CSV delays.
- **Given** an order transitions to `READY_FOR_WMS`
- **When** OMS emits `order.ready_for_fulfillment`
- **Then** WMS ingests the order within 30 seconds and transitions status to `WMS_QUEUED`.

### `US-14` | Zone-Wise Barcode Pick-Slip Generation *(3 pts | Should Have)*
**As a** warehouse picker, **I want** pick-slips sorted by aisle/zone with scannable SKU barcodes, **so that** picking speed improves and wrong-item picks drop.
- **Given** a batch of `WMS_QUEUED` orders is released for picking
- **When** pick-slips are generated
- **Then** line items are grouped by `warehouse_zone` and printed with SKU barcodes.

### `US-15` | Physical Stock Shortage Exception Handling *(5 pts | Must Have)*
**As a** Warehouse Manager, **I want** pickers to flag physical bin shortages directly in WMS, **so that** Ops can resolve partial fulfillment or refund immediately.
- **Given** a picker encounters fewer physical units than ordered
- **When** the picker submits a `SHORTAGE_HOLD` scan
- **Then** OMS updates status to `SHORTAGE_HOLD` and alerts Ops with affected SKU and short quantity.

### `US-16` | Dead-Letter Retry for Failed OMS-to-WMS Webhooks *(3 pts | Must Have)*
**As a** Tech Lead, **I want** failed WMS webhook deliveries retried automatically and escalated if still failing, **so that** no approved order is silently dropped.
- **Given** WMS returns HTTP 500 or times out on webhook delivery
- **When** 3 exponential retries (`1m`, `5m`, `15m`) fail
- **Then** the payload moves to the Dead-Letter Queue and triggers an Ops/Tech alert.

### `US-17` | Courier Manifest & AWB Assignment on Pack *(3 pts | Must Have)*
**As a** Dispatch Coordinator, **I want** packing completion to automatically fetch a courier AWB tracking number, **so that** shipping labels print immediately.
- **Given** all items in an order are scanned and marked `PACKED`
- **When** the pack event fires
- **Then** WMS retrieves an AWB from the assigned courier partner and attaches it to the order record.

---

## Epic 4: Automated GST Invoicing (`FR-09`, `FR-10`)

### `US-18` | Sequential GST Invoice Generation on Pack Event *(5 pts | Must Have)*
**As a** Tax Controller, **I want** a sequential GST invoice PDF generated automatically upon packing, **so that** invoicing is 100% compliant and requires zero manual entry.
- **Given** an order fires `order.packed`
- **When** the Billing service runs
- **Then** a unique gapless invoice number (`INV/FY26-27/XXXXXX`) and PDF are generated and linked to the order.

### `US-19` | Automated CGST/SGST vs. IGST Tax Split *(3 pts | Must Have)*
**As a** Finance Analyst, **I want** tax components split automatically based on Seller State vs. Ship-To State, **so that** GST filings contain zero manual tax-split errors.
- **Given** an order has Seller State = `Tamil Nadu`
- **When** Ship-To State is `Tamil Nadu` (intrastate) vs. `Karnataka` (interstate)
- **Then** intrastate applies `CGST (50%) + SGST (50%)`, while interstate applies `IGST (100%)`.

### `US-20` | Automated Invoice Email Dispatch *(2 pts | Should Have)*
**As a** customer, **I want** my GST invoice emailed automatically when my order is packed, **so that** I don't have to contact support for tax receipts.
- **Given** an invoice PDF is successfully generated
- **When** generation completes
- **Then** an email with the PDF attachment is dispatched to the registered email within 2 minutes.

### `US-21` | Self-Serve Invoice PDF Download *(2 pts | Should Have)*
**As a** customer, **I want** to download my GST invoice directly from the order tracking page, **so that** I can retrieve copies anytime.
- **Given** an order has reached `PACKED` or later
- **When** the customer clicks "Download GST Invoice" in the tracking portal
- **Then** the signed invoice PDF downloads immediately.

---

## Epic 5: Order Tracking Portal, Self-Cancellation & SLA Alerts (`FR-11` – `FR-14`)

### `US-22` | Five-Milestone Visual Order Timeline *(5 pts | Must Have)*
**As a** customer, **I want** a clear visual timeline showing Order Placed, Verified, Packed, Shipped, and Delivered, **so that** I know exactly where my order stands.
- **Given** a customer views a valid order on the tracking portal
- **When** the page loads
- **Then** completed milestones display timestamps, the current milestone is highlighted, and AWB/courier details appear once shipped.

### `US-23` | Guest Order Lookup with Masked PII *(3 pts | Must Have)*
**As a** Security Lead, **I want** guest order tracking to mask sensitive phone and address fields, **so that** customer PII is protected.
- **Given** a user searches by `Order ID + Registered Phone/Email`
- **When** the order details render
- **Then** phone renders masked (`******3385`) and street address shows only city/PIN unless authenticated.

### `US-24` | Self-Serve Cancellation Before Packing Cutoff *(5 pts | Must Have)*
**As a** customer, **I want** to cancel my order directly in the portal before it is packed, **so that** I don't have to call support.
- **Given** an order is in `ORDER_CREATED`, `EXCEPTION_HOLD`, or `WMS_QUEUED` (not yet `PACKED`)
- **When** the customer clicks "Cancel Order" and confirms
- **Then** the order cancels immediately, stock returns to ATP, and prepaid refund is initiated; once `PACKED`, the Cancel button is disabled with a tooltip.

### `US-25` | Automated Status Notifications (Email/SMS) *(3 pts | Should Have)*
**As a** customer, **I want** proactive SMS/email updates when my order is verified, packed, or shipped, **so that** I stay informed without checking manually.
- **Given** an order hits `READY_FOR_WMS`, `PACKED`, or `DISPATCHED`
- **When** the event fires
- **Then** the customer receives a templated alert containing order ID and tracking link.

### `US-26` | Automated Queue SLA Breach Detection *(5 pts | Should Have)*
**As an** Operations Lead, **I want** automated alerts whenever orders exceed `EXCEPTION_HOLD` (2h) or `WMS_QUEUED` (4h) SLAs, **so that** bottlenecks are cleared before customer delays occur.
- **Given** an order remains in `EXCEPTION_HOLD > 2h` or `WMS_QUEUED > 4h`
- **When** the 15-minute SLA monitor runs
- **Then** an escalation alert listing order IDs and breach duration is sent to Ops supervisors.

### `US-27` | Operations SLA & Bottleneck Summary View *(3 pts | Could Have)*
**As an** Operations Head, **I want** a daily view of average hours spent per O2C stage, **so that** I can track adherence against our `30.2h` To-Be target.
- **Given** orders complete lifecycle stages
- **When** the Ops SLA summary refreshes
- **Then** average stage cycle times and breach counts display by date range and payment type.

### `US-28` | BI Analytics CSV / SQL Export Feed *(2 pts | Could Have)*
**As a** Business/Data Analyst, **I want** clean anonymized stage-timestamp exports, **so that** I can run Power BI and SQL bottleneck deep dives.
- **Given** an authorized analyst triggers the daily O2C export
- **When** the export finishes
- **Then** a CSV/SQL view with `order_id`, stage timestamps, `reason_code`, and `total_cycle_hours` (with PII stripped) is generated.
