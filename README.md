# Electricity Consumption Forecasting Dashboard

## Project Overview
This project focuses on forecasting electricity consumption using multiple statistical and machine learning models in Python.  
The main goal is to predict future electricity usage based on historical data and evaluate the performance of different forecasting models.  

The workflow includes:  
1. **Data Collection & Cleaning:** Historical electricity consumption data is collected and preprocessed to ensure quality and consistency.  
2. **Exploratory Data Analysis (EDA):** Trends, seasonality, and patterns are analyzed to understand the underlying data structure.  
3. **Forecasting Models:** Four models are implemented to predict future electricity consumption:  
   - **Prophet:** Captures trend and seasonality patterns in time series data.  
   - **SARIMA:** Seasonal ARIMA model that handles seasonal variations effectively.  
   - **Random Forest:** A machine learning regression approach that captures non-linear relationships.  
   - **XGBoost:** Gradient boosting regression model for accurate predictions.  
4. **Model Evaluation:** Forecasts are compared using error metrics such as MAE, RMSE, and R² Score to determine the most accurate model.  
5. **Output:** All forecasts are saved in a CSV file (`forecast_results.csv`) containing the actual values and predicted values from all models.  

This project provides a foundation for building an **interactive Power BI dashboard** to visualize actual vs predicted values, compare models, and analyze forecasting errors.  
It demonstrates the complete end-to-end process of data analytics: data preprocessing, modeling, evaluation, and visualization preparation.

---

## Dataset
https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

**Columns:**

| Column Name   | Description                              |
|---------------|------------------------------------------|
| Date          | Timestamp of the observation             |
| Actual        | Observed electricity consumption         |
| Prophet       | Forecast using Prophet model             |
| SARIMA        | Forecast using SARIMA model              |
| RandomForest  | Forecast using Random Forest             |
| XGBoost       | Forecast using XGBoost                   |

---

## Forecasting Models
1. **Prophet** – Time series model for trend and seasonality.  
2. **SARIMA** – Seasonal ARIMA model for capturing seasonal patterns.  
3. **Random Forest** – Machine learning regression model.  
4. **XGBoost** – Gradient boosting model for regression.

---


## Evaluation Metrics
- **MAE:** Mean Absolute Error  
- **RMSE:** Root Mean Squared Error  
- **R² Score:** Coefficient of determination  

---

## Files in this Repository
- `forecast_results.csv` – Forecast results from all models  
- `index1.ipynb`- Code including various working models in notebook 
- `household_power_consumption.csv`- Dataset 
- `README.md` – Project overview and instructions  

---

## Conclusion
This project demonstrates forecasting using multiple models and effective visualization in Python libraries.
It allows stakeholders to easily compare model performance and understand electricity consumption trends.
