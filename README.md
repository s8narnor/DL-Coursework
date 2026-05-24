# Advanced Deep Learning Coursework

This repository contains my implementations for two advanced Deep Learning assignments, focusing on model robustness, generalization techniques, and generative modeling applied to earth observation data.

## 📂 Repository Structure

### 🔬 Assignment 1: Model Validation and Generalisation in Neural Networks
This project explores the critical challenge of making deep neural networks generalize well to unseen data. It focuses on diagnosing overfitting and implementing empirical strategies to stabilize training.

* **Key Concepts Covered:**
  * **Validation Strategies:** Implementing robust train/validation/test splits and $k$-fold cross-validation for deep architectures.
  * **Regularization Techniques:** Analyzing the effects of Dropout, $L_1$/$L_2$ weight decay, and Batch Normalization on the loss landscape.
  * **Optimization & Convergence:** Comparing convergence rates across different optimizers (SGD, Adam, AdamW) and using learning rate schedulers.
  * **Evaluation Metrics:** Tracking accuracy, precision, recall, F1-score, and plotting confusion matrices to assess true model generalization.

### 🌍 Assignment 2: Variational Autoencoders (VAEs) for Remote Sensing
This project applies unsupervised generative modeling to remote sensing and satellite imagery. It leverages Variational Autoencoders to learn compact, continuous latent representations of complex spatial data.

* **Key Concepts Covered:**
  * **Probabilistic Generative Modeling:** Implementing the VAE architecture with an encoder, decoder, and the reparameterization trick.
  * **Loss Function Optimization:** Balancing Reconstruction Loss (MSE/BCE) and Kullback-Leibler (KL) Divergence to regularize the latent space.
  * **Remote Sensing Application:** Handling multi-spectral satellite imagery, dimensionality reduction, and feature extraction from unstructured spatial data.
  * **Latent Space Exploration:** Visualizing the learned latent space using t-SNE/UMAP and generating novel, synthetic remote sensing patches.

## 🛠️ Tech Stack & Tools
* **Language:** Python
* **Frameworks:** PyTorch / TensorFlow
* **Domain-Specific Libraries:** Rasterio / GDAL (for remote sensing data), Scikit-Learn, Matplotlib, Seaborn

## 🚀 How to Use
1. Clone the repository:
   ```bash
   git clone [https://github.com/s8narnor/DL-Coursework.git](https://github.com/s8narnor/DL-Coursework.git)
