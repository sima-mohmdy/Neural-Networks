
# MLP Classification on Wine Dataset

## Overview

This assignment focuses on **multiclass classification** using a Multi-Layer Perceptron (MLP) neural network.

The objective is to investigate the performance of different combinations of activation functions, loss functions, and optimization algorithms on the Wine dataset.

## Dataset

The dataset used in this assignment is the **Wine Recognition Dataset**, which contains:

- 178 samples
- 13 numerical features
- 3 target classes
- No missing values

## Data Preprocessing

The following preprocessing steps were applied:

- Splitting the dataset into training, validation, and test sets (65%, 17.5%, and 17.5%).
- Stratified splitting to preserve class proportions.
- Feature standardization using `StandardScaler`.
- One-hot encoding of target labels.

## Model Architecture

A Multi-Layer Perceptron (MLP) was implemented using TensorFlow/Keras.

The network architecture consists of:

- Input layer: 13 features
- Hidden layer 1: 64 neurons
- Dropout: 0.2
- Hidden layer 2: 32 neurons
- Dropout: 0.1
- Output layer: 3 neurons with Softmax activation

Early Stopping was also used during training.

## Experiments

Three different configurations were evaluated:

| Model | Activation Function | Loss Function | Optimizer |
|---|---|---|---|
| Type 1 | ReLU | Categorical Crossentropy | Adam |
| Type 2 | Tanh | Kullback-Leibler Divergence | SGD |
| Type 3 | LeakyReLU | Mean Squared Error (MSE) | RMSprop |

## Results

The models were evaluated using training, validation, and test accuracy.

| Model | Training Accuracy | Validation Accuracy | Test Accuracy |
|---|---:|---:|---:|
| Type 1 | 98.26% | 87.10% | 84.38% |
| Type 2 | 93.04% | 87.10% | 93.75% |
| Type 3 | 99.13% | 90.32% | 96.88% |

### Best Performance

**Type 3 (LeakyReLU + MSE + RMSprop)** achieved the highest test accuracy of **96.88%**, correctly classifying 31 out of 32 test samples.

## Technologies & Libraries

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Conclusion

Three MLP configurations were implemented and compared on the Wine Recognition Dataset.

Among the evaluated configurations, Type 3 achieved the highest test accuracy. The experiments demonstrate how different activation functions, loss functions, and optimizers can affect neural network classification performance.
