# User Acceptance Testing (UAT) Test Scenarios & Sign-Off Checklist
**Project:** OmniCart Retail Order-to-Cash (O2C) Process Optimization  
**Traceability Link:** [04_RTM_Requirements_Traceability_Matrix.md](./04_RTM_Requirements_Traceability_Matrix.md)  
**Total Test Cases:** 32 (`UAT-01` – `UAT-32`) | **Target Pass Criteria:** 100% Critical/High Pass, 0 Open P1/P2 Defects

---

## 1. Test Scenarios by Business Module

### Module A: Checkout Validation & Inventory Lock (`BR-01` | `UAT-01` – `UAT-06`)
| UAT ID | Story | Test Scenario | Expected Result | Priority |
| :--- | :--- | :--- | :--- | :---: |
| **UAT-01** | `US-01` | Checkout with sufficient ATP stock (`qty = 2`, `ATP = 5`) | 2 units locked for 15 min; `ATP` drops to 3 | High |
| **UAT-02** | `US-01` | Checkout when requested `qty > ATP` | Payment blocked; clear "Out of Stock" alert shown | High |
| **UAT-03** | `US-02` | Wait 15 min on unpaid lock and run expiry job | Lock expires; 2 units restored to `ATP` | High |
| **UAT-04** | `US-03` | Enter unserviceable PIN code (`999999`) at checkout | "Pay Now" disabled; non-serviceable message displayed | High |
| **UAT-05** | `US-04` | Submit duplicate checkout request with same `idempotency_key` | Single `order_id` returned; zero duplicate charge | Critical |
| **UAT-06** | `US-05` | Idle cart > 10 min where SKU price changed before checkout | Updated price/stock banner displayed before payment | Medium |

### Module B: Rule Engine, Exception Queue & Audit (`BR-02`, `BR-07` | `UAT-07` – `UAT-16`)
| UAT ID | Story | Test Scenario | Expected Result | Priority |
| :--- | :--- | :--- | :--- | :---: |
| **UAT-07** | `US-06` | Standard prepaid order (`₹4,500`, fraud score `12`, valid PIN) | Auto-approved to `READY_FOR_WMS` in `<= 5s` | Critical |
| **UAT-08** | `US-07` | High-risk prepaid order (fraud score `65`) | Routed to `EXCEPTION_HOLD` (`FRAUD_RISK`) | High |
| **UAT-09** | `US-07` | High-value COD order (`₹12,500 >= ₹10,000`) | Routed to `EXCEPTION_HOLD` (`HIGH_COD`) | High |
| **UAT-10** | `US-08` | B2B order exceeding available account credit limit | Routed to `EXCEPTION_HOLD` (`CREDIT_LIMIT`) | High |
| **UAT-11** | `US-11` | Reject prepaid order from Exception Queue | Status `CANCELLED_REFUND_INITIATED`; refund API called & stock released | Critical |
| **UAT-12** | `US-11` | Reject COD order from Exception Queue | Order cancelled & stock released; no gateway refund call made | Medium |
| **UAT-13** | `US-09` | Filter Exception Queue by `FRAUD_RISK` & verify sort order | Only `FRAUD_RISK` orders shown, sorted by shortest SLA first | Medium |
| **UAT-14** | `US-10` | Attempt approve/reject with empty or `< 10` char remark | Action blocked with validation message | High |
| **UAT-15** | `US-10` | Approve exception with valid `>= 10` char remark | Order moves to `READY_FOR_WMS` and webhook queues | High |
| **UAT-16** | `US-12` | Inspect audit trail after multi-step exception approval | Immutable log shows `actor_id`, UTC timestamp, old/new states, remark | Medium |

