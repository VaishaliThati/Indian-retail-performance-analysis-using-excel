# Indian Retail Performance Analysis | Excel, Power Pivot, DAX

A single-page interactive Excel dashboard on Indian retail sales, built on a Power Pivot star schema. It tracks sales, profit, discounts and store performance.

![Dashboard](screenshots/[your-dashboard-screenshot].png)

## Project Overview

I built this to practise the full analyst workflow in Excel: modelling the data, writing DAX measures, and turning them into a dashboard someone could use. I wanted to answer:

- Which categories and products drive sales and profit?
- Do discounts help or hurt profit margins?
- How do stores and regions compare?
- How do sales change over the year?

## Key Findings

- **Dairy and Grocery drive 54% of sales and profit.** Margin is about 37% in every category, so differences between categories come from volume, not margin.
- **Discounts cut margin without selling more.** Margin falls from 38% with no discount to 27% at 15% off, while units per invoice stay at about 1.45. Only 15% of invoices were discounted, costing ₹14K (1.2% of gross sales).
- **Store performance is even.** North holds 35% of sales and East 10%, but sales per store are almost the same (about ₹29K), so regional gaps come from the number of stores (14 in North vs 4 in East).
- **Sales are steady through 2024**, from ₹91K (Feb) to ₹107K (Aug), with no strong seasonal swing.

Overall: net sales ₹11.58 lakh, profit ₹4.31 lakh, margin 37.2%, 8,000 invoices.

## Dataset

- **Source:** [name and link]
- **Size:** 8,000 invoices, 40 stores in 8+ states, 105 products in 6 categories, Jan to Dec 2024
- Sample retail data for learning purposes. No real customer or confidential business data.

## Data Model

Star schema with one fact table and four dimensions, connected by one-to-many relationships.

| Table | Contents |
| --- | --- |
| **FACT_SALES** | Quantity, price, discounts, net sales, cost, profit |
| **DIM_DATE** | Day, month, quarter, year |
| **DIM_ITEM** | SKU, item name, category, subcategory |
| **DIM_OUTLET** | Store, city, state, region, outlet type |
| **CUS_INFO** | Customer type and payment type |

![Data model](screenshots/[your-data-model-screenshot].png)

## DAX Measures

| Measure | Formula |
| --- | --- |
| Profit Margin % | `SUM(Profit) / SUM(Net Sales)` |
| [Net Sales] | [your formula] |
| [Avg Discount %] | [your formula] |

## Dashboard Features

- KPI cards: net sales, profit, quantity, invoices, average discount %, profit margin %
- Sales and profit trends over time
- Top and bottom products by profit
- Store-level sales (map and charts)
- Discount vs profitability
- Slicers for time, category, subcategory, store and customer type

## Limitations

- The data looks synthetic: cost is a fixed 62% of price, so margins are the same everywhere and can't separate products
- Each customer appears in only one invoice, and each invoice has one product, so repeat-customer and basket analysis aren't possible
- One year of data, so seasonality can't be compared across years

## Tools

Microsoft Excel · Power Pivot · PivotTables and PivotCharts · Slicers · DAX

## Repository Contents

- `INDIAN_RETAIL_PERFORMANCE_ANALYSIS.xlsx`: the dashboard
- `data/`: fact and dimension tables (CSV)
- `screenshots/`: dashboard and data model images

*Best opened in Excel for Windows, since the data model uses Power Pivot.*
