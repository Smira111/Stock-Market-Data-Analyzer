# 📈 Stock Market Data Analyzer

> **⚠️ DISCLAIMER: This project is for educational purposes only. It does NOT constitute financial advice. Always consult a qualified financial advisor before making investment decisions.**

---

## 🔍 Project Overview

A complete, industry-oriented Python system that ingests historical market data from Yahoo Finance, computes technical indicators (SMA, RSI, MACD, Bollinger Bands), runs a vectorized backtest, and visualizes everything in an interactive **Streamlit dashboard** — all with zero paid APIs.

Built as a proof-of-work GitHub project demonstrating skills relevant to **Python Developer**, **Data Analyst**, **Financial Analyst**, **Business Analyst**, and **FinTech** roles.

---

## 🎯 Problem Statement

Manual stock tracking in spreadsheets is slow, error-prone, and doesn't scale. This tool automates the entire pipeline:

```
Yahoo Finance
     │
     ▼
Data Ingestion (yfinance) → SQLite Storage
     │
     ├── Technical Indicators (SMA / RSI / MACD / Bollinger)
     ├── Returns & Risk Analysis (Sharpe / VaR / Drawdown)
     ├── Vectorized Backtest (SMA Crossover Strategy)
     └── Streamlit Dashboard + Reports
```

---

## 🏭 Industry Relevance

| Domain | How This Maps |
|--------|--------------|
| Data Engineering | Ingest pipeline, normalized SQLite schema |
| Data Analysis | Time-series feature engineering, statistical metrics |
| Quantitative Finance | Vectorized backtest, Sharpe, Max Drawdown, VaR |
| FinTech Development | FastAPI-ready modular code, reproducible results |
| Data Visualization | Plotly interactive charts, Streamlit UI |

---

## ✨ Features

- 📡 **Live Data Fetching** — Yahoo Finance via `yfinance` (free, no API key needed)
- 💾 **CSV Fallback** — works offline with local CSV files
- 🗄️ **SQLite Storage** — normalized OHLCV + indicator tables
- 📊 **Technical Indicators** — SMA-20/50/200, RSI-14, MACD, Bollinger Bands
- 📉 **Risk Metrics** — Sharpe Ratio, Max Drawdown, VaR 95%, Volatility
- ⚡ **Vectorized Backtest** — SMA crossover with transaction costs
- 📈 **Interactive Dashboard** — 7-tab Streamlit app with Plotly charts
- 📥 **Export** — Text report, Excel workbook, CSV downloads
- 🔄 **Modular Architecture** — swap data providers without refactoring

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.11 | Core language |
| yfinance 0.2 | Stock data fetching |
| pandas / numpy | Data manipulation & math |
| ta (technical-analysis-lib) | SMA, RSI, MACD, Bollinger |
| plotly | Interactive charts |
| streamlit | Dashboard UI |
| SQLite | Local data storage |
| matplotlib / seaborn | Static chart exports |
| openpyxl | Excel report generation |

---

## 📁 Folder Structure

```
Stock-Market-Data-Analyzer/
│
├── data/               # Raw CSV files (fallback data)
├── notebooks/          # Jupyter exploration notebooks
├── src/                # Core Python modules
│   ├── __init__.py
│   ├── ingest.py       # Data fetching & SQLite upsert
│   ├── indicators.py   # Technical indicator computation
│   ├── analysis.py     # Returns, volatility, risk metrics
│   ├── backtest.py     # Vectorized SMA crossover backtest
│   ├── visualize.py    # Matplotlib/Seaborn chart generation
│   └── report.py       # Text & Excel report generation
├── outputs/            # Generated charts (PNG)
├── images/             # Screenshots for README
├── reports/            # Generated TXT & XLSX reports
├── docs/               # Additional documentation
├── db/                 # SQLite database (auto-created)
├── dashboard.py        # 🚀 Streamlit dashboard (main UI)
├── main.py             # CLI pipeline runner
├── requirements.txt    # Python dependencies
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

### Prerequisites
- Python 3.10+ installed
- pip or conda

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/Stock-Market-Data-Analyzer.git
cd Stock-Market-Data-Analyzer
```

### 2. Create Virtual Environment

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Mac / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run

