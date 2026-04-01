# Bitcoin Price Prediction
### Time Series Forecasting & Machine Learning

## Overview
A robust forecasting framework to predict Bitcoin closing
prices using both statistical time series models and modern
machine learning techniques. Built to support trading
decisions, risk management, and strategy optimization.

Built as part of the BIA® Research Internship at
First Quadrant Labs. Project 3 of 6.

## Business Objective
- Forecast future Bitcoin closing prices
- Compare statistical vs ML forecasting approaches
- Translate predictions into actionable trading signals

## Dataset
- **Source:** Historical BTC-USD daily data
- **Size:** 3,565 daily observations
- **Target:** `Close` price
- **Features:** Open, High, Low, Close, Adj Close, Volume

## Methodology
1. Data Loading & Preprocessing
   - Date conversion & chronological indexing
   - Missing value verification
   - Multi-frequency resampling (daily/weekly/monthly)
2. Exploratory Data Analysis
   - Long-term price trend analysis
   - Trading volume behavior
   - Rolling volatility inspection
   - Daily return distribution analysis
3. Feature Engineering
   - Moving averages (7, 14, 30, 90 day)
   - Rolling volatility (30-day std)
   - Daily percentage returns
   - Lag-based features
4. Stationarity Analysis
   - Augmented Dickey-Fuller (ADF) test
   - Differencing applied for ARIMA
5. Model Development
   - ARIMA/SARIMA — statistical baseline
   - Gradient Boosting — non-linear ML approach
6. Evaluation
   - RMSE vs naïve baseline comparison
   - Chronological split — zero data leakage
   - Overfitting and robustness checks
7. Business Interpretation

## Model Results
| Model | Approach | Notes |
|---|---|---|
| ARIMA/SARIMA | Statistical | Strong on linear trends |
| **Gradient Boosting** | **ML** | **Best on non-linear patterns** |

**Primary metric:** RMSE vs naïve baseline
**Split strategy:** Chronological — real-world simulation

## Key Findings
- Bitcoin returns exhibit heavy tails — normal distribution
  assumptions consistently underestimate extreme moves
- Rolling volatility & momentum features are strongest
  predictors of short-term price direction
- Volume spikes signal instability rather than price level
- ML models outperform ARIMA on non-linear price behavior
- Predictions should be treated as directional signals,
  not price guarantees

## Limitations
- External factors not included — news sentiment,
  macroeconomic events, regulatory changes
- Cryptocurrency markets remain inherently unpredictable
- Model outputs are decision-support tools only

## Future Enhancements
- Sentiment analysis from news and social media
- On-chain blockchain metrics integration
- Probabilistic forecasting with confidence intervals
- LSTM / Prophet for advanced time series modeling
- SHAP for feature importance interpretability

## Tech Stack
Python • Pandas • NumPy • Scikit-learn • Statsmodels •
Matplotlib • Seaborn • Jupyter Notebooks

## Deliverables
- `Bitcoin_Price_Prediction_Forecasting.ipynb` — Full pipeline
- `Bitcoin_Price_Prediction_Project.pptx` — Executive summary

## About
Part of a 6-month BIA® Research Internship at
First Quadrant Labs.
Project 3 of 6 — financial forecasting domain.
