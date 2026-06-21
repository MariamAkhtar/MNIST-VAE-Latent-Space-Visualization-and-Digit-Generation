# MNIST-VAE-Latent-Space-Visualization-and-Digit-Generation
A Variational Autoencoder (VAE) project on the MNIST handwritten digits dataset to analyze 2D latent space representations and compare generated digit quality across 5, 15, and 30 training epochs.


# MNIST VAE: Latent Space Visualization and Digit Generation

This project implements a **Variational Autoencoder (VAE)** using **TensorFlow/Keras** to generate handwritten digits from the **MNIST dataset**. The project focuses on understanding how the learned **2D latent space** evolves with training and how the quality of generated digits improves as the number of epochs increases.

## Project Objectives
- Build a Variational Autoencoder (VAE) for handwritten digit generation
- Visualize the **2D latent space** learned by the encoder
- Compare latent space structure after **5, 15, and 30 epochs**
- Generate new handwritten digits from random latent vectors
- Analyze how training duration affects latent space organization and output quality

## Tasks Covered
### Task 1: Visualize the latent space
- Generated 2D scatterplots of the latent space using the encoder output (`z_mean`)
- Used different colors for each digit class (0–9)
- Applied `alpha=0.7` and `s=3` as required

### Task 2: Compare different training epochs
- Trained separate VAE models for:
  - **5 epochs**
  - **15 epochs**
  - **30 epochs**
- Generated latent space visualizations and sample digits for each run

### Task 3: Analyze model behavior
- Compared how the latent space becomes more structured with more training
- Observed improvements in generated digit clarity and realism as epochs increase

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib

## Key Observations
- At **5 epochs**, the latent space is highly overlapping and generated digits are blurry
- At **15 epochs**, clusters begin to form and digits become more recognizable
- At **30 epochs**, the latent space is more organized and generated digits are clearer and more realistic

## Files
- `VAE_MNIST_Assignment.ipynb` – Jupyter notebook containing full implementation and experiments
- `report.pdf` / `report.docx` – assignment analysis and screenshots
