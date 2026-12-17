<div align="center">

# 💳 Credit Card Financial & Customer Analytics Dashboard

*An end-to-end **PostgreSQL + Power BI** analytics solution tracking **657K+ transactions**, revenue streams, interest earnings, and customer demographics for weekly executive decision-making.*

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/docs/)
[![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](#)

[📊 View Dashboards](#-dashboard-previews) • [💡 Key Insights](#-key-business-insights) • [📐 DAX Formulas](#-key-dax-calculations) • [📬 Connect](#-connect-with-me)

</div>

---

## 📌 Executive Snapshot

<div align="center">

| 💰 Total Revenue | 📈 Interest Earned | 💳 Transaction Amount | 🔢 Transaction Count | ⭐ Avg. Customer Satisfaction |
| :---: | :---: | :---: | :---: | :---: |
| **$55.4M** | **$7.9M** | **$45M** | **657K** | **3.19 / 5** |

</div>

---

## 🧠 Skills Demonstrated

| 🗄️ Data Engineering | 📐 Analytics | 📊 Visualization | 💼 Business |
| :---: | :---: | :---: | :---: |
| PostgreSQL, SQL, Power Query, ETL, Query Optimization | DAX, Data Modeling, WoW Analysis, Data Cleaning, Excel | Power BI, KPI Design, KPI Reporting | Customer Segmentation, Recommendations |

---

## 📊 Dashboard Previews

### 1. Credit Card Transaction Report
> Monitors weekly and quarterly revenue, interest earned, transaction volume, card category profitability, expenditure trends, and payment modes (`Swipe`, `Chip`, `Online`).

<p align="center">
  <img src="transaction_report.png" alt="Credit Card Transaction Report" width="95%"/>
</p>

### 2. Credit Card Customer Report
> Analyzes customer demographics across age groups, salary brackets, gender, marital status, education level, occupation, and top-performing states.

<p align="center">
  <img src="customer_report.png" alt="Credit Card Customer Report" width="95%"/>
</p>

---

## 🎯 Business Objective

Stakeholders needed a centralized, interactive weekly dashboard to replace static reporting and enable:

- **Weekly KPI tracking** across Revenue, Interest Earned, Transaction Volume, and Customer Satisfaction.
- **Profitability comparison** across **Blue, Silver, Gold, and Platinum** card tiers against acquisition costs.
- **Demographic & geographic targeting** to guide customer retention and marketing spend.

---

## 💡 Key Business Insights

| Area | Highlight |
| :--- | :--- |
| **Card Category Dominance** | **Blue** cards generate the highest revenue (**~$46.2M**), interest (**~$6.5M**), and annual fees (**~$2.7M**), while also carrying the highest customer acquisition cost (**$0.89M**). |
| **Payment Channel Split** | **Swipe** (**$35M**) leads revenue over **Chip** (**$17M**) and **Online** (**$3M**). |
| **Top Revenue Categories** | **Bills** (**$14M**) and **Entertainment** (**$10M**) lead, followed by **Fuel** (**$9M**), **Grocery** (**$9M**), **Food** (**$8M**), and **Travel** (**$6M**). |
| **Customer Demographics** | Customers aged **40–50** and **50–60** are the largest contributors; **Female** customers (**$29.6M**) slightly outpace **Male** customers (**$25.8M**). |
| **Top Occupations & States** | **Self-employed**, **Businessmen**, and **Blue-collar** workers drive the most revenue, led geographically by **TX, NY, and CA**. |
| **Quarterly Trend** | **Q3** was the peak quarter (**$14.2M** revenue, **166.6K** transactions); **Q4** was the lowest (**$13.4M**, **162.8K**). |
| **Education** | **Graduates** contribute the most revenue (**~$22M**), followed by **High School** (**~$11M**). |
| **Revenue Concentration** | **Blue** cards account for about **83%** of total revenue. |

---

## 🚀 Strategic Recommendations

1. **Drive Digital & Chip Adoption:** Introduce targeted cashback or reward incentives on **Online** and **Chip** transactions to reduce reliance on **Swipe**.
2. **Optimize Acquisition Spend:** Audit marketing costs on **Blue** cards (**$0.89M**) and launch upgrade campaigns for high-income Blue cardholders to **Silver**, **Gold**, and **Platinum** tiers.
3. **Focus Retention on Core Segments:** Prioritize loyalty programs for the **40–50** age bracket, **High** income group, and **Self-employed / Businessmen** segments in **TX, NY, and CA**.

---

## 🛠️ Tech Stack & Workflow

```mermaid
flowchart LR
    A[Raw CSV Data] --> B[PostgreSQL / pgAdmin 4]
    B --> C[Power Query ETL]
    C --> D[Data Modeling & DAX]
    D --> E[Power BI Dashboard]
```

- **Database:** PostgreSQL (`pgAdmin 4`): created the `ccdb` database, structured tables (`cc_detail`, `cust_detail`), and bulk `COPY` ingestion.
- **ETL & Cleaning:** Power Query: validated data types, standardized column names, and managed weekly refreshes.
- **Modeling & DAX:** Built calculated columns and measures for dynamic segmentation and week-over-week (WoW) tracking.
- **Visualization:** Power BI: cross-filtered slicers (`Quarter`, `Gender`, `IncomeGroup`, `Card_Category`, `Week_Start_Date`), KPI cards, combo charts, and demographic breakdowns.

---

## 📐 Key DAX Calculations

```dax
-- Total Revenue
Revenue =
'public cc_detail'[annual_fees] +
'public cc_detail'[total_trans_amt] +
'public cc_detail'[interest_earned]

-- Week Number
week_num2 = WEEKNUM('public cc_detail'[week_start_date])

-- Current Week Revenue
Current_week_Revenue =
CALCULATE(
    SUM('public cc_detail'[Revenue]),
    FILTER(
        ALL('public cc_detail'),
        'public cc_detail'[week_num2] = MAX('public cc_detail'[week_num2])
    )
)

-- Previous Week Revenue
Previous_week_Revenue =
CALCULATE(
    SUM('public cc_detail'[Revenue]),
    FILTER(
        ALL('public cc_detail'),
        'public cc_detail'[week_num2] = MAX('public cc_detail'[week_num2]) - 1
    )
)

-- Customer Age Group Segmentation
AgeGroup =
SWITCH(
    TRUE(),
    'public cust_detail'[customer_age] < 30, "20-30",
    'public cust_detail'[customer_age] >= 30 && 'public cust_detail'[customer_age] < 40, "30-40",
    'public cust_detail'[customer_age] >= 40 && 'public cust_detail'[customer_age] < 50, "40-50",
    'public cust_detail'[customer_age] >= 50 && 'public cust_detail'[customer_age] < 60, "50-60",
    'public cust_detail'[customer_age] >= 60, "60+",
    "Unknown"
)

-- Income Group Segmentation
IncomeGroup =
SWITCH(
    TRUE(),
    'public cust_detail'[income] < 35000, "Low",
    'public cust_detail'[income] >= 35000 && 'public cust_detail'[income] < 70000, "Mid",
    'public cust_detail'[income] >= 70000, "High",
    "Unknown"
)
```

---

## 📁 Repository Contents

| File | Description |
| :--- | :--- |
| `credit_card_db_setup.sql` | PostgreSQL schema creation & CSV import script |
| `credit_card.csv` | Credit card transaction dataset |
| `customer.csv` | Customer demographic dataset |
| `transaction_report.png` | Transaction Report dashboard preview |
| `customer_report.png` | Customer Report dashboard preview |

---

## 📜 Certifications

<div align="center">

<table>
  <tr>
    <td align="center" width="350">
      <br>
      <h3>📊 Data Analytics Certification</h3>
      <b>ETLHive Institute, Kharadi, Pune</b><br>
      <sub>Issued: 2026 • SQL, Python, Power BI, Excel</sub><br><br>
      <a href="https://credsverse.com/credentials/88007859-34c0-48bb-974c-cbd1d3756974?preview=1">
        <img src="https://img.shields.io/badge/Verify-Certificate-2ea44f?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Verify Data Analytics Certificate"/>
      </a>
      <br><br>
    </td>
    <td align="center" width="350">
      <br>
      <h3>🤖 Data Science Certification</h3>
      <b>ETLHive Institute, Kharadi, Pune</b><br>
      <sub>Issued: 2026 • Python, ML, Statistics, AI/NLP</sub><br><br>
      <a href="https://credsverse.com/credentials/4bc7d1a5-98a4-47e1-907e-6ed7a5f4646e?preview=1">
        <img src="https://img.shields.io/badge/Verify-Certificate-2ea44f?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Verify Data Science Certificate"/>
      </a>
      <br><br>
    </td>
  </tr>
</table>

</div>

---

## 📬 Connect With Me

<div align="center">

### 👨‍💻 Pranav Bhandwalkar

<sub>
🎓 <b>B.E. (ENTC)</b>, Savitribai Phule Pune University (2026) &nbsp;•&nbsp; Dhole Patil College of Engineering, Pune (CGPA: 7.00/10)<br>
📜 <b>Data Analytics & Data Science Certifications</b>, ETLHive Institute, Kharadi, Pune (2026) &nbsp;•&nbsp; 📍 Pune, Maharashtra, India
</sub>

</div>

<br>

| Category | Skills & Tools |
| :--- | :--- |
| **🛠️ Languages & SQL** | Python (Pandas, NumPy, Matplotlib, Seaborn) • SQL (MySQL, PostgreSQL, MS SQL Server, SQLite, CTEs, Window Functions, Joins) |
| **📊 BI & Analytics** | Power BI (DAX, Power Query) • Tableau • Advanced Excel (Pivot Tables, VLOOKUP/XLOOKUP) • Data Cleaning • EDA • KPI Reporting |
| **🗄️ Data Engineering** | ETL Pipelines • Data Modeling • Data Warehousing • Query Optimization • FastAPI • REST APIs • Docker |
| **🤖 AI & ML Basics** | Scikit-learn • Feature Engineering • Statistics • NLP • LLMs • Prompting • Embeddings • RAG |
| **💻 Developer Tools** | Git • GitHub • Jupyter Notebook • VS Code |

<br>

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://pranav-bhandwalkar-portfolio.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pranavb1041/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pranavb1041)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pranavb1041@gmail.com)

<br>

⭐ **If you found this project insightful, leave a star on the repository!** ⭐

</div>
