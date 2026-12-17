<div align="center">

# 💳 Credit Card Financial & Customer Analytics Dashboard

*An end-to-end **PostgreSQL + Power BI** analytics solution tracking **657K+ transactions**, revenue streams, interest earnings, and customer demographics for weekly executive decision-making.*

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.w3schools.com/sql/)
[![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](#)

[📊 View Dashboards](#-dashboard-previews) • [💡 Key Insights](#-key-business-insights) • [📐 DAX Formulas](#-key-dax-calculations) • [📬 Connect](#-connect-with-me)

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

### 1. Credit Card Transaction Report
> Monitors weekly and quarterly revenue, interest earned, transaction volume, card category profitability, expenditure trends, and payment modes (`Swipe`, `Chip`, `Online`).

<p align="center">
  <img src="transaction_report.png" alt="Credit Card Transaction Report" width="95%" style="border-radius: 8px;"/>
</p>

### 2. Credit Card Customer Report
> Analyzes customer demographics across age groups, salary brackets, gender, marital status, education level, occupation, and top-performing states.

<p align="center">
  <img src="customer_report.png" alt="Credit Card Customer Report" width="95%" style="border-radius: 8px;"/>
</p>

---

## 🎯 Business Objective
Stakeholders needed a centralized, interactive weekly dashboard to replace static reporting and enable:
- **Real-time KPI tracking** across Revenue, Interest Earned, Transaction Volume, and Customer Satisfaction.
- **Profitability comparison** across **Blue, Silver, Gold, and Platinum** card tiers against acquisition costs.
- **Demographic & geographic targeting** to guide customer retention and marketing spend.

---

## 💡 Key Business Insights

| Area | Highlight |
| :--- | :--- |
| **Card Category Dominance** | **Blue** cards generate the highest revenue (**~$46.2M**), interest (**~$6.5M**), and annual fees (**~$2.7M**), while also carrying the highest customer acquisition cost (**$0.89M**). |
| **Payment Channel Split** | **Swipe** (**$35M**) dominates transaction revenue over **Chip** (**$17M**) and **Online** (**$3M**). |
| **Top Spending Categories** | **Bills** (**$14M**) and **Entertainment** (**$10M**) lead spend, followed by **Fuel** (**$9M**), **Grocery** (**$9M**), **Food** (**$8M**), and **Travel** (**$6M**). |
| **Customer Demographics** | Customers aged **40–50** and **50–60** are the largest contributors; **Female** customers (**$29.6M**) slightly outpace **Male** customers (**$25.8M**). |
| **Top Occupations & States** | **Self-employed**, **Businessmen**, and **Blue-collar** workers drive the most revenue, led geographically by **TX, NY, and CA**. |

---

## 🚀 Strategic Recommendations
1. **Drive Digital & Chip Adoption:** Introduce targeted cashback or reward incentives on **Online** and **Chip** transactions to reduce heavy reliance on traditional **Swipe** usage.
2. **Optimize Acquisition Spend:** Audit marketing costs on **Blue** cards (**$0.89M** acquisition cost) and launch upgrade campaigns for high-income **Blue** cardholders to **Silver**, **Gold**, and **Platinum** tiers.
3. **Focus Retention on Core Segments:** Prioritize loyalty programs for the **40–50** age bracket, **High** salary group, and **Self-employed / Businessmen** segments in **TX, NY, and CA**.

---

## 🛠️ Tech Stack & Workflow

```mermaid
flowchart LR
    A[Raw CSV Data] --> B[PostgreSQL / pgAdmin 4]
    B --> C[Power Query ETL]
    C --> D[Data Modeling & DAX]
    D --> E[Power BI Dashboard]
