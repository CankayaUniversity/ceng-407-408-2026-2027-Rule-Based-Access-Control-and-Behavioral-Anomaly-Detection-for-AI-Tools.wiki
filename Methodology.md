# Methodology

**Rule-Based Access Control and Behavioral Anomaly Detection for AI Tools**  
Çankaya University · Department of Computer Engineering · CENG 407–408

An AI assistant may have permission to read a file. A rapid sequence of permitted reads may still warrant review. Our project addresses these two questions separately. **Which requests may the server execute? Which patterns of tool use warrant further investigation?**

We use explicit rules to authorize individual Model Context Protocol (MCP) requests and study session behavior through offline classification. A labeled API dataset was used to train and evaluate classification models and investigate their transferability to MCP tool usage without retraining. The MCP pilot explored how to record and summarize tool activity.

## 1. System architecture

The proposed system separates the authority to run a tool from the analysis of past activity. The local MCP server makes the access decision before execution. An offline classifier can flag a session for review but cannot grant or revoke access.

### 1.1 Request and audit flow

```mermaid
flowchart TD
    A[MCP client] --> B{Tool explicitly allowed?}
    B -->|No| C[Deny request]
    B -->|Yes| D{Arguments valid?}
    D -->|No| C
    D -->|Yes| E[Allow and attempt execution]
    C --> F[Record decision and reason]
    E --> F
    F --> G[Return decision and outcome]
    F -. Recorded events .-> H[Extract session features offline]
    H --> I[Flag unusual sessions for review]
```

### 1.2 Decision rules

The server will apply a default-deny policy. A request may proceed only if the tool is explicitly permitted and its arguments satisfy the tool's input requirements. The server will evaluate these conditions in order so that each rejection has a clear reason.

| Policy check | Argument check | Expected decision | Execution |
|---|---|---|---|
| No explicit permission | Skipped | Deny | No attempt |
| Permitted | Invalid | Deny | No attempt |
| Permitted | Valid | Allow | Attempt the operation and return its outcome |

For example, a calculator request with a missing operand should fail validation. A permitted read of a valid file name may still fail if the file is unavailable. The first case is a rejected request. The second is an execution error after authorization.

The audit specification includes a UTC timestamp, session ID, tool name, decision, reason and access-check duration. It excludes raw arguments, file contents and credentials. We will measure the time spent checking policy and arguments separately from tool execution and model inference.

## 2. Dataset selection and preparation

We selected the API Access Behaviour Anomaly Dataset because it provides labeled examples of call volume, diversity and timing. In the 12-column `supervised_dataset.csv`, we treated `outlier` as the positive class and `normal` as the negative class.

### 2.1 Cleaning and partitioning

After removing the exported index, we removed 21 exact duplicates and excluded four incomplete outlier records. We excluded record identifiers and the target label from the predictors. The accompanying *Dataset Preprocessing and Feature Selection* document gives the full cleaning procedure and numerical checks.

| Partition | Normal | Outlier | Total |
|---|---:|---:|---:|
| Training | 885 | 454 | 1,339 |
| Test | 221 | 114 | 335 |
| Retained records | 1,106 | 568 | 1,674 |

We used a shuffled, stratified 80/20 split with seed 42. Within each training fold, we fitted one-hot encoding where categorical inputs were used and standardized numerical inputs for Logistic Regression. Random Forest used the original numerical scales.

### 2.2 A limitation of the API labels

All 568 retained outliers had one user, while all 1,106 normal records had more than one. User count alone therefore separates the labels in this dataset. This association gives us no basis for treating single-user MCP sessions as anomalous. We excluded user and session counts as direct inputs to Experiments 9 and 10. Experiment 10 still depends on both counts through a derived feature.

## 3. Behavioral features and model evaluation

### 3.1 Feature selection

Experiment 9 used request interval, access uniqueness, sequence length and session duration. Experiment 10 replaced sequence length with estimated calls per session while keeping the other three inputs unchanged.

The estimate divides the product of sequence length and user count by the number of sessions. Its derivation and consistency checks appear in Section 3 of *Dataset Preprocessing and Feature Selection*. Every retained API record summarizes at least two sessions. A per-session average from that record may conceal bursts visible in an individual MCP session.

### 3.2 Training and validation

Random Forest can represent interactions between call frequency, timing and diversity. We used Logistic Regression as a linear baseline with the same inputs and folds as Experiment 9.

We compared 12 configurations using 200-tree Random Forests and five shuffled, stratified folds of the 1,339 training records. We used seed 42 for both the folds and the forests. For the ablation study, we removed one Exp 9 input at a time and retrained the forest on the same folds.

