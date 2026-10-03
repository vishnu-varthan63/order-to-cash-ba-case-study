# Business Requirements Document (BRD)
**Project:** OmniCart Retail Order-to-Cash (O2C) Process Optimization  
**Document ID:** `BRD-O2C-2026-01` | **Version:** 1.0 | **Status:** Approved for Functional Design  
**Author:** Vishnuvarthan Senthilkumar (Business Analyst)

---

## 1. Executive Summary
OmniCart is a simulated multi-channel retail platform processing B2C prepaid/COD and B2B wholesale orders across web and mobile storefronts. Rapid order-volume growth exposed severe operational bottlenecks between checkout, payment/fraud verification, warehouse dispatch, and GST invoicing—resulting in an average **Order-to-Cash cycle time of 46.5 hours**, frequent stockouts after payment capture, and high customer-support ticket volume ("Where is my order?").

This BRD defines the business requirements to re-engineer the end-to-end **Order-to-Cash (O2C)** workflow by introducing real-time inventory locking, an automated credit/fraud rule engine, event-driven OMS-to-WMS integration, automated GST invoicing, and a self-serve customer tracking portal. Implementing these requirements reduces simulated total cycle time from **46.5 hours to 30.2 hours (-35.1%)** while eliminating **4 redundant manual approval handoffs**.

---

## 2. Business Problem & As-Is Pain Points
Through stakeholder interviews (Operations, Warehouse, Finance, Customer Support) and workflow audits, five root causes were identified:

1. **No Real-Time Inventory Reservation at Checkout:** Stock was only decremented during manual OMS verification (avg. 4.0h delay), causing overselling on high-velocity SKUs and forced post-payment cancellations.
2. **100% Manual Order & Credit/Fraud Review:** Finance and Operations manually reviewed every high-value, COD, and B2B order via spreadsheets, adding **14.0 hours** of queue latency and **4 redundant handoffs** between Sales Ops, Risk, Finance, and Warehouse Supervisors.
3. **Batch CSV OMS-to-WMS Handoffs:** Orders were exported twice daily via CSV/email to the Warehouse Management System (WMS), introducing **8.0 hours** of dispatch lag and no automated shortage feedback loop.
4. **Manual GST Invoice Preparation:** Accounting teams manually generated invoices post-dispatch, delaying customer delivery of tax documents and risking CGST/SGST vs. IGST classification errors.
5. **Zero Self-Serve Visibility:** Customers lacked milestone tracking or pre-pack self-cancellation, driving avoidable WISMO ("Where Is My Order") support tickets and manual refund requests.

---

## 3. Project Objectives & Success KPIs

| KPI / Metric | As-Is Baseline | To-Be Target | Expected Impact |
| :--- | :---: | :---: | :--- |
| **Total O2C Cycle Time** | 46.5 hours | 30.2 hours | **-35.1% reduction** |
| **Stock & Capture Latency** | 4.0 hours | 0.2 hours | **-95.0% (real-time lock)** |
| **Credit / Fraud Verification** | 14.0 hours | 2.5 hours | **-82.1% (auto-approve standard orders)** |
| **OMS-to-WMS Handoff Delay** | 8.0 hours | 0.3 hours | **-96.3% (event-driven webhook)** |
| **Manual Approval Handoffs** | 4 redundant steps | 0 redundant steps | **100% eliminated** |
| **Oversell / Stockout Cancellations** | High (~6% orders) | < 0.5% | **Near-zero post-payment stockouts** |

---

## 4. Stakeholder Register & RACI Matrix

| Stakeholder Role | Department | Interest / Concern | RACI (BRD/UAT) |
| :--- | :--- | :--- | :---: |
| **Head of Retail Operations** | Operations | Cycle-time reduction, exception SLA adherence | **A** (Accountable) |
| **Business Analyst (Vishnuvarthan)** | Product / BA | Elicitation, BRD/FRD, BPMN, Backlog, UAT coordination | **R** (Responsible) |
| **Engineering & OMS/WMS Lead** | Technology | API feasibility, webhook reliability, idempotency | **C** (Consulted) |
| **Finance & Tax Controller** | Finance | B2B credit limits, automated refunds, GST compliance | **C** (Consulted) |
| **Warehouse Manager** | Fulfillment | Pick-slip accuracy, shortage exception handling | **C** (Consulted) |
| **Customer Support Lead** | CX / Support | Self-serve order tracking, cancellation cutoff | **I / C** |

---

## 5. Scope Definition