### Option A — Streamlit Dashboard (Recommended)
```bash
streamlit run dashboard.py
```
Then open `http://localhost:8501` in your browser.

### Option B — CLI Pipeline
```bash
# Run full pipeline for AAPL
python main.py

# Custom ticker and date range
python main.py --ticker TSLA --start 2021-01-01

# Indian stocks (NSE)
python main.py --ticker RELIANCE.NS
```

---

## 📊 Expected Output

### Terminal Output
```
============================================================
  STOCK MARKET DATA ANALYZER
  Ticker: AAPL  |  2020-01-01 → 2024-12-31
============================================================
[1/7] Fetching stock data…
      1259 trading days loaded.
[2/7] Computing technical indicators…
[3/7] Calculating returns and risk metrics…

  Latest Close  : $189.30
  Annual Return : 24.5%
  Volatility    : 28.3%
  Sharpe Ratio  : 0.865
  Max Drawdown  : -31.2%

[4/7] Generating charts…
[5/7] Running backtest (SMA20/50 crossover)…
[6/7] Generating reports…
[7/7] ✅ All done!
```

### Generated Files
- `outputs/{TICKER}_price_volume.png`
- `outputs/{TICKER}_moving_averages.png`
- `outputs/{TICKER}_bollinger.png`
- `outputs/{TICKER}_rsi.png`
- `outputs/{TICKER}_macd.png`
- `outputs/{TICKER}_returns_dist.png`
- `outputs/{TICKER}_drawdown.png`
- `outputs/{TICKER}_equity_curve.png`
- `reports/{TICKER}_report.txt`
- `reports/{TICKER}_data.xlsx`

---

## 📸 Screenshots

*(Add screenshots here after running the project)*

| Dashboard Tab | Description |
|---|---|
| Price & Volume | Candlestick + SMA overlays + Volume bars |
| Technical Indicators | RSI, MACD, Bollinger Bands |
| Backtest | Equity curve vs Buy-and-Hold |
| Risk Analysis | Drawdown, volatility, distribution |

---

## 📚 Learning Outcomes

After completing this project, you will understand:

- How to fetch and clean financial time-series data
- How to compute and interpret technical indicators
- What Sharpe Ratio, Max Drawdown, and VaR mean
- How a simple algorithmic trading strategy works
- How to build interactive dashboards with Streamlit
- How to structure a Python project for GitHub

---

## 🎯 GitHub Upload Steps

```bash
git init
git add .
git commit -m "feat: initial project setup — ingest, indicators, backtest, dashboard"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/Stock-Market-Data-Analyzer.git
git push -u origin main
```

**Recommended commit messages:**
- `feat: add yfinance data ingestion module`
- `feat: compute SMA, RSI, MACD, Bollinger indicators`
- `feat: add vectorized SMA crossover backtest`
- `feat: build Streamlit dashboard with 7 tabs`
- `docs: add README with screenshots and instructions`

**GitHub tags:** `python` `stock-market` `data-analysis` `streamlit` `yfinance` `technical-analysis` `backtest` `fintech` `pandas` `plotly`

---

## 🎙️ Interview Preparation

**Q: Explain your project.**  
A: I built a Python system that fetches real stock data from Yahoo Finance, stores it in SQLite, computes technical indicators like SMA, RSI, MACD and Bollinger Bands, runs a vectorized SMA crossover backtest with transaction costs, and presents everything in an interactive Streamlit dashboard with downloadable reports.

**Q: Why SQLite instead of CSV?**  
A: SQLite provides structured queries, fast lookups by ticker+date, and avoids re-downloading data on every run. It also mirrors a real production database architecture.

**Q: What is the Sharpe Ratio?**  
A: Annualized return divided by annualized volatility. It measures how much return you get per unit of risk. Higher is better; anything above 1.0 is considered good.

**Q: How did you handle missing data?**  
A: Used `dropna()` before indicator computation and stored NULLs in SQLite so historical joins still work without corrupting rolling calculations.

---

> ⚠️ **DISCLAIMER:** This project is for **educational purposes only**. Data sourced from Yahoo Finance. This is NOT financial advice. Do not make real investment decisions based on this tool.

---

*Built with ❤️ using Python · Streamlit · Plotly · yfinance*
