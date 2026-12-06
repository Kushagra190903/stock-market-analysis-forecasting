# Stock Market Data Analysis & Forecasting

**Team project (8 students)** · Department of Mathematics, BITS Pilani · Course: Data Analysis for Investments · Supervisor: Prof. Sumanta Pasari · Aug – Dec 2024

An analysis of the Indian equity market using NIFTY 50 data, with an ARIMA model to forecast TCS stock prices.

📄 **Report:** [Data Analysis for Investments (PDF, 23 pages)](report/Data_Analysis_for_Investments.pdf)

---

## Project summary

| | |
|---|---|
| **Question** | How do risk and return behave across the NIFTY 50, and how well can a time-series model forecast a large-cap stock? |
| **Data** | Historical NIFTY 50 and TCS price data |
| **Approach** | Market and risk metrics → portfolio comparison → stationarity testing → ARIMA model selection and forecasting |
| **Tools** | Python, pandas, statsmodels, pmdarima, Matplotlib |

## What the report covers
1. **Market basics:** NSE, how the NIFTY 50 index is built, benchmark returns, Sharpe ratio and historical volatility
2. **Portfolios:** conservative, intermediate and growth portfolios and their risk/return
3. **Return patterns:** average returns by weekday and by week of the month
4. **Forecasting TCS:**
   - Stationarity (Augmented Dickey-Fuller) and distribution (Anderson-Darling) tests
   - ACF/PACF analysis; ARIMA preferred over SARIMA as no clear seasonality was found
   - Manual ARIMA(1,1,1) compared with automated selection (`auto_arima` → ARIMA(1,0,0)) for short-term forecasts

**Team:** Abhilash Chandrasekar, Yashovardhan Naik, Tanishq Rulania, Adarsh Mishra, Yash Kumar, Jayant Aggarwal, Kushagra Singhvi, Vishnu Goyal
