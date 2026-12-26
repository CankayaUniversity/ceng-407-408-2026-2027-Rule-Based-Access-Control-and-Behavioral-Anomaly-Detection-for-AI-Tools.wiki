# Methodology

**Rule-Based Access Control and Behavioral Anomaly Detection for AI Tools**

Çankaya University · Computer Engineering · CENG 407–408 · 2026–2027

## 1. Research Objective and Problem Definition

This study investigates whether a behavioral anomaly detection model trained on labeled API access behavior can be applied to **Model Context Protocol (MCP)** tool-call telemetry **without retraining**, while a deterministic **rule-based access control** layer enforces authoritative tool access.

### API vs. MCP Domain Differences and Domain Shift

| Dimension | API Training Domain | MCP Runtime Domain | 
| :--- | :--- | :--- | 
| Interaction Pattern | Aggregated HTTP/REST API requests across users and sessions | Sequential MCP tool requests submitted through the desktop client | 
| Feature Scale | Multi-user and multi-session counts (`num_sessions`, `num_users`) | Cumulative requests within a single MCP server session | 
| Time Resolution | Mixed units across logs | Request intervals in seconds and session duration in minutes, as required by Exp 9 | 
| Ground-Truth Labels | Labeled supervised API subset (`1,699 × 12` raw; `1,674` cleaned split `1,339 / 335`) | No independently labeled MCP ground-truth dataset in the current phase | 

Because of these structural and statistical differences, **domain shift** can distort advisory anomaly scores without retraining. Retraining on MCP logs is deferred to CENG 408 (`B6`–`B7`) until independently labeled MCP evaluation sessions are prepared and reviewed.

## 2. System Architecture

Access control decisions (`ALLOW` / `DENY`) and behavioral anomaly scores are decoupled. Policy rules and input validation determine whether a tool may run; ML outputs are advisory-only and never grant, block, or override execution.

### Roles and Components

* **Admin:** Manages registered tools and updates shared policy rules (`ALLOW` / `DENY`, with default-deny for unlisted or removed rules), views all local sessions in Activity Logs, and inspects advisory scores.

* **User:** Sends tool requests through the client under role-scoped visibility and cannot alter shared policies.

* **Client & MCP Server:** Formats tool requests over `stdio` / `asyncio`, enforces allowlists and parameter/path checks (numeric bounds, symlink and path checks inside the permitted workspace, write byte limits, and rule-check timing), and appends sanitized audit records without raw arguments, file contents, or credentials.

* **Behavioral Scoring Layer:** The admin interface uses the saved Exp 9 Random Forest to evaluate each session after its second request and again after each subsequent request. Both allowed and denied attempts contribute to the session history. A denied request skips tool execution but still contributes to the behavioral assessment. Including denied attempts in timing and volume counts can shift session features relative to API logs, adding to the domain shift risk.

The Admin and User roles determine which interface features and records are available. Tool permissions are shared across accounts. Administrators can create and delete custom tools, edit individual rules, or review pending changes from a JSON rule set before applying them.

```mermaid
flowchart TD
    C[Desktop MCP client] --> S[Server policy and input checks]
    S -- DENY --> B[Skip execution]
    S -- ALLOW --> T[Attempt tool execution]
    B --> L[Record request metadata and outcome]
    T --> L
    L --> R[Return decision and result to client]
    R --> F[Update session features in admin view]
    F --> Q{At least two requests?}
    Q -- No --> P[Pending]
    Q -- Yes --> M[Exp 9 advisory prediction]
    M --> D[Behavior Analysis]
```

An ALLOW decision authorizes an execution attempt. For example, a permitted file read may still fail if the file is missing. Model predictions never change the recorded decision.

## 3. Feature Engineering Methodology

Feature selection combines deduplication checks, ablation studies, and a 12-experiment Random Forest comparison around **Exp 9** (primary candidate) and **Exp 10** (engineered alternative).

| Dimension | API Measurement | MCP Pilot Measurement | Notes | 
| :--- | :--- | :--- | :--- | 
| Call Volume | `sequence_length(count)` (Exp 9) or `calls_per_session` (Exp 10) | Count of tool calls in a session | `calls_per_session` estimates calls per session from users, uniqueness, and sessions | 
| Diversity | `api_access_uniqueness` | Distinct tools divided by calls | Working hypothesis across domains | 
| Timing | `inter_api_access_duration(sec)` | Mean interval between request starts | Zero-call and missing records excluded | 
| Duration | `vsession_duration(min)` | Minutes from first to last request start | Derived in seconds from timestamps, then converted to minutes for Exp 9 | 

