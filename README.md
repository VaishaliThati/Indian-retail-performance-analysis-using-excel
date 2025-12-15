# Indian-retail-performance-analysis-using-excel
Excel-based Indian Retail Performance Analysis

## 📊 Project Overview

This project focuses on analyzing retail sales data using **Microsoft Excel** and **Power Pivot** to build a clean data model and an insight-driven, single-page dashboard. The dashboard provides a holistic view of sales performance, profitability, customer behavior, and product-level insights.

The goal of the project is to demonstrate practical data modeling, KPI creation, and business-focused analysis using Excel — similar to real-world retail analytics scenarios.

---

## 🎯 Objective

* Analyze overall sales and profit performance
* Identify profitable and low-performing products
* Understand sales trends over time
* Evaluate discount impact on profitability
* Provide actionable business insights through a single dashboard

---

## 🛠 Tools & Technologies Used

* Microsoft Excel
* Power Pivot (Data Model)
* PivotTables & PivotCharts
* Excel Slicers
* DAX (basic calculated measures)

---

## 🗂 Data Model Overview

The project follows a **star schema** design:

### Fact Table

* **FACT_SALES**: Transaction-level sales data including quantity, pricing, discounts, net sales, cost, and profit.

### Dimension Tables

* **DIM_DATE**: Date attributes (day, month, quarter, year, weekend/holiday)
* **DIM_ITEM**: Product details (SKU, item name, category, subcategory, cost)
* **DIM_OUTLET**: Store details (outlet, city, state, region, outlet type)
* **CUS_INFO**: Customer and payment information

Relationships are built using one-to-many relationships from dimensions to the fact table.

---

## 📌 Key KPIs Calculated

* Total Net Sales
* Total Profit
* Total Quantity Sold
* Total Invoices
* Average Discount Percentage
* Profit Margin Percentage

**Profit Margin % Formula:**

> SUM(Profit) / SUM(Net Sales)

---

## 📈 Dashboard Highlights

The dashboard is designed as a **single-page executive view** and includes:

* KPI summary cards for quick performance overview
* Sales & profit trends over time
* Product profitability analysis (top & bottom items)
* Category and item-level performance using slicers
* Outlet-level sales contribution (map & charts)
* Discount vs profitability analysis

Visuals are fully interactive using slicers for time, category, subcategory, outlet, and customer type.

---

## 💡 Key Business Insights Enabled

* Identify high-revenue but low-margin products
* Spot top-performing and underperforming SKUs
* Understand seasonal sales patterns
* Analyze the impact of discounts on profit margins
* Compare outlet-level performance

---

## 📁 Repository Contents

* `INDIAN_RETAIL_PERFORMANCE_ANALYSIS.xlsx` – Main Excel dashboard file
* `data/` – Cleaned fact and dimension tables (CSV)
* `screenshots/` – Dashboard and Data model snapshots
* `README.md` – Project documentation

---

## 📌 Notes

* Dataset used is a sample retail dataset for learning and demonstration purposes
* No real customer or confidential business data is included

---

⭐ *This project demonstrates practical Excel-based data analytics, data modeling, and dashboard storytelling skills suitable for entry-level to intermediate data analyst roles.*

