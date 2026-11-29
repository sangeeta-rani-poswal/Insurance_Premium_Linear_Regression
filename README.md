# Insurance Premium Prediction | Linear Regression

##  Project Overview

An end-to-end Machine Learning project to predict annual medical insurance premiums using customer demographic, lifestyle, and clinical attributes.

**Business Objective:** Build an interpretable predictive model to estimate insurance premiums and identify the key factors influencing insurance pricing.

##  Dataset Information

- **Total Records:** 2,500
- **Total Columns:** 12
- **Target Variable:** `annual_premium`
- **Target Type:** Continuous (Regression)
- **Currency:** USD

**Features include:**
- Demographic: Age, Sex, Region
- Lifestyle: Smoking Status, Exercise Frequency
- Medical: BMI, Chronic Conditions, Blood Pressure, Cholesterol
- Financial: Annual Income
- Family: Number of Children

##  Target Variable

`annual_premium` – Annual health insurance premium billed to each customer, measured in USD.

##  Tech Stack

- **Programming:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy, Statsmodels
- **Machine Learning:** Scikit-learn
- **Techniques:** Linear Regression, Ridge, Lasso, Elastic Net

##  Project Workflow

1. **Data Exploration:** Dataset structure, descriptive statistics, and missing-value analysis.
2. **Data Cleaning:** Missing-value imputation using KNN and mode imputation.
3. **Outlier Treatment:** Detection and capping using the IQR method.
4. **EDA:** Distribution analysis, correlation analysis, and feature relationships.
5. **Statistical Analysis:** Hypothesis testing, VIF, and regression assumption checks.
6. **Feature Engineering:** Categorical encoding and numerical feature scaling.
7. **Model Building:** Ordinary Least Squares (OLS) and Linear Regression.
8. **Model Validation:** Train-validation-test split and 5-fold cross-validation.
9. **Model Evaluation:** R², Adjusted R², RMSE, and MAE.
10. **Model Comparison:** Linear Regression, Ridge, Lasso, and Elastic Net.

##  Key Findings

### 1. Important Business Drivers

- Smoking status is the strongest predictor of insurance premiums.
- Age, BMI, and chronic medical conditions are other important premium drivers.
- Regular exercise is associated with lower predicted premiums, holding other model features constant.

### 2. Linear Regression Model Performance

- **Train R²:** 0.8835
- **Validation R²:** 0.8483
- **Test R²:** 0.8682
- **Adjusted R²:** 0.8643
- **5-Fold Cross-Validation R²:** 0.8726 ± 0.0251
- **Test RMSE:** $2,658.26
- **Test MAE:** $1,878.21

The model explains approximately 86.82% of the variation in annual insurance premiums on the test dataset and demonstrates good generalisation.

### 3. Model Comparison

| Model | Test R² | Test RMSE | Test MAE |
|---|---:|---:|---:|
| Linear Regression | 0.8682 | 2658.26 | 1878.21 |
| Ridge Regression | 0.8682 | 2658.13 | 1878.27 |
| Lasso Regression | 0.8682 | 2658.14 | 1878.10 |
| Elastic Net | 0.7732 | 3486.62 | 2674.55 |

**Key Comparison Insights:**
- Linear Regression, Ridge, and Lasso demonstrate almost identical predictive performance.
- Ridge achieves the lowest RMSE, while Lasso achieves the lowest MAE.
- Elastic Net performs comparatively lower with a test R² of 0.7732.
- Regularisation provides no meaningful improvement over the baseline Linear Regression model in this experiment.

## Business Insights

The analysis demonstrates that lifestyle and health-related attributes play an important role in insurance premium estimation.

An interpretable regression model can help insurance businesses understand premium drivers, improve pricing transparency, and support data-driven decisions.

##  Future Improvements

- Explore interaction features such as BMI × Smoking Status.
- Apply log transformation to the target variable.
- Optimise regularisation parameters using cross-validation.
- Compare performance with tree-based regression algorithms.

---