For categorical baselines involving `ip_type` and `source`, encoders are fitted only on training data; Exp 9 uses numeric features only.

## 4. Multicollinearity Analysis

Multicollinearity is reviewed via pairwise correlation (e.g., strong association between `num_sessions` and `num_users`) and, where applicable, Variance Inflation Factor ($\text{VIF}_j = \frac{1}{1 - R_j^2}$) to avoid redundant predictors and distorted feature importance. Candidate exclusions are cross-checked against cross-validation stability and whether an equivalent measurement exists in single-session MCP telemetry.

## 5. Model Selection and Experimental Design

The controlled API comparison uses a 200-tree **Random Forest** (`seed = 42`) with **5-fold Stratified Cross-Validation** on the 1,339 training records (`1,699` raw → `21` exact repeats removed → `4` incomplete zero-call outlier rows excluded → `1,674` records split `1,339 / 335`). **Logistic Regression** (with per-fold `StandardScaler`) serves as a linear reference.

| Exp | Inputs | Accuracy | Outlier F1 | Missed Outliers | 
| :---: | :--- | :---: | :---: | :---: | 
| 1 | All nine predictors | 100.00% | 100.00% | 0 | 
| 2 | Reduced baseline | 99.93% | 99.89% | 1 | 
| 3 | Reduced baseline plus estimated calls/session | 99.93% | 99.89% | 1 | 
| 4 | All predictors plus estimated calls/session | 100.00% | 100.00% | 0 | 
| 5 | Estimated calls/session and uniqueness | 98.43% | 97.66% | 15 | 
| 6 | Uniqueness alone | 95.97% | 94.02% | 30 | 
| 7 | Sequence length, distinct APIs, both times | 99.78% | 99.67% | 2 | 
| 8 | Estimated calls/session, distinct APIs, both times | 98.81% | 98.21% | 14 | 
| 9 | Sequence length, uniqueness, both times | 99.78% | 99.67% | 1 | 
| 10 | Estimated calls/session, uniqueness, both times | 98.73% | 98.11% | 13 | 
| 11 | Exp 5 plus request interval | 98.28% | 97.43% | 18 | 
| 12 | Exp 5 plus session duration | 98.73% | 98.11% | 12 | 

**Exp 9** is selected as the primary candidate (1 missed outlier in CV; `99.70%` accuracy and `99.56%` outlier F1 on the 335-row test split), while **Exp 10** (`98.81%` test accuracy, `98.25%` outlier F1) is retained as the engineered comparison.

### 5.1. Rationale for Selecting Exp 9 for the Demo

The comparison table reports cross-validation results on the training partition. The held-out test results above are reported separately. The deployment decision also considers whether the MCP client can measure each input consistently within a single session.

Experiments 1 and 4 achieved perfect cross-validation scores on the API data. Their full predictor sets include multi-user and multi-session aggregates that the desktop client cannot observe within one MCP session. Exp 9 uses four quantities with direct runtime counterparts, including the observed request count. Exp 10 substitutes an estimated calls-per-session feature. Among these two candidates, Exp 9 missed fewer outliers in cross-validation (1 versus 13). These considerations support using Exp 9 in the prototype. Its relative performance on independently labeled MCP sessions remains unknown.

## 6. Ablation Study and Feature Importance

Leave-one-feature-out retraining on the 1,339 training records separates split-level impurity importance from compensation under absence:

| Model / Removed Input | Mean Accuracy | Mean Outlier F1 | False Alarms | Missed Outliers | 
| :--- | :---: | :---: | :---: | :---: | 
| Exp 9 · Random Forest | 99.78% | 99.67% | 2 | 1 | 
| Logistic Regression (Exp 9 inputs) | 99.25% | 98.88% | 0 | 10 | 
| RF without request interval | 99.78% | 99.67% | 2 | 1 | 
| RF without uniqueness | 99.70% | 99.55% | 0 | 4 | 
| RF without sequence length | 98.28% | 97.44% | 7 | 16 | 
| RF without duration | 99.70% | 99.56% | 3 | 1 | 

In the Exp 9 forest, impurity importance was 65.49% for uniqueness, 21.06% for interval, 9.16% for sequence length, and 4.29% for duration; dropping `sequence_length(count)` caused the largest F1 drop (`-2.23` percentage points).

## 7. Time Unit Standardization

The desktop client derives elapsed time from UTC request timestamps. Exp 9 receives the mean interval in seconds and the session duration in minutes. The first request remains pending because no interval exists yet. All subsequent attempts contribute to the timing calculations, including denied requests. The interface reports policy-check latency separately in milliseconds.

## 8. MCP Pilot and Domain Transfer

