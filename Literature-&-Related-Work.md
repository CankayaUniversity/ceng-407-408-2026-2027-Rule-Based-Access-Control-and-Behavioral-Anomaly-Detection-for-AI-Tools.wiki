# Rule-Based Access Control and Behavioral Anomaly Detection for AI Tools

**Literature & Related Work**

## 1. Introduction

An AI application can use the Model Context Protocol (MCP) to call external tools. Consider a client that sends dozens of valid requests to an approved calculator tool in a few seconds. Each request may satisfy the access policy, yet the pattern may be unusual for a session. Conversely, a single rejected request may simply reflect a typing error.

This distinction motivates two complementary parts of our proposed project. Rules will determine whether a tool may run. A Random Forest trained on labeled API access data will separately flag unusual MCP sessions for analysis. This review examines the evidence for both approaches and the challenges of applying a classifier to a new data source.

## 2. Theoretical Background

### 2.1 Model Context Protocol

An MCP host manages client connections to servers that expose tools. A client can discover the available tools through `tools/list` and request an invocation through `tools/call` [5]. Each call identifies a tool and supplies its arguments. These two inputs support separate checks on permission and parameter validity.

### 2.2 Rule-Based Access Control

A default-deny policy requires explicit permission before a tool can run [1]. In an allowlist, the presence of a tool establishes whether it is permitted. Parameter validation answers a separate question about whether the supplied arguments meet the tool’s requirements. For example, a calculator may be permitted while a request missing a required operand is invalid. Recording the reason for rejection preserves this distinction.

### 2.3 Session-Level Anomaly Detection

A session groups related calls so that their timing and frequency can be analyzed together [2]. Candidate features include session duration, call count, mean time between requests and the number of distinct tools used. A session label describes the overall behavior. Assigning an anomaly label solely because a request was rejected would conflate behavior with authorization.

### 2.4 Random Forest and Cross-Dataset Generalization

Random Forest combines predictions from multiple decision trees [6]. In supervised binary classification, labeled examples teach the model to distinguish two classes, such as normal and anomalous access behavior [3].

A held-out test split measures performance on unseen observations from the training source. Cross-dataset evaluation examines whether the learned patterns also apply to a different source [4]. This requires consistent feature definitions. For example, a count of distinct API endpoints may overstate operation diversity if several endpoints serve the same function. Comparing that count with the number of distinct MCP tools requires checking what each count represents.

## 3. Related Work

### 3.1 Access Control and Behavioral Monitoring in MCP

Mishra’s ZT-MCP [1, pp. 4–6] evaluates each invocation against capability and attribute policies. The architecture also verifies tool identity, filters outputs and records activity. Mishra reports that both enforcement modes blocked all four predefined attack categories in an evaluation with 35 runs per condition. This limited set of scenarios makes the result specific to the tested configuration. Our project will use a narrower mechanism for pre-execution checks, combining a configurable default-deny allowlist with parameter validation.

Zhan et al. [2, Table IV] examine how relationships among calls can reveal suspicious behavior. Their AegisMCP detector represents agents, tools, servers and devices in a temporal graph. In a smart-home setting, the detector achieved an AUROC of 0.985 and a session recall of 55.7% at a threshold selected on validation data to target a 2% false-positive rate. These results illustrate how a detector with strong overall ranking performance can still miss anomalous sessions at a particular threshold.

The authors also evaluated Lite-F, a Random Forest classifier built on 19 statistical features. Lite-F achieved higher recall than the graph model at the same false-positive target. Its use of numerical features makes it particularly relevant to our session classifier.

These studies examine different units of analysis. ZT-MCP evaluates permission at the point of invocation, while AegisMCP draws evidence from interactions over time. Our project will keep per-call decisions separate from session predictions. We will use numerical session summaries that can also be derived from API records. Classifier predictions will never grant or deny access.

### 3.2 API Behavior Classification and Transfer to MCP

Behbehani et al. [3, Sec. III-D] compared Random Forest and a linear support vector machine for detecting unusual API access behavior. Their initial experiment reported F-scores of 0.9727 and 0.937, respectively. The study provides a precedent for using Random Forest on labeled API behavior. Because training and test observations came from the same source, these scores leave performance on MCP sessions uncertain.

Cantone et al. [4, §3.3.1 and p. 9] examined this source dependence in network intrusion detection. A Random Forest trained on CIC-IDS2017 achieved an F1-score of 99.79% on its held-out split and 25.76% on CSE-CIC-IDS2018. The size of this decline is specific to those network datasets. The experimental design offers a way to distinguish performance within one source from generalization across sources.

### 3.3 Comparison with the Proposed Project

The four studies leave one question open. **Can a Random Forest trained on API access records detect anomalous MCP sessions without retraining?**

Our project will bring these two lines of work together by training one Random Forest on labeled API data and evaluating the saved pipeline on held-out API data and independently labeled MCP sessions. We will fit preprocessing on the API training split alone and keep the model, transformations and feature definitions fixed during MCP evaluation.

| Study | Main objective | Method | Connection to our project | Key difference |
|---|---|---|---|---|
| ZT-MCP [1] | Prevent unauthorized MCP calls | Capability and attribute policies | Both check permissions before execution and log activity. | We use a configurable allowlist and validate tool arguments. |
| AegisMCP [2] | Detect suspicious MCP sessions | GraphSAGE and Lite-F (Random Forest) | Both analyze MCP sessions using numerical features. | Lite-F learns from MCP activity. We train on API records. |
| Open Banking API Security [3] | Identify abnormal API access | Random Forest and linear SVM | Both classify labeled API behavior with Random Forest. | We also test the saved model on MCP sessions. |
| Cantone et al. [4] | Measure generalization across datasets | Four classifiers, including Random Forest | Both compare performance within and across data sources. | They compare network flows across networks. We compare API and MCP sessions. |

## 4. References

[1] S. Mishra, [ZT-MCP: A Zero-Trust Security Architecture for MCP-Connected AI Agents](https://doi.org/10.1109/COINS69995.2026.11715596), IEEE COINS, 2026.

[2] Z. Zhan, A. Al Sadi, K. Li and H. Haddadi, [AegisMCP: Online Graph Intrusion Detection for Tool-Augmented LLMs on Edge Devices](https://arxiv.org/abs/2510.19462v2), arXiv:2510.19462v2, 2025.

[3] D. Behbehani, N. Komninos, K. Al-Begain and M. Rajarajan, [Open Banking API Security: Anomalous Access Behaviour](https://doi.org/10.1109/INISTA59065.2023.10310517), INISTA, 2023.

[4] M. Cantone, C. Marrocco and A. Bria, [On the Cross-Dataset Generalization of Machine Learning for Network Intrusion Detection](https://arxiv.org/abs/2402.10974v1), arXiv:2402.10974v1, 2024.

[5] Model Context Protocol, [Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture).

[6] L. Breiman, [Random Forests](https://doi.org/10.1023/A:1010933404324), *Machine Learning*, vol. 45, pp. 5–32, 2001.
