<div align="center">

![Project Banner](assets/banner.png)

# Hourly Energy Demand Forecasting

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1572B6?style=flat-square&logo=xgboost&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

Forecasting hourly electrical grid load (`EnergyDemand_MW`) across two calendar years (17,520 hourly observations from 2022-01-01 to 2023-12-31 in `dataset/energy_consumption.csv`). The experiment separates **1-hour-ahead rolling dispatch** (where `lag_1` is observed one hour prior) from **24-hour-ahead day-ahead forecasting** (built on `lag_24`, `lag_168`, and calendar features without same-day load measurements).

## Chronological Split Design

Because random shuffling leaks future demand trajectories across train and evaluation sets, the series is split strictly by timestamp after discarding the 168-hour lag warmup window:

| Split Window | Hours | Date Range | Role |
| :--- | :---: | :--- | :--- |
| Train | 12,216 | 2022-01-08 to 2023-05-31 | Fit XGBoost regressors |
| Validation | 1,464 | 2023-06-01 to 2023-07-31 | Early stopping (patience 50 rounds) |
| Out-of-time test | 3,672 | 2023-08-01 to 2023-12-31 | Held-out evaluation |

<p align="center">
  <img src="assets/energy-trend.png" alt="Hourly energy demand timeline across train, validation, and test splits" width="800">
</p>

## Seasonality Findings in the Data

Across the two-year log (mean 29,040.20 MW, min 18,228.12 MW, max 38,128.08 MW), three recurring cycles stand out:

Daily demand hits its lowest median at midnight (00:00 at 24,563.0 MW), climbs through the morning, holds a daytime plateau near 14:00 (median 31,727.1 MW), and tapers after 17:00. Across the week, weekday consumption averages 30,045.0 MW compared to 26,552.1 MW on weekends (a 3,492.9 MW gap). Over the year, demand peaks during winter (February median 30,735.9 MW, alongside December and January) and bottoms out in midsummer (July median 27,672.9 MW).

<p align="center">
  <img src="assets/seasonality-analysis.png" alt="Hourly and monthly energy demand distributions" width="800">
</p>

## 1-Hour-Ahead vs 24-Hour-Ahead Benchmark

Keeping `lag_1` across a multi-month horizon assumes the previous hour's metered load is always available before generating the next prediction. To measure dependency on that short lag, [time_series_forecasting.ipynb](time_series_forecasting.ipynb) compares both feature sets using XGBoost (`learning_rate=0.03`, `max_depth=6`, `early_stopping_rounds=50` on June through July 2023):

| Forecast Setup | Features Used | Best Iteration | Test RMSE (MW) | Test MAE (MW) | Test MAPE | Test R2 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 1-Hour-Ahead Rolling | Calendar + `lag_1`, `lag_24`, `lag_168`, `rolling_mean_24`, `rolling_std_24` | 603 | 1,022.82 | 796.77 | 2.80% | 0.9062 |
| 24-Hour-Ahead Dispatch | Calendar + `lag_24`, `lag_168` (no `lag_1` or 1h rolling stats) | 597 | 1,014.62 | 789.50 | 2.77% | 0.9077 |

Dropping `lag_1` reduces RMSE slightly (1,014.62 MW vs 1,022.82 MW) because weekly periodicity (`lag_168`) drives most of the gain signal (0.6638 share in the 1-hour model vs 0.1327 for `lag_1`), whereas single-hour movements behave closer to short-term noise.

<p align="center">
  <img src="assets/feature-importance.png" alt="XGBoost feature gain importance showing lag_168 dominance" width="680">
</p>

## Forecast Alignment & Residuals

<p align="center">
  <img src="assets/forecast-vs-actual.png" alt="Actual vs 1h and 24h forecasts for Oct 1-15, 2023" width="800">
</p>

<p align="center">
  <img src="assets/prediction-residuals.png" alt="Residuals vs predicted values and error histogram" width="800">
</p>

Test residuals average 1.94 MW with standard deviation 1,022.96 MW, remaining centered across low and peak load regimes.

## Execution

```bash
pip install -r requirements.txt
jupyter notebook time_series_forecasting.ipynb
```

Running [time_series_forecasting.ipynb](time_series_forecasting.ipynb) trains both horizons, exports `models/xgboost_energy_model.joblib`, and saves all five diagnostic charts into `assets/`.

LICENSE: [MIT](LICENSE)
