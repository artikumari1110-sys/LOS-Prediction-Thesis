# Predictive Modelling for Hospital Length of Stay (LOS)

This repository contains the implementation code developed for the MSc Data Science dissertation:

**Predictive Modelling for Hospital Length of Stay Using Machine Learning Techniques**

The objective of this project is to develop an interpretable predictive modelling framework for estimating hospital Length of Stay (LOS) using statistical, machine learning, and explainable artificial intelligence (XAI) approaches applied to structured administrative healthcare data.

## Project Overview

Accurate prediction of hospital Length of Stay (LOS) is essential for improving healthcare resource allocation, discharge planning, and operational efficiency.

This study develops a comparative regression-based modelling framework that evaluates multiple predictive algorithms and integrates explainability techniques to improve transparency and usability of predictions in healthcare decision-support environments.

The framework balances predictive performance with interpretability using feature importance analysis and SHAP explainability methods.


## Dataset

This study uses a publicly available healthcare dataset from Kaggle:

Healthcare Dataset (55,500 inpatient admission records)

Dataset link:
https://www.kaggle.com/datasets/prasad22/healthcare-dataset

The dataset includes:

- patient demographic variables
- admission characteristics
- medical condition categories
- billing information
- temporal admission attributes

The target variable **Length of Stay (LOS)** was computed as:

LOS = Discharge Date − Admission Date

and treated as a continuous regression variable.

## Feature Engineering

Additional predictors were created to improve modelling performance:

- Admission Severity (derived from admission type)
- High Billing Indicator (based on billing amount threshold)
- Admission Month
- Admission Day of Week

These engineered features help capture operational admission-level characteristics influencing hospital stay duration.

## Models Implemented

The following regression models were implemented and compared:

- Linear Regression (baseline model)
- Random Forest Regression
- Support Vector Regression (SVR)
- XGBoost Regression
- Artificial Neural Network (ANN)

Model performance was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Cross-validation techniques


## Explainable Artificial Intelligence (XAI)

Model interpretability was enhanced using:

**SHAP (SHapley Additive Explanations)**

SHAP analysis was used to:

- identify key predictors influencing LOS
- measure feature contribution strength
- interpret prediction behaviour across observations

This improves transparency and supports clinical usability of predictive models.


## Key Findings

Results indicate that ensemble-based models such as Random Forest and XGBoost achieved stronger predictive performance compared to baseline regression methods.

However, overall prediction accuracy remained moderate due to weak correlations between administrative predictors and Length of Stay.

Feature importance and SHAP explainability analysis identified:

- Admission Severity
- Billing Amount

as the most influential predictors of LOS.


## Tools and Technologies

Implementation was performed using Python and the following libraries:

- Pandas
- NumPy
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- Matplotlib
- Seaborn
- SHAP


## Repository Structure

This repository includes:

- data preprocessing pipeline
- feature engineering workflow
- regression model implementation
- hyperparameter tuning procedures
- evaluation metrics
- residual analysis
- feature importance analysis
- SHAP explainability visualisations


## Reproducibility

To reproduce the results:

1. Download the dataset from Kaggle
2. Install required dependencies
3. Run the notebook sequentially

