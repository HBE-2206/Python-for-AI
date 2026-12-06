# Deep Learning Foundations

**Author:** Hazem Elshafey | HBE_2206  
**Goal:** Understand neural-network training with PyTorch before moving to CNNs and sequence models.  
**Status:** Substantive notebook content added; clean-runtime execution verification pending.

## Learning outcomes
- Explain neurons, weights, biases, layers and nonlinear activations.
- Work with tensor shapes, devices and automatic differentiation.
- Explain forward propagation, loss, backpropagation and gradient descent.
- Implement mini-batch training and validation loops.
- Interpret learning curves and diagnose underfitting/overfitting.
- Use reproducible seeds and separate validation from test data.

## Concepts in order
1. Perceptron and multilayer perceptron (MLP).
2. Linear layers, ReLU and output logits.
3. Regression versus classification losses.
4. Backpropagation, SGD, momentum and Adam.
5. Epochs, batches, learning rate and weight decay.
6. Dropout, initialization, validation and generalization.

## Practical lab
[Open the PyTorch MLP notebook](notebooks/deep_learning_starter_lab.ipynb). It uses generated data to teach tensor flow and a complete training/validation loop without a dataset download.

## Environment
Python 3.10+ recommended. Install PyTorch using the selector for your operating system and compute platform at the official PyTorch install page, then install Matplotlib and Jupyter:
```bash
python -m pip install matplotlib jupyter
jupyter notebook
```

## Next project
Train an MLP on Fashion-MNIST, compare against a simple majority-class baseline, and report learning curves, confusion matrix, per-class metrics and misclassified examples. See [project brief](project/README.md).

## Completion
- [ ] Explain tensor dimensions and logits.
- [ ] Run the notebook top-to-bottom.
- [ ] Complete exercises.
- [ ] Complete Fashion-MNIST project with a held-out test set.
- [ ] Discuss limitations and reproducibility.

**Do not mark Run-Verified until the notebook passes a clean run.**
