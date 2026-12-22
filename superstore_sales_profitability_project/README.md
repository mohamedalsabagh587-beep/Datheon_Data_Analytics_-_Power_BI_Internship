# Datheon Data Analytics & Power BI Internship — Superstore Sales & Profitability

## Overview
End-to-end data cleaning, exploratory data analysis (EDA), and interactive Power BI reporting on the US Superstore dataset (`9,994` cleaned transaction records across `2015–2018`).

## Repository Contents
- `Superstore_PowerBI_Clean.csv` — Cleaned Superstore dataset (`9,994` rows, zero duplicates or missing required fields, formatted dates/postal codes, and `Discount_Tier` grouping).
- `Superstore_Sales_Profitability_Dashboard.pbix` — Interactive Power BI Desktop report featuring **Executive Overview** and **Profitability & Discount Analysis**.
- Dashboard preview screenshots (`.png`) for quick visual review.

## Key Findings (Task 1 & Task 2)
- **Total Sales:** `$2,297,200.86` (`$2.30M`)
- **Total Profit:** `$286,397.02` (`$286.40K`)
- **Overall Profit Margin:** `12.47%`
- **Distinct Orders:** `5,009` (`5K`)
- **Average Discount:** `15.62%`
- **Category & Discount Highlights:** **Technology** (`$836.15K` sales, `$145.45K` profit) and **Office Supplies** (`$719.05K` sales, `$122.49K` profit) lead profit generation, while **High** discounting drives negative profit (`-$135.38K`), compared to strong profitability under **No Discount** (`$320.99K`).

## DAX Measures
- `Total Sales = SUM('Superstore_Orders'[Sales])`
- `Total Profit = SUM('Superstore_Orders'[Profit])`
- `Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)`
- `Total Orders = DISTINCTCOUNT('Superstore_Orders'[Order ID])`
- `Total Quantity = SUM('Superstore_Orders'[Quantity])`
- `Avg Order Value = DIVIDE([Total Sales], [Total Orders], 0)`
- `Avg Discount % = AVERAGE('Superstore_Orders'[Discount])`
- `Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Superstore_Orders'[Order Date]))`
- `Sales YoY % = DIVIDE([Total Sales] - [Sales PY], [Sales PY], 0)`
- `Profit PY = CALCULATE([Total Profit], SAMEPERIODLASTYEAR('Superstore_Orders'[Order Date]))`
- `Profit YoY % = DIVIDE([Total Profit] - [Profit PY], [Profit PY], 0)`
