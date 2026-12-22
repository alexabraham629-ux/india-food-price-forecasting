# Forecasting India's food prices: Holt-Winters vs SARIMA

Which standard model forecasts India's food price index better over the next two years? Both were trained on 2013-2023 and judged on 24 months they had never seen.

![Forecasts against actual values, 2024-2025](images/test_period_comparison.png)

## Business challenge

Food and beverages carry 45.86% of the weight in India's consumer price index, so food prices drive much of headline inflation. The RBI, FMCG companies and retailers all need a reliable view of where they're heading.

## Data

The all-India CPI for Food and Beverages (combined, 2012 = 100), monthly from January 2013 to December 2025: 156 observations with no gaps. Source: Ministry of Statistics and Programme Implementation (MoSPI), eSankhyiki CPI API. The cleaned file is in `data/`.

## Method

- Trained on January 2013 to December 2023, tested on January 2024 to December 2025
- ADF and KPSS stationarity tests
- Holt-Winters form (additive or multiplicative, damped or not) chosen on a 2022-23 validation window inside the training data
- SARIMA(2,1,0)(0,1,1)₁₂ identified from ACF and PACF, with Ljung-Box and Jarque-Bera diagnostics
- Benchmarks: seasonal naive and Holt's linear trend
- Diebold-Mariano test of whether the gap between models is real

## Key findings

| Model | RMSE | MAE | MAPE | MASE |
|---|---|---|---|---|
| **Holt-Winters (additive)** | **4.54** | **3.80** | **1.87%** | **0.52** |
| SARIMA(2,1,0)(0,1,1)₁₂ | 4.58 | 3.83 | 1.89% | 0.52 |
| Holt's linear (no seasonality) | 5.25 | 4.47 | 2.22% | 0.61 |
| Seasonal naive | 14.93 | 14.44 | 7.25% | 1.97 |

- **Holt-Winters wins narrowly.** The gap to SARIMA is not statistically significant (Diebold-Mariano p = 0.54). I recommend Holt-Winters because it's simpler and less biased.
- **Both beat the benchmark clearly.** They cut the seasonal naive RMSE by about 70% (p < 0.001).
- **The two models agree.** Both reduce to a random walk with steady drift and a fixed yearly pattern, so their forecasts never differ by more than 0.37 points.
- **Neither saw the shocks coming.** They under-forecast the October 2024 vegetable spike by almost 10 points and ran too high in 2025, when food inflation fell to about 0.45%.

## Limitations

The models use only past prices, so they can't react to rainfall or supply shocks. A 24-month test also limits the power of the Diebold-Mariano test. MoSPI moved to a base-2024 series in January 2026, so the notebook's 2026 forecast is illustrative only.

## Repository structure

```
├── food_price_forecasting.ipynb    # Full analysis with outputs
├── data/                           # CPI Food & Beverages, 2013-2025
├── reports/report.pdf              # Written report (19 pages)
├── images/                         # Key charts
└── requirements.txt
```

## How to run

```
pip install -r requirements.txt
jupyter notebook food_price_forecasting.ipynb
```

Run it from the repository root. A clean re-run gives the same accuracy table; a few decimals elsewhere can shift slightly between statsmodels versions.

## Tech stack

Python · pandas · statsmodels · SciPy · Matplotlib

MBA coursework in Economic and Financial Time Series Analysis, CHRIST (Deemed to be University), December 2026.