Both 200-tree forests were compared on six MCP sessions (300 calls total, no MCP retraining), agreeing on five sessions (`S1`–`S4`, `S6`) and disagreeing on `S5` (100 calls, 3 tools: Exp 9 `normal` at `0.130`, Exp 10 `outlier` at `0.695`). Because independent MCP ground-truth labels are absent, pilot runs do not establish transfer accuracy; the six-session comparison describes agreement between Exp 9 and Exp 10 only.

## 9. Model and Demo Consistency

The desktop prototype uses one dataset, the **API Access Behaviour Anomaly Dataset**, and one deployed classifier, **Exp 9**. Exp 10 and Logistic Regression are research comparisons. The application loads the saved model without retraining it on MCP requests.

| Property | Desktop implementation |
| :--- | :--- |
| Model artifact | `exp9/exp9.joblib`, verified against `exp9/model_config.json` |
| Classifier | Random Forest, 200 trees, random seed 42 |
| Inputs | Mean request interval, session duration, request count and distinct-tool proportion |
| Scoring scope | Cumulative history of one MCP server session, beginning with the second request |
| Access enforcement | Shared default-deny policy and server-side input validation |
| Model availability | The admin dashboard opens while the model loads. Requests received during loading are scored once the model is ready. |

### 9.1. Dashboard and Behavior Analysis

**Dashboard** displays request totals, allowed and denied requests, and active sessions. An active session has at least one request in the five minutes preceding the dashboard refresh. This interval is used only for the activity counter. It does not limit the history used by Exp 9.

**Behavior Analysis** displays the current session prediction and anomaly score. The summary groups requests by session and counts each eligible session once. The anomaly rate is the proportion of scored sessions classified as unusual. Sessions with fewer than two requests are excluded. Administrators can view all logged sessions or restrict the summary to the current sign-in.

### 9.2. Offline Sample and Live Predictions

The interface displays a reproducible sample of 24 held-out API records, with 12 from each class. The sample accuracy and prediction matrix describe those 24 records only. Section 5 reports the full 335-record test results. Neither result measures accuracy on live MCP sessions, which lack independent reference labels.

## 10. Reproducibility

* **Splits & overlap:** Reconstructing the `1,339 / 335` stratified split (`seed = 42`) shows 5 test rows sharing an identical Exp 9 / Exp 10 feature vector with training rows (and 18 additional repeated Exp 9 feature rows among cleaned records).

* **Scripts & versions:** Run `evaluate_models.py` and `compare_pilot.py` (with `pandas 2.2.3` and `scikit-learn 1.8.0` in the documented rerun) to reproduce `results/model_cv.csv`, `results/model_test.csv`, and `results/pilot_comparison.csv` without altering stored pilot artifacts.

* **Desktop artifact:** The demo records scikit-learn `1.9.0` in `exp9/model_config.json` (with `Python [X.Y.Z]` and `pandas [X.Y.Z]` to be confirmed from the build environment). This version describes the packaged model, while `1.8.0` refers to the separate research rerun above. The desktop build script is `build_exp9.py`.

## 11. Usability Testing Methodology

The planned evaluation asks first-time users to submit allowed and denied requests, distinguish access decisions from execution outcomes, and interpret a session warning. Admin tasks include creating and deleting a custom tool, reviewing pending rules and applying a rule set. The evaluation will compare task completion and error rates before and after revisions, including whether participants understand the timing units and distinguish offline sample results from live predictions.

## 12. Limitations and Future Work (Aligned with CENG 408 Plan)

Key limitations are API-to-MCP domain shift, lack of independently labeled MCP data, feature-overlap optimism, and cross-branch model/version differences. Planned CENG 408 work packages address these directly:

* **B1 & B5 (Başak Akdoğan):** Interface-to-MCP integration, advisory scoring hookup, and latency measurement separated from policy checks.

* **B2 & B6 (Berranur Yüceaktaş):** Reproducible unit/feature definitions and independently labeled MCP sessions (excluding pilots).

* **B3 & B7 (Elvin Peren Demirel):** Freezing the selected pipeline and threshold, comparing against a simple baseline, and transfer evaluation with error, precision, recall, and F1 reporting.

* **B4 & B8 (Sena Şimşek):** Default-deny rules, privacy-preserving logging, and at least 30 automated policy and schema checks.

* **B9 (Team):** Final report, Appendix A revision, and defense.

## 13. GitHub Wiki and Report Consistency

Keep GitHub Wiki pages (`Project Plan`, `Methodology`, `Appendix A`), Markdown docs, and Word/PDF reports aligned on tables, model labels, and references, and explicitly mark planned or unmeasured items as future work rather than completed results.