### In Scope
- Real-time SKU stock reservation (15-minute TTL) and PIN-code serviceability checks at checkout.
- Automated Order Rule Engine (prepaid auto-approval, COD/fraud risk scoring, B2B credit-limit check).
- Role-based Ops Exception Queue with mandatory audit remarks and automated refund triggers.
- Event-driven OMS-to-WMS dispatch, shortage exception routing, and courier AWB assignment.
- Automated sequential GST invoice generation (CGST/SGST vs. IGST) and email/portal delivery.
- Customer self-serve 5-milestone order tracking portal, pre-pack cancellation, and SLA breach alerts.

### Out of Scope (Phase 1)
- Reverse logistics / automated returns pick-up scheduling (planned for Phase 2).
- Multi-currency international taxation outside Indian GST jurisdiction.
- Warehouse robotics or automated conveyor hardware integration.

---

## 6. Business Requirements (`BR-01` to `BR-08`)

| BR ID | Business Requirement | Business Justification | Mapped FRs |
| :--- | :--- | :--- | :--- |
| **BR-01** | **Real-Time Inventory Reservation & Checkout Validation** | Prevent overselling and duplicate order submissions by locking stock and validating PIN serviceability before payment capture. | `FR-01`, `FR-02` |
| **BR-02** | **Automated Order & Credit/Fraud Rule Engine** | Eliminate manual verification on low-risk prepaid orders while enforcing B2B credit limits and automated refunds on rejections. | `FR-03`, `FR-04` |
| **BR-03** | **Automated OMS-to-WMS Dispatch & Shortage Handling** | Replace twice-daily batch CSVs with real-time event sync, dead-letter retries, and structured physical shortage workflows. | `FR-07`, `FR-08` |
| **BR-04** | **Automated GST Invoice Generation & Delivery** | Ensure 100% GST-compliant sequential invoicing with automatic CGST/SGST vs. IGST tax splits triggered on packing completion. | `FR-09`, `FR-10` |
| **BR-05** | **Self-Serve Order Tracking Portal & Cancellation Cutoff** | Reduce WISMO support tickets by providing real-time 5-milestone tracking, masked PII lookup, and pre-pack self-cancellation. | `FR-11`, `FR-12` |
| **BR-06** | **Proactive Delay & Queue SLA Alerts** | Detect orders stuck in exception or warehouse queues beyond SLA thresholds and trigger automated alerts to Ops leads. | `FR-13` |
| **BR-07** | **Role-Based Exception Queue & Audit Trail** | Give Finance/Ops reviewers a prioritized queue with SLA timers, mandatory decision remarks, and immutable audit logs. | `FR-05`, `FR-06` |
| **BR-08** | **O2C Operational Audit & Cycle-Time KPI Feed** | Provide daily operations summary views and clean CSV/SQL exports for continuous cycle-time and bottleneck monitoring. | `FR-14` |

---

## 7. Gap Analysis Summary (As-Is vs. To-Be)

| Process Stage | As-Is State | Gap Identified | To-Be Resolution |
| :--- | :--- | :--- | :--- |
| **Checkout** | Stock checked asynchronously after payment | Overselling & duplicate orders | Synchronous stock lock (`15m` TTL) + idempotency key |
| **Verification** | Manual review of 100% orders via email/Excel | 14.0h bottleneck & 4 handoffs | Rule engine auto-approves standard orders; flags only exceptions |
| **OMS → WMS** | Twice-daily manual CSV upload | 8.0h lag & silent sync failures | Event webhook push with retry queue & shortage alert |
| **Invoicing** | Manual invoice entry post-dispatch | Tax split errors & delayed delivery | Auto-generated GST PDF on pack event + portal download |
| **Tracking** | Support agent lookup on request | High CX ticket load | Self-serve tracking portal + automated SMS/email alerts |

---

## 8. Risks, Assumptions & Constraints
- **Assumption:** Payment gateway supports instant authorization/capture webhooks and idempotency keys.
- **Risk 1 (WMS Webhook Downtime):** Mitigated via dead-letter queue with exponential retry and Ops alert (`US-16`).
- **Risk 2 (Ghost Inventory Locks):** Mitigated via automatic 15-minute lock expiry releasing unpurchased stock (`US-02`).
- **Constraint:** All tax invoices must follow sequential financial-year numbering under Indian GST compliance rules.

---

## 9. Cost-Benefit & Sign-Off
By shifting manual verification from 100% of orders to exception-only review (~12–15% of volume) and automating OMS-to-WMS handoffs, Operations saves an estimated **16.3 hours per order cycle** across fulfillment queues while cutting support escalations.

| Approver Role | Name | Sign-Off Status |
| :--- | :--- | :--- |
| Business Analyst | Vishnuvarthan Senthilkumar | Submitted |
| Operations Sponsor | Retail Ops Lead (Simulated) | Approved for FRD & Backlog |
