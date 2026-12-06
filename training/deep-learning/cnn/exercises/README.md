# CNN — Exercises

Use the [CNN lab](../notebooks/cnn_starter_lab.ipynb).

## Concept checks
1. What does each input tensor dimension N, C, H and W mean?
2. How do stride and padding affect convolution output size?
3. What is a feature map? What is a receptive field?
4. Compare max pooling with average pooling.
5. Why is flattening needed before a conventional dense classifier?
6. Explain why augmentation must be applied only to training data.
7. Compare a CNN with an MLP for image inputs.

## Practical tasks
1. Change the first convolution from 8 to 16 output channels and inspect shapes.
2. Change pooling size and calculate the resulting feature dimensions.
3. Remove dropout and describe the expected regularization effect.
4. Add a second convolutional block and count parameters.
5. Train on Fashion-MNIST and compare with the MLP baseline using the same split.
6. Inspect at least 12 incorrect predictions and group the failure patterns.

## Submission
- [ ] Show tensor shapes after each major block.
- [ ] Record parameter count and training time.
- [ ] Report per-class precision/recall and confusion matrix.
- [ ] Explain at least one architectural trade-off.