### Module C: OMS-to-WMS Fulfillment (`BR-03` | `UAT-17` – `UAT-21`)
| UAT ID | Story | Test Scenario | Expected Result | Priority |
| :--- | :--- | :--- | :--- | :---: |
| **UAT-17** | `US-13` | Auto-approved order triggers OMS-to-WMS webhook | Order appears in WMS pick queue (`WMS_QUEUED`) within 30s | Critical |
| **UAT-18** | `US-14` | Generate pick-slip for multi-zone 4-item order | Items sorted by `warehouse_zone` with scannable SKU barcodes | Medium |
| **UAT-19** | `US-15` | Picker scans physical bin shortage (`ordered 3, found 1`) | Status updates to `SHORTAGE_HOLD`; Ops alert triggered | High |
| **UAT-20** | `US-16` | Simulate WMS HTTP 500 across 3 retry attempts | Exponential retries fire; payload enters DLQ + alert sent | High |
| **UAT-21** | `US-17` | Complete packing scan for all order items | Courier AWB generated and attached to order record | High |

### Module D: Automated GST Invoicing (`BR-04` | `UAT-22` – `UAT-25`)
| UAT ID | Story | Test Scenario | Expected Result | Priority |
| :--- | :--- | :--- | :--- | :---: |
| **UAT-22** | `US-18` | Trigger `order.packed` on 5 consecutive orders | Gapless sequential invoice numbers (`...001` to `...005`) | Critical |
| **UAT-23** | `US-19` | Intrastate shipment (`Tamil Nadu -> Tamil Nadu`) | Invoice splits tax 50/50 into `CGST` + `SGST` | Critical |
| **UAT-24** | `US-19` | Interstate shipment (`Tamil Nadu -> Karnataka`) | Invoice applies 100% `IGST` | Critical |
| **UAT-25** | `US-20`, `US-21` | Check email inbox & tracking portal post-pack | Invoice PDF emailed within 2m & downloadable on portal | High |

### Module E: Tracking Portal, Self-Cancellation & SLA Alerts (`BR-05`, `BR-06`, `BR-08` | `UAT-26` – `UAT-32`)
| UAT ID | Story | Test Scenario | Expected Result | Priority |
| :--- | :--- | :--- | :--- | :---: |
| **UAT-26** | `US-22` | Open tracking portal for `DISPATCHED` order | 5-milestone bar shows Placed, Verified, Packed, Shipped + AWB | High |
| **UAT-27** | `US-23` | Guest lookup using `Order ID + Phone` | Phone displays masked (`******3385`); street address masked | High |
| **UAT-28** | `US-24` | Self-cancel order while status is `WMS_QUEUED` | Order cancelled, stock restored, prepaid refund triggered | Critical |
| **UAT-29** | `US-24` | Attempt self-cancel after status reaches `PACKED` | Cancel button disabled with "Already packed" explanation | High |
| **UAT-30** | `US-26` | Hold test order in `EXCEPTION_HOLD` for `> 2 hours` | 15-min SLA monitor sends breach alert to Ops channel | Medium |
| **UAT-31** | `US-25`, `US-26` | Hold test order in `WMS_QUEUED > 4 hours` & transition states | Queue SLA alert fires; customer SMS/email notifications sent | Medium |
| **UAT-32** | `US-27`, `US-28` | View Ops SLA summary & export daily BI CSV feed | Stage cycle hours match timestamps; exported CSV has zero PII | Medium |

---

## 2. Defect Triage Severity Matrix
- **P1 (Blocker):** Data loss, duplicate charges, wrong GST tax split, broken OMS→WMS sync. *(Must fix before Go-Live)*
- **P2 (Major):** SLA alert failure, missing audit remark check, broken PDF link. *(Must fix before Go-Live)*
- **P3 (Minor):** UI alignment, non-blocking tooltip wording. *(Can ship with sprint backlog ticket)*

## 3. UAT Business Sign-Off Checklist
- [x] 100% of `BR-01` – `BR-08` covered by `UAT-01` – `UAT-32`
- [ ] All Critical/High UAT scenarios executed and passed in Staging
- [ ] Zero open P1/P2 defects in Defect Triage Log
- [ ] Finance sign-off on GST invoice numbering & tax-split sample PDFs
- [ ] Operations Lead sign-off on Exception Queue SOP & SLA alert thresholds
