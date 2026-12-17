# Stock Price Prediction

An interactive intermediate-level time-series stock price forecasting pipeline built in Python using `yfinance`, `scikit-learn`, and `ipywidgets` for Google Colab. The project predicts the next trading day's (`t + 1`) closing price while enforcing strict time-series discipline—avoiding random shuffling and preventing data leakage.

## Key Features
- **Dynamic Data Ingestion:** Fetches historical OHLCV market data via `yfinance` for preset tickers (`AAPL`, `MSFT`, `GOOGL`, `RELIANCE.NS`, `TCS.NS`, `INFY.NS`) or any custom ticker symbol.
- **Leakage-Free Feature Engineering:** Computes returns (`Return_1d`, `Return_5d`), moving averages (`SMA_10`, `SMA_20`, `SMA_Ratio_10_20`), rolling volatility (`Volatility_10d`), intraday range (`High_Low_Spread`), volume changes (`Volume_Change_1d`), and lagged closing prices (`Close_Lag_1` to `Close_Lag_3`) strictly using information available at or before time `t`.
- **Chronological Train-Test Split:** Splits data sequentially (configurable train ratio) rather than randomly to preserve temporal order.
- **Model Benchmarking:** Compares **Naive Persistence** (baseline) against **Ridge Regression** and **Random Forest Regressor** using `MAE`, `RMSE`, and **Directional Accuracy (%)**.
- **Interpretability & Interactive UI:** Displays top feature importances from Random Forest, actual vs. predicted price plots, and interactive Colab widgets (`ipywidgets`) to adjust tickers, train/test split ratios, and tree counts.

## How to Run in Google Colab
1. Open the notebook in **Google Colab**.
2. Run the code cell (installs/uses `yfinance`, `scikit-learn`, `pandas`, `numpy`, `matplotlib`, and `ipywidgets`).
3. Choose a stock from the dropdown or enter a custom ticker (e.g., `NVDA` or `HDFCBANK.NS`), adjust **Train Split** and **RF Trees** if desired, and click **Run Prediction**.

## Notes & Limitations
- This project is designed for educational and analytical experimentation on historical market data; it is not financial or trading advice.
- Future stock prices are noisy and non-stationary, so baseline persistence models can often remain competitive on short-horizon level prediction.
-
