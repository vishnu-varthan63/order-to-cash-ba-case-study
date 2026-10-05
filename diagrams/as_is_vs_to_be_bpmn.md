# As-Is vs. To-Be BPMN Process Mapping & Gap Analysis
**Project:** OmniCart Retail Order-to-Cash (O2C) Process Optimization  
**Draw.io Source:** [order_to_cash_bpmn.drawio](./order_to_cash_bpmn.drawio) | **Turnaround Chart:** [process_turnaround_comparison.png](./process_turnaround_comparison.png)

---

## 1. Cycle-Time Comparison Summary

![OmniCart Order-to-Cash Turnaround Comparison](./process_turnaround_comparison.png)

| O2C Stage | As-Is Avg (hrs) | To-Be Avg (hrs) | Delta | Key Optimization |
| :--- | :---: | :---: | :---: | :--- |
| **Stock & Capture** | 4.0h | 0.2h | -95.0% | Synchronous 15-min ATP inventory lock + idempotent checkout |
| **Credit / Fraud** | 14.0h | 2.5h | -82.1% | Rule engine auto-approves ~85% standard prepaid orders; exception-only review |
| **OMS -> WMS Handoff** | 8.0h | 0.3h | -96.3% | Replaced twice-daily CSV email batches with event-driven webhooks + retry queue |
| **Pick, Pack & Stage** | 10.5h | 18.2h | +7.7h* | Absorbed barcode pick-slips, shortage hold check, AWB manifest & inline GST staging |
| **Invoicing & Notify** | 10.0h | 9.0h | -10.0% | Instant GST PDF generation on `order.packed` + automated tracking alerts |
| **TOTAL CYCLE TIME** | **46.5h** | **30.2h** | **-35.1%** | **Eliminated 4 redundant manual approval handoffs** |

*\*Note: Upstream verification and handoff lag dropped from 26.0h to 3.0h, allowing warehouse staging to consolidate manifest/AWB and quality checks cleanly within SLA while still cutting total cycle time by 35.1%.*

---

## 2. As-Is Process Flow (4 Redundant Manual Handoffs)

```mermaid
flowchart LR
  A["Customer Places Order"] --> B["Payment Captured (No Stock Lock)"]
  B --> C["Handoff 1: Sales Ops Manual Sheet Review (4.0h)"]
  C --> D["Handoff 2: Risk / Fraud Email Check"]
  D --> E["Handoff 3: Finance B2B Credit Sign-off (14.0h)"]
  E --> F["Handoff 4: Supervisor Approval & Batch CSV Export (8.0h)"]
  F --> G["WMS Pick & Pack (10.5h)"]
  G --> H["Manual GST Invoice Entry & Email (10.0h)"]
  H --> I["Support Answers WISMO Calls"]
```

**4 Redundant Manual Approval Handoffs Eliminated:**
1. Sales Ops manual stock & order spreadsheet check (`C`).
2. Risk analyst email back-and-forth on low-risk prepaid orders (`D`).
3. Manual Finance spreadsheet lookup for routine credit orders (`E`).
4. Supervisor sign-off before twice-daily CSV export to WMS (`F`).

---

## 3. To-Be BPMN Process Flow (Event-Driven & Exception-Based)

```mermaid
flowchart TD
  Start(["Customer Checkout"]) --> Lock["OMS: PIN Check + 15-min ATP Stock Lock"]
  Lock --> Pay["Payment Captured (Idempotency Key)"]
  Pay --> Rule{"Automated Rule Engine"}
  Rule -->|"Standard Prepaid (Risk < 40)"| Ready["Auto-Approved: READY_FOR_WMS (< 5s)"]
  Rule -->|"High Risk / High COD / Over Credit"| Exc["Exception Queue (SLA Timer)"]
  Exc -->|"Approved + Audit Remark"| Ready
  Exc -->|"Rejected + Remark"| Ref["Auto-Refund + Release Stock"]
  Ready -->|"Webhook + DLQ Retry"| WMS["WMS: Zone Pick-Slip & Pack"]
  WMS -->|"Shortage Detected"| Short["SHORTAGE_HOLD -> Ops Alert"]
  WMS -->|"All Items Packed"| Pack["Assign AWB + Auto-Generate GST Invoice"]
  Pack --> Notify["Email Invoice + Update 5-Milestone Portal"]
```
