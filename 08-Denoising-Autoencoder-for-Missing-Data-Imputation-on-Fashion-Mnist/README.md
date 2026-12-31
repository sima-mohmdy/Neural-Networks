# Denoising Autoencoder for Missing Data Imputation

## Overview
This project implements a **Denoising Autoencoder (DAE)** to impute missing numerical values in the Titanic dataset.

The model learns to reconstruct clean input data from corrupted versions of the same data. Its imputation performance is evaluated against a simple median-based baseline.

## Dataset
- **Dataset:** Titanic
- **Total samples:** 891
- **Total features:** 12
- **Selected numerical features:** `Age`, `Fare`, `SibSp`, `Parch`

Rows containing missing values in the selected numerical features were excluded during the initial model training and evaluation preparation.

## Methodology

### 1. Data Preparation
- Selected four numerical features.
- Extracted complete rows for model training and evaluation.
- Split the data into training and testing sets (80/20).
- Applied `StandardScaler`, fitted only on the training data.

### 2. Denoising Autoencoder Architecture

The autoencoder uses a symmetric fully connected architecture:

- Input layer: 4 features
- Dense(16, ReLU)
- Dense(8, ReLU)
- Bottleneck: Dense(2, ReLU)
- Dense(8, ReLU)
- Dense(16, ReLU)
- Output layer: Dense(4, Linear)

**Training configuration:**
- Optimizer: Adam
- Learning rate: 0.001
- Loss function: Mean Squared Error (MSE)
- Gaussian noise and masking corruption
- Early Stopping with patience of 20 epochs

The model receives corrupted inputs and learns to reconstruct the original clean data.

### 3. Evaluation
The trained model was evaluated on artificially masked values from the test set.

Its performance was compared with a median imputation baseline using MAE and RMSE.

## Results

| Metric | Autoencoder | Median Baseline |
|---|---:|---:|
| MAE | 6.0245 | 5.7852 |
| RMSE | 12.0707 | 12.4101 |

### Per-Feature MAE

| Feature | Autoencoder | Median |
|---|---:|---:|
| Age | 10.3254 | 10.7692 |
| Fare | 15.5544 | 13.7449 |
| SibSp | 0.6524 | 0.6279 |
| Parch | 0.4587 | 0.5000 |

The autoencoder achieved better MAE for **Age** and **Parch**, while the median baseline performed better for **Fare** and **SibSp**.

Although the autoencoder achieved a lower RMSE, the median baseline obtained a slightly lower overall MAE. Therefore, the results indicate mixed performance rather than a consistent improvement over median imputation.

## Final Imputation
The trained autoencoder was used to impute missing values in the selected numerical features.

Additional preprocessing included:
- Median-independent autoencoder predictions for numerical missing values.
- Mode imputation for `Embarked`.
- Rounding and non-negative clipping for `SibSp` and `Parch`.

The resulting dataset contained 891 rows and 12 columns and was saved as `titanic_imputed.csv`.

## Technologies
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Notebook
`Denoising_Autoencoder_Imputation.ipynb`

The notebook contains data preparation, model construction, training, evaluation, baseline comparison, and final imputation.
