<div align="center">

# 💳 Credit Card Financial & Customer Analytics Dashboard

*End-to-end **PostgreSQL + SQL + Power BI** analytics solution tracking **657K+ transactions**, revenue streams, interest earnings, and customer demographics.*

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.postgresql.org/docs/)
[![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/dax/)

</div>

---

## Executive Snapshot

<div align="center">

| 💰 Total Revenue | 📈 Interest Earned | 💳 Transaction Amount | 🔢 Transaction Count | ⭐ Avg. CSS |
| :---: | :---: | :---: | :---: | :---: |
| **$55.4M** | **$7.9M** | **$45M** | **657K** | **3.19 / 5** |

</div>

---

## 📊 Dashboard Previews

### Credit Card Transaction Report
<p align="center">
  <img src="transaction_report.png" alt="Credit Card Transaction Report" width="95%"/>
</p>

### Credit Card Customer Report
<p align="center">
  <img src="customer_report.png" alt="Credit Card Customer Report" width="95%"/>
</p>

---

## 💡 Key Business Insights

* **Card Tier Performance:** **Blue** cards generate the highest revenue (**~$46.2M**), interest (**~$6.5M**), and annual fees (**~$2.7M**), while carrying the highest acquisition cost (**$0.89M**). **Silver** follows with **~$5.6M** in revenue.
* **Payment Mode:** **Swipe** (**$35M**) dominates transaction revenue over **Chip** (**$17M**) and **Online** (**$3M**).
* **Top Spending Categories:** **Bills** (**$14M**) and **Entertainment** (**$10M**) lead expenditure, followed by **Fuel** (**$9M**), **Grocery** (**$9M**), **Food** (**$8M**), and **Travel** (**$6M**).
* **Customer Demographics:**
  * Ages **40–50** and **50–60** are the highest revenue-contributing brackets.
  * **Female** customers (**$29.6M**) slightly outpace **Male** customers (**$25.8M**).
  * **Self-employed**, **Businessmen**, and **Blue-collar** workers generate the most revenue, led geographically by **TX, NY, and CA**.

---

## 🚀 Strategic Recommendations

1. **Drive Digital & Chip Adoption:** Offer targeted cashback or reward points on **Online** and **Chip** transactions to balance reliance away from **Swipe**.
2. **Optimize Acquisition Spend:** Audit **Blue** card marketing spend (**$0.89M**) and run upgrade campaigns moving high-income **Blue** cardholders to **Silver**, **Gold**, and **Platinum**.
3. **Focus Retention on Core Segments:** Target loyalty perks toward the **40–50** age group, **High** salary tier, and **Self-employed / Businessmen** in **TX, NY, and CA**.

---

## 🛠️ Tech Stack & Workflow

```mermaid
flowchart LR
    A[CSV Datasets] --> B[PostgreSQL / pgAdmin 4]
    B --> C[Power Query ETL]
    C --> D[Data Modeling & DAX]
    D --> E[Power BI Dashboard]
