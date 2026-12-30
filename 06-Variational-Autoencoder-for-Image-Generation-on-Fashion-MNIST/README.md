
# Variational Autoencoder (VAE) on Fashion-MNIST

## Overview
This project implements a Variational Autoencoder (VAE) using TensorFlow and Keras to learn latent representations of Fashion-MNIST images and generate new clothing images.

## Dataset
The [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) dataset contains 70,000 grayscale images across 10 clothing categories.

- Image dimensions: 28 × 28 pixels
- Number of classes: 10
- Pixel values: Normalized to the range [0, 1]

**Note:** The original training and test sets were combined and used for training.

## Model Architecture
The VAE consists of three main components:

- **Encoder:** Maps input images to the mean and log variance of a latent probability distribution.
- **Sampling Layer:** Uses the reparameterization trick to sample latent vectors.
- **Decoder:** Reconstructs images from sampled latent vectors.

The latent dimension is set to 2 to enable visualization of the latent space.

## Loss Function
The model is trained using a combination of two loss terms:

- **Reconstruction Loss:** Measures the difference between input and reconstructed images.
- **KL Divergence:** Regularizes the latent distribution toward a standard normal distribution.

**Total Loss = Reconstruction Loss + KL Divergence**

## Training Configuration

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Batch Size | 128 |
| Epochs | 30 |
| Latent Dimension | 2 |

## Results
The notebook includes:

- Image reconstruction.
- Visualization of the 2D latent space.
- Generation of new images by sampling from the latent space.

The total training loss decreased from approximately **298.5** in the first epoch to **259.4** in the final epoch.

## Limitations
- The training and test sets were combined; therefore, no independent test evaluation was performed.
- The latent dimension was limited to 2 for visualization purposes.

## Technologies
- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn

## Reference
Original notebook: Kaggle – Variational Autoencoders
