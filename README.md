# Time Series Sales Forecasting

Comparison of classical and ML-based approaches to sales forecasting on time series data.

## Problem Statement
Given historical sales data, forecast future sales using multiple approaches and compare their accuracy. The goal is to determine which method generalizes best for retail time series data.

## Models Compared
| Model | Type | Library |
|-------|------|---------|
| ARIMA | Classical statistical | statsmodels |
| Prophet | Additive decomposition | prophet |
| XGBoost | Gradient boosted trees | xgboost |

## Evaluation Metrics
- **MAE** — Mean Absolute Error
- **RMSE** — Root Mean Squared Error

## Results Summary
> _To be updated after experiments are complete._

## Getting Started
```bash
git clone https://github.com/Ahmed-Na7rawy/time-series-sales-forecasting.git
cd time-series-sales-forecasting
pip install -r requirements.txt
jupyter notebook
```
