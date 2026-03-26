<p align="center">
  <a href="https://www.kaggle.com/code/hassanjameelahmed/oracle-orcl-historical-stock-prices-2000-2026/edit" target="_blank">
    <img src="2021.png" alt="Hassan Jameel" alt="Hassan" width="500">
  </a>
</p>
<br>
# Oracle (ORCL) Historical Stock Prices Dataset – Project Documentation (PRD)

---

## 📊 Dataset Overview
- **File:** `ORCL.csv`
- **Columns:** `Date`, `Close`, `High`, `Low`, `Open`, `Volume`
- **Rows:** 6561 records covering daily stock data.

---

## 🗂️ Column Details
| Column | Description |
|--------|-------------|
| **Date** | Trading date (MM/DD/YYYY). |
| **Close** | Closing price of Oracle stock on that day (adjusted for splits/dividends). |
| **High** | Highest price reached during the trading day. |
| **Low** | Lowest price reached during the trading day. |
| **Open** | Opening price at the start of the trading session. |
| **Volume** | Number of shares traded on that day. |

---

## 🏷️ Top 5 Kaggle Tags
1. `stock-market`
2. `finance`
3. `oracle`
4. `historical-data`
5. `time-series`

---

## 🔎 SEO‑Optimized Project Name & Description
**Project Name:** **Oracle (ORCL) Historical Stock Prices Dataset for Financial Analysis**

**Description:**
A clean, comprehensive, and ready‑to‑use collection of daily Oracle Corporation (ticker: ORCL) stock prices spanning over two decades. The dataset includes open, high, low, close, and volume data, making it ideal for time‑series forecasting, quantitative finance research, algorithmic trading backtesting, and exploring tech sector trends.

---

## 🌍 Coverage Information
- **Geographic Coverage:** United States (NASDAQ exchange timeframe). Oracle’s headquarters are in Austin, Texas (originally Redwood City, California), but the data reflects market activity on the US stock exchange.
- **Temporal Coverage:** 
  - **Start Date:** 01/03/2000 (MM/DD/YYYY)  
  - **End Date:** 01/30/2026 (MM/DD/YYYY)  
- **Sector:** Technology – Software & Cloud Services.

---

## 📜 Provenance & Data Collection Methodology
- **Source:** Yahoo Finance historical data API for ticker **ORCL**.  
- **Methodology:** Daily market data was programmatically exported or downloaded via Yahoo Finance’s CSV export feature. Prices are adjusted for corporate actions (like stock splits and dividends) to ensure a consistent, continuous time series. Volume denotes the overall trading activity (number of shares exchanged) for each session.

---

## ⚠️ Biggest Problems & Challenges
1. **Missing Trading Days:** Weekends and public holidays inherently create irregular time gaps in the sequential data (e.g., non-trading days). Time-series algorithms need to account for this.
2. **Corporate Actions:** Historical changes like stock splits can heavily alter original price data perspectives, though this dataset reflects an adjusted continuous format.
3. **Data Quality & Scaling:** Volatility and market shocks (like the 2000 dot-com bubble or the 2020 pandemic) introduce large variances in the data, which may require normalization.
4. **Limited Scope:** The dataset only focuses on price structure (OHLCV) and does not contain fundamental financial metrics (like P/E ratios, earnings reports, or macroeconomic indicators).
5. **Timezone Adjustments:** Trading records reflect US Eastern Time, requiring consideration for latency or global trading analysis.

---

## 📎 Source of the Dataset
- **Official Source:** Yahoo Finance – Oracle (ORCL) historical price data.
- **Source Link:** https://finance.yahoo.com/quote/ORCL/history

---

## 🛠️ How the Problem Developed – Step‑by‑Step Explanation
1. **Identify Need:** Financial analysts, researchers, and machine learning practitioners require a reliable, long-term historical dataset for Oracle to run predictive models, build dashboards, and test algorithmic trading logic.
2. **Select Asset:** Oracle (ORCL) was selected owing to its vast historical footprint as a major enterprise technology and cloud solutions leader since its IPO.
3. **Locate Source:** Yahoo Finance serves as the premier source for reliable, free, and daily-updated stock market data for publicly traded companies.
4. **Download Data:** The historical data covering 2000 to early 2026 was downloaded via Yahoo Finance filtering it by a daily ("1d") interval, creating the raw `ORCL.csv` file.
5. **Inspect & Clean Data:** Validation checks established that standard OHLCV fields (Open, High, Low, Close, Volume) were present alongside the trading date without malformed strings.
6. **Produce PRD Documentation:** To make the dataset structured and reusable across platforms like Kaggle, a comprehensive PRD (`app.md`) was generated. This encapsulated metadata, SEO terminology, tags, temporal scope, provenance, and data challenges.
7. **Prepare for Kaggle Publishing:** The dataset, fully contextualized, is now prepared to enhance user understanding and citation upon uploaded to the Kaggle ecosystem.

---

*End of Documentation*