We averaged accuracy and outlier F1 across folds and summed missed outliers. We then refitted each model on the full training partition to evaluate the same 335 test records.

## 4. MCP pilot protocol

The pilot examined whether we could reconstruct sessions from tool calls and compute interpretable behavioral features. We collected 300 calls across six controlled local MCP sessions containing 5, 15, 30, 50, 100 and 100 calls. We grouped events by session ID and ordered them by request start time.

Let *N* be the number of observed calls, *K* the number of distinct tools and *T* the elapsed seconds between the first and last request starts.

| Measurement | Calculation | Unit |
|---|---|---|
| Call volume | `N` | Calls |
| Tool diversity | `K / N` | Ratio |
| Mean request interval | `T / (N − 1)` | Seconds |
| Session duration | `T / 60` | Minutes |

A session with one call has no observed interval. We will specify how to handle these sessions before independent evaluation.

As an exploratory check, we supplied the observed call count as a proxy for the API volume feature and compared the classifiers' outputs without retraining. The six sessions had no independent labels. Agreement between classifiers can be measured, but it cannot establish whether either classifier was correct.

## 5. Preliminary results

### 5.1 API classification

| Configuration | Mean CV accuracy | Mean CV outlier F1 | Missed outliers across folds |
|---|---:|---:|---:|
| Exp 9 · Random Forest | 99.78% | 99.67% | 1 |
| Logistic Regression · Exp 9 inputs | 99.25% | 98.88% | 10 |
| Exp 10 · Random Forest | 98.73% | 98.11% | 13 |

Experiment 9 missed one of the 454 training outliers and raised two false alarms across the validation folds. We retained it as a reference for the API exercise. These scores describe API records only. Selection of a model for MCP monitoring requires labeled MCP evidence.

### 5.2 Feature removal

Removing sequence length produced the largest drop in mean outlier F1 in both the original and repeated calculations. The exact reduction varied. Removing a feature and retraining measures how well the remaining inputs compensate for its absence. Impurity importance instead describes how a fitted forest used its inputs.

### 5.3 MCP pilot observations

In the Experiment 9 and 10 comparison, both classifiers produced the same label for five of the six sessions. They disagreed on S5, which contained 100 calls across three tools. Experiment 9 assigned the normal label and Experiment 10 assigned the outlier label. Without a reference label, S5 illustrates sensitivity to the representation of call volume. It cannot identify the better classifier.

## 6. Limitations and planned evaluation

- **Aggregation and timing.** The API exercise used aggregate records. The MCP pilot used single sessions and request start times. Matching units alone cannot ensure equivalent measurements.
- **Repeated patterns.** Eighteen additional records shared Experiment 9 feature values. Under each candidate configuration, five test rows matched a training feature vector. We had also inspected the test partition during baseline experiments. The API test results are exploratory.
- **Pilot scope.** Six unlabeled sessions with three tools provide limited coverage. We will exclude these sessions from independent evaluation.

During CENG 408, we plan to evaluate two outcomes separately.

| Evaluation | Protocol | Measures |
|---|---|---|
| Rule enforcement | Define expected decisions for at least 30 permitted, unauthorized and invalid-input requests. Compare each decision with its expected outcome. | Incorrect approvals, incorrect denials and access-check duration |
| MCP session monitoring | Define labeling criteria before collecting new MCP sessions. Keep related runs and windows from the same session in one partition. Freeze the API-trained model, feature definitions and decision threshold before evaluating independently labeled MCP sessions without retraining. | Confusion matrix, precision, recall, F1, accuracy and scoring latency |

An unusual session may reflect legitimate automation. We will examine false alarms and missed anomalies by scenario. Access decisions will remain rule-based.

## 7. Reproducibility

The original matched comparison reported pandas 2.2.3 and scikit-learn 1.8.0. A separate calculation using pandas 3.0.3 and scikit-learn 1.9.0 reproduced the cross-validation values in Section 5.1 to the precision shown.

| API test accuracy | Original comparison | Repeat calculation |
|---|---:|---:|
| Exp 9 · Random Forest | 99.70% | 99.70% |
| Logistic Regression | 99.10% | 99.10% |
| Exp 10 · Random Forest | 98.81% | 99.10% |

The cause of the Experiment 10 discrepancy remains unresolved. Some ablation values, feature importances and individual pilot scores also varied. The difference in software versions alone does not establish the cause.

The earlier `transfer_comparison.csv` contains Experiments 8 and 10. Section 5.3 describes a separate comparison of Experiments 9 and 10 using the six recorded session vectors. To reproduce each comparison, retain the input snapshot, feature order, data split, preprocessing code, package versions, fitted model and prediction table together.
