# Advanced Time Series Forecasting Model Development

This repository contains a complete Jupyter Notebook deliverable for the **Advanced Time Series Forecasting Model Development** task.

## Dataset

The notebook uses the public **Daily Minimum Temperatures in Melbourne, Australia, 1981–1990** dataset. It is loaded directly from a public GitHub raw CSV URL, so no manual download is required.

Dataset URL used in notebook:

```text
https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv
```

## Models Implemented

1. **SARIMAX with Fourier exogenous seasonality features**
2. **XGBoost Regressor with lag, rolling, Fourier, and date-based features**

If XGBoost is unavailable, the notebook includes a fallback to scikit-learn's `HistGradientBoostingRegressor`, but the included `requirements.txt` installs XGBoost.

## Feature Engineering Techniques

The notebook applies more than three time-series-specific feature engineering methods:

- Lag features: 1, 2, 7, 14, 30, and 365 days
- Rolling statistics: rolling mean, standard deviation, minimum, and maximum
- Fourier features for annual seasonality
- Calendar/date features: day of week, month, quarter, day of year, weekend flag
- Expanding mean feature

## Evaluation

The final 365 days are held out as the test set. Models are evaluated using:

- MAE
- RMSE
- MAPE

Forecasts are plotted against actual values, and model strengths/weaknesses are discussed in the notebook.

## How to Run

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
jupyter notebook advanced_time_series_forecasting.ipynb
```

Run all notebook cells from top to bottom.

## Deliverables

- `advanced_time_series_forecasting.ipynb`
- `requirements.txt`
- `README.md`
- `task_comment.txt`
