# Project — Fashion-MNIST MLP Classifier

## Objective
Train a PyTorch multilayer perceptron to classify the 10 Fashion-MNIST clothing categories. Compare it with a simple baseline and analyze generalization and errors.

## Dataset and provenance
Fashion-MNIST is a public benchmark dataset distributed through torchvision. Record the official dataset reference, license/terms, download date and torchvision version in your report. Do not commit dataset files or model weights to this repository.

## Workflow
1. Inspect class names, image dimensions and class counts.
2. Create train/validation partitions from the training split; preserve the official test split for final evaluation.
3. Normalize using training-set statistics only.
4. Establish a majority-class baseline.
5. Flatten images and train an MLP with a documented architecture.
6. Select hyperparameters using validation data only.
7. Evaluate once on the held-out test set.
8. Inspect confusion matrix and representative incorrect predictions.

## Required reporting
- Test accuracy and macro-F1.
- Per-class precision and recall.
- Training/validation loss curves.
- Confusion matrix and at least 12 misclassified examples.
- Architecture, optimizer, learning rate, batch size, epochs, seed, package versions and hardware.

## Deliverables
Notebook, concise report, plots, error analysis and reproducible setup steps.

## Rubric (100)
| Criterion | Points |
|---|---:|
| Dataset inspection and split integrity | 15 |
| Baseline and model implementation | 25 |
| Correct metrics and held-out evaluation | 20 |
| Error analysis | 15 |
| Interpretation and limitations | 15 |
| Reproducibility and communication | 10 |

**Avoid:** tuning on test data, reporting training accuracy as final performance, or claiming benchmark results without a recorded run.
