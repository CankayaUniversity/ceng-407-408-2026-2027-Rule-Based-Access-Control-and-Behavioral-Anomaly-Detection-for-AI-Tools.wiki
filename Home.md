<p align="center">
  <img src="https://github.com/user-attachments/assets/b6aee26d-0f64-473f-8148-291f66a4b311" width="100%" alt="Project Banner">
</p>
<p align="center">
  <strong>Project Team</strong><br>
  Başak Akdoğan · Sena Şimşek · Elvin Peren Demirel · Berranur Yüceaktaş
</p>
<p align="center">
  <strong>Supervisor</strong> · Arda Sezen<br>
  Çankaya University · Department of Computer Engineering<br>
  CENG 407–408 Senior Project · 2026–2027
</p>

## Project Aim

Our project investigates two questions about how AI applications use tools through the Model Context Protocol (MCP).

| Can this tool call proceed? | Is the session unusual? |
|---|---|
| A local MCP server will check each request against a configurable allowlist and validate its arguments before execution. | A Random Forest classifier will analyze patterns across calls and flag unusual sessions for review. |

An agent can make a series of valid requests at an unusual rate. **Only the access rules determine whether a tool runs.** The classifier cannot grant or revoke access.
## Introduction & Problem Statement

AI applications increasingly rely on external tools to perform operations such as reading files, processing data and executing calculations. The Model Context Protocol (MCP) provides a standardized way for AI applications to interact with these tools.

However, an individually authorized request may still be part of an unusual sequence of operations. For example, an AI agent may repeatedly access a permitted file within a short period. Traditional rule-based access control can verify individual requests but may overlook unusual behavioral patterns across a session.

This creates a need to examine both individual access decisions and session-level behavior while maintaining a clear separation between authorization and anomaly detection.

## Project Aim

The project aims to investigate how rule-based access control and machine learning-based behavioral analysis can complement each other in MCP environments.

| Can this tool call proceed? | Is the session unusual? |
|---|---|
| A local MCP server checks each request against a configurable allowlist and validates its arguments before execution. | A Random Forest classifier is evaluated using behavioral features such as call frequency, timing and tool diversity. |

**Only the access rules determine whether a tool runs.** Behavioral predictions remain advisory and cannot grant or revoke access.

## Research Questions

- **RQ1:** How can rule-based access control be used to enforce tool permissions and validate input parameters in MCP environments?

- **RQ2:** To what extent can behavioral patterns learned from API activity data be transferred to MCP tool sessions?

- **RQ3:** What limitations arise from differences between API activity data and MCP session behavior when applying a trained anomaly detection model?

## Project Significance

The project addresses the limitations of evaluating AI tool requests individually by investigating behavioral patterns across multiple interactions.

It also explores the feasibility and limitations of transferring an API-trained machine learning model to MCP environments without retraining, providing a foundation for further experimental evaluation.

## Explore the Wiki

### [Literature & Related Work](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Rule-Based-Access-Control-and-Behavioral-Anomaly-Detection-for-AI-Tools/wiki/Literature-&-Related-Work)

Start with the distinction between authorization and anomaly detection, then compare four studies on MCP security, API behavior, and model generalization.


### [Datasets & Preprocessing](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Rule-Based-Access-Control-and-Behavioral-Anomaly-Detection-for-AI-Tools/wiki/Datasets&Preprocessing)

Review the API data, label definitions, and preparation steps for session analysis.

### [Project Plan](Project-Plan)

The project timeline, work packages, team responsibilities,
Gantt chart, risk management strategies, and planned
activities for CENG 407 and CENG 408.

### [Methodology](Methodology)

Local MCP setup, rule-based access checks, session logging, and evaluation of the saved Random Forest model on API and MCP sessions.

