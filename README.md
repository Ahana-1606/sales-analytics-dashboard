# Sales Analytics Dashboard

An interactive Microsoft Excel dashboard for analyzing revenue, orders,
products, regions, salespeople, and monthly sales performance.

![Sales Analytics Dashboard](assets/dashboard-preview.png)

## Project Overview

This project converts 100 order-level sales records into a concise business
intelligence dashboard. It provides management-friendly KPIs and visual
breakdowns that make it easier to identify strong products, regions,
salespeople, and seasonal sales patterns.

## Dashboard Highlights

| KPI | Result |
|---|---:|
| Total revenue | 13,920,268 |
| Total orders | 100 |
| Average order value | 139,202.68 |
| Highest single sale | 478,490 |
| Units sold | 558 |
| Highest-revenue product | Tablet |
| Best-performing region | East |
| Best-performing salesperson | Sneha |

## Key Insights

- The **East** region generated the highest revenue at **4,313,528**.
- **Tablet** was the leading product with revenue of **3,705,548**.
- **Sneha** was the top salesperson, producing **3,884,360** in revenue.
- **April** was the strongest month with revenue of **2,212,800**.
- **November** recorded the lowest monthly revenue at **346,422**.
- Electronics generated **8,560,782**, compared with **5,359,486** from
  accessories.
- The top three products by revenue were Tablet, Smartwatch, and Laptop.

## Features

- KPI cards for revenue, orders, average order value, and highest sale
- Revenue analysis by region
- Revenue analysis by product
- Salesperson performance comparison
- Monthly revenue trend analysis
- Dynamic identification of the best product, region, and salesperson
- Formula-driven revenue calculations and summary metrics

## Workbook Structure

### `Sales_Data`

Contains the order-level source data and calculated revenue fields.

| Column | Description |
|---|---|
| Order ID | Unique order identifier |
| Date | Transaction date |
| Product | Product sold |
| Category | Product category |
| Region | Sales region |
| Salesperson | Sales representative |
| Quantity | Number of units sold |
| Unit Price | Price per unit |
| Revenue | Quantity multiplied by unit price |
| Month | Month derived from the order date |

### `Sales_Dashboard`

Contains KPI summaries, supporting analysis tables, and four charts:

1. Revenue by region
2. Revenue by product
3. Top salesperson performance
4. Monthly revenue trend

## Tools Used

- Microsoft Excel
- Excel formulas
- Charts and data visualization
- KPI reporting
- Business and sales analysis

## How to Use

1. Download [`Sales-Analytics-Dashboard.xlsx`](Sales-Analytics-Dashboard.xlsx).
2. Open the workbook in Microsoft Excel.
3. Review or update transactions in the `Sales_Data` sheet.
4. Open `Sales_Dashboard` to explore the summarized results.

## Project Files

```text
sales-analytics-dashboard/
|-- Sales-Analytics-Dashboard.xlsx
|-- README.md
|-- assets/
    |-- dashboard-preview.png
    |-- revenue-by-region.png
    |-- revenue-by-product.png
    |-- salesperson-performance.png
    |-- monthly-revenue-trend.png
```

## Author

**Ahana Ganguli**

