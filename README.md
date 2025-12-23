# Amazon E‑Commerce Sales Dashboard (Power BI)

Recruiter-focused data analyst portfolio project showing an end-to-end workflow: raw data → cleaning → KPIs → executive + operations dashboards → business insights.

## Problem
An e-commerce business wants a decision-ready view of performance:
- How much are we selling? (revenue, orders, quantity, AOV)
- How does performance change over time?
- Which categories drive revenue?
- How is revenue split by fulfilment method?
- Where are we strongest geographically?

## Dataset
- **Raw**: `data/raw/Amazon_Sale_Report.csv`
- **Cleaned**: `data/processed/Amazon_Sale_Report_Cleaned.xlsx`

## KPIs (DAX Measures)
- **Total Sales** = SUM(Amount)
- **Total Orders** = DISTINCTCOUNT(Order ID)
- **Total Quantity** = SUM(Qty)
- **AOV** = Total Sales / Total Orders

Report pages use a page filter:
- `Is_Completed_Sale = TRUE` (so KPIs reflect completed sales)

## Dashboard Pages
### Page 1 — Executive Overview
- KPI Cards: Total Sales, Total Quantity, Total Orders, AOV
- Monthly Sales Trend
- Total Sales by Category
- Sales by Fulfilment

### Page 2 — Operations & Geography
- Sales by State
- Top 10 Cities by Sales
- Order Status Distribution
- Slicers: Month‑Year, Category, ship‑state

## Key Insights (summary)
See: `insights/business_insights.md`

## Files
- Power BI report: `powerbi/Amazon_Ecommerce_Sales_Dashboard.pbix`
- Screenshots: `images/page1_dashboard.png`, `images/page2_dashboard.png`

## How to View
1. Open `powerbi/Amazon_Ecommerce_Sales_Dashboard.pbix` in Power BI Desktop.
2. If prompted, update the data source to the local path of `data/processed/Amazon_Sale_Report_Cleaned.xlsx`.
3. Refresh.

## Tools
Excel • Power BI • DAX
