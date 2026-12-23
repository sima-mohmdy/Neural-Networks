
# MLP Regression on Forest Fires Dataset

## Overview
In this exercise, an Artificial Neural Network (ANN) based on a Multi-Layer Perceptron (MLP) was implemented to predict the burned area of forest fires using meteorological and spatial features.

## Dataset
- **Dataset:** Forest Fires Dataset
- **Samples:** 513 (after removing 4 duplicate rows)
- **Input Features:** 27 (after one-hot encoding categorical features)
- **Target:** `area` (burned area in hectares)
- **Task:** Regression

### Preprocessing
- Removed duplicate rows.
- Checked for missing values.
- Applied one-hot encoding to `month` and `day`.
- Applied `log1p` transformation to the target variable to reduce its skewness.
- Split the dataset into training (70%), validation (15%), and testing (15%) sets.
- Applied StandardScaler to input features, fitting it only on the training set.

## Model Architecture
All three models used the same general MLP architecture:
- Input layer: 27 features
- Hidden layers: 128, 64, and 32 neurons
- Dropout layers: 0.3 and 0.2
- Output layer: 1 neuron (linear activation, except Type 2 which used Softplus)

## Experiments and Results

Three combinations of activation functions, loss functions, and optimizers were evaluated.

| Model | Activation Function | Loss Function | Optimizer | Test MAE | Test MSE | Test R² |
|---|---|---|---|---:|---:|---:|
| Type 1 | Tanh | Mean Squared Error (MSE) | Adam | 0.480 | 0.325 | 0.248 |
| Type 2 | ReLU | Mean Squared Logarithmic Error (MSLE) | SGD | 1.218 | 5.768 | -0.700 |
| Type 3 | LeakyReLU | Mean Absolute Error (MAE) | RMSprop | 0.888 | 6.629 | -1.709 |

*Note: Evaluation metrics are reported in the log-transformed target space.*

## Conclusion
Among the three configurations, **Type 1 (Tanh + MSE + Adam)** achieved the best overall performance, with the lowest test MAE and MSE and the highest R² score.

The results indicate that predicting burned area is challenging due to the highly skewed target distribution, the large number of zero values, and the relatively small dataset size.
The available meteorological and spatial features may not fully capture the factors influencing the final burned area.
