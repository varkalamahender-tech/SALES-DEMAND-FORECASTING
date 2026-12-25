# Sales & Demand Forecasting Using Machine Learning

## Project Overview

This project focuses on analyzing historical sales data and predicting future sales using Machine Learning techniques.

The project uses Python for data preprocessing, exploratory data analysis, feature engineering, and model development. A Random Forest Regression algorithm is implemented to forecast future sales.

An interactive Power BI dashboard is also developed to visualize historical sales trends, forecast results, and business insights.

## Objectives

- Analyze historical sales data.
- Perform data cleaning and preprocessing.
- Identify sales trends and seasonal patterns.
- Apply feature engineering techniques.
- Develop a Random Forest Regression model.
- Predict future sales for 30 days.
- Evaluate model performance.
- Visualize insights using Power BI.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Power BI
- Jupyter Notebook

## Dataset

**Dataset:** Store Sales – Time Series Forecasting

**Source:** Kaggle

The dataset contains historical sales information from stores in Ecuador, including store details, product families, oil prices, holidays, and transactions.

## Machine Learning Model

**Algorithm:** Random Forest Regression

Feature engineering includes:
- Year, Month, Day
- Day of the Week
- Day of the Year
- Week of the Year
- Quarter
- Lag Features (1, 7, 14, 28 days)
- Rolling Averages (7 and 28 days)

## Model Evaluation

The model was evaluated using the following metrics:

| Metric | Result |
|---|---:|
| MAE | 44,435.99 |
| RMSE | 58,401.56 |
| MAPE | 5.27% |

## Forecasting

The trained model generates a 30-day future sales forecast using historical sales patterns and engineered features.

## Power BI Dashboard

The interactive dashboard presents:
- Historical Sales Trends
- Historical vs Forecast Sales
- Future Sales Forecast
- KPI Indicators
- Model Evaluation
- Feature Importance
- 
  <img width="1238" height="695" alt="IMAGE 2026-12-25 18_04_26" src="https://github.com/user-attachments/assets/4e7db00c-7a9b-4746-9bbc-66d91b03b58d" />


## Project Structure

- `Report/` – Project documentation.
- `Notebooks/` – Python implementation.
- `Dashboard/` – Power BI dashboard and screenshots.
- `Dataset/` – Dataset information.
- `Output/` – Forecast results.

## Future Enhancements

- Forecast sales for individual stores and product families.
- Experiment with advanced time-series algorithms.
- Include promotions, holidays, and oil prices.
- Compare multiple machine learning models.
- Improve accuracy through hyperparameter tuning.

## Author

**VARKALA MAHENDER**

BCA Student | KL University

**Project Domain:** Machine Learning & Data Analytics
