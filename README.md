# AAPL vs NVDA Daily Movement Analysis

A concise, reproducible notebook that examines how Apple (AAPL) and NVIDIA (NVDA) move together or apart on a daily basis, then adds a market-neutral predictive modeling layer for next-day relative outperformance.

## Overview
Exploratory analysis:
- Computes daily percentage and log returns
- Builds directional (up/down) indicators
- Measures same-day correlations and rolling 30/90-day correlations
- Evaluates lead-lag relationships (1-5 trading days)
- Produces contingency tables for up/down co-movements

Modeling and inference:
- Market-neutral excess returns using QQQ as the market proxy
- Binary target: whether NVDA outperforms AAPL the next day (excess returns)
- Past-only features: spread, lags, rolling stats, rolling correlations, RSI
- Time-aware evaluation (TimeSeriesSplit, no shuffling)
- Logistic Regression and Random Forest baselines with interpretable outputs
- Optional market-neutral paper strategy simulation

## Data Source
- Yahoo Finance via `yfinance`
- Daily adjusted close prices for `AAPL`, `NVDA`, and `QQQ`
- Date range: 2025-01-01 through the most recent available trading day at run time

## Modeling Objective
Forecast next-day **relative outperformance**:
- `y[t] = 1` if `ex_nvda[t+1] > ex_aapl[t+1]`, else `0`
- Features at time `t` only (no leakage)

## Outputs
Outputs are written under `outputs/` and organized by type.
- Analysis tables: `outputs/csv/`
- Figures: `outputs/figures/`
- Modeling artifacts: `outputs/model/`

Key files:
- `outputs/csv/aapl_nvda_features.csv`
- `outputs/csv/aapl_nvda_lag_correlations.csv`
- `outputs/csv/aapl_nvda_direction_contingency_counts.csv`
- `outputs/csv/aapl_nvda_direction_contingency_pct.csv`
- `outputs/csv/aapl_nvda_summary.csv`
- `outputs/model/model_metrics.csv`
- `outputs/model/feature_importance.csv`
- `outputs/model/predictions_test_set.csv`
- `outputs/model/strategy_performance.csv`

## Example Figures
![Daily returns scatter](outputs/figures/scatter_returns.png)
![Rolling return correlation](outputs/figures/rolling_returns_corr.png)

## Quickstart
1. `python -m venv .venv`
2. `source .venv/bin/activate`
3. `pip install -r requirements.txt`
4. Open `aapl_nvda_analysis.ipynb` in Jupyter or VS Code and run all cells

## Project Structure
```text
.
├── aapl_nvda_analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── outputs/
    ├── csv/
    ├── figures/
    └── model/
```

## Reproducibility Notes
- Results will change over time as new trading days become available.
- Yahoo Finance data availability can vary by ticker and run date.
- The strategy backtest is simplified and ignores transaction costs.
- Models can be sensitive to regime changes and non-stationarity.
