# Literature & Related Work

**Project — Rule-Based Access Control and Behavioral Anomaly Detection for AI Tools**

## 1. Introduction

An AI application can use the Model Context Protocol (MCP) to call external tools. Consider a client that sends dozens of valid requests to an approved calculator tool in a few seconds. Each request may satisfy the access policy, yet the pattern may be unusual for a session. Conversely, a single rejected request may simply reflect a typing error.

This distinction motivates two complementary parts of our proposed project. Rules will determine whether a tool may run. A Random Forest trained on labeled API access data will separately flag unusual MCP sessions for analysis. This review examines the evidence for both approaches and the challenges of applying a classifier to a new data source.

## 2. Theoretical Background

### 2.1 Rule-based access control

A default-deny policy requires explicit permission before a tool can run [1]. In an allowlist, the presence of a tool establishes whether it is permitted. Parameter validation answers a separate question about whether the supplied arguments meet the tool’s requirements. For example, a calculator may be permitted while a request missing a required operand is invalid. Recording the reason for rejection preserves this distinction.

### 2.2 Session-level anomaly detection

A session groups related calls so that their timing and frequency can be analyzed together [2]. Candidate features include session duration, call count, mean time between requests and the number of distinct tools used. A session label describes the overall behavior. Assigning an anomaly label solely because a request was rejected would conflate behavior with authorization.

### 2.3 Random Forest and cross-dataset generalization

Random Forest combines predictions from multiple decision trees. In supervised binary classification, labeled examples teach the model to distinguish two classes, such as normal and anomalous access behavior [3].

A held-out test split measures performance on unseen observations from the training source. Cross-dataset evaluation examines whether the learned patterns also apply to a different source [4]. This requires consistent feature definitions. For example, a count of distinct API endpoints may overstate operation diversity if several endpoints serve the same function. Comparing that count with the number of distinct MCP tools requires checking what each count represents.

## 3. Related Work

### 3.1 Access control and behavioral monitoring in MCP

Mishra’s ZT-MCP [1, pp. 4–6] evaluates each invocation against capability and attribute policies. The architecture also verifies tool identity, filters outputs and records activity. The author reports that the prototype blocked all tested attacks across a fixed evaluation of 35 executions. This limited set of scenarios makes the result specific to the tested configuration. Our project will use a narrower mechanism for pre-execution checks, combining a configurable default-deny allowlist with parameter validation.

Zhan et al. [2, Table IV] examine how relationships among calls can reveal suspicious behavior. Their AegisMCP detector represents agents, tools, servers and devices in a temporal graph. In a smart-home setting, the detector achieved an AUROC of 0.985 and a session recall of 55.7% at a threshold selected on validation data to target a 2% false-positive rate. The difference illustrates how a detector with strong overall ranking performance can still miss anomalous sessions at a particular threshold.

These studies examine different units of analysis. ZT-MCP evaluates permission at the point of invocation, while AegisMCP draws evidence from interactions over time. Our project will keep per-call decisions separate from session predictions. We will use numerical session summaries that can also be derived from API records. Classifier predictions will never grant or deny access.

### 3.2 API behavior classification and transfer to MCP

Behbehani et al. [3, §D] compared Random Forest and a linear support vector machine for detecting unusual API access behavior. Their initial experiment reported F-scores of 0.9727 and 0.937, respectively. The study provides a precedent for using Random Forest on labeled API behavior. Because training and test observations came from the same source, these scores leave performance on MCP sessions uncertain.

Cantone et al. [4, §3.3.1 and p. 9] examined this source dependence in network intrusion detection. A Random Forest trained on CIC-IDS2017 achieved an F1-score of 99.79% on its held-out split and 25.76% on CSE-CIC-IDS2018. The size of this decline is specific to those network datasets. The experimental design offers a way to distinguish performance within one source from generalization across sources.

Our project will bring these two lines of work together by training one Random Forest on labeled API data and evaluating the saved pipeline on held-out API data and independently labeled MCP sessions. We will fit preprocessing on the API training split alone and keep the model, transformations and feature definitions fixed during MCP evaluation.

### 3.3 Comparison with the proposed project

| Study | Method / Approach | Similarities | Differences | Limitations |
|---|---|---|---|---|
| ZT-MCP [1] | CapBAC & ABAC | Rule-based access control | Advanced authorization policies | Limited experimental scope |
| AegisMCP [2] | GraphSAGE | MCP behavioral monitoring | Graph-based detection | Smart-home-focused evaluation |
| Open Banking API Security [3] | Random Forest & SVM | API anomaly detection | Same-source evaluation | Limited evidence of generalization |
| Cross-Dataset Generalization [4] | RF, DT, LDA, XGBoost | Cross-dataset evaluation | Network traffic datasets | Dataset-dependent performance |

## 5. Conclusion

The reviewed studies show why permission checks and behavioral monitoring answer different questions. An allowed call can contribute to an unusual session, and a rejected call alone does not establish anomalous behavior. The literature also highlights the limits of using results from one data source to predict performance on another. Whether API access patterns carry over to MCP sessions remains an empirical question for the proposed project.

## 6. References


[1] S. Mishra, [ZT-MCP: A Zero-Trust Security Architecture for MCP-Connected AI Agents](https://doi.org/10.1109/COINS69995.2026.11715596), IEEE COINS, 2026.

[2] Z. Zhan, A. Al Sadi, K. Li and H. Haddadi, [AegisMCP: Online Graph Intrusion Detection for Tool-Augmented LLMs on Edge Devices](https://arxiv.org/abs/2510.19462v2), arXiv:2510.19462v2, 2025.

[3] D. Behbehani, N. Komninos, K. Al-Begain and M. Rajarajan, [Open Banking API Security: Anomalous Access Behaviour](https://doi.org/10.1109/INISTA59065.2023.10310517), INISTA, 2023.

[4] M. Cantone, C. Marrocco and A. Bria, [On the Cross-Dataset Generalization of Machine Learning for Network Intrusion Detection](https://arxiv.org/abs/2402.10974v1), arXiv:2402.10974v1, 2024.

