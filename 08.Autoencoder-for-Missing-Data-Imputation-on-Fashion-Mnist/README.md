# Autoencoder for Missing Data Imputation

## Overview
This project explores the use of an **Autoencoder Neural Network** for handling missing values in a dataset.

The main objective is to learn relationships between features and use the trained autoencoder to reconstruct missing values.

## Dataset
- **Dataset:** Titanic
- **Source:** Kaggle
- **Task:** Missing Value Imputation

## Methodology

The project follows these main steps:

1. **Data Preprocessing:** Loading the dataset, identifying missing values, and preparing the features.
2. **Autoencoder Architecture:** Building an encoder-decoder neural network.
3. **Model Training:** Training the autoencoder to learn patterns and relationships between features.
4. **Missing Value Imputation:** Using the trained model to estimate missing values.
5. **Evaluation:** Examining the imputed results and assessing the model's performance.

## Technologies
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Notebook
`Autoencoder_for_Missing_Data_Imputation.ipynb`

The notebook contains the complete implementation, including data preprocessing, model construction, training, and missing value imputation.
