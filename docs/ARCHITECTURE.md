# Architecture & Data Flow

## Text-Based Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                   INPUT SOURCES                             │
│  ┌─────────────────┐      ┌──────────────────┐             │
│  │  Yahoo Finance  │      │   Local CSV File  │             │
│  │   (yfinance)    │      │   (fallback)      │             │
│  └────────┬────────┘      └────────┬──────────┘             │
└───────────┼──────────────────────┼─────────────────────────┘
            │                      │
            ▼                      ▼
┌─────────────────────────────────────────────────────────────┐
│               DATA INGESTION  (src/ingest.py)               │
│   fetch_daily() → clean → normalize → upsert_daily()        │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  SQLite DATABASE (db/market.db)              │
│  ┌─────────────┐  ┌──────────────────┐  ┌───────────────┐  │
│  │   symbols   │  │  candles_daily   │  │indicators_    │  │
│  │  (ticker,   │  │ (ticker, date,   │  │daily (SMA,    │  │
│  │   name...)  │  │  OHLCV)          │  │RSI, MACD, BB) │  │
│  └─────────────┘  └──────────────────┘  └───────────────┘  │
│  ┌─────────────┐  ┌──────────────────┐  ┌───────────────┐  │
│  │  backtests  │  │  portfolio_tx    │  │   alerts      │  │
│  │ (results)   │  │ (transactions)   │  │   (rules)     │  │
│  └─────────────┘  └──────────────────┘  └───────────────┘  │
└──────────────────────────┬──────────────────────────────────┘
                           │
            ┌──────────────┼──────────────┐
            ▼              ▼              ▼
┌───────────────┐ ┌──────────────┐ ┌────────────────┐
│  INDICATORS   │ │   ANALYSIS   │ │   BACKTEST     │
│(indicators.py)│ │(analysis.py) │ │(backtest.py)   │
│ SMA 20/50/200 │ │Daily returns │ │SMA Crossover   │
│ RSI-14        │ │Volatility    │ │Equity Curve    │
│ MACD          │ │Sharpe Ratio  │ │Sharpe, MaxDD   │
│ Bollinger     │ │Max Drawdown  │ │Win Rate        │
└───────┬───────┘ └──────┬───────┘ └───────┬────────┘
        │                │                  │
        └────────────────┼──────────────────┘
                         │
            ┌────────────┼────────────┐
            ▼            ▼            ▼
┌───────────────┐ ┌──────────────┐ ┌────────────────┐
│  VISUALIZE    │ │   REPORT     │ │   DASHBOARD    │
│(visualize.py) │ │(report.py)   │ │(dashboard.py)  │
│ 8 PNG charts  │ │ TXT report   │ │ Streamlit App  │
│               │ │ XLSX report  │ │ 7 tabs         │
│               │ │ CSV export   │ │ Plotly charts  │
└───────────────┘ └──────────────┘ └────────────────┘
```

## Data Flow Explanation

1. **Input**: User provides ticker symbol + date range
2. **Ingest**: `yfinance` downloads OHLCV candles; stored in SQLite
3. **Indicators**: `ta` library computes SMA/RSI/MACD/Bollinger from close prices
4. **Analysis**: `pandas`/`numpy` compute daily returns, cumulative returns, risk metrics
5. **Backtest**: Vectorized SMA cross signal → equity curve → performance stats
6. **Output**: Plotly charts in Streamlit; static PNG via Matplotlib; TXT+XLSX reports

## Key Design Decisions

- **SQLite over CSV**: Structured queries, fast re-reads, no re-download needed
- **Vendor-agnostic ingest**: `fetch_daily()` is easily swapped for Alpha Vantage, Polygon, etc.
- **Vectorized backtest**: Uses pandas Series operations — no Python loops — scales to decades of data
- **Cached Streamlit**: `@st.cache_data(ttl=3600)` avoids hammering Yahoo Finance on every interaction
