# Linear Regression Projects

This repository contains implementations of **Linear Regression models** applied to multiple real-world datasets, including housing price prediction and wine quality estimation. The focus is on data preprocessing, feature engineering, and performance evaluation using standard regression metrics.

---

## Overview

The repository demonstrates:

* End-to-end regression pipelines
* Data cleaning and preprocessing techniques
* Feature scaling and outlier removal
* Model training using `LinearRegression` from scikit-learn
* Evaluation using metrics such as **R² score** and **Mean Squared Error (MSE)**

---

## Datasets Used

### 1. Housing Prices Dataset

* Target: `price`
* Key features:

  * `sqft_living`, `sqft_lot`
  * `bedrooms`, `bathrooms`
  * `floors`, `waterfront`, `view`
  * Engineered feature: `sqft_total = sqft_above + sqft_basement`

### 2. Wine Quality Dataset

* Target: `quality`
* Features:

  * Chemical properties such as acidity, pH, alcohol, sulphates, etc.
* Dataset size: 1599 samples, 12 columns 

---

## Project Structure

```
LinearRegression/
│── linear_regression_housing.ipynb
│── linear_regression.ipynb
│── housing_prices.csv
│── wine.csv
```

---

## Methodology

### Data Preprocessing

* Removed non-numeric and irrelevant columns (e.g., location fields)
* Selected numeric features for modeling
* Applied **MinMax Scaling**
* Created additional meaningful features
* Removed outliers using **IQR (Interquartile Range)** method

### Train-Test Split

* 80% training, 20% testing
* Fixed random state for reproducibility

### Model

* Algorithm: **Linear Regression**
* Library: `sklearn.linear_model`

---

## Results

### Housing Price Prediction

* R² Score: **0.47**
* Observations:

  * Moderate predictive performance
  * Strongest correlations with:

    * `sqft_living`
    * `sqft_above`
    * `bathrooms`

### Wine Quality Prediction

* Mean Squared Error: **0.39**
* R² Score: **0.40**
* Key influencing feature:

  * `alcohol` shows the highest positive correlation with quality

---

## Key Insights

* Linear regression captures general trends but struggles with complex, nonlinear relationships.
* Feature engineering (e.g., combining square footage features) improves performance.
* Outlier removal significantly stabilizes model training.
* Correlation analysis helps identify the most impactful predictors.

---

## Limitations

* Assumes linear relationships between features and target
* Sensitive to multicollinearity
* Performance is limited for complex datasets without nonlinear modeling

---

## Future Improvements

* Apply polynomial regression or regularization (Ridge/Lasso)
* Experiment with tree-based models (Random Forest, Gradient Boosting)
* Perform feature selection and dimensionality reduction
* Hyperparameter tuning and cross-validation

---

## Dependencies

* Python 3.x
* NumPy
* Pandas
* Matplotlib / Seaborn
* Scikit-learn

---

## Summary

This repository provides a structured implementation of linear regression workflows across different datasets, highlighting preprocessing techniques, feature engineering, and evaluation strategies essential for supervised learning tasks.
