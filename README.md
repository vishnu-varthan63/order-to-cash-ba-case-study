# Retail Order-to-Cash (O2C) Process Optimization & BRD Case Study

**Role:** Business Analyst | **Domain:** E-Commerce & Omni-Channel Retail Operations  
**Tools & Frameworks:** BRD / FRD, BPMN 2.0 (Draw.io), Agile User Stories (Jira CSV), Gherkin Acceptance Criteria, Requirements Traceability Matrix (RTM), UAT Test Cases, Interactive HTML Wireframe

---

## 1. Business Problem
OmniCart, a simulated multi-channel B2C/B2B retail platform, suffered from an **average Order-to-Cash (O2C) turnaround time of 46.5 hours**, ~6% post-payment stockout cancellations, manual GST tax-split errors, and heavy WISMO (*"Where Is My Order?"*) customer support tickets.

Root-cause investigation revealed **4 redundant manual approval handoffs**, twice-daily batch CSV exports from OMS to WMS (8.0h lag), and manual review of 100% of orders rather than exception-based routing.

---

## 2. Solution & Impact Summary

![OmniCart Order-to-Cash Turnaround Comparison](./diagrams/process_turnaround_comparison.png)

| Metric | As-Is | To-Be | Impact |
| :--- | :---: | :---: | :--- |
| **Total O2C Cycle Time** | 46.5 hrs | 30.2 hrs | **-35.1% reduction** |
| **Stock & Capture Lag** | 4.0 hrs | 0.2 hrs | Real-time 15-min ATP inventory lock |
| **Credit / Fraud Verification** | 14.0 hrs | 2.5 hrs | Automated rule engine; exception-only review |
| **OMS → WMS Handoff** | 8.0 hrs | 0.3 hrs | Event-driven webhook + dead-letter retry |
| **Manual Approval Handoffs** | 4 steps | 0 steps | **100% eliminated** |

---

## 3. Repository Structure & Deliverables

| Artifact | Description | Link |
| :--- | :--- | :--- |
| **Business Requirements Document (BRD)** | Executive summary, stakeholder RACI, scope, gap analysis, `BR-01`–`BR-08` | [01_BRD_Order_to_Cash.md](./docs/01_BRD_Order_to_Cash.md) |
| **Functional Requirements Document (FRD)** | Order state machine, `FR-01`–`FR-14`, webhook JSON contract, NFRs | [02_FRD_Order_to_Cash.md](./docs/02_FRD_Order_to_Cash.md) |
| **Agile Backlog & User Stories** | 5 Epics, 28 Jira-ready User Stories (`US-01`–`US-28`) with Gherkin AC | [03_User_Stories_Jira_Backlog.md](./docs/03_User_Stories_Jira_Backlog.md) |
| **Jira Import CSV** | Ready-to-import CSV for Jira backlog creation | [backlog_jira_import.csv](./docs/backlog_jira_import.csv) |
| **Requirements Traceability Matrix** | End-to-end mapping `BR -> FR -> US -> UAT` (100% coverage) | [04_RTM_Requirements_Traceability_Matrix.md](./docs/04_RTM_Requirements_Traceability_Matrix.md) & [rtm_matrix.csv](./docs/rtm_matrix.csv) |
| **UAT Test Scenarios & Checklist** | 32 executable UAT cases (`UAT-01`–`UAT-32`), defect severity & sign-off | [05_UAT_Test_Scenarios_and_Checklist.md](./docs/05_UAT_Test_Scenarios_and_Checklist.md) |
| **BPMN Process Diagrams** | As-Is vs. To-Be Mermaid flows & editable Draw.io BPMN 2.0 XML | [as_is_vs_to_be_bpmn.md](./diagrams/as_is_vs_to_be_bpmn.md) & [order_to_cash_bpmn.drawio](./diagrams/order_to_cash_bpmn.drawio) |
| **Interactive Wireframe Prototype** | Dual-tab HTML prototype: 5-Milestone Tracking Portal + Ops Exception Queue | [order_tracking_wireframe.html](./wireframes/order_tracking_wireframe.html) |

---

## 4. Key BA Skills Demonstrated
- **Requirement Elicitation & Gap Analysis:** Diagnosed process bottlenecks across Sales Ops, Risk, Finance, and Warehouse teams.
- **Process Modeling (BPMN 2.0):** Designed swimlane As-Is and To-Be flows eliminating 4 manual handoffs.
- **Agile & Technical Specs:** Wrote 28 sprint-ready User Stories with `Given-When-Then` acceptance criteria, idempotency rules, webhook retry SLAs, and GST tax-split logic.
- **UAT & Governance:** Built full forward/backward traceability (`RTM`) and 32 UAT scenarios covering critical financial and compliance edge cases.
