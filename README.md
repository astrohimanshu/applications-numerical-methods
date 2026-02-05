# Applications of Numerical Methods in Data Science and Computer Vision

This repository demonstrates how **numerical methods and linear algebra** can be applied to solve **real-world data science and computer vision problems**.  
The focus is on **mathematical modeling, algorithmic reasoning, and interpretable results**, rather than black-box implementations.

The implementations are written in **Python** and executed in **Jupyter / Google Colab**, with **visual outputs** included for clarity and reproducibility.

---

## 📌 Contents

### 1. Image Inpainting Using Partial Differential Equations (PDEs)
- Laplace equation–based image inpainting
- Finite difference discretization (five-point stencil)
- Solution using **Successive Over-Relaxation (SOR)**
- Binary masking for damaged region handling
- Visualization of original image, damaged mask, and reconstructed image

### 2. Anomaly Detection Using Principal Component Analysis (PCA)
- PCA-based anomaly detection via reconstruction error
- Application on the **Olivetti Faces dataset**
- Artificial anomaly creation by image inversion
- Visualization of original images, reconstructions, and error maps

### 3. PCA via Singular Value Decomposition (SVD)
- Manual PCA implementation using SVD
- Mean-centering and basis construction
- Encoding and decoding using leading singular vectors
- Mathematical interpretation of inverse transformation
- Comparison with sklearn PCA

---

## 🧠 Key Concepts Demonstrated

- Finite difference methods for PDEs  
- Sparse linear systems and iterative solvers  
- Convergence behavior of numerical algorithms  
- Orthogonal projections and subspace methods  
- Data-driven basis representations  
- Reconstruction error as an anomaly metric  

---

## 📐 Project 1: Image Inpainting Using the Laplace Equation

### Problem Statement
Given an image with missing or corrupted pixels, reconstruct the damaged region using surrounding pixel information.

### Mathematical Model
- The damaged region is assumed to satisfy the **Laplace equation**:
  \[
  \nabla^2 u(x,y) = 0
  \]
- The equation is discretized using **second-order central differences**, leading to a sparse linear system.
- The system is solved iteratively using the **SOR method**.

### Highlights
- Binary mask ensures boundary pixels remain fixed
- Iterative convergence monitored via residual norm
- Smooth and visually coherent reconstructions

### Result Visualization
- Original image with missing pixels  
- Binary damage mask  
- Inpainted image after convergence  

---

## 📊 Project 2: PCA-Based Anomaly Detection

### Idea
PCA learns a low-dimensional subspace capturing dominant data structure.  
Samples that do not conform to this structure produce **high reconstruction errors**, making PCA suitable for anomaly detection.

### Dataset
- **Olivetti Faces Dataset** (400 grayscale face images, 64×64)
- Dataset loaded from `.mat` format for Colab compatibility

### Anomaly Creation
- Selected images are flipped upside down
- These images violate learned facial structure

### Methodology
1. Fit PCA on normal data
2. Project data to low-dimensional subspace
3. Reconstruct images
4. Compute reconstruction error:
   \[
   \|\mathbf{x} - \hat{\mathbf{x}}\|_2^2
   \]

### Results
- Normal faces reconstruct well
- Anomalous faces show visibly distorted reconstructions
- Reconstruction error is significantly higher for anomalies
- Pixel-wise error maps clearly localize anomalies

---

## 🔁 Project 3: PCA Using Singular Value Decomposition (SVD)

### Motivation
To demonstrate that PCA is fundamentally a **numerical linear algebra method**, not a library abstraction.

### Steps
- Compute average face
- Center data matrix
- Apply SVD:
  \[
  X_c^T = U \Sigma V^T
  \]
- Use leading singular vectors for encoding and decoding

### Insight
- Decoding is the inverse transform due to orthonormality:
  \[
  \hat{X} = U_k U_k^T (X - \mu) + \mu
  \]
- As the number of retained components increases:
  \[
  U_k U_k^T \rightarrow I
  \]

---

## 🔍 Interpretation & Takeaways

- Numerical PDEs provide principled solutions for image reconstruction
- Iterative solvers like SOR are efficient for large sparse systems
- PCA acts as a **data-driven transform**, analogous to Fourier analysis
- Reconstruction error is a powerful and interpretable anomaly signal
- Linear algebra concepts directly translate into practical ML workflows

---

## 🛠 Tools & Libraries

- Python
- NumPy
- SciPy
- Matplotlib
- scikit-learn
- Jupyter / Google Colab

---

## 📎 How to Run

1. Open the notebook in Jupyter or Google Colab
2. Upload the required dataset files (instructions included)
3. Run all cells to reproduce results and visualizations

---

## 🎯 Why This Repository

This project demonstrates the ability to:
- Translate mathematical models into working algorithms
- Apply numerical methods to real datasets
- Produce interpretable, visual results
- Bridge theory and practical machine learning

---

## 📬 Author

**Himanshu**  
M.Tech – Computational Data Science  
Interests: Numerical Methods, Linear Algebra, Machine Learning, Optimization  

---

