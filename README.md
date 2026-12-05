WeIntern Week 2 – Data Science Project

Project Overview

An end-to-end Data Science project using the Brazilian E-Commerce Public Dataset (Olist).

This project covers three stages of the Data Science workflow:

1. Data Cleaning and Preprocessing
2. Exploratory Data Analysis (EDA)
3. Sales Prediction using Machine Learning

Project Objectives

- Prepare reliable datasets through data cleaning and preprocessing.
- Identify business patterns, trends and insights through EDA.
- Build and evaluate machine learning models for daily sales prediction.
- Translate analytical findings into business recommendations.

Project Tasks

Task 1 – Data Cleaning and Preprocessing

- Load and inspect nine Olist datasets.
- Handle missing values and duplicate records.
- Standardize column names and data types.
- Perform data validation and categorical encoding.
- Export cleaned datasets and cleaning reports.

Task 2 – Exploratory Data Analysis

- Generate descriptive statistics.
- Analyze distributions using histograms and KDE plots.
- Examine correlations and outliers.
- Analyze order, payment, product and customer patterns.
- Create visualizations and business insights.

Task 3 – Sales Prediction

- Build a daily sales dataset.
- Perform date-based feature engineering.
- Create lag and rolling-average features.
- Train Linear Regression and Random Forest models.
- Evaluate using RMSE, MAE and R².
- Perform hyperparameter tuning.
- Interpret model performance and limitations.

Technology Stack

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

Final Model Performance

Selected model: Tuned Random Forest Regressor

Metric| Test Result
RMSE| 6972.71
MAE| 5392.17
R²| 0.5569

Project Structure

WeIntern-Week2-DataScience/
├── Task-1-Data-Cleaning/
├── Task-2-EDA/
├── Task-3-Sales-Prediction/
├── requirements.txt
└── README.md

Limitations and Future Scope

The current sales prediction model performs one-step-ahead forecasting. Recursive multi-step forecasting can be explored for 30-day predictions. Long-term forecasting requires seasonal analysis, additional business variables and further validation.

How to Run

1. Clone this repository.
2. Install dependencies using "pip install -r requirements.txt".
3. Open the relevant Jupyter Notebook.
4. Configure dataset paths.
5. Execute notebook cells sequentially.

Conclusion

This project demonstrates an end-to-end Data Science workflow, from data preparation and exploratory analysis to machine learning model development and business interpretation.

Project: WeIntern Week 2 – Data Science
