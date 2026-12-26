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

## Explore the Wiki

### [Literature & Related Work](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Rule-Based-Access-Control-and-Behavioral-Anomaly-Detection-for-AI-Tools/wiki/Literature-&-Related-Work)

Start with the distinction between authorization and anomaly detection, then compare four studies on MCP security, API behavior, and model generalization.

[Introduction](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Rule-Based-Access-Control-and-Behavioral-Anomaly-Detection-for-AI-Tools/wiki/Literature-&-Related-Work#1-introduction) · [Theoretical Background](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Rule-Based-Access-Control-and-Behavioral-Anomaly-Detection-for-AI-Tools/wiki/Literature-&-Related-Work#2-theoretical-background) · [Related Work](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Rule-Based-Access-Control-and-Behavioral-Anomaly-Detection-for-AI-Tools/wiki/Literature-&-Related-Work#3-related-work)

### [Datasets & Preprocessing](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Rule-Based-Access-Control-and-Behavioral-Anomaly-Detection-for-AI-Tools/wiki/Datasets&Preprocessing)

Review the API data, label definitions, and preparation steps for session analysis.

### [Project Plan](Project-Plan)

The project timeline, work packages, team responsibilities,
Gantt chart, risk management strategies, and planned
activities for CENG 407 and CENG 408.

### [Methodology](Methodology)

Local MCP setup, rule-based access checks, session logging, and evaluation of the saved Random Forest model on API and MCP sessions.

