# Linear Algebra Fall 2026 – Semester Project

**Project Title:** Linear Regression & the Rayleigh Quotient

## Project Overview

This project explores two major applications of linear algebra:

- **Part A – Linear Regression:** Implementation of linear regression from scratch using Normal Equations, Modified Gram–Schmidt QR Decomposition, and Batch Gradient Descent. Results are compared with Scikit-learn.
- **Part B – Rayleigh Quotient:** Implementation and application of the Rayleigh Quotient, Power Iteration, Rayleigh Quotient Iteration (RQI), Principal Component Analysis (PCA), Fisher's Linear Discriminant (LDA), and Spectral Graph Partitioning.

## Project Structure

```text
Linear-Algebra_Final-Project/
│
├── part A.ipynb
├── part B.ipynb
├── README.md
├── requirements.txt
└── report.pdf
```

## Technologies and Libraries

- Python 3.10 or later
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Installation and Setup

### 1. Clone the Repository

```powershell
git clone https://github.com/i253123-aa/Linear-Algebra_Final-Project.git
```

### 2. Navigate to the Project Directory

```powershell
cd Linear-Algebra_Final-Project
```

### 3. Create a Virtual Environment

```powershell
py -3 -m venv .venv
```

### 4. Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the environment again:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```powershell
py -m pip install --upgrade pip
py -m pip install -r requirements.txt
```

## Running the Project

The project consists of two independent Jupyter notebooks.

### Part A – Linear Regression

Open and run:

```text
part A.ipynb
```

This notebook covers:

- Auto MPG dataset preparation and preprocessing.
- Normal Equations.
- Modified Gram–Schmidt QR Decomposition.
- Batch Gradient Descent.
- Comparison with Scikit-learn Linear Regression.
- Model evaluation and residual diagnostics.

### Part B – Rayleigh Quotient

Open and run:

```text
part B.ipynb
```

This notebook covers:

- Rayleigh Quotient properties.
- Power Iteration and Rayleigh Quotient Iteration.
- Principal Component Analysis (PCA).
- Fisher's Linear Discriminant (LDA).
- Spectral Graph Partitioning.

### Opening Jupyter Notebook

If Jupyter Notebook is installed, run:

```powershell
jupyter notebook
```

Alternatively, open the project folder in Visual Studio Code and use its Jupyter Notebook support.

**Important:** Run each notebook from top to bottom to reproduce the results and visualizations.

## Datasets

**Part A:** Auto MPG dataset, loaded using Seaborn or the provided CSV dataset.

**Part B:** Wine dataset, loaded using `sklearn.datasets.load_wine()`.

An internet connection may be required when downloading datasets for the first time.

## Reproducibility

- Random seed: 42
- Train/test split: 80/20
- Random state: 42
- Feature standardization is performed using training data statistics where applicable.

## Academic Note

The project implements the required mathematical algorithms manually using NumPy operations. Scikit-learn is used for dataset loading and comparison/verification where permitted by the project instructions.

---

**Course:** Linear Algebra – Fall 2026  
**Project:** Semester Project  
**Topic:** Linear Regression & the Rayleigh Quotient
