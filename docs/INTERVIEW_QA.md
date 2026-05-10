# 🎙️ Interview Q&A — Stock Market Data Analyzer

> Use these for technical interviews, HR rounds, and project presentations.

---

## Q1: Explain your project. (Most Important)

**HR-friendly answer:**  
I built a Python tool called "Stock Market Data Analyzer." It automatically downloads historical stock price data, analyzes trends using popular financial indicators, tests a simple trading strategy, and presents everything in an easy-to-use visual dashboard. It's like having a personal stock research assistant that works 24/7.

**Technical answer:**  
I built a modular pipeline using Python, yfinance, pandas, and SQLite. The system fetches daily OHLCV candles, computes technical indicators (SMA-20/50/200, RSI-14, MACD, Bollinger Bands) using the `ta` library, runs a vectorized long-only SMA crossover backtest with basis-point transaction costs, and serves results through a 7-tab Streamlit dashboard with Plotly charts and downloadable Excel/text reports.

---

## Q2: What problem does this project solve?

Manually tracking stocks in spreadsheets is slow, error-prone, and not reproducible. This system automates the entire pipeline — from raw price data to actionable insights — in seconds, with the same results every run.

---

## Q3: What technologies did you use and why?

| Tool | Why |
|------|-----|
| yfinance | Free Yahoo Finance API — no paid subscription needed |
| pandas | Best library for time-series tabular data manipulation |
| SQLite | Lightweight, serverless DB — avoids re-downloading data |
| ta library | Production-grade financial indicator formulas |
| plotly + streamlit | Interactive, web-based dashboard without frontend code |
| openpyxl | Excel export for stakeholder-friendly reporting |

---

## Q4: What is a Moving Average and why did you use it?

A moving average smooths price data by averaging the last N closing prices. I used 3 periods:
- **SMA-20**: Short-term trend (1 month)
- **SMA-50**: Medium-term trend (quarter)
- **SMA-200**: Long-term trend (year)

When SMA-20 crosses above SMA-50, it's a bullish signal (Golden Cross). When it crosses below, it's bearish (Death Cross).

---

## Q5: What is RSI and how do you interpret it?

RSI (Relative Strength Index) measures momentum on a 0–100 scale:
- **Above 70**: Overbought — price may be due for a correction
- **Below 30**: Oversold — price may rebound
- I use a 14-day window as per standard financial practice

---

## Q6: What is daily return and why does it matter?

Daily return = `(Today's Close - Yesterday's Close) / Yesterday's Close`

It normalizes price changes as percentages, making different stocks comparable regardless of their absolute price. It's the foundation for return distribution analysis, Sharpe ratio, and volatility calculation.

---

## Q7: What is volatility and how did you calculate it?

Volatility measures price fluctuation risk. I calculate it as:
- **Daily**: Standard deviation of daily returns
- **Annualized**: `daily_std × √252` (252 trading days/year)

Higher volatility = higher risk. A stock with 40% annualized vol is much riskier than one with 15%.

---

## Q8: Explain the Sharpe Ratio.

`Sharpe = Annualized Return / Annualized Volatility`

It measures return per unit of risk. Rules of thumb:
- < 0: Strategy loses money
- 0–1: Acceptable
- 1–2: Good
- > 2: Excellent

This lets you compare two strategies that have different returns but different risks.

---

## Q9: What is Max Drawdown?

Max Drawdown is the largest peak-to-trough decline in portfolio value. For example, -31% means the portfolio once fell 31% from its highest point before recovering. It's the key metric for measuring downside risk.

---

## Q10: What challenges did you face?

1. **yfinance column structure**: MultiIndex columns after download needed flattening
2. **NaN handling**: Indicators produce NaN for the first N rows — must handle before SQLite insert
3. **Vectorized backtest accuracy**: Position shift by 1 day (signal at close → enter next day) to avoid look-ahead bias
4. **Streamlit caching**: Used `@st.cache_data` to prevent re-downloading on every UI interaction

---

## Bonus: How would you scale this to production?

1. Replace yfinance with a paid provider (Polygon.io, Alpha Vantage)
2. Replace SQLite with PostgreSQL or DuckDB for multi-user, multi-ticker scale
3. Add APScheduler for automatic daily refresh
4. Containerize with Docker
5. Add authentication (Streamlit-Authenticator or Auth0)
6. Walk-forward optimization to avoid overfitting in backtests

---

> ⚠️ DISCLAIMER: This Q&A is for educational and interview preparation purposes only.
