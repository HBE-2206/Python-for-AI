# Deep Learning Foundations — Exercises

Use the [PyTorch MLP lab](../notebooks/deep_learning_starter_lab.ipynb). Record code, results and explanations.

## Concept checks
1. What do weights and biases represent in a linear layer?
2. Why does a network need nonlinear activations between linear layers?
3. Explain the difference between logits, probabilities and predicted class IDs.
4. Why does `CrossEntropyLoss` receive raw logits rather than softmax probabilities?
5. Describe the forward pass, loss calculation, backpropagation and optimizer step.
6. Distinguish epoch, batch size, iteration and learning rate.
7. Explain underfitting, overfitting and the purpose of validation data.

## Practical tasks
1. Change the hidden layer widths to 8, 32 and 64; compare validation results.
2. Compare Adam and SGD. State the learning rates used.
3. Remove weight decay and compare training/validation loss curves.
4. Compare batch sizes 16, 64 and 256.
5. Add a confusion matrix and per-class precision/recall.
6. Repeat with at least three random seeds and report mean and standard deviation.

## Submission
- [ ] Notebook runs from a fresh kernel.
- [ ] Experiment settings are recorded.
- [ ] At least two plots are labeled.
- [ ] Validation is not used for gradient updates.
- [ ] Explain one failure mode and one limitation.
