# house-price-regression

# House Price Regression - SVR Model

This project focuses on predicting house prices using machine learning regression techniques.

---

## Project Overview

The objective is to estimate house sale prices based on numerical property features extracted from the dataset.

Target variable:
- `SalePrice`

Example features used:
- GrLivArea
- OverallQual
- TotalBsmtSF
- GarageArea
- YearBuilt

---

## Model Used

- Support Vector Regression (SVR) with RBF kernel

---

## Why SVR?

SVR is capable of modeling non-linear relationships and works well on structured numerical datasets. The RBF kernel allows the model to capture complex patterns between property features and price.

---

## Preprocessing

- Missing values handled using median imputation
- Feature scaling applied using StandardScaler
- Train/Test split for evaluation
- Hyperparameter tuning using GridSearchCV

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn

---

## Purpose

This project demonstrates regression modeling, feature preprocessing, and hyperparameter tuning using Support Vector Machines.