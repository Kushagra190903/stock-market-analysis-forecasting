# Data Analysis for Investments: NIFTY 50 Portfolios & ARIMA Forecasting of TCS

*Team project (8 students) · Department of Mathematics, BITS Pilani · Supervised by Prof. Sumanta Pasari · Aug – Dec 2024*

## The question
How should an Indian retail investor think about risk and return in the NIFTY 50, and **how far ahead can a simple, well-specified time-series model forecast a large-cap stock's price?**

## What we did
1. **Market and risk basics:** NIFTY 50 index method, benchmark comparison, Sharpe ratio and historical volatility ranges
2. **Risk-tiered portfolios:** built conservative, intermediate and growth portfolios and compared their risk-adjusted returns
3. **Forecasting TCS stock:**
   - Tested stationarity (Augmented Dickey-Fuller) and checked the distribution (Anderson-Darling)
   - Used ACF/PACF plots and compared ARIMA with SARIMA; chose ARIMA because there was no meaningful seasonality
   - Compared a manual ARIMA(1,1,1) with automated selection (`auto_arima`, which picked ARIMA(1,0,0)), then forecast the next four trading days

## Why it matters
It shows how simple, well-specified statistical models and clear risk metrics can support retail investment decisions. I later applied this directly in my work on FinEase, a retail investment app.

## Files
- [`report/Data_Analysis_for_Investments.pdf`](report/Data_Analysis_for_Investments.pdf): full 23-page project report

**Methods & tools:** Python · pandas · statsmodels · pmdarima · ADF test · ARIMA/SARIMA · Sharpe ratio

*Team: Abhilash Chandrasekar, Yashovardhan Naik, Tanishq Rulania, Adarsh Mishra, Yash Kumar, Jayant Aggarwal, Kushagra Singhvi, Vishnu Goyal.*
