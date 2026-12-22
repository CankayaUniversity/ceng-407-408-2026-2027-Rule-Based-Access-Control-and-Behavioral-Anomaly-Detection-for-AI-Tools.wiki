<p align="center">
  <img src="assets/project-header.svg" width="100%" alt="Rule-Based Access Control and Behavioral Anomaly Detection for AI Tools">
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

### [Literature & Related Work](Literature-and-Related-Work.md)

Start with the distinction between authorization and anomaly detection, then compare four studies on MCP security, API behavior, and model generalization.

[Introduction](Literature-and-Related-Work.md#1-introduction) · [Theoretical Background](Literature-and-Related-Work.md#2-theoretical-background) · [Related Work](Literature-and-Related-Work.md#3-related-work)

### Planned Documentation

| Page | What it will cover |
|---|---|
| Project Plan | Team responsibilities, milestones, and project risks |
| Dataset Description & Preprocessing | API data, label definitions, and features that can be measured consistently in API and MCP sessions |
| Methodology | Local MCP setup, access checks, session logging, and model evaluation |

## Research Question

> Can a Random Forest trained on labeled API access records distinguish normal from anomalous MCP sessions without retraining?

We will compare the saved model’s performance on held-out API records and independently labeled MCP sessions. Keeping preprocessing and feature definitions fixed will let us examine how performance changes across the two environments.
