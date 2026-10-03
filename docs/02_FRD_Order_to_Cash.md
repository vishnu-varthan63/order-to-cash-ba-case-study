# Functional Requirements Document (FRD)
**Project:** OmniCart Retail Order-to-Cash (O2C) Process Optimization  
**Document ID:** `FRD-O2C-2026-01` | **Parent BRD:** `BRD-O2C-2026-01` | **Version:** 1.0  
**Author:** Vishnuvarthan Senthilkumar (Business Analyst)

---

## 1. Purpose & System Scope
This Functional Requirements Document translates Business Requirements `BR-01` through `BR-08` into concrete system behaviors, business rules, data contracts, and non-functional requirements across OmniCart's **Storefront**, **Order Management System (OMS)**, **Rule & Exception Engine**, **Warehouse Management System (WMS)**, **Billing/GST Service**, and **Customer Tracking Portal**.

---

## 2. Order Lifecycle State Machine (To-Be)
Every order progresses through deterministic, auditable states:

```
CART_CHECKOUT
  └─> STOCK_LOCKED (15-min TTL)
        ├─[Expired / Abandoned]──> LOCK_RELEASED
        └─[Payment Captured]─────> ORDER_CREATED
                                     ├─[Auto-Approved]──> READY_FOR_WMS ──> WMS_QUEUED
                                     └─[Flagged]────────> EXCEPTION_HOLD
                                                            ├─[Approved]──> READY_FOR_WMS
                                                            └─[Rejected]──> CANCELLED_REFUND_INITIATED
WMS_QUEUED ──> PICKING
                 ├─[Shortage]──> SHORTAGE_HOLD (Ops/Customer Resolution)
                 └─[Picked]────> PACKED (Triggers GST Invoice + AWB)
                                   └─> DISPATCHED ──> DELIVERED
```

---

## 3. Functional Requirements (`FR-01` to `FR-14`)

### Module A: Checkout Validation & Inventory Reservation (`BR-01`)
- **`FR-01` — Real-Time Stock Validation & 15-Min Inventory Lock:**  
  At checkout initiation, OMS shall query available-to-promise (ATP) inventory (`on_hand - reserved`). If sufficient, OMS creates a reservation record with a 15-minute TTL. Unpaid locks expire automatically via scheduled worker (`US-01`, `US-02`, `US-05`).
- **`FR-02` — PIN Serviceability & Idempotent Submission Guard:**  
  Checkout shall validate delivery PIN code against active courier lanes before payment (`US-03`) and enforce an `idempotency_key` header on order-submit requests to prevent duplicate charges on double-clicks/retries (`US-04`).

### Module B: Automated Rule Engine & Exception Queue (`BR-02`, `BR-07`)
- **`FR-03` — Automated Prepaid Order Approval:**  
  Orders meeting all standard criteria (Prepaid captured, valid PIN, order value `< ₹25,000`, fraud risk score `< 40`) shall transition to `READY_FOR_WMS` within 5 seconds without human intervention (`US-06`).
- **`FR-04` — Risk Routing, B2B Credit Check & Auto-Refund:**  
  Orders exceeding fraud risk threshold (`>= 40`), high-value COD (`>= ₹10,000`), or B2B orders exceeding `available_credit_limit` shall route to `EXCEPTION_HOLD` (`US-07`, `US-08`). Rejections in the queue shall automatically call the payment gateway refund API (`US-11`).
- **`FR-05` — Role-Based Exception Queue Dashboard:**  
  Ops and Finance analysts shall view a filterable queue sorted by SLA breach countdown, filterable by reason code (`FRAUD_RISK`, `CREDIT_LIMIT`, `HIGH_COD`), payment type, and order value (`US-09`).
- **`FR-06` — Mandatory Decision Remarks & Immutable Audit Log:**  
  Approving or rejecting any exception order requires a non-empty reason code and text remark (`>= 10` characters). Every state transition logs `actor_id`, `timestamp_utc`, `previous_state`, `new_state`, and `remark` into an append-only audit table (`US-10`, `US-12`).

