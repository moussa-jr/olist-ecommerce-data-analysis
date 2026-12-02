# 🛒 Olist E-Commerce Data Analysis & Market Insights

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Tech Stack](https://img.shields.io/badge/Tools-SQL%20%7C%20Excel%20%7C%20Python-blue)
![Python Version](https://img.shields.io/badge/Python-3.x-yellow)

An end-to-end data analysis project exploring the **Olist E-Commerce Dataset** from Brazil. This project demonstrates a full data pipeline: extracting and querying relational databases using **SQL**, refining metrics and growth rates in **Excel**, and automating visualization workflows in **Python (Pandas & Matplotlib)**.

**Author:** Mohamed Moussa  

---

## 📌 Project Overview & Pipeline
The goal of this analysis is to evaluate sales performance, identify key market hubs, analyze product demand in top regions, and provide strategic business recommendations.

┌────────────────┐     ┌────────────────┐     ┌─────────────────────┐
│   1. SQL       │ ──> │   2. Excel     │ ──> │   3. Python         │
│ Data Extraction│     │ Processing     │     │ Automated Plotting  │
└────────────────┘     └────────────────┘     └─────────────────────┘
---

## 🚀 Key Analysis Phases

### Phase 1: Monthly Sales Summary & Trends
* **SQL:** Extracted order timestamps and prices from `olist_orders` and `order_items` tables, filtering for `delivered` status to calculate monthly revenue and order volume.
* **Excel:** Calculated Month-over-Month (MoM) growth rates and cleaned dataset.
* **Python:** Plotted a time-series line chart tracking sales trajectories from 2016 to 2018.
* **Key Insight:** Clear upward sales trend with significant revenue spikes in late 2017 corresponding to Brazilian retail holidays (e.g., Black Friday).

---

### Phase 2: Top Cities Performance & Regional Dominance
* **SQL:** Multi-table join across `Orders`, `Customers`, and `Items` to aggregate total revenue, order count, and Average Order Value (AOV) per city.
* **Excel:** Quantified market share percentage and order probabilities for the top 10 hubs.
* **Python:** Built a customized teal bar chart visualizing revenue distribution across cities.
* **Key Insight:** **Sao Paulo** is the primary market driver, generating over $1.9M in revenue (with top 2 cities accounting for over 40% of top-tier sales).

---

### Phase 3: Sao Paulo Product Category Analysis
* **SQL:** Joined 4 relational datasets (`Orders`, `Customers`, `Order_Items`, `Products`) to isolate delivered orders specifically in the Sao Paulo market.
* **Excel:** Mapped product categories and formatted high-density revenue contribution data.
* **Python:** Generated a horizontal bar chart (`barh`) with a salmon color scheme for clear category rankings.
* **Key Insight:** **Health & Beauty (`beleza_saude`)** and **Bed, Bath & Table (`cama_mesa_banho`)** are the highest-grossing product categories in Sao Paulo.

---

## 💡 Strategic Business Recommendations
1. **Logistics Optimization:** Prioritize fulfillment center placements and warehouse capacity in **Sao Paulo** to optimize shipping speeds and reduce costs.
2. **Targeted Campaigns:** Focus marketing budgets on high-demand lifestyle categories like **Personal Care/Health & Beauty** during Q4 peak seasons.
3. **Inventory Planning:** Use historical peak season insights to forecast stock requirements for holiday demand surges.

---

## 🛠️ Tech Stack & Libraries
* **Database Management:** SQL Server Management Studio (SSMS) / SQL
* **Spreadsheet Processing:** Microsoft Excel (MoM %, Market Share calculations)
* **Data Science & Visualization:** Python 3, Pandas, Matplotlib
* **IDE:** PyCharm / VS Code

---

## 📁 Repository Structure

├── sql_queries/       # SQL scripts for data extraction & joins
├── data/              # Refined CSV / Excel files
├── scripts/           # Python plotting & automation scripts (.py)
├── visuals/           # Generated charts & figures
└── README.md          # Project documentation
