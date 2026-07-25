# E-Commerce Customer Churn & Revenue Analysis

## Problem Statement
E-commerce businesses lose significant revenue when high-value customers stop purchasing. This project analyzes customer purchase behavior on a real-world Brazilian e-commerce dataset (Olist, 96,000+ delivered orders) to identify churn patterns and quantify the revenue impact of customer attrition.

## Key Insight
**29.25% of total revenue (R$4.5M+) comes from customers classified as "High-Value At Risk"** — customers who previously spent heavily but haven't purchased recently. This represents the single largest revenue risk in the customer base and the highest-priority segment for retention efforts.

## Business Recommendation
Prioritize retention campaigns (personalized offers, win-back emails) toward the High-Value At Risk segment before targeting lower-value churned customers, since this segment carries disproportionately high revenue impact relative to its size (~15,000 customers, ~R$4.5M revenue).

## Approach
1. **Data Cleaning (Python/pandas)** — Loaded and cleaned 8 relational datasets (orders, customers, payments, products, reviews). Filtered to delivered orders only and handled missing values in delivery timestamps.
2. **Churn Labeling** — Defined churn as no purchase in 90+ days from a customer's last order, relative to the dataset's most recent date.
3. **RFM Analysis (Python/pandas)** — Calculated Recency, Frequency, and Monetary scores per customer, then segmented customers into 5 business-relevant groups (High-Value Active, High-Value At Risk, Mid-Value, Lost Low-Value, New/Low-Spend Active).
4. **SQL Analysis (MySQL)** — Loaded cleaned data into a MySQL database. Wrote SQL queries for segment-level revenue breakdown, state-wise churn and revenue trends, and product category performance.
5. **Dashboard (Power BI)** — Built an interactive dashboard visualizing total revenue, revenue at risk, segment breakdown, churn rate, and top revenue-generating states.

## Tech Stack
- **Python** (pandas, numpy) — data cleaning, RFM scoring, churn labeling
- **SQL** (MySQL) — relational data storage, segment and regional analysis queries
- **Power BI** — interactive dashboard and visualization
- **Dataset**: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle)

## Project Structure
```
ecommerce-churn-analysis/
├── data/
│   └── processed/        # Cleaned RFM output (CSV)
├── notebooks/
│   └── 01_data_exploration.ipynb   # Full analysis: cleaning, churn labeling, RFM
├── dashboard/
│   └── churn_dashboard.pbix        # Power BI dashboard file
├── screenshots/
│   └── dashboard_overview.png      # Dashboard preview image
└── README.md
```

## Dashboard Preview
<img width="1162" height="611" alt="image" src="https://github.com/user-attachments/assets/91022425-7ff1-417f-bc94-9aa0cb515cf8" />


## Results Summary
| Segment | Customers | Total Revenue |
|---|---|---|
| High-Value Active | 15,989 | R$4,716,881 |
| Mid-Value | 34,589 | R$4,520,252 |
| High-Value At Risk | 15,039 | R$4,511,168 |
| Lost Low-Value | 15,941 | R$872,904 |
| New/Low-Spend Active | 14,920 | R$801,256 |

**Overall churn rate: 80.5%** (customers with no purchase in 90+ days) — reflecting the dataset's high proportion of one-time buyers, a common pattern in e-commerce that highlights the importance of retention strategy.
