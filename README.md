# Indian Retail Performance Analysis | Excel, Power Pivot, DAX

A single-page interactive Excel dashboard on Indian retail sales, built on a Power Pivot star schema. It tracks sales, profit, discounts and store performance.

![Dashboard](screenshots/IRP_Dashboard_Screenshot.PNG)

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

- **Source:** Synthetic dataset generated with an AI tool for learning and demonstration (not real business data)
- **Size:** 8,000 invoices, 40 stores across 8+ states, 105 products in 6 categories, Jan to Dec 2024
- No real customer or confidential business data is included.

## Data Model

Star schema with one fact table and four dimension tables, built in Power Pivot.

| Table | Contents |
| --- | --- |
| **FACT_TABLE** | Quantity, price, discounts, net sales, cost, profit |
| **DIM_DATE** | Dates |
| **DIM_ITEMS** | SKU, item name, category, subcategory |
| **DIM_OUTLETS** | Store, city, state, region, outlet type |
| **CUS_INFO** | Customer type and payment type |

![Data model](screenshots/StarSchema_Diagram_of_Data.PNG)

## DAX Measures

| Measure | What it does |
| --- | --- |
| Profit Margin % | Profit as a share of net sales |
| Average Purchase Per InvoiceID | Average purchase value per invoice |

The other KPIs (net sales, profit, quantity, invoice count, average discount %) use PivotTable aggregations on the data model.

## Dashboard Features

- Seven PivotTable sheets feeding one dashboard: KPIs, outlet performance, sales and profit trend, highest and lowest performers, net sales by product, discount impact and customer insights
- Five charts: sales and profit trend, net sales by product, outlet performance, discount impact and customer insights
- Slicers for category, subcategory, region, state and customer type

## Limitations

- The data is synthetic: cost is a fixed 62% of price, so margins are the same everywhere and can't separate products
- Each customer appears in only one invoice, and each invoice has one product, so repeat-customer and basket analysis aren't possible
- The cost column in the item table doesn't match the fact table for some products, so profit uses the fact table's cost
- One year of data, so seasonality can't be compared across years

## Tools

Microsoft Excel · Power Pivot · PivotTables and PivotCharts · Slicers · DAX

## Repository Contents

- `INDIAN_RETAIL_PERFORMANCE_ANALYSIS.xlsx`: the dashboard
- `data/`: fact and dimension tables (CSV)
- `screenshots/`: dashboard and data model images

*Best opened in Excel for Windows, since the data model uses Power Pivot.*
