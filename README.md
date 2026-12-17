# Credit Card Financial & Customer Dashboard

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0078D4?style=for-the-badge)

An end-to-end **PostgreSQL, SQL, and Power BI** analytics project that transforms raw credit card transaction and customer records into interactive weekly reports. Built to help stakeholders track revenue drivers, card tier profitability, expenditure patterns, and customer demographics at a glance.

---

## 📌 Project Objective
To design and deploy an automated reporting pipeline connecting a relational **PostgreSQL (`ccdb`)** database to **Power BI Desktop**—consolidating weekly transaction operations and customer profile data into real-time KPIs for business performance and risk evaluation.

---

## 📊 Executive KPI Snapshot (YTD)

| Metric | Value | Breakdown / Context |
| :--- | :---: | :--- |
| **Total Revenue** | **55.4M** | Annual Fees + Transaction Amount + Interest Earned |
| **Total Interest Earned** | **7.9M** | Highest contributor: Blue tier (6.5M) |
| **Total Transaction Amount** | **45M** | Across **657K** total transactions |
| **Total Customer Income** | **577M** | Average Customer Satisfaction Score (**CSS**): **3.19** |
| **Gender Revenue Split** | **29.6M / 25.8M** | Male (53.4%) vs. Female (46.6%) |

---

## 🖥️ Dashboard Previews

### 1. Credit Card Transaction Report
Tracks quarterly and weekly revenue/transaction trends, card category breakdowns, payment channels, expenditure categories, education/job segments, and customer acquisition costs.

![Credit Card Transaction Report](transaction_report.png)

### 2. Credit Card Customer Report
Analyzes customer demographics, gender-based revenue trends over time, geographic distribution across top states, salary/age segmentation, dependent counts, and job-level income contribution.

![Credit Card Customer Report](customer_report.png)

---

## 💡 Key Business Insights
* **Card Tier Dominance:** **Blue** cards drive the highest share of revenue (**46.23M**) and acquisition cost (**0.89M**), followed by **Silver** (**5.59M**), **Gold** (**2.45M**), and **Platinum** (**1.14M**).
* **Quarterly Consistency:** Revenue stayed stable across all four quarters, peaking in **Q3 (14.2M | 166.6K transactions)** and dipping slightly in **Q4 (13.4M | 162.8K transactions)**.
* **Channel Preference:** **Swipe (35M)** remains the primary payment mode, outpacing **Chip (17M)** and **Online (3M)**.
* **Spending & Education Drivers:** **Bills (14M)** and **Entertainment (10M)** lead expenditure types; **Graduates (22M)** represent the largest revenue share by education level.
* **Customer Profile:**
  * **Top States:** **TX, NY, CA, FL, and NJ** account for the highest geographic revenue concentration.
  * **Top Occupations:** **Self-employed (14M)** and **Businessmen (11M)** are the highest-contributing job segments.
  * **Peak Age Group:** Customers aged **40–50** generate the highest revenue overall.

---

## 🛠️ Tech Stack & Workflow
* **Database & ETL:** PostgreSQL (`pgAdmin 4`) — Schema design (`cc_detail`, `cust_detail`), date formatting (`ISO, DMY`), and bulk CSV ingestion via `COPY`, including incremental Week 53 data loads.
* **Data Modeling & Analytics:** DAX — Calculated columns for demographic bucketing and time-intelligence measures for week-over-week tracking.
* **Data Visualization:** Microsoft Power BI Desktop — Interactive slicers (Quarter, Gender, Income Group, Card Category), combo charts, KPI cards, and drill-ready summary tables.

---

## 🧮 Key DAX Measures & Calculated Columns

<details>
<summary><b>Click to expand DAX formulas</b></summary>

```dax
// Revenue Calculation
Revenue =
'public cc_detail'[annual_fees]
+ 'public cc_detail'[total_trans_amt]
+ 'public cc_detail'[interest_earned]

// Week Number Extraction
week_num2 = WEEKNUM('public cc_detail'[week_start_date])

// Current Week Revenue
Current_week_Revenue =
CALCULATE(
    SUM('public cc_detail'[Revenue]),
    FILTER(ALL('public cc_detail'), 'public cc_detail'[week_num2] = MAX('public cc_detail'[week_num2]))
)

// Previous Week Revenue
Previous_week_Revenue =
CALCULATE(
    SUM('public cc_detail'[Revenue]),
    FILTER(ALL('public cc_detail'), 'public cc_detail'[week_num2] = MAX('public cc_detail'[week_num2]) - 1)
)

// Age Group Segmentation
AgeGroup =
SWITCH(
    TRUE(),
    'public cust_detail'[customer_age] < 30, "20-30",
    'public cust_detail'[customer_age] >= 30 && 'public cust_detail'[customer_age] < 40, "30-40",
    'public cust_detail'[customer_age] >= 40 && 'public cust_detail'[customer_age] < 50, "40-50",
    'public cust_detail'[customer_age] >= 50 && 'public cust_detail'[customer_age] < 60, "50-60",
    'public cust_detail'[customer_age] >= 60, "60+",
    "unknown"
)

// Income Group Segmentation
IncomeGroup =
SWITCH(
    TRUE(),
    'public cust_detail'[income] < 35000, "Low",
    'public cust_detail'[income] >= 35000 && 'public cust_detail'[income] < 70000, "Med",
    'public cust_detail'[income] >= 70000, "High",
    "unknown"
)
