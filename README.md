# 📦 Supplier Performance Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-orange)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

An interactive procurement analytics dashboard that evaluates supplier performance on delivery speed, quality, backorders and cost savings, with KPI targets and month-over-month tracking.

![Dashboard Preview](Supplier-Dashboard.png)

## 🎯 Business Problem
Procurement teams need to know which suppliers deliver on time, maintain quality and create savings. This dashboard turns raw order data into clear, actionable insights.

## 📊 Key KPIs
| KPI | Value | Target |
|-----|-------|--------|
| Total Orders | 777 | - |
| Backorders (Pending + Partially Delivered) | 154 | - |
| Avg Lead Time | 10.56 days | ≤ 10 days |
| Defect Rate | 6.82% | ≤ 5% |
| Negotiated Savings | 3.64M | - |
| Lead Time MoM | Tracked monthly | - |

## 🔍 Key Insights
- Average lead time (10.56 days) is slightly above the 10-day target.
- Defect rate (6.82%) exceeds the 5% quality threshold.
- A large share of backorders is aged 90+ days, needing urgent follow-up.

## 📈 Visuals Used
- **Supplier bubble chart:** Lead Time vs Defect Rate (bubble size = order volume)
- **Line chart:** Average Lead Time by Month
- **Bar chart:** Backorder Aging (0-30, 31-60, 90+ days)
- **Treemap:** Savings by Category
- **KPI cards** with conditional colour rules based on targets

## 🎛️ Interactivity
Slicers for **Year**, **Supplier** and **Item Category** let users filter the whole report.

## 🧹 Data Preparation (Power Query)
- Delivered orders with no delivery date are counted as orders but excluded from lead time.
- Orders marked Pending that have a delivery date remain Pending.
- Cancelled orders are excluded from performance measures.
- Custom Date table created (2022-2024) and related to the order data.

## 🛠️ Tools & Skills
Power BI Desktop · Power Query · DAX · Data Modeling · Data Visualization

## 📂 Repository Contents
- `Supplier Performance dashboard.pbix`: Power BI report file
- `Supplier-Dashboard.png`: dashboard preview image

## 📚 Dataset
Kaggle: Procurement KPI Analysis Dataset

## 👩‍💻 Author
**Malaika Saleem**
Computer Science Student | Aspiring Data Analyst
[LinkedIn](https://www.linkedin.com/in/malaika-saleem-311030428) · [GitHub](https://github.com/malaika-saleem284)