### Module C: OMS-to-WMS Integration & Fulfillment (`BR-03`)
- **`FR-07` — Event-Driven WMS Dispatch & Dead-Letter Retry:**  
  Upon entering `READY_FOR_WMS`, OMS publishes an `order.ready_for_fulfillment` JSON webhook to WMS (`US-13`). Failed deliveries (HTTP non-2xx / timeout) enter a retry queue (`1m`, `5m`, `15m`) and escalate to a dead-letter alert after 3 failures (`US-16`).
- **`FR-08` — Zone Pick-Slips, Physical Shortage Handling & AWB Manifest:**  
  WMS generates zone-sorted barcode pick-slips (`US-14`). If physical bin stock is short, picker flags `SHORTAGE_HOLD`, triggering an automated Ops alert and customer partial-ship/refund option (`US-15`). On pack completion, WMS requests courier AWB and updates tracking (`US-17`).

### Module D: Automated GST Invoicing (`BR-04`)
- **`FR-09` — Sequential GST Invoice Generation & Tax Split:**  
  Triggered by the `order.packed` event, Billing generates a tamper-evident PDF invoice with a gapless financial-year sequence (`INV/FY26-27/000001`). Tax logic checks Seller State vs. Ship-To State: same state applies `CGST + SGST` (50/50 split); interstate applies `IGST` (`US-18`, `US-19`).
- **`FR-10` — Automated Invoice Dispatch & Portal Download:**  
  Generated invoice PDFs are emailed automatically to the customer within 2 minutes of packing (`US-20`) and exposed as a signed download link in the Order Tracking Portal (`US-21`).

### Module E: Tracking Portal, Self-Cancellation & SLA Analytics (`BR-05`, `BR-06`, `BR-08`)
- **`FR-11` — 5-Milestone Order Tracking & Masked PII Guest Lookup:**  
  Customers can track orders across 5 milestones (*Order Placed → Verified → Packed → Shipped → Delivered*) using `Order ID + Registered Phone/Email` with masked address/contact PII (`US-22`, `US-23`).
- **`FR-12` — Pre-Pack Self-Cancellation & Status Notifications:**  
  Customers can self-cancel orders any time prior to `PACKED` status (`US-24`), releasing stock and initiating instant refund. Milestone changes trigger SMS/Email templates (`US-25`).
- **`FR-13` — Automated Queue SLA Breach Alerts:**  
  A background monitor checks every 15 minutes for orders exceeding queue SLAs (`EXCEPTION_HOLD > 2h`, `WMS_QUEUED > 4h`) and posts Slack/Email alerts to Ops supervisors (`US-26`).
- **`FR-14` — Operational SLA Summary & BI Export Feed:**  
  Ops leads can view daily cycle-time metrics by stage and export anonymized stage-timestamp CSV/SQL feeds for Power BI/analytics reporting (`US-27`, `US-28`).

---

## 4. Sample Integration Contract (`order.ready_for_fulfillment`)
```json
{
  "event_id": "evt_982341",
  "event_type": "order.ready_for_fulfillment",
  "timestamp_utc": "2026-11-30T10:15:00Z",
  "order_id": "ORD-2026-10482",
  "idempotency_key": "idem_7731a9c2",
  "priority": "STANDARD",
  "ship_to": { "city": "Chennai", "state": "Tamil Nadu", "pincode": "600001" },
  "items": [
    { "sku": "SKU-EL-402", "qty": 2, "warehouse_zone": "Z-A2" }
  ]
}
```

---

## 5. Non-Functional Requirements (NFRs)
- **Performance:** Checkout stock validation p95 latency `<= 300ms`; rule engine evaluation `<= 5s`.
- **Reliability & Idempotency:** Zero duplicate orders or duplicate GST invoice numbers under concurrent retries.
- **Security & Privacy:** Guest order lookup masks customer phone (`******3385`) and street address; RBAC restricts Exception Queue actions to `FINANCE_ANALYST` and `OPS_LEAD` roles.
- **Auditability:** 100% of state changes, approvals, rejections, and refund triggers retained for 7 years (GST statutory alignment).
