# 📅 Day-wise Proof Building Plan

> Follow this plan to build a strong, documented GitHub timeline.

---

## Day 1 — Setup & Architecture

**What to do:**
- Install Python, create virtual environment
- `pip install -r requirements.txt`
- Read `docs/ARCHITECTURE.md`
- Create GitHub repo

**Commit:**
```
git add .
git commit -m "chore: project setup — folder structure, requirements, README"
```

**Screenshots to save:**
- `images/01_folder_structure.png` — screenshot of VS Code / explorer showing folders
- `images/02_pip_install.png` — terminal showing successful pip install

---

## Day 2 — Stock Data Fetching

**What to do:**
- Run `python main.py --ticker AAPL --no-backtest`
- Verify data downloads successfully
- Open `db/market.db` with DB Browser for SQLite
- Preview `candles_daily` table

**Commit:**
```
git add src/ingest.py db/ outputs/
git commit -m "feat: yfinance ingestion pipeline — fetch and store OHLCV in SQLite"
```

**Screenshots to save:**
- `images/03_terminal_fetch.png` — terminal showing data download
- `images/04_sqlite_table.png` — DB Browser showing candles_daily
- `images/05_dataset_preview.png` — first 10 rows printed in terminal

---

## Day 3 — Data Cleaning & EDA

**What to do:**
- Run indicators computation
- Print summary statistics
- Check for nulls and data quality

**Commit:**
```
git add src/indicators.py src/analysis.py
git commit -m "feat: compute SMA/RSI/MACD/Bollinger indicators + returns analysis"
```

**Screenshots to save:**
- `images/06_indicators_table.png` — indicators DataFrame preview
- `images/07_risk_metrics.png` — terminal output of risk metrics

---

## Day 4 — Moving Averages & Returns Analysis

**What to do:**
- Run full `python main.py`
- Examine `outputs/AAPL_moving_averages.png`
- Examine `outputs/AAPL_returns_dist.png`
- Analyse SMA signals

**Commit:**
```
git add outputs/ src/visualize.py
git commit -m "feat: moving averages, returns distribution, drawdown visualization"
```

**Screenshots to save:**
- `images/08_moving_averages.png`
- `images/09_returns_dist.png`
- `images/10_drawdown.png`

---

## Day 5 — Backtest & Dashboard

**What to do:**
- Run `streamlit run dashboard.py`
- Use multiple tickers (TSLA, MSFT, GOOGL)
- Run backtest on dashboard
- Capture all 7 tabs

**Commit:**
```
git add dashboard.py src/backtest.py outputs/
git commit -m "feat: Streamlit dashboard (7 tabs) + SMA crossover backtest"
```

**Screenshots to save:**
- `images/11_dashboard_home.png`
- `images/12_backtest_result.png`
- `images/13_risk_tab.png`
- `images/14_bollinger.png`
- `images/15_rsi_macd.png`

---

## Day 6 — Reports, README & Final GitHub Push

**What to do:**
- Generate text and Excel reports from dashboard
- Update README with actual screenshots
- Add `images/` to repo
- Write final commit message

**Commit:**
```
git add reports/ images/ README.md docs/
git commit -m "docs: add screenshots, reports, interview Q&A, architecture diagram"
git push origin main
```

**Final GitHub checks:**
- [ ] README renders correctly with images
- [ ] All source files committed
- [ ] `.gitignore` excludes `.db`, `venv/`, `__pycache__`
- [ ] GitHub description + tags added

---

## GitHub Repository Setup

**Repo name:** `Stock-Market-Data-Analyzer`

**Description:**  
> Python stock market analysis tool with technical indicators, SMA backtest, risk metrics, and interactive Streamlit dashboard. Uses yfinance (free). Educational project.

**Topics (add these):**  
`python` `stock-market` `yfinance` `pandas` `streamlit` `plotly` `technical-analysis` `backtest` `data-analysis` `fintech`
