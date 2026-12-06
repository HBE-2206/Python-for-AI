# Project — Wine Classification: From Baseline to Evaluation

## Objective
Build a reproducible multiclass classification workflow and communicate whether a trained model improves on a simple baseline.

## Dataset
Use scikit-learn's built-in Wine dataset via `load_wine(as_frame=True)`. It contains numeric measurements and a three-class target. The notebook does not require an external download.

## Tasks
1. State the problem and define the target.
2. Inspect dimensions, feature types, missing values, and class distribution.
3. Split into train and test sets with stratification and a fixed random seed.
4. Train a DummyClassifier baseline.
5. Train at least two candidate classifiers.
6. Compare candidates using stratified cross-validation and macro F1.
7. Select a model using training-only evidence.
8. Evaluate the selected model once on the held-out test set.
9. Include a confusion matrix and class-wise precision/recall/F1.
10. Discuss errors, limitations, and what you would test next.

## Deliverables
- Executable Jupyter notebook.
- Project README with setup and reproducibility instructions.
- Model comparison table (mean and standard deviation across folds).
- Confusion matrix and classification report.
- Short error analysis and limitations.

## Evaluation rubric (100 points)
| Area | Points |
|---|---:|
| Problem framing and dataset inspection | 10 |
| Correct split and leakage prevention | 20 |
| Baseline and model comparison | 15 |
| Appropriate metrics and interpretation | 20 |
| Error analysis and limitations | 15 |
| Reproducibility, code quality, documentation | 20 |

## Rules
- Do not fit preprocessing on the full dataset before splitting.
- Do not tune repeatedly against the test set.
- Report actual observed metrics, not expected or invented scores.
- Explain that this educational dataset does not establish real-world deployment readiness.

## Extension
Package the selected pipeline with joblib, write a small prediction script, and document input validation. Do not expose a model endpoint publicly without authentication, input validation, monitoring, and appropriate security controls.
