# Dataset preprocessing and feature selection

**Rule-Based Access Control and Behavioral Anomaly Detection for AI Tools**

**Selected candidate for MCP evaluation — Exp 9.** The Random Forest uses four original API features. It missed one of 454 outliers during cross-validation. **Exp 10** replaces sequence length with estimated calls per session and missed 13. We retain it as the engineered alternative. These results measure API classification. MCP transfer accuracy remains open.

## 1. Data and labels

The supervised API dataset contains 1,699 records and 12 columns. The target is `classification`, with 1,106 normal and 593 outlier records. Outlier is the positive class. The separate `behavior_type` field in the remaining dataset was not used as a training label.

Four outlier rows lack both request interval and access uniqueness. Each has zero sequence length and zero distinct APIs. We excluded these records because median imputation would assign unsupported behavioral measurements. Zero-call behavior falls outside this evaluation.

## 2. Preprocessing and partitioning

| Stage | Normal | Outlier | Records |
|---|---:|---:|---:|
| Original CSV | 1,106 | 593 | 1,699 |
| Remove 21 exact repeats | 1,106 | 572 | 1,678 |
| Exclude four incomplete records | 1,106 | 568 | **1,674** |
| Training partition | 885 | 454 | 1,339 |
| Test partition | 221 | 114 | 335 |

We removed the exported index because row order was associated with class. We compared all remaining fields, including the record ID, to detect exact repeats. We then excluded the ID and label from the predictors. For baselines involving IP type and source, the encoder was fitted on training data. Exp 9 uses numeric features only.

We retained distinct records with matching measurements. This preserves their observed frequency across all experiments. There were 18 additional rows with repeated Exp 9 feature values among the cleaned records.

Reconstructing the 1,339/335 stratified split with seed 42 showed that five test rows have an identical training feature vector under Exp 9. The count is also five under Exp 10. This does not establish that the underlying events were identical. It limits claims about unseen patterns. For a future comparison, keep identical feature vectors together when splitting and check overlap before fitting.

## 3. Feature definitions and assumptions

| Dimension | API measurement | MCP pilot measurement |
|---|---|---|
| Call volume | `sequence_length(count)` in Exp 9 or `calls_per_session` in Exp 10 | Count of tool calls in a session |
| Diversity | `api_access_uniqueness` | Distinct tools divided by calls |
| Timing | `inter_api_access_duration(sec)` | Mean interval between request starts |
| Duration | `vsession_duration(min)` | Minutes from first to last request start |

All cleaned API records have at least two sessions. The MCP pilot measures one session at a time. These mappings are working hypotheses.

For the 1,695 complete rows, the two expressions below agreed within numerical tolerance.

- Estimated calls = sequence length × number of users
- Estimated calls = distinct APIs / access uniqueness

Exp 10 divides this estimate by the number of sessions. Four complete records gave fewer estimated calls than sessions. The algebra alone cannot identify the true event count or establish that sequence length is a per-user average.

Temporal features were extracted from MCP request timestamps. Differences in measurement scales and aggregation methods between API and MCP data remain a limitation of the transfer evaluation.

## 4. Controlled API comparison

The team used a 200-tree Random Forest with seed 42. Five stratified folds were drawn from the 1,339 training records. The table reports fold means and pooled false negatives. All time pairs refer to request interval and session duration. The reduced baseline excludes user and session counts.

| Exp | Inputs | Accuracy | Outlier F1 | Missed outliers |
|---|---|---:|---:|---:|
| 1 | All nine predictors | 100.00% | 100.00% | 0 |
| 2 | Reduced baseline | 99.93% | 99.89% | 0 |
| 3 | Reduced baseline plus estimated calls/session | 99.93% | 99.89% | 0 |
| 4 | All predictors plus estimated calls/session | 100.00% | 100.00% | 0 |
| 5 | Estimated calls/session and uniqueness | 98.43% | 97.66% | 15 |
| 6 | Uniqueness alone | 95.97% | 94.02% | 30 |
| 7 | Sequence length, distinct APIs, both times | 99.78% | 99.67% | 2 |
| 8 | Estimated calls/session, distinct APIs, both times | 98.81% | 98.21% | 14 |
| **9** | **Sequence length, uniqueness, both times** | **99.78%** | **99.67%** | **1** |
| 10 | Estimated calls/session, uniqueness, both times | 98.73% | 98.11% | 13 |
| 11 | Exp 5 plus request interval | 98.28% | 97.43% | 18 |
| 12 | Exp 5 plus session duration | 98.73% | 98.11% | 12 |

User and session counts accounted for 66.59% of baseline impurity importance. The pilot observes a single session and lacks equivalent aggregate counts. We prioritized inputs with plausible session-level measurements. Exp 9 tied Exp 7 on accuracy while missing one fewer outlier at the cost of one extra false alarm.

Experiments 7–8 and 9–10 isolate the choice of call-volume feature. Replacing sequence length with the estimate increased missed outliers by 12 in both pairs. The estimate did help when added to uniqueness alone (95.97% to 98.43% accuracy). Its value therefore depends on which other measurements are available.

## 5. Model comparison and ablation

