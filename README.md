# RetailPulse 360 | End-to-End E-Commerce Business Intelligence Solution

![Executive Overview](01_Executive_Overview.png.jpeg)

## 📌 Project Overview
**RetailPulse 360** is an interactive 6-page executive Power BI analytics solution built on the **Olist Brazilian E-Commerce Dataset** (~100,000 orders across 2016–2018). The project transforms raw multi-table transactional logs, customer reviews, payment installments, geolocation coordinates, and warehouse stock records into an actionable decision-support system.

* 📄 **[View Full 6-Page Executive PDF Report](RetailPulse_360_Dashboard%20pdf.pdf)**
* 📊 **[Download Interactive Power BI File (.pbix)](https://drive.google.com/file/d/1sDHjl7j1yXlD9XG-iG8TsjuoXf5jic7h/view?usp=sharing)**

---

## 🏗️ Data Architecture & Technical Stack
* **Tools & Languages:** Power BI Desktop, Power Query (M), DAX, Python (Data Enrichment & Geolocation Deduplication)
* **Data Modeling (10-Table Star / Galaxy Schema):**
  * **Fact Tables (5):** `Fact_Orders`, `Fact_OrderItems`, `Fact_Payments`, `Fact_Reviews`, `Fact_Inventory`
  * **Dimension Tables (5):** `Dim_Date` (custom calendar table), `Dim_Customer`, `Dim_Product`, `Dim_Seller`, `Dim_Geolocation`
  * **Model Design:** Single-direction `1:*` relationships preventing bidirectional ambiguity and double-counting across multi-fact queries.
* **Analytics & DAX Engine:**
  * **29 Custom DAX Measures:** Time Intelligence (`Revenue YTD`, `Revenue MoM %`, `Orders MoM %`), Profitability (`Gross Profit`, `Gross Margin %`), Customer Retention (`Repeat Purchase Rate %`, `CLV`), Logistics SLAs (`On-Time Delivery %`, `Late Delivery Rate %`), and Inventory Health (`Stockout SKU Count`, `Inventory Turnover Ratio`).
  * **Calculated Segmentation:** RFM-style customer tiering (`Champions`, `Loyal Repeaters`, `High-Value One-Time`, `Standard One-Time`) and dynamic inventory reorder flags (`Out of Stock`, `Reorder Needed`, `Healthy`, `Overstocked`).

---

## 🔍 Key Business Insights Uncovered
1. **Delivery SLAs Directly Govern Customer Satisfaction:**
   * **91.9%** of orders delivered on time average **4.29 / 5.0 ★**, whereas the **8.1%** late deliveries drop sharply to **2.57 / 5.0 ★**.
   * AI Decomposition Tree diagnostics reveal late deliveries cluster heavily in remote Northeast states such as **Alagoas (AL ~23.9%)** and **Maranhão (MA ~19.7%)**.
2. **Severe Customer Retention Gap (3.1% Repeat Rate):**
   * Out of **~96,100 unique buyers**, **96.9%** are one-time purchasers, indicating heavy reliance on new-customer acquisition.
   * RFM segmentation isolates a high-spending **`High-Value One-Time`** cohort ideal for post-purchase retention campaigns.
3. **Credit Installments & Weekday Seasonality Drive GMV:**
   * Credit cards account for **>75% of total GMV (~$15.84M)**, and Average Order Value (**AOV ~$159**) scales directly with **6x–10x installment plans**.
   * Order volume peaks on **Mondays and Tuesdays**, dipping ~25–30% over weekends.
4. **Geographic Concentration & SKU Stockout Risk:**
   * **São Paulo (SP)** generates **~37% of total revenue**, followed by **RJ** and **MG**.
   * Category Matrix identifies **`health_beauty`** and **`watches_gifts`** as high-margin, high-volume Star categories, while pinpointing high-velocity SKUs in **`WH-SP`** at immediate **Out of Stock** risk.

---

## 💡 Strategic Recommendations
* **Logistics SLA Optimization:** Renegotiate carrier SLAs and partner with regional micro-fulfillment hubs in Northeast states (AL, MA, SE) to lift On-Time Delivery from **91.9%** toward the **95.0% target**.
* **Automated 30-Day Retention Campaigns:** Trigger targeted post-delivery discount vouchers 21–30 days after purchase for `High-Value One-Time` buyers to double repeat purchase rates.
* **Proactive Inventory Replenishment:** Issue automated purchase orders for `Out of Stock` and `Reorder Needed` SKUs with high historical velocity in `WH-SP` prior to promotional campaigns.
* **Installment Merchandising:** Highlight zero-interest 6x–10x installment options on high-margin Star categories during Monday–Tuesday traffic peaks.

---

## 📊 Dashboard Walkthrough (6 Interactive Pages)

### 1. Executive Overview
*Top-line Revenue, Gross Profit, Orders, AOV, On-Time Delivery %, Monthly Trends, Top 5 Categories, and SLA vs. Review Score impact.*
![Executive Overview](01_Executive_Overview.png.jpeg)

### 2. Sales Analysis
*GMV, YTD Revenue, MoM Growth %, Payment Method Mix, Day-of-Week seasonality, and Installment vs. AOV scaling.*
![Sales Analysis](02_Sales_Analysis.png.jpeg)

### 3. Customer & Regional Analytics
*Unique vs. Repeat Buyers, RFM Customer Segmentation, Brazil State Revenue Map, Top 10 States, and Top 15 VIP Customers.*
![Customer & Regional Analytics](03_Customer_Regional.png.jpeg)

### 4. Product & Inventory Health
*Category Margin vs. Volume Scatter Matrix, Top 10 Profit Categories, Warehouse Stock Status Donut, and Urgent Stockout/Reorder Action Table.*
![Product & Inventory Health](04_Product_Inventory.png.jpeg)

### 5. Forecasting & AI Insights
*3-Month Revenue Forecast (95% confidence band), AI Late-Delivery Root Cause Decomposition Tree, Category Rank Ribbon Chart, and SLA Target Gauge.*
![Forecasting & AI Insights](05_Forecasting_AI.png.jpeg)

### 6. Key Insights & Strategic Action Plan
*Executive decision brief summarizing root-cause findings and prioritized commercial, retention, and supply-chain actions.*
![Insights & Strategic Actions](06_Insights_Actions.png.jpeg)
