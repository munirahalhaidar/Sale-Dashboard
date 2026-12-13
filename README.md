# Sales Dashboard – January 2026

An interactive sales dashboard built as a single HTML file. Explore sales by day, category, region and product, filter the data, and upload your own CSV to replace the sample dataset.

** Live demo: https://munirahalhaidar.github.io/Sale-Dashboard/

## Data
- The sample dataset is dummy data generated with ChatGPT, not real company data.
- 20 transactions, 2–21 January 2026.
- Categories: Electronics, Furniture, Stationery.
- Regions: Riyadh, Jeddah, Dammam, Makkah.

## Features
- **KPI cards: total sales, net revenue, profit margin, units sold, transactions, average sale.
- **Six charts:
- Sales (or net revenue) by day – line chart
- Sales by category – doughnut chart
- Cost and net revenue by region – stacked bar chart
- Top products – horizontal bar chart (top 8)
- Profit margin by product – horizontal bar chart
- Volume against unit price – bubble chart (bubble size = net revenue, log price axis)
- **Filters: category and region chips, plus a Sales / Net revenue switch. Clicking a doughnut slice or a region bar also focuses the dashboard on it, and "Reset -filters" clears everything.
- **Dynamic headline** that summarises the leading category and strongest region for the current filters.
- **Transactions table that updates with the filters (first 200 rows shown).
- **Upload CSV** to replace the dataset, with validation and a "Use sample data" button to go back.
- Light and dark mode, and a responsive layout for mobile.

## Uploading your own data
The CSV must contain these columns (names are not case-sensitive):

`TransactionDate, Product, Category, Region, Quantity, TotalCost, TotalPrice, NetRevenue`

Optional: `TransactionID`, `PricePerUnit`. Rows with missing or invalid numbers are skipped.

## Tools
- HTML, CSS and JavaScript (single file, no backend)
- Chart.js 4.4.1 for the charts
- PapaParse 5.4.1 for CSV parsing
- Built with the help of Claude (Anthropic); sample data generated with ChatGPT
- Hosted on GitHub Pages

 ## Key findings (sample data)
- Total sales: 41,305, net revenue: 12,935 (31.3% margin).
- Electronics leads with about 62% of total sales.

## Notes
This is a practice / portfolio project. The numbers are illustrative only.

This is a practice / portfolio project. The numbers are illustrative only.
