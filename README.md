# USD/EGP Exchange Rate -- EDA and Time Series Forecasting

A structured exploratory data analysis and multi-model forecasting study of the USD/EGP exchange rate from 1990 to 2023.

## Dataset

**Source:** [Time Series of USD/EGP -- Kaggle](https://www.kaggle.com/datasets/mh0386/usd-to-egp)

| Property   | Detail                                      |
|------------|---------------------------------------------|
| Period     | May 31, 1990 -- August 28, 2023             |
| Records    | ~9,870 trading days                         |
| Features   | Date, Price, Open, High, Low, Change %      |
| Author     | Mohamed Hisham Abdelzaher                   |

## Notebook Structure

| Step | Section                                    |
|------|--------------------------------------------|
| 1    | Environment Setup and Imports              |
| 2    | Load and Inspect Raw Data                  |
| 3    | Data Cleaning and Feature Engineering      |
| 4    | Descriptive Statistics                     |
| 5    | Exchange Rate Over Time                    |
| 6    | Distribution Analysis                      |
| 7    | Yearly Trend Analysis                      |
| 8    | Monthly Seasonality Exploration            |
| 9    | Volatility and Return Analysis             |
| 10   | Rolling Mean and Standard Deviation        |
| 11   | Correlation Analysis                       |
| 12   | Seasonal Decomposition                     |
| 13   | Stationarity Testing (ADF)                 |
| 14   | ACF and PACF                               |
| 15   | Train / Test Split                         |
| 16   | ARIMA Forecasting                          |
| 17   | Prophet Forecasting                        |
| 18   | XGBoost Forecasting                        |
| 19   | Model Comparison                           |
| 20   | Key Insights and Findings                  |

## Models Compared

| Model       | Type                     | Library      |
|-------------|--------------------------|--------------|
| ARIMA(2,1,2)| Classical statistical    | statsmodels  |
| Prophet     | Additive decomposition   | prophet      |
| XGBoost     | Gradient boosted trees   | xgboost      |

## Evaluation Metrics

- **MAE** -- Mean Absolute Error
- **RMSE** -- Root Mean Squared Error

## Key Findings

- The EGP depreciated over **1,000%** against the USD across the 33-year period.
- Three major devaluation episodes are identifiable: **2003**, **2016**, and **2022-2023**.
- The price series is **non-stationary** and becomes stationary after first differencing.
- Daily returns are highly **leptokurtic**, indicating frequent extreme moves relative to normal expectations.
- **ARIMA(2,1,2)** achieved the lowest forecast error by successfully adapting to the recent level shifts, whereas XGBoost struggled to extrapolate past training prices.
- Forecasting accuracy is inherently limited because devaluations are **policy-driven exogenous events**.

## Getting Started

```bash
git clone https://github.com/Ahmed-Na7rawy/time-series-sales-forecasting.git
cd time-series-sales-forecasting
pip install -r requirements.txt
jupyter notebook
```
