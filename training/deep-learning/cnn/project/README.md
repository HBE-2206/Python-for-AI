# Project — Fashion-MNIST CNN vs MLP

## Objective
Train a CNN for 10-class Fashion-MNIST classification and compare it fairly with the MLP from the foundations module.

## Experimental protocol
- Use the same train/validation/test partitions for both models.
- Normalize using training-set statistics.
- Apply augmentation only to training images and document every transform.
- Tune hyperparameters on validation data, not test data.
- Keep random seeds and record hardware and package versions.

## Models
1. Dense MLP baseline: flatten 28×28 input, dense hidden layer(s), output logits.
2. CNN: at least two convolutional blocks followed by a classification head.

## Report
Accuracy, macro-F1, per-class precision/recall, confusion matrix, learning curves, parameter count, training time, inference latency and at least 12 reviewed errors.

## Deliverables
Reproducible notebook, comparison table, plots, error analysis and conclusion.

## Rubric (100)
| Criterion | Points |
|---|---:|
| Fair split and data preprocessing | 15 |
| Correct CNN implementation | 25 |
| Fair comparison with MLP | 20 |
| Metrics and error analysis | 20 |
| Compute/latency discussion | 10 |
| Reproducibility and clarity | 10 |

Do not infer that a CNN is better solely from architecture; conclusions must follow measured results.
