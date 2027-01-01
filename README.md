# 🛒 Retail Analytics Executive Dashboard

## 📌 Project Overview
An interactive executive dashboard designed to deliver a unified view of multi-year sales, profitability, product performance, regional store operations, and inventory health. Analyzing **641,798 sales records across 50 stores, 3 UAE cities, and 200 products from January 2021 to October 2025** (with inventory snapshots as of **31 October 2025**), this project translates high-volume retail data into clear operational and inventory decisions.

---

## 🎯 Business Objectives
- **Revenue & Margin Visibility:** Track multi-year sales, gross profit, profit margins, and category dependency to identify core revenue drivers.
- **Omnichannel & Geographic Performance:** Compare physical store revenue against digital channels (Website, Mobile App, Amazon.ae, Noon) and evaluate market share across Dubai, Abu Dhabi, and Sharjah.
- **Proactive Inventory Monitoring:** Flag high-velocity, low-stock store-product combinations before they breach reorder thresholds.

---

## 📊 Executive KPIs

| Metric | Value | Scope / Context |
| :--- | :--- | :--- |
| **Total Sales** | **≈ 73.2M** | Jan 2021 – Oct 2025 |
| **Total Profit** | **≈ 21.3M** | Overall gross profit |
| **Profit Margin** | **≈ 29%** | Network-wide margin |
| **Units Sold** | **≈ 1.68M** | Cumulative unit volume |
| **Average Sale** | **114.07** | Mean transaction value |
| **Sales Records** | **641,798** | Multi-year transaction log |
| **Store Network** | **50 Stores** | Operating across **3 cities** |
| **Product Catalog** | **200 Products** | Spanning **7 categories** |

---

## 📈 Dashboard Sections & Key Insights

### 1. Executive Summary & Interactive Controls
- **Single-Dimension Slicers:** Filter views by **Year**, **Category**, **City**, **Channel**, or **Store** alongside a one-click **Reset Filters** button.
- **At-a-Glance Callout Cards:** Highlights core business concentration—**55%** of sales and profit from Electronics, **56%** of sales from Dubai, **59%** from non-store digital channels, and **2,098** high-sales/low-stock watch-list records.

### 2. Sales Over Time & Seasonality
- **Monthly Revenue Trend (2021–2025):** January–October annual totals remain flat between **12.7M and 13.5M** every year with no structural upward growth.
- **Seasonal Pattern:** Sales consistently peak in **January** and soften between **September and November**, signaling a clear need for seasonal inventory and staffing adjustments.

### 3. Category, Product & Regional Breakdown
- **Sales & Profit by Category:** **Electronics** dominates with **≈ 40.8M in sales and ≈ 11.9M in profit (55% of total)**, followed by **Household (≈ 8.28M)**, **Personal Care (≈ 8.28M)**, **Grocery (≈ 5.61M)**, **Snacks (≈ 4.41M)**, **Dairy (≈ 4.28M)**, and **Beverages (≈ 2.01M)**.
- **Top Profitable Product Groups:** High-turnover items such as **Chips (≈ 277K)**, **Soap (≈ 262K)**, **Deodorant (≈ 248K)**, **Milk (≈ 248K)**, and electronics accessories (batteries, cables, chargers, mobile accessories) drive consistent bottom-line returns.
- **Sales by City:** **Dubai** leads with **≈ 41.0M (56%)**, followed by **Abu Dhabi at ≈ 20.5M (28%)** and **Sharjah at ≈ 11.7M (16%)**.
- **Omnichannel Mix:** Physical **Stores** represent the largest single channel at **≈ 30.3M (41%)**, while digital and marketplace channels combined generate **59%**—led by **Website (≈ 20.3M)**, **MobileApp (≈ 13.2M)**, **Amazon.ae (≈ 6.52M)**, and **Noon (≈ 3.15M)**.

### 4. Ad Hoc Inventory & Product Risk Insights
- **Stock-Out Risk Watch List:** Identifies **2,098 store-product records** (24% of 8,735 combinations) with above-median sales and below-median stock on hand.
- **Reorder Point Status:** **0 items** were below their reorder point on **31 October 2025**, confirming no overdue replenishments on the snapshot date.
- **Core Earners:** **92 of 200 products** perform above the median on both total sales and profit.

### 5. Product & Store Granularity
- **Searchable Product Table:** Displays product-level sales, profit, and margin (e.g., *Personal Care · Toothpaste · 1185* with **615,214 sales** and **16% margin**, vs. *1099* at **39% margin**), plus unit volume rankings across SKUs.
- **All-50 Store Ranking:** Shows remarkably consistent store performance ranging from **≈ 1.43M to 1.50M** per store (a ~5% spread between highest-performing **Store 41** and lowest-performing **Stores 03 and 12**).
- **High-Sales, Low-Stock Inventory Table:** Lists exact store-level `Stock on hand` vs. `Reorder point` thresholds for fast-moving SKUs (such as Products `1001` and `1196`).

### 6. Management Takeaways
1. **Protect the Electronics Core:** Over half of revenue and profit depends on Electronics; supply or pricing disruptions here carry outsized business impact.
2. **Plan Around Flat Seasonality:** Align inventory purchasing and store staffing for the recurring **January peak** and **September–November dip**.
3. **Prioritize Dubai Operations:** As 56% of total revenue, changes in Dubai performance move overall company results the most.
4. **Invest in Digital Channels:** With **59%** of sales coming from Website, MobileApp, Amazon.ae, and Noon, digital experience and fulfillment are core revenue engines.
5. **Maintain Uniform Store Standards:** Store revenues vary by only ~5% across all 50 locations, reflecting highly standardized store execution.
6. **Monitor Fast-Moving Stock:** Proactively track the **2,098** high-sales, low-stock records before they cross reorder thresholds.

---

## 🛠️ Tech Stack
- **Data Cleaning & Exploratory Analysis:** Python (Pandas, NumPy) / SQL
- **Dashboard & Interactive UI:** HTML / CSS / JavaScript *(or update to Power BI / Tableau if applicable)*

---

## 📸 Dashboard Preview
https://github.com/swatibarnwal-02/Retail-Analytics-Dashboard/blob/main/Retail_Analytics_1.png
https://github.com/swatibarnwal-02/Retail-Analytics-Dashboard/blob/main/Retail_Analytics_2.png
https://github.com/swatibarnwal-02/Retail-Analytics-Dashboard/blob/main/Retail_Analytics_3.png
https://github.com/swatibarnwal-02/Retail-Analytics-Dashboard/blob/main/Retail_Analytics_4.png
https://github.com/swatibarnwal-02/Retail-Analytics-Dashboard/blob/main/Retail_Analytics_5.png
https://github.com/swatibarnwal-02/Retail-Analytics-Dashboard/blob/main/Retail_Analytics_6.png
https://github.com/swatibarnwal-02/Retail-Analytics-Dashboard/blob/main/Retail_Analytics_7.png
https://github.com/swatibarnwal-02/Retail-Analytics-Dashboard/blob/main/Retail_Analytics_8.png
