# MLP Function Approximation on Sine Function

## Overview
This exercise implements a Multi-Layer Perceptron (MLP) to approximate the sine function:

\[
y = \sin(x), \quad 0 \leq x \leq 6
\]

Unlike previous exercises, the dataset was generated using the mathematical function itself.

## Dataset
- 600 samples generated using `np.linspace(0, 6, 600)`.
- Input: X values.
- Target: Sine of X.
- Train/Test split: 80% / 20%.

## Model Architecture
- Input layer: 1 neuron
- Hidden layers: 64 and 64 neurons (ReLU)
- Output layer: 1 neuron (Linear)

## Training Configuration
- Optimizer: Adam
- Loss function: Mean Squared Error (MSE)
- Epochs: 120

## Evaluation
- Test MSE: **0.00502**

The model learned to approximate the sine function, and its predictions were compared with the original function using a plot.

## Conclusion
The experiment demonstrates how an MLP can learn and approximate a nonlinear mathematical function using generated training data.
