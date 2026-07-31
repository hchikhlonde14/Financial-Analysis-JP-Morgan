# JP Morgan Financial Data Analysis

A comprehensive end-to-end financial data analytics project simulating real-world banking operations. The analysis covers data cleaning, transactional intelligence, customer profiling, risk identification, exploratory visualization, and statistical hypothesis testing on a JP Morgan banking dataset.

---

## Project Structure

```
├── Jp_morgan.ipynb       # Main analysis notebook
├── jp_morgan.csv         # Source dataset (banking transactions)
└── README.md
```

---

## Tasks Overview

### Task 1 — Data Cleaning & Formatting
- Removed special characters and non-numeric entries from financial fields
- Converted currency strings to numeric format
- Parsed and validated `TransactionDate` using `pd.to_datetime`
- Standardized account types and transaction category labels

### Task 2 — Descriptive Transactional Analysis
- Computed monthly and yearly summaries of total credits, debits, and net transaction volume
- Plotted time-series trends (credit vs debit) using line plots, stacked area charts, and bar charts
- Ranked accounts by net inflow to identify top and bottom performers
- Flagged dormant accounts with a 60-day inactivity threshold between consecutive transactions

### Task 3 — Customer Profile Building
- Segmented accounts by activity level using a frequency rubric:
  - **High**: ≥ 8 transactions
  - **Medium**: 4–7 transactions
  - **Low**: ≤ 3 transactions
- Segmented customers by average balance into Low / Medium / High tiers (33rd and 66th percentile splits)
- Built three customer profiles:
  - **High Net Inflow** — top 25% by net inflow
  - **High-Frequency Low-Balance** — above 75th percentile in transaction count AND below 25th percentile in average balance
  - **Negative or Near-Zero Balance** — bottom 10% by average balance

### Task 4 — Financial Risk Identification
- Flagged large withdrawals exceeding mean + 1.5× standard deviation
- Identified overdraft transactions (negative account balance)
- Calculated balance volatility using Coefficient of Variation (CV) per account
- Detected anomalous transactions using:
  - **IQR method**: flagged values outside [Q1 − 1.5×IQR, Q3 + 1.5×IQR]
  - **Z-Score method**: flagged transactions with |z| > 3
- Computed a composite risk score (weighted sum of normalized risk metrics) to surface the top 10% highest-risk accounts

### Task 5 — Exploratory Data Analysis & Visualizations
- Transaction type distribution (bar chart) and account type breakdown (pie chart)
- Average transaction amount and balance distribution by account type (bar + boxplot)
- Regional transaction volume and average risk scores (bar charts)
- Heatmap of transaction volume (in $ millions) across account types and years
- Risk score distribution histogram with mean annotation
- Scatter plot of customer tenure vs account balance, colored by risk score

### Task 6 — Hypothesis Testing
Three statistical tests conducted at **α = 0.05**:

| Test | Hypothesis | Method |
|---|---|---|
| 1 | High-volume accounts have higher avg balance than low-volume accounts | One-tailed independent t-test |
| 2 | Savings and Credit accounts differ in avg transaction amount | Welch's t-test |
| 3 | High-risk accounts have lower avg balance than low-risk accounts | One-tailed Welch's t-test |

Results visualized with histograms, violin plots, and boxplots.

---

## Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data manipulation, aggregation, pivoting |
| `numpy` | Numerical operations |
| `matplotlib` | Core plotting (line, bar, scatter, histogram) |
| `seaborn` | Heatmaps, violin plots |
| `scipy.stats` | Z-scores, t-tests |

---

## Getting Started

```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn scipy

# Launch the notebook
jupyter notebook Jp_morgan.ipynb
```

Make sure `jp_morgan.csv` is in the same directory as the notebook before running.

---

## Key Insights

- Dormancy flagging revealed accounts with multi-month gaps, useful for re-engagement campaigns
- Composite risk scoring weighted anomalies, overdrafts, and large withdrawals to surface the top 10% high-risk accounts
- Hypothesis tests confirmed statistically significant differences in average balances between high and low transaction-volume accounts
- Regional risk score analysis enables geographic risk monitoring

---

## Author

**Himanshu Chikhlonde** — Electronics & Telecommunication Engineering Graduate  
Domains: Data Science · Machine Learning · Data Analytics