# msft-stock-forecasting
Time-series analysis and forecasting of Microsoft (MSFT) historical stock prices using Python.


# Microsoft Stock Price Trend Analysis and Forecasting

## Project overview
This project explores historical daily closing prices for Microsoft (MSFT) and compares three simple forecasting methods.

## Dataset
The historical stock-price data was downloaded from Yahoo Finance.(https://finance.yahoo.com/quote/MSFT/history/).
Date range: From 12/2/2021 To 12/1/2026.

## Methods
- Naive baseline
- 30-day moving average
- Simple exponential smoothing

## Results
The naive baseline had the lowest Mean Absolute Error (MAE) in my test results: **$53.12**. The 30-day moving average had an MAE of **$63.25**, and exponential smoothing had an MAE of **$53.26**.

## Files
- `Project.ipynb` — notebook containing the analysis and code.
- `Report.pdf` — project report with charts and interpretations.

## Note
This is an educational project. Forecasts are estimates based on historical data and do not guarantee future stock prices.
