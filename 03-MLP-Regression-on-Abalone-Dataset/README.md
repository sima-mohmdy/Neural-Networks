# MLP Regression on Abalone Dataset

## Overview
This project focuses on implementing a Multi-Layer Perceptron (MLP) neural network for a regression task using the Abalone dataset. The goal is to predict the number of rings (`Rings`) based on the physical measurements of abalones.

Three different combinations of activation functions, loss functions, and optimizers were implemented and evaluated.

## Dataset
- **Dataset:** Abalone Dataset
- **Samples:** 4,177
- **Input Features:** 8 original features (9 after one-hot encoding)
- **Target:** `Rings`
- **Task:** Regression

### Features
- Sex
- Length
- Diameter
- Height
- Whole weight
- Shucked weight
- Viscera weight
- Shell weight

## Preprocessing
- Converted the categorical `Sex` feature into numerical features using One-Hot Encoding (`drop_first=True`).
- Separated the input features (`X`) and target variable (`y`).
- Split the dataset into training, validation, and test sets:
  - Training: 70%
  - Validation: 15%
  - Test: 15%
- Applied StandardScaler to normalize the input features.
- The scaler was fitted only on the training data and then applied to the validation and test sets to prevent data leakage.

## Model Architecture
All three models use the same MLP architecture, with different activation functions:

- Input Layer: 9 features
- Hidden Layer 1: 128 neurons + Dropout (0.3)
- Hidden Layer 2: 64 neurons + Dropout (0.2)
- Hidden Layer 3: 32 neurons + Dropout (0.2)
- Output Layer: 1 neuron with linear activation

## Model Experiments

Three configurations were implemented:

| Model | Activation Function | Loss Function | Optimizer |
|---|---|---|---|
| Type 1 | tanh | Mean Squared Error (MSE) | Adam |
| Type 2 | ReLU | Mean Squared Logarithmic Error (MSLE) | SGD |
| Type 3 | LeakyReLU | Mean Absolute Error (MAE) | RMSprop |

## Training Configuration
- **Epochs:** 50
- **Batch Size:** 32
- **Early Stopping:**
  - Monitor: `val_loss`
  - Patience: 15
  - Restore best weights: True
- **Evaluation Metrics:** MAE, MSE, RMSE, and R² Score

## Results

The models were evaluated on the test set.

| Model | MAE | MSE | R² Score |
|---|---:|---:|---:|
| Type 1 | 1.4950 | 4.3246 | 0.5721 |
| Type 2 | 1.5461 | 5.0083 | 0.5044 |
| Type 3 | 1.4248 | 4.4093 | 0.5637 |

### Conclusion
All three models were able to learn the relationship between the input features and the target variable.

- **Type 1** achieved the lowest MSE and the highest R² score.
- **Type 2** showed comparatively weaker performance across the evaluation metrics.
- **Type 3** achieved the lowest MAE, indicating the smallest average absolute prediction error.

Overall, Type 1 and Type 3 achieved relatively close results, with their performance depending on the evaluation metric.

## Technologies
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
