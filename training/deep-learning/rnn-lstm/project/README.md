# Project — Sequence Modeling with RNN/LSTM

## Objective
Compare a simple baseline with an LSTM on one selected sequential task.

## Choose one track

### Track A — Time-series forecasting
- Define the target, forecast horizon, frequency and input window.
- Split chronologically into train, validation and test.
- Fit scalers on training data only.
- Establish a persistence/last-value baseline.
- Train an LSTM and compare MAE and RMSE.
- Plot predictions against actual values and inspect large errors.

### Track B — Sentiment sequence classification
- Document dataset source, license, label definitions and class balance.
- Split by example/source before fitting vocabulary or preprocessing.
- Establish a majority-class baseline.
- Define tokenization, vocabulary, padding and truncation.
- Train an LSTM and report accuracy, macro-F1, per-class precision/recall and confusion matrix.
- Inspect false positives and false negatives.

## Required deliverables
Notebook, dataset/provenance note, baseline, LSTM implementation, evaluation table, plots, error analysis and limitations.

## Rubric (100)
| Criterion | Points |
|---|---:|
| Problem framing and dataset provenance | 15 |
| Leakage-safe preprocessing and split | 20 |
| Baseline and LSTM implementation | 25 |
| Correct evaluation and error analysis | 20 |
| Interpretation and limitations | 10 |
| Reproducibility | 10 |

Do not shuffle time-series examples across chronological train/test boundaries. Do not fit preprocessing transformations on validation or test data.
