# Bike Sharing Demand Prediction

## Project Overview

This project predicts hourly and daily bike rental demand using weather and calendar information to support bike availability and operational planning.

## Dataset

Capital Bikeshare, Washington D.C. (2011–2012).

- `hour.csv`: 17,379 hourly observations.
- `day.csv`: 731 daily observations.
- **Target:** `cnt` (total rentals).
- **Features:** Weather, temperature, humidity, windspeed, season, hour, calendar information and time trend.

## Methodology

1. Data validation and exploratory data analysis.
2. Feature engineering: create a time trend and exclude `casual` and `registered` to prevent target leakage.
3. Chronological split: training (Jan 2011–Jun 2012), validation (Jul–Sep 2012), testing (Oct–Dec 2012).
4. Preprocessing using One-Hot Encoding and StandardScaler.
5. Model training, validation-based selection and retraining.
6. Test evaluation using MAE, RMSE and R².
7. Weather feature ablation, permutation feature importance and residual-based anomaly detection.

## Models and Results

### Hourly Test Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Historical Mean | 79.05 | 119.95 | 0.6459 |
| Linear Regression | 89.28 | 121.81 | 0.6349 |
| Random Forest | 51.37 | 82.12 | 0.8340 |
| XGBoost | 57.56 | 86.42 | 0.8162 |

### Daily Test Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Historical Mean | 1745.64 | 2044.72 | -0.1347 |
| Linear Regression | 889.01 | 1276.64 | 0.5577 |
| Random Forest | 1265.25 | 1821.80 | 0.0992 |
| XGBoost | 994.69 | 1388.98 | 0.4764 |

XGBoost (hourly) and Random Forest (daily) were selected using validation MAE. Random Forest and Linear Regression achieved the lowest hourly and daily test MAE, respectively.

## Key Findings

- Weather features reduced hourly MAE by **42.2%** and daily MAE by **47.4%** compared with calendar-only versions of the selected models.
- Hour of the day and temperature were the most important features for hourly and daily forecasting, respectively.
- Working-day demand peaked around 8 AM, 5 PM and 6 PM.
- Unfavorable weather was associated with lower demand.
- Residual-based anomaly detection flagged 35 hourly and 23 daily observations.

## Business Recommendations

- Prepare bikes before peak demand hours.
- Integrate weather forecasts into operational planning.
- Schedule maintenance during expected low-demand periods.
- Monitor unusual demand through prediction residuals.

## Technologies

Python, NumPy, Pandas, Matplotlib, Scikit-learn, XGBoost and Google Colab.

## How to Run

1. Open `bike_sharing_colab.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Select **Runtime → Run all**.
3. Upload `hour.csv` and `day.csv` when prompted.
4. Download the generated results ZIP.

## Limitations and Future Work

The experiment uses observed weather rather than future forecasts. Station-level availability is unavailable, and the selected daily model requires improvement. Future work includes rolling time-series validation, hyperparameter tuning, lag features and special-event information.

## Dataset Reference

Fanaee-T, H., and Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. Progress in Artificial Intelligence. [DOI](https://doi.org/10.1007/s13748-013-0040-3).
