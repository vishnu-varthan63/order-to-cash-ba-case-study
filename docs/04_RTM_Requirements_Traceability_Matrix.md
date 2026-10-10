# Requirements Traceability Matrix (RTM)
**Project:** OmniCart Retail Order-to-Cash (O2C) Process Optimization  
**CSV Companion:** [rtm_matrix.csv](./rtm_matrix.csv) | **Coverage:** 100% (`8/8` BRs, `14/14` FRs, `28/28` User Stories, `32/32` UAT Cases)

---

## 1. End-to-End Traceability Matrix

| BR ID | Business Requirement | FR IDs | User Story IDs | UAT Case IDs | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BR-01** | Real-Time Inventory Reservation & Checkout Validation | `FR-01`, `FR-02` | `US-01` – `US-05` | `UAT-01` – `UAT-06` | Ready for UAT |
| **BR-02** | Automated Order & Credit/Fraud Rule Engine | `FR-03`, `FR-04` | `US-06` – `US-08`, `US-11` | `UAT-07` – `UAT-12` | Ready for UAT |
| **BR-07** | Role-Based Exception Queue & Audit Trail | `FR-05`, `FR-06` | `US-09`, `US-10`, `US-12` | `UAT-13` – `UAT-16` | Ready for UAT |
| **BR-03** | Automated OMS-to-WMS Dispatch & Shortage Handling | `FR-07`, `FR-08` | `US-13` – `US-17` | `UAT-17` – `UAT-21` | Ready for UAT |
| **BR-04** | Automated GST Invoice Generation & Delivery | `FR-09`, `FR-10` | `US-18` – `US-21` | `UAT-22` – `UAT-25` | Ready for UAT |
| **BR-05** | Self-Serve Order Tracking Portal & Cancellation Cutoff | `FR-11`, `FR-12` | `US-22` – `US-25` | `UAT-26` – `UAT-29` | Ready for UAT |
| **BR-06** | Proactive Delay & Queue SLA Alerts | `FR-13` | `US-26` | `UAT-30` – `UAT-31` | Ready for UAT |
| **BR-08** | O2C Operational Audit & Cycle-Time KPI Feed | `FR-14` | `US-27`, `US-28` | `UAT-32` | Ready for UAT |

---

## 2. Coverage & Governance Summary
- **Forward Traceability:** Every Business Requirement (`BR-01` – `BR-08`) decomposes cleanly into Functional Requirements (`FR-01` – `FR-14`), Sprint-ready User Stories (`US-01` – `US-28`), and executable UAT Test Cases (`UAT-01` – `UAT-32`).
- **Backward Traceability:** Zero orphan User Stories or unlinked UAT test cases exist; every test scenario validates an explicit business objective.
- **Change Control:** Any post-baseline scope addition (e.g., Phase 2 automated reverse-logistics pickups) must be logged as a Change Request (`CR`) against `BRD-O2C-2026-01` before sprint grooming.
