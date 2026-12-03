# Bike Sharing Demand Prediction

## Project Overview

This project predicts hourly and daily bike rental demand using historical, weather, and calendar information. The objective is to identify demand patterns and support better bike availability, resource allocation, and operational planning.

## Dataset

The Capital Bikeshare dataset contains rental records from Washington D.C. for 2011–2012.

- `hour.csv` — 17,379 hourly observations.
- `day.csv` — 731 daily observations.
- **Target variable:** `cnt` (total bike rentals).
- **Input features:** Temperature, humidity, windspeed, weather condition, season, hour, weekday, holiday, working day, and time trend.

## Methodology

1. **Data Cleaning:** Checked missing values, duplicates, and timestamps.
2. **Exploratory Data Analysis:** Analyzed weather impact, seasonal patterns, and peak rental hours.
3. **Feature Engineering:** Created a time trend feature and excluded `casual` and `registered` to prevent target leakage.
4. **Data Splitting:** Used chronological training, validation, and testing splits.
5. **Preprocessing:** Applied One-Hot Encoding and StandardScaler.
6. **Model Training:** Trained and compared multiple regression models.
7. **Model Evaluation:** Evaluated performance using MAE, RMSE, and R².
8. **Ablation Study:** Measured the contribution of weather features.
9. **Feature Importance:** Applied Permutation Feature Importance.
10. **Anomaly Detection:** Identified unusual demand using prediction residuals.

## Models Used

- Historical Mean (Baseline)
- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

## Experimental Results

### Hourly Demand Prediction

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Historical Mean | 79.05 | 119.95 | 0.6459 |
| Linear Regression | 89.28 | 121.81 | 0.6349 |
| Random Forest | 51.37 | 82.12 | 0.8340 |
| XGBoost | 57.56 | 86.42 | 0.8162 |

### Daily Demand Prediction

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Historical Mean | 1745.64 | 2044.72 | -0.1347 |
| Linear Regression | 889.01 | 1276.64 | 0.5577 |
| Random Forest | 1265.25 | 1821.80 | 0.0992 |
| XGBoost | 994.69 | 1388.98 | 0.4764 |

XGBoost and Random Forest were selected for hourly and daily forecasting, respectively, based on validation MAE. Random Forest and Linear Regression achieved the best hourly and daily test performance, respectively.

## Key Findings

- Weather features reduced hourly prediction MAE by **42.2%** and daily prediction MAE by **47.4%** compared with calendar-only models.
- Hour of the day was the most important feature for hourly forecasting.
- Temperature was the most important feature for daily forecasting.
- Working-day demand peaked around 8 AM, 5 PM, and 6 PM.
- Unfavorable weather was associated with lower rental demand.
- Residual-based anomaly detection flagged 35 hourly and 23 daily observations.

## Business Recommendations

- Improve bike availability before peak demand hours.
- Integrate weather forecasts into operational planning.
- Schedule maintenance during expected low-demand periods.
- Monitor unexpected demand changes using anomaly detection.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- XGBoost
- Google Colab

## How to Run

1. Open `bike_sharing_colab.ipynb` in Google Colab.
2. Upload `hour.csv` and `day.csv`.
3. Select **Runtime → Run all**.
4. Download the generated experimental results.

## Assumptions and Limitations

- Historical demand patterns are assumed to be useful for future predictions.
- Future weather information is assumed to be available.
- The experiment uses observed weather rather than actual future forecasts.
- Station-level availability data is unavailable.
- The selected daily model requires further improvement.

## Future Improvements

- Hyperparameter optimization.
- Time-series cross-validation.
- Lag features and rolling averages.
- Real-time weather API integration.
- Special-event and holiday modelling.

## Conclusion

The project demonstrates the usefulness of machine learning and weather information for bike rental demand forecasting. The findings can support operational planning, resource management, and demand monitoring, although further improvements are required for reliable daily forecasting.

## Dataset Reference

Fanaee-T, H., and Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. Progress in Artificial Intelligence.

DOI: https://doi.org/10.1007/s13748-013-0040-3
