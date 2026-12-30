# Autoencoder for Missing Data Imputation

## Overview
This project demonstrates the use of an Autoencoder neural network for handling missing values in the Titanic dataset.

The Autoencoder learns to reconstruct input features through a compressed representation (bottleneck layer). The reconstructed features are then used by an XGBoost classifier to predict passenger survival.

## Dataset
- **Titanic Dataset (Kaggle)**
- Training data: `train.csv`
- Test data: `test.csv`

## Implementation Steps
1. **Exploratory Data Analysis (EDA):** Examine dataset features and identify missing values.
2. **Data Preprocessing:** Normalize ticket numbers, extract titles from passenger names, and handle missing values.
3. **Missing Value Imputation:** Fill missing values using random sampling from available training data.
4. **Feature Encoding:** Apply One-Hot Encoding to low-cardinality categorical features and Count Encoding to high-cardinality categorical features.
5. **Feature Scaling:** Standardize numerical and encoded categorical features using StandardScaler.
6. **Autoencoder Construction:** Build a fully connected Autoencoder with a 10-neuron bottleneck layer.
7. **Model Training:** Train the Autoencoder to reconstruct input features.
8. **Feature Reconstruction:** Generate reconstructed feature representations using the trained Autoencoder.
9. **Classification:** Train an XGBoost classifier on the reconstructed features to predict passenger survival.
10. **Prediction:** Generate predictions for the Kaggle test dataset and create a submission file.

## Model Architecture

| Layer | Neurons | Activation |
|---|---:|---|
| Input | Input dimension | — |
| Encoder | 20 | GELU |
| Encoder | 16 | GELU |
| Bottleneck | 10 | GELU |
| Decoder | 16 | GELU |
| Decoder | 20 | GELU |
| Output | Input dimension | Linear |

## Technologies
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow / Keras
- Category Encoders
- XGBoost

## Results

| Metric | Score |
|---|---:|
| Training Accuracy | 91.17% |
| Test Accuracy | 77.58% |

## Output
The notebook generates `submission.csv`, containing passenger IDs and predicted survival labels, ready for submission to the Kaggle Titanic competition.

## Reference
[Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic)
