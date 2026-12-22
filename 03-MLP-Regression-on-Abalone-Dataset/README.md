# MLP Regression on Abalone Dataset

## Overview
This project implements a Multi-Layer Perceptron (MLP) neural network for a regression task using the Abalone dataset. The goal is to predict the number of rings of an abalone based on its physical measurements.

Three different combinations of activation functions, loss functions, and optimizers are implemented and evaluated.

## Dataset
- **Dataset:** Abalone
- **Samples:** 4,177
- **Input Features:** 9 (after one-hot encoding)
- **Target:** Rings

The dataset contains physical measurements such as length, diameter, height, and different weight measurements.

## Preprocessing
- Converted the categorical `Sex` feature into numerical values using one-hot encoding.
- Separated input features and target variable.
- Split the dataset into training (70%), validation (15%), and testing (15%) sets.
- Applied StandardScaler to normalize the input features.
- Fitted the scaler only on the training data to prevent data leakage.

## Model Architecture
All three models use the same general architecture, with different activation functions:

- Input layer: 9 features
- Dense layer: 128 neurons
- Dropout: 0.3
- Dense layer: 64 neurons
- Dropout: 0.2
- Dense layer: 32 neurons
- Dropout: 0.2
- Output layer: 1 neuron (linear activation)

## Model Experiments

Three configurations were tested:

| Model | Activation Function | Loss Function | Optimizer |
|---|---|---|---|
| Type 1 | Tanh | Mean Squared Error (MSE) | Adam |
| Type 2 | ReLU | Mean Squared Logarithmic Error (MSLE) | SGD |
| Type 3 | Leaky ReLU | Mean Absolute Error (MAE) | RMSprop |

## Training Configuration
- Epochs: 50
- Batch size: 32
- Early Stopping:
  - Monitor: `val_loss`
  - Patience: 15
  - Restore best weights: True

## Results

The models were evaluated using MAE, MSE, RMSE, and R² score.

| Model | MAE | MSE | R² Score |
|---|---:|---:|---:|
| Type 1 | 1.4950 | **4.3246** | **0.5721** |
| Type 2 | 1.5774 | 5.0875 | 0.4965 |
| Type 3 | **1.4248** | 4.4093 | 0.5637 |

## Conclusion
Type 3 achieved the lowest MAE and RMSE, while Type 1 achieved the lowest MSE and highest R² score. Overall, both models performed similarly, whereas Type 2 showed comparatively weaker results.

This experiment demonstrates how different activation functions, loss functions, and optimizers can affect the performance of an MLP regression model.

## Technologies
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
