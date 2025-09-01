# Air-Quality-Prediction
This notebook focuses on predicting air quality using machine learning techniques. It handles missing values, detects outliers, prepares features, and applies both classification (AQI categories) and regression (pollutant values) models to evaluate air pollution trends. The dataset used appears to be from Narayanganj Air Quality Monitoring.\
Key Features:

Handles missing values with advanced imputation (MICE).

Outlier detection using IQR and Z-scores.

Classification models for AQI categories.

Regression models for pollutant prediction.

Evaluation with accuracy, MAE, RMSE, R².

Visualization of residuals, correlations, and pollutant trends.
🔑 Step-by-Step Breakdown

Environment Setup

Installs required libraries: missingpy, missingno, fancyimpute.

Connects Google Drive for dataset loading.

Data Loading & Cleaning

Loads raw air quality dataset (narayenhanj_air_quality_cleaned.csv).

Converts numeric columns from string to float (handling parsing issues).

Checks missing values using Missingno visualizations.

Handles missing data with:

Iterative Imputer (MICE) from fancyimpute.

Simple Imputer (mean/median strategies).

Imputation Evaluation

Compares imputed data with original data.

Computes residuals (difference between real & imputed).

Visualizes residuals with plots for validation.

Exploratory Data Analysis (EDA)

Scatter matrix for multivariate relationships.

Outlier detection using:

IQR method.

Z-score method.

Correlation heatmaps & pollutant trend visualization.

Feature Engineering

Aggregates data to daily averages for AQI calculation.

Prepares features for both regression and classification tasks.

Classification Models (Air Quality Index categories)

Logistic Regression

Random Forest Classifier

Support Vector Classifier (SVC)

Metrics: Accuracy, Confusion Matrix, Classification Report.

Regression Models (Pollutant prediction)

Linear Regression

Random Forest Regressor

Support Vector Regressor (SVR)

XGBoost Regressor

Metrics: MAE, MSE, RMSE, R².

Results & Insights

Classification models predict AQI categories effectively.

Regression models predict pollutant levels with varying accuracy.

Random Forest & XGBoost often outperform simpler models.
