# Stock Market Data Analysis & Forecasting

Team project (8 students) · Department of Mathematics, BITS Pilani · Course: Data Analysis for Investments · Supervisor: Prof. Sumanta Pasari · Aug – Dec 2024

## Overview
An analysis of the Indian equity market using NIFTY 50 data, with an ARIMA model to forecast TCS stock prices.

## Report
- [Full project report (PDF, 23 pages)](report/Data_Analysis_for_Investments.pdf)

## What the report covers
1. **Market basics:** NSE, NIFTY 50 index method, benchmark returns, Sharpe ratio and historical volatility
2. **Portfolios:** conservative, intermediate and growth portfolios and their risk/return
3. **Return patterns:** average returns by weekday and by week of the month
4. **Forecasting TCS:**
   - Stationarity check (Augmented Dickey-Fuller test) and distribution check (Anderson-Darling test)
   - ACF/PACF plots and a comparison of ARIMA vs SARIMA (ARIMA chosen, as there was no clear seasonality)
   - Manual ARIMA(1,1,1) compared with automated selection (`auto_arima`, which selected ARIMA(1,0,0)), then short-term forecasts

**Tools:** Python, pandas, statsmodels, pmdarima, Matplotlib

**Team:** Abhilash Chandrasekar, Yashovardhan Naik, Tanishq Rulania, Adarsh Mishra, Yash Kumar, Jayant Aggarwal, Kushagra Singhvi, Vishnu Goyal
