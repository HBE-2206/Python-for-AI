# Project — Sentiment Analysis: TF-IDF vs Transformer

## Objective
Build a classical sentiment baseline and compare it with a pretrained transformer on a documented dataset. The goal is a fair evaluation, not merely a high score.

## Dataset requirements
Choose a dataset whose license permits your intended use. Record source URL, version, access date, license, language, label definitions, class counts and any filtering. Do not commit data unless redistribution is allowed.

## Experimental protocol
1. Inspect duplicates, class balance, language and label quality.
2. Create train/validation/test splits. Group by author/source/time if examples are correlated.
3. Fit tokenization/vectorization only on training data.
4. Train a majority-class baseline.
5. Train TF-IDF + Logistic Regression (and optionally Naive Bayes or Linear SVM).
6. Fine-tune or evaluate a pretrained transformer with a clearly documented protocol.
7. Tune only on validation data and evaluate once on the held-out test set.

## Metrics and analysis
Report accuracy, macro-F1, per-class precision/recall and confusion matrix. Inspect false positives and false negatives; analyze negation, sarcasm, ambiguity, domain shift and class imbalance. Record inference time and model size if comparing deployment suitability.

## Deliverables
Dataset card, reproducible notebook, baseline and transformer configurations, comparison table, error analysis and limitations.

## Rubric (100)
| Criterion | Points |
|---|---:|
| Dataset provenance and label audit | 15 |
| Leakage-aware split and preprocessing | 20 |
| Classical baseline | 20 |
| Transformer experiment | 15 |
| Metrics and error analysis | 20 |
| Reproducibility and limitations | 10 |

Do not claim the small synthetic teaching corpus in the module notebook is a valid benchmark. It exists only to demonstrate the workflow.
