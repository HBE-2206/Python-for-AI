# Convolutional Neural Networks (CNNs)

**Author:** Hazem Elshafey | HBE_2206  
**Goal:** Understand spatial feature learning and compare convolutional models with dense baselines.  
**Status:** Practical shape and optimization notebook added; clean-runtime verification pending.

## Learning outcomes
- Represent image batches as N × C × H × W tensors.
- Explain kernels, channels, stride, padding and feature maps.
- Calculate how convolution and pooling change spatial dimensions.
- Build a CNN with convolution, activation, pooling and classification layers.
- Explain receptive fields, augmentation, normalization and transfer learning.
- Evaluate class-wise performance and inspect errors.

## Study sequence
1. Image tensors and channels.
2. Convolution operation and learned filters.
3. Stride, padding, dilation and output dimensions.
4. ReLU and pooling.
5. Flattening and classification heads.
6. LeNet, AlexNet, VGG and ResNet at an architectural level.
7. Regularization, augmentation and transfer learning.

## Practical notebook
[CNN study lab](notebooks/cnn_starter_lab.ipynb) demonstrates feature-map shapes and one optimization step on synthetic tensors. It does not claim trained Fashion-MNIST accuracy.

## Project
Train a CNN on Fashion-MNIST and compare it with the MLP from the Deep Learning Foundations module. Use identical data splits and report per-class metrics, confusion matrix, misclassified examples and training/inference cost.

## Completion checklist
- [ ] Explain output dimensions for each layer.
- [ ] Run the notebook in a fresh environment.
- [ ] Complete exercises.
- [ ] Complete CNN-vs-MLP project.
- [ ] Document augmentation, limitations and errors.
