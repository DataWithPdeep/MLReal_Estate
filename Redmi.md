
#  Dragon Real Estate Price Predictor

A Machine Learning project to predict real estate house prices using regression models and Scikit-learn pipelines.

---

# Project Description

This project focuses on predicting house prices (`MEDV`) using various housing-related features.
It demonstrates a complete **end-to-end Machine Learning workflow**, including:

- Data loading
- Exploratory Data Analysis (EDA)
- Train-Test splitting
- Feature engineering
- Data preprocessing using pipelines
- Model training
- Model evaluation using RMSE and Cross-Validation

---

# Dataset Information

- **File Name:** `data.csv`
- **Target Variable:** `MEDV`
- **Important Features:**
  - `RM` – Average number of rooms per dwelling
  - `LSTAT` – % lower status population
  - `ZN` – Proportion of residential land
  - `TAX` – Property tax rate
  - `CHAS` – Charles River dummy variable

---

## ⚙️ Tech Stack Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn


#  Data Loading & Exploration
- Dataset loaded using Pandas
- `.info()`, `.describe()` and value counts used for analysis

# Train-Test Splitting
- Normal Train-Test split (80/20)
- Stratified sampling applied on `CHAS` feature

#  Exploratory Data Analysis
- Correlation matrix
- Scatter matrix
- Feature vs target plots

# Feature Engineering
- Created a new feature:
