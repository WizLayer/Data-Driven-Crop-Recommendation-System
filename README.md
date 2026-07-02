# Data-Driven Crop Recommendation System with Business Impact Analysis

## Overview

Crop selection is a critical agricultural decision that affects yield, cost, and profitability, but is often based on farmer experience rather than data. This project builds a machine learning system that recommends suitable crops from soil nutrients (N, P, K, pH) and climatic factors (rainfall, temperature) across **40 crop types**. Beyond predictive accuracy, model predictions are translated into estimated profit to assess real-world economic impact.

## Methods

- **EDA:** Class distribution, feature distribution, outlier, and correlation analysis
- **Preprocessing:** No missing values; SMOTE for class imbalance (train set only); Z-score normalization via `StandardScaler`
- **Split:** 80:20 stratified train-test split
- **Models Trained:** Logistic Regression, SVM, KNN, Random Forest, XGBoost
- **Business Simulation:** Profit = (Yield × Price) − Cost, comparing ideal vs. model-predicted outcomes
- **Interpretability:** SHAP applied to the best model (Random Forest)

## Key Findings

- **Random Forest performed best** — 93% accuracy, 0.97 F1-score, outperforming all other models
- **Business value preserved:** The model retains **~97.88%** of maximum achievable profit (Rp78.66B vs. Rp80.37B ideal), with an average loss of only Rp470,000 per sample
- **Most influential features:** **Soil Nitrogen (N)** and **pH** drive most predictions — the model relies more on soil chemistry (N, P, K, pH) than climatic factors (rainfall, temperature)
- Misclassifications mostly occur between crops with similar soil/climate requirements, indicating agronomically reasonable errors
