# MLP Binary Classification on Titanic Dataset

## Overview
This project implements a Multi-Layer Perceptron (MLP) neural network for binary classification using the Titanic dataset. The goal is to predict whether a passenger survived the Titanic disaster based on passenger information.

## Dataset
- **Dataset:** Titanic Dataset
- **Source:** Kaggle
- **Training samples:** 891
- **Features:** 9 selected features after preprocessing
- **Target:** `Survived` (0 = Not Survived, 1 = Survived)

## Data Preprocessing
- Handled missing values using median and mode imputation.
- Removed `PassengerId`, `Name`, `Cabin`, and `Ticket` columns.
- Encoded the `Sex` feature using binary encoding.
- Applied one-hot encoding to the `Embarked` feature.
- Standardized numerical features using `StandardScaler`.
- Split the data into training (65%), validation (17.5%), and testing (17.5%) sets.

## Model Architecture
The MLP architecture consists of:
- Input layer: 9 features
- Hidden layer 1: 64 neurons
- Dropout: 0.2
- Hidden layer 2: 32 neurons
- Dropout: 0.1
- Output layer: 1 neuron with Sigmoid activation

## Model Experiments
Three combinations of activation functions, loss functions, and optimizers were evaluated.

| Model | Activation | Loss Function | Optimizer |
|---|---|---|---|
| Type 1 | ReLU | Binary Crossentropy | Adam |
| Type 2 | Tanh | Kullback-Leibler Divergence | SGD |
| Type 3 | LeakyReLU | Mean Squared Error (MSE) | RMSprop |

## Training Configuration
- Epochs: 25
- Batch size: 128
- Early Stopping: Patience = 4
- Min Delta: 0.001
- Restore Best Weights: True

## Results

| Model | Test Accuracy | F1-Score (Survived) |
|---|---:|---:|
| Type 1 | 79.49% | 0.72 |
| Type 2 | 59.62% | 0.64 |
| Type 3 | **80.13%** | **0.73** |

## Conclusion
Among the three experimental configurations, Type 3 (LeakyReLU + MSE + RMSprop) achieved the best test accuracy and F1-score for the survived class, with Type 1 (ReLU + Binary Crossentropy + Adam) showing comparable performance.

This experiment demonstrates how different combinations of activation functions, loss functions, and optimizers can affect MLP performance in binary classification tasks.

## Technologies
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
