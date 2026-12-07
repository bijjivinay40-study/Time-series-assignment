# Household Electricity Forecasting with XGBoost and Chronos

## Objective
This study evaluates 24-hour household electricity demand forecasting using statistical methods, XGBoost regression and the Chronos foundation model. It investigates whether historical electrical measurements and seasonal patterns improve prediction accuracy.

## Dataset
The [UCI Individual Household Electric Power Consumption dataset](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption) contains minute-level electricity measurements, which are aggregated into hourly averages.

**Forecast target:** `Global_active_power` (kW).

## Analysis and Modelling
- Exploratory analysis, STL decomposition and stationarity testing
- Five forecasting benchmarks
- ARIMA parameter search and seasonal SARIMA modelling
- SARIMAX using lagged reactive power, voltage, intensity and weekly Fourier features
- XGBoost regression with engineered features
- Chronos foundation model forecasting
- Residual analysis and forecast visualisations

## Model Comparison
The final 14 days are reserved for testing using rolling 24-hour predictions.

Nine forecasting methods are compared using MAE, RMSE, forecast bias and percentage improvement over the weekly seasonal naive benchmark. The final comparison uses 335 common valid hourly observations.

## Running the Project
1. Open `24137323.ipynb` in Google Colab.
2. Run the cells sequentially.
3. Upload the UCI dataset text file when prompted.
4. Review the generated charts, forecasts and performance tables.

## Purpose
The analysis assesses whether feature-based learning and pretrained forecasting models offer practical improvements over conventional statistical and seasonal forecasting approaches.
