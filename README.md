# 📊 Trader Behavior & Market Sentiment Analysis  

---

## 🚀 Project Overview

This project explores the dynamic relationship between **trader behavior** and **Bitcoin market sentiment** using two real-world datasets: **Hyperliquid trading logs** and the **Fear & Greed Index**. The goal is to uncover patterns in trading activity—profitability, volume, and timing—that align with or diverge from prevailing market sentiment (Fear vs Greed), supporting smarter strategy development in crypto trading.

---

## 📁 Datasets Used

1. **Bitcoin Market Sentiment Dataset**  
   - Columns: `date`, `classification` (Fear or Greed)  
   - Captures daily sentiment state of the crypto market.

2. **Historical Trader Data from Hyperliquid**  
   - Columns: `account`, `symbol`, `execution_price`, `size`, `side`, `time`, `event`, `closedPnL`, etc.  
   - Reflects real trader activity across multiple crypto pairs.

---

## 🛠️ Key Steps & Methodology

### 🔄 Data Preprocessing & Merging
- Standardized datetime formats for both datasets.
- Merged on common time fields after parsing to `datetime64`.
- Engineered key features:
  - `size_usd` = `execution_price` × `size`
  - Extracted trade hour from `time`.

### 📊 Exploratory Data Analysis (EDA)
- Analyzed PnL distribution under Fear vs Greed.
- Compared trade volumes, sizes, and frequency between sentiments.
- Identified time-based trading patterns for each sentiment group.

### 📈 Aggregated Metrics
- Grouped data by sentiment (`classification`) to compute:
  - **Average & total PnL**
  - **Trade size behavior**
  - **Hourly trading trends**

### 📉 Visualization
- Histograms of `closedPnL` by sentiment.
- Scatter plots of `size_usd` vs `closedPnL`.
- Time-of-day trade frequency heatmaps.

---

## 📊 Summary of Findings

- **Greed Days**:
  - Higher total trade volumes and USD notional values.
  - More profitable trades, especially during **midday to evening hours**.
  - Traders took larger risks and reaped higher returns.

- **Fear Days**:
  - Trades were more evenly spread throughout the day.
  - Lower total profit but slightly higher **median PnL**, suggesting smaller but more stable trades.
  - Indicates risk-averse behavior and conservative position sizing.

---

## 📌 Key Takeaways

- Market sentiment strongly influences trading behavior.
- Greed leads to **higher risk, higher reward** patterns.
- Fear drives **cautious but consistent** trading strategies.
- These behavioral insights can improve **automated trading models**, **risk scoring**, and **portfolio allocation**.

---

## 🧠 Next Steps

- Include **leverage** once available to analyze risk-adjusted returns.
- Use **clustering techniques** to segment traders by behavior.
- Develop a **predictive classifier** for market regime forecasting.
- Integrate results into a **Shiny dashboard** or trading simulation tool.

---

## ⚙️ Tech Stack

- **Language**: Python  
- **Libraries**: `pandas`, `numpy`, `matplotlib`, `seaborn`, `datetime`

---

## 📎 Links

- 📄 Google Colab Notebook: [Google Colab Notebook](https://colab.research.google.com/drive/1ANNkUmKmT8ZyjaGQ3lvaWkMYeDJfGzha?usp=sharing)
- 📁 [Fear & Greed Dataset](https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing)  
- 📁 [Hyperliquid Trader Data](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing)

---

*Crafted with care to uncover real market signals through data.*