We refitted Logistic Regression using the same inputs and folds as Exp 9. StandardScaler was fitted separately inside each training fold. The Random Forest used the original numeric scales. For each ablation we removed one input and retrained the forest. The table uses only the 1,339 training records.

| Model or removed input | Mean accuracy | Mean outlier F1 | False alarms | Missed outliers |
|---|---:|---:|---:|---:|
| Exp 9 · Random Forest | 99.78% | 99.67% | 2 | 1 |
| Logistic Regression (Exp 9 inputs) | 99.25% | 98.88% | 0 | 10 |
| RF without request interval | 99.78% | 99.67% | 2 | 1 |
| RF without uniqueness | 99.70% | 99.55% | 0 | 4 |
| RF without sequence length | 98.28% | 97.44% | 7 | 16 |
| RF without duration | 99.70% | 99.56% | 3 | 1 |

Logistic Regression avoided two false alarms but missed nine more outliers than the full forest. Removing sequence length increased misses from 1 to 16 and reduced F1 by 2.23 percentage points. Removing request interval left aggregate scores unchanged. We keep it in the four-feature candidate to evaluate timing behavior. These results do not establish that all four inputs are necessary.

**Feature importance and ablation answer different questions.** In the Exp 9 forest, impurity importance was 65.49% for uniqueness, 21.06% for interval, 9.16% for sequence length and 4.29% for duration. Importance measures how the trained trees used each input. Ablation measures how well a retrained forest compensates for its absence. This explains why the most frequently rewarded input can differ from the one whose removal costs the most F1.

## 6. API test results

Each model was fitted on all 1,339 training rows and evaluated on the same 335 test rows. Precision, recall and F1 refer to outliers.

| Model | Accuracy | Precision | Recall | F1 | TN | FP | FN | TP |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Exp 9 · Random Forest** | **99.70%** | 100.00% | 99.12% | 99.56% | 221 | 0 | 1 | 113 |
| Logistic Regression (Exp 9 inputs) | 99.10% | 100.00% | 97.37% | 98.67% | 221 | 0 | 3 | 111 |
| Exp 10 · Random Forest | 98.81% | 98.25% | 98.25% | 98.25% | 219 | 2 | 2 | 112 |

Exp 9 classified 334 of 335 records correctly. The team had previously inspected this partition during baseline testing. Interpret the small differences in light of that reuse and the feature overlap described in Section 2.

## 7. MCP transfer readiness

We compared Exp 9 and Exp 10 on six sessions covering 300 calls. We refitted both 200-tree forests on the same 1,339 API training records and used the six-decimal measurements from the pilot output. No MCP data entered training. Both models received the observed session call count as a proxy for their respective API call-volume input. The Exp 10 scores matched all six previous scores to three decimal places.

| Session | Calls | Tools | Exp 9 prediction | Exp 9 outlier score | Exp 10 prediction | Exp 10 outlier score |
|---|---:|---:|---|---:|---|---:|
| S1 | 5 | 3 | outlier | 1.000 | outlier | 1.000 |
| S2 | 15 | 3 | outlier | 1.000 | outlier | 0.985 |
| S3 | 30 | 3 | outlier | 0.945 | outlier | 0.960 |
| S4 | 50 | 1 | normal | 0.070 | normal | 0.420 |
| S5 | 100 | 3 | normal | 0.130 | outlier | 0.695 |
| S6 | 100 | 1 | normal | 0.075 | normal | 0.345 |

**S5 was the only disagreement.** For 100 calls across three tools, Exp 9 classified the session as normal and Exp 10 flagged it as an outlier. Exp 9 flagged three sessions overall and Exp 10 flagged four. The scores describe model output. Without independent labels, agreement on five sessions cannot establish transfer accuracy or identify the better model.

### Decision

Use Exp 9 as the primary candidate and retain Exp 10 as the engineered comparison. Keep both API results separate from MCP claims. Before the final transfer evaluation, document aggregation and time units, freeze the chosen API-trained model and mapping, and evaluate on separate MCP sessions labeled independently of predictions. Access decisions remain rule-based.

## 8. Reproduction

The [original experiment log](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Rule-Based-Access-Control-and-Behavioral-Anomaly-Detection-for-AI-Tools/blob/feature/mcp-pilot/data_preprocessing/EXPERIMENT_REPORT.md) documents the 12 configurations and earlier Exp 10 pilot. This selection supersedes the initial pilot choice. The existing pilot model corresponds to Exp 10.

Run the companion script from the data_preprocessing directory with the original CSV at data/supervised_dataset.csv.

```bash
python evaluate_models.py
python compare_pilot.py
```

The rerun used pandas 2.2.3 and scikit-learn 1.8.0. It reproduced the reported Exp 9 and Exp 10 validation metrics and generated the matched Logistic Regression, ablation and API test results. Other configurations in Section 4 use the original experiment log. The script writes results/model_cv.csv and results/model_test.csv and leaves the stored pilot model unchanged.

The pilot script reads pilot_inputs.csv and writes results/pilot_comparison.csv. To repeat with the full-precision export, run `python compare_pilot.py data/supervised_dataset.csv mcp_pilot/logs/pilot_session_features.csv`.
