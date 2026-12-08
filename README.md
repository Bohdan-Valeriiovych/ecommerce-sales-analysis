# E-commerce Sales & Marketing Analysis

Sales and marketing analysis of an online furniture store, from raw data in Google BigQuery to an interactive dashboard in Tableau.

- **Author:** Bohdan Baran
- **Data Period:** November 2020 - January 2021
- **Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/bohdan.b7636/viz/E-commerceSalesMarketingDashboard/E-commerceSalesMarketingPerformance)

---

## Business Problem & Objective

The online furniture store had fragmented raw data across sessions, orders, products, accounts, and advertising spend, without a unified view of what actually drives the business.

**Project Objective:** Combine these sources into a single analytical model and provide specific answers to core business questions:
- Where does revenue actually come from (traffic channels, devices, geography)?
- Can the built-in revenue forecasting model be trusted?
- Do the data hide systemic issues that are not visible on the surface?

---

## Tech Stack & Methods

| Stage | Tools | Environment |
| :--- | :--- | :--- |
| Data Extraction & Processing | SQL (Google BigQuery), Python (Pandas, NumPy) | Google Colab, GCP |
| Statistical Analysis | SciPy (Pearson correlation, p-value) | Python |
| Visualization (EDA) | Matplotlib, Seaborn | Python |
| Final Dashboard | Tableau | Desktop / Tableau Public |

### SQL
- Multi-table `LEFT JOIN` (5 tables) preserving full funnel granularity: `sessions -> session_params -> orders -> products -> accounts`.
- **Window Functions:** `LAG()` to calculate month-over-month profit dynamics and growth across product categories; `ROW_NUMBER()` to rank countries by revenue within each month.
- **CTEs (`WITH ...`):** Structured multi-step queries for building an extended financial matrix and calculating customer retention.
- **Cohort Analysis:** Calculated Month-over-Month Retention Rate via a table self-join with a 1-month date offset.
- `NULLIF()` and `COALESCE()` to protect calculations from division by zero and null values.
- `DATE_TRUNC()` and `DATE_ADD()` for monthly aggregations and cohort step intervals.

### Python (Pandas, NumPy, SciPy)
- **Data Quality Audit:** Checked for duplicates, hidden missing values (whitespace-only strings), anomalous prices, and `NaN` logic at every funnel stage.
- **Memory Optimization:** Converted data types (`object -> category`) and filled missing IDs with `-1` to cast to `int64`, cutting RAM usage in half (from `49.3 MB` to `25.0 MB`).
- **Pivot Tables (`pivot_table`):** Cross-analyzed traffic channels, device types, product categories, and geography.
- **Pareto Analysis:** Calculated cumulative revenue distribution to identify income concentration.
- **Correlation Analysis:** Computed Pearson correlation coefficients and built heatmaps across continents, traffic channels, devices, and product categories.

---

## Key Findings

### Financial Dynamics & Forecast Validation
- **Net Profit:** November - **7.7M**, December - **9.7M (+26% MoM)**, January - **7.3M**. December growth was driven by the first two weeks of the month (pre-New Year demand), followed by a downward trend.
- The forecasting model accurately predicts seasonal waves and sales direction, but systematically overestimates absolute revenue figures. **Conclusion:** suitable for planning marketing budgets, but not for inventory procurement.

### Geography & Devices
- **Americas** is the clear sales leader. Correlation across all three continents is high (`r = 0.66-0.69`), proving a shared global seasonality (such as Black Friday) rather than isolated regional markets.
- **Desktop** and **Mobile** show a strong correlation (`r = 0.81`), meaning marketing campaigns stimulate both platforms equally. **Tablet** sits outside the main trend (`r ≈ 0.50`), with sales appearing largely sporadic.

### Marketing Channels
- **Organic Search** is the primary traffic driver. A strong correlation between Organic and Paid Search (`r = 0.81`) indicates that paid ads build brand awareness that later converts into organic search traffic. **Social Search** (`r ≈ 0.45`) moves independently of other channels.

### Cross-Sell Potential
- The strongest category correlation is between **Sofas & armchairs** and storage systems: **Bookcases & shelving units** (`r = 0.66`) and **Cabinets & cupboards** (`r = 0.66`). This provides a direct foundation for product bundles and cross-sell scripts to increase average order value.

### Critical Systemic Issues Found in Data
- **Guest User Tracking Flaw:** `92%` of sessions lack a `user_id`, which is expected behavior for unauthenticated guests. However, when calculating revenue per user, this entire segment (filled with the technical marker `-1`) appears as a single "user" generating the bulk of store revenue. This is neither a VIP customer nor an anomaly, but a systemic tracking flaw: the site does not distinguish between anonymous buyers. Without unique Client IDs, accurate retention or LTV cannot be calculated.
- **Hidden Technical Outage:** Overall correlation between traffic and sales is very strong (`r = 0.79, p < 0.05`), yet **4 specific high-traffic days** (`2,800-4,100` sessions) generated zero revenue, pointing to a payment gateway or checkout outage that went unnoticed without statistical analysis.

---

## Business Recommendations

1. **Fix Tracking Logic:** Implement unique Client IDs (based on cookies/sessions) for anonymous users; without this, accurate cohort analytics, LTV, and Retention Rate are impossible.
2. **Investigate Technical Outage:** Share the 4 identified zero-sales days with the IT team to audit payment gateway logs.
3. **Introduce Cross-Sell Scripts:** Pass the identified product associations (sofas + storage systems) to the sales team to build bundle offers.
4. **Adjust Forecast Model Usage:** Use the model for marketing budget planning (accurate seasonality), but avoid relying on its absolute figures for warehouse inventory purchasing.

---

## Repository Structure

```text
ecommerce-sales-analysis/
├── README.md
├── notebook/
│   └── analysis.ipynb
├── data/
│   ├── master_dataset.csv
│   ├── revenue_predict.csv
│   ├── financial_geo.csv
│   ├── net_profit_dynamics.csv
│   └── category_revenue_dynamics.csv
├── images/
│   ├── Pareto Analysis Revenue Distribution by User.png
│   ├── Actual income vs forecast.png
│   ├── correlation between the number of sessions and sales.png
│   ├── Sales dynamics by continent.png
│   ├── Sales dynamics by traffic channel.png
│   ├── Sales dynamics by device type.png
│   ├── Heat map of sales correlations between continents.png
│   ├── Heatmap of sales correlation between traffic channels.png
│   ├── Cross-device sales correlation.png
│   └── Sales correlation among the top 5 product categories.png
└── dashboard/
    └── sales_dashboard.twbx
```

---

## Dashboard Overview

The interactive Tableau dashboard (with a global monthly filter) includes:
- KPI cards (`Total Revenue`, `Revenue After Ad Spend`, `Forecast Accuracy`)
- Forecast vs. actual revenue and monthly net profit dynamics
- Product ranking with `MoM%` and revenue breakdown by traffic channel
- Top 10 countries by revenue with dynamics

[View Dashboard on Tableau Public](https://public.tableau.com/app/profile/bohdan.b7636/viz/E-commerceSalesMarketingDashboard/E-commerceSalesMarketingPerformance)
