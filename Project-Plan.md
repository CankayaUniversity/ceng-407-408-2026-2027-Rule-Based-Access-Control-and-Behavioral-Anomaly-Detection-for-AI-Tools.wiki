**Rule-Based Access Control and Behavioral Anomaly Detection for AI Tools**  
Çankaya University · Computer Engineering · CENG 407–408 · 2026–2027  
Prepared 24 December 2026

## 1. Project overview

The team will develop a local Model Context Protocol (MCP) prototype that checks whether a tool call is permitted and monitors session behavior. The access policy will determine whether a request may proceed. A separate classifier will flag unusual sessions for review without granting or revoking access.

## 2. Project objectives

- Demonstrate permitted, denied and invalid requests using a local MCP client and server.
- Define behavioral features that have comparable meanings in API and MCP data.
- Evaluate whether a Random Forest trained on API behavior can identify anomalous MCP sessions without retraining.
- Measure access-check overhead and scoring latency separately from classification performance.

## 3. Project Gantt chart

```mermaid
gantt
    title CENG 407 and CENG 408
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    tickInterval 1month
    section CENG 407
    A1 Scope and literature :a1, 2026-10-01, 46d
    A2 Dataset and preprocessing :a2, 2026-11-01, 29d
    A3 Methodology and planning :a3, 2026-11-01, 43d
    A4 API and MCP pilot studies :a4, 2026-12-01, 24d
    A5 Demo development :a5, 2026-12-01, 24d
    A6 Report and Appendix A :a6, 2026-12-01, 25d
    A7 Presentation and exhibition :a7, 2026-12-01, 28d
    section CENG 408
    B1 Desktop Application Integration :b1, 2027-02-01, 59d
    B2 Data and feature definitions :b2, 2027-02-01, 59d
    B3 Model development :b3, 2027-02-01, 59d
    B4 Access rules and logging :b4, 2027-02-01, 59d
    B5 Scoring and latency :b5, 2027-04-01, 61d
    B6 Independent MCP sessions :b6, 2027-04-01, 30d
    B7 Transfer evaluation :b7, 2027-05-01, 31d
    B8 Policy and schema tests :b8, 2027-04-01, 61d
    B9 Final report and defense :b9, 2027-05-01, 61d
```

The fall schedule reconstructs approximate work periods from the roadmap and course milestones. January is reserved as a tentative transition period. Spring dates are estimates pending the CENG 408 calendar. Bar length represents calendar time, not effort or completion.

## 4. Work packages and responsibilities

Team means Başak Akdoğan, Berranur Yüceaktaş, Elvin Peren Demirel and Sena Şimşek. The IDs below match the chart. Fall assignments reflect the team's account of its work. Spring leads are proposed.

### CENG 407 · October–December 2026

| ID | Work package | Period | Responsibility | Scope |
|---|---|---|---|---|
| A1 | Scope and literature | Oct–15 Nov | Team | Define the scope and compare related approaches to authorization and behavioral monitoring. |
| A2 | Dataset and preprocessing | 1–29 Nov | Team | Document labels, missing values, duplicate records and the data split. |
| A3 | Methodology and planning | Nov–13 Dec | Team | Define evaluation criteria, access rules, work packages and the proposed architecture. |
| A4 | API and MCP pilot studies | Dec | Team | Review model behavior, session features and the limits of transferring API models to MCP. |
| A5 | Demo development | Dec | Team | Build the local demonstration. All members review the demo. |
| A6 | Report and Appendix A | 1–25 Dec | Team | Review all seven appendix sections and assemble the report and Wiki pages. |
| A7 | Presentation and exhibition | 1–28 Dec | Team | Prepare English slides, rehearse together and present the prototype. |

### CENG 408 · February–June 2027

| ID | Work package | Period | Proposed lead | Scope |
|---|---|---|---|---|
| B1 | Desktop Application Integration | Feb–Mar | Başak | Connect the interface to the MCP client and distinguish authorization from execution outcomes. |
| B2 | Data and feature definitions | Feb–Mar | Berranur | Define units, aggregation, missing values and session boundaries in a reproducible pipeline. |
| B3 | Model development | Feb–Mar | Elvin | Compare Random Forest with a simple baseline. Freeze the selected pipeline and threshold. |
| B4 | Access rules and logging | Feb–Mar | Sena | Implement default-deny rules, parameter checks and privacy-preserving event logs. |
| B5 | Scoring and latency | Apr–May | Başak | Integrate advisory scoring and measure latency. Verify that scores cannot change access decisions. |
| B6 | Independent MCP sessions | Apr | Berranur | Prepare independently labeled sessions, exclude pilots and verify feature compatibility. |
| B7 | Transfer evaluation | May | Elvin | Evaluate the frozen model on reviewed sessions. Report errors, precision, recall, F1 and uncertainty. |
| B8 | Policy and schema tests | Apr–May | Sena | Automate at least 30 checks and report rule outcomes separately from classifier metrics. |
| B9 | Final report and defense | May–Jun | Team | Reproduce the demo, revise Appendix A and prepare the final report and defense together. |

## 5. CENG 408 — Individual responsibilities

| Member | Technical packages | Peer review |
|---|---|---|
| Başak Akdoğan | B1 and B5 · Integration and performance | B4 and B8 |
| Berranur Yüceaktaş | B2 and B6 · Data preparation and validation | B1 and B5 |
| Elvin Peren Demirel | B3 and B7 · Modeling and evaluation | B2 and B6 |
| Sena Şimşek | B4 and B8 · Policy implementation and testing | B3 and B7 |

Each member will lead two technical packages, review two others and share B9 equally. The team will review workload weekly and redistribute unfinished tasks if the expected effort becomes uneven. B7 will start once the B3 model is frozen and the B6 sessions have passed independent review.

## 6. Risk management

| Risk | Planned response |
|---|---|
| API and MCP features use different units or meanings | Verify definitions before training and exclude incompatible features. |
| Pilot data influence the final evaluation | Exclude exploratory sessions, keep windows from each session together and freeze the threshold before testing. |
| Delays affect live scoring | Demonstrate authorization live and clearly label any offline scoring step. |
| Private information enters shared material | Use synthetic examples and exclude local accounts, raw user logs and credentials. |
| Team workloads diverge | Review outstanding tasks and reassign work before the next milestone. |

## 7. Project management and communication

The team will use a shared task board to record responsibilities, dependencies and review decisions. At each weekly meeting, members will check progress against the schedule and agree on the next deliverables. The team will preserve the approved plan and record subsequent changes with their date, reason and impact.

The team will maintain the plan and its embedded Gantt chart on the Project Plan Wiki page. Technical methods will be documented in Methodology, findings in the evaluation report and changes to proposed techniques in Appendix A, section 3.
