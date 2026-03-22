# 🚲 Adventure Works Sales Analysis (2011-2013)

## 📌 Project Overview
This project analyzes sales performance data from Adventure Works Cycles —  a fictional bicycle manufacturer — using SQL Server and Microsoft Excel. 
The goal is to uncover revenue trends, top-performing products, and geographic distribution of sales across 2011-2013.

## Tools & Technologies
- **SQL Server 2019** — Data extraction & transformation
- **Microsoft Excel 365** — Pivot Tables, Charts, Dashboard design
- **Dataset**: AdventureWorksDW2019 (Microsoft Sample Database)

## 📂 Project Structure
AdventureWorks-Sales-Analysis/
│
├── 01_yearly_revenue_yoy.sql
├── 02_top10_products.sql
├── 03_geography_revenue.sql
├── 04_monthly_trend.sql
├── SQL1.xlsx
├── dashboard_preview.png
└── README.md

## ❓ Business Questions
1. How has total revenue trended year-over-year from 2011 to 2013?
2. Which products generate the highest revenue?
3. Which countries and regions drive the most sales?
4. Are there seasonal patterns in monthly revenue?

---

## 💡 Key Insights

**1. Explosive Growth in 2013**
Revenue reached $16.4M in 2013, a 180% increase from 2012 ($5.8M) — the strongest growth in the analysis period, suggesting successful
market expansion or new product launches.

**2. Mountain-200 Dominates Product Revenue**
The Mountain-200 product line holds 6 out of 10 spots in the top products list, contributing over $7.8M in total revenue.
This makes it the core product line requiring priority in inventory and marketing strategy.

**3. United States is the Primary Revenue Driver**
The US leads with $9.3M (~32% of total revenue), nearly 3x Australia ($9.1M). However, Australia's close performance signals strong growth potential in the APAC market.

**4. Seasonality Pattern — Mid-Year Peak**
Monthly trends consistently show revenue peaking between April and June across all three years, suggesting marketing campaigns should be intensified in Q1-Q2 to maximize revenue capture.

**5. High Revenue ≠ High Volume**
Mountain-200 Black 46 generates high revenue with relatively low unit sales (620 units), indicating a high-value, low-volume pricing strategy — contrasting with Road-150 Red which shows higher volume but lower revenue per unit.

## 📊 Dashboard Preview

![Dashboard](dashboard_preview.png)

## 📈 Skills Demonstrated
- Complex SQL queries with CTEs and Window Functions (LAG, RANK)
- Data cleaning and filtering in SQL
- Pivot Table design and management in Excel
- Dashboard layout and data visualization
- Business insight generation from raw data

## 👤 Author
**Lê Thị Trang**
Aspiring Data Analyst
