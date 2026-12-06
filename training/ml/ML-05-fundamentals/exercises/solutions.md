# Part 05 — Reference Solutions

These are concise reference answers. Equivalent well-reasoned answers are acceptable.

1. AI is the broad field of systems performing tasks associated with intelligence; ML is a set of methods that learn patterns from data; DL is ML based on multi-layer neural networks.
2. Supervised learning uses labeled examples; unsupervised learning finds structure without target labels; reinforcement learning learns actions through rewards and interaction.
3. Classification predicts categories; regression predicts numeric values.
4. A sample is one observation; a feature is an input variable; a label/target is the desired output; an estimator is a learning object; a prediction is its output for new inputs.
5. Training performance alone measures fit to seen data, not performance on future or unseen observations.
6. Split data first; fit preprocessing and models on training data; tune with validation or cross-validation; evaluate once on the held-out test set.
7. Stratification keeps class proportions approximately consistent across splits; useful when class counts differ.
8. A baseline provides a simple reference and reveals whether a more complex model adds value.
9. Cross-validation repeats fitting/evaluation across folds; it costs more computation and does not remove dataset or distribution bias.
10. Fitting preprocessing on all rows before splitting; using a feature created after the outcome; including future information in a forecasting task.
11. TP: positive correctly predicted; TN: negative correctly predicted; FP: negative predicted positive; FN: positive predicted negative.
12. Accuracy can hide poor minority-class performance when classes are imbalanced.
13. Precision asks how many flagged emails are truly spam; recall asks how much of all spam was caught.
14. Macro F1 computes F1 per class and averages classes equally, regardless of support.
15. MAE averages absolute errors; RMSE squares errors before averaging and taking the root, so large errors weigh more.
16. Negative R² means the model performed worse than predicting the test-set mean under the standard R² definition.
17–20. Results depend on the executed experiment. Report the actual scores and observations from your run; do not copy fabricated metrics.
