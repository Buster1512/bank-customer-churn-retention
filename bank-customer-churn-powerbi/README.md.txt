# Bank Customer Churn & Retention Analysis

End-to-end Data Analyst portfolio project using the Kaggle European banking churn dataset (`Customer-Churn-Records.csv`, 10,000 customers) with Python cleaning/feature engineering and a Power BI executive dashboard.

## Dashboard Preview
![Power BI Churn Dashboard](dashboard/dashboard_churn.png)

## Key KPIs & Findings
- **Overall Churn Rate:** 20.38% (Retention: 79.62%)
- **Geography:** Germany has the highest churn (~32%) compared to Spain and France.
- **Product Holding:** Churn spikes sharply among customers holding 3–4 products.
- **Priority Segmentation:** High-priority customers show the steepest churn concentration (`1,262` customers in the high tier).

## Caveats & Data Notes
- `complain` overlaps heavily with `exited`—treat it carefully as a post-complaint / operational signal rather than a standalone early churn predictor.
- No historical date/quarter column is present in the raw table, so time-based trends are excluded from the report.

## Repository Structure
- `notebooks/Bank_Customer_Churn_Retention.ipynb` — cleaning, risk bucketing, and EDA
- `dashboard/churn_dashboard.pbix` — Power BI Desktop source file (DAX measures & layout)
- `dashboard/dashboard_churn.png` — exported report view

## How to View
1. Download `dashboard/churn_dashboard.pbix`.
2. Open in **Power BI Desktop** (no organizational login required).