# Linear Algebra Semester Project — Fall 2026

**Linear Regression & the Rayleigh Quotient**

This repository contains the implementation and analysis of two major applications of Linear Algebra, developed as part of the Fall 2026 Linear Algebra semester project.

The project explores numerical methods, matrix decompositions, optimization techniques, and eigenvalue-based algorithms through practical implementations in Python.

## Project Overview

The project is divided into two independent parts.

### Part A — Linear Regression from Scratch

Implementation of linear regression using fundamental Linear Algebra concepts, with the Auto MPG dataset.

Topics covered:

- Data preprocessing and feature standardization
- One-hot encoding and design matrices
- Normal Equations
- Modified Gram–Schmidt QR Decomposition
- Back Substitution
- Batch Gradient Descent
- Numerical stability and condition numbers
- Model evaluation and comparison with Scikit-learn
- Residual analysis and geometric interpretation of linear regression

### Part B — Rayleigh Quotient and Its Applications

Exploration of the Rayleigh Quotient and its applications using the Wine dataset.

Topics covered:

- Rayleigh Quotient and its mathematical properties
- Power Iteration
- Rayleigh Quotient Iteration (RQI)
- Principal Component Analysis (PCA)
- Fisher's Linear Discriminant Analysis (LDA)
- Between-class and within-class scatter matrices
- Spectral Graph Partitioning
- Graph Laplacians and Fiedler Vectors

## Datasets

The project uses two datasets:

| Dataset | Application |
|---|---|
| Auto MPG | Linear Regression |
| Wine | Rayleigh Quotient, PCA, LDA, and Spectral Partitioning |

## Technologies & Libraries

- Python 3.10+
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
linear-algebra-semester-project/
│
├── part A.ipynb
├── part B.ipynb
├── report.pdf
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd linear-algebra-semester-project
```

### 2. Create a Virtual Environment (Optional)

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Project

Open the notebooks using Jupyter Notebook:

```bash
jupyter notebook
```

Run `part A.ipynb` and `part B.ipynb` sequentially to reproduce the implementations, results, and visualizations.

## Implementation Guidelines

The project emphasizes implementing mathematical algorithms from scratch rather than relying entirely on pre-built machine learning functions.

NumPy is used for permitted matrix operations and numerical computations, while Scikit-learn is used for specified comparisons and verification.

Reproducibility is maintained using random state 42 and NumPy's random seed.

## Academic Context

**Course:** Linear Algebra — Fall 2026  
**Institution:** National University of Computer and Emerging Sciences (FAST-NUCES)

**Project Title:** Linear Regression & the Rayleigh Quotient

---

*This repository documents the practical application of Linear Algebra concepts through mathematical derivations, algorithm implementation, numerical experiments, and data analysis.*
