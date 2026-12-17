# Credit Card Financial & Customer Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

An end-to-end **PostgreSQL + Power BI** analytics solution tracking **657K+ credit card transactions**, revenue streams, interest earnings, and customer demographics to help stakeholders monitor weekly operations and identify high-value segments.

---

## Dashboard Previews

### 1. Credit Card Transaction Report
Tracks overall revenue, interest earned, transaction volume, card category profitability, expenditure trends, and payment modes across quarters.

![Credit Card Transaction Report](transaction_report.jpg)

### 2. Credit Card Customer Report
Analyzes customer demographics including age, income group, gender, marital status, education level, occupation, and top-performing states.

![Credit Card Customer Report](customer_report.jpg)

---

## Executive Snapshot (YTD Metrics)

| Metric | Value |
| :--- | :--- |
| **Total Revenue** | **$55.4M** |
| **Total Interest Earned** | **$7.9M** |
| **Total Transaction Amount** | **$45M** |
| **Total Transaction Count** | **657K** |
| **Avg. Customer Satisfaction Score (CSS)** | **3.19 / 5** |

---

## Key Business Insights

* **Card Category Dominance:** **Blue** cards drive the vast majority of revenue (**~$46.2M**), interest (**~$6.5M**), and annual fees (**~$2.7M**), while also carrying the highest customer acquisition cost (**$0.89M**).
* **Payment Channel Behavior:** **Swipe** (**$35M**) dominates transaction revenue over **Chip** (**$17M**) and **Online** (**$3M**), highlighting an opportunity to drive digital adoption.
* **Top Spending Categories:** **Bills** (**$14M**) and **Entertainment** (**$10M**) lead expenditure, followed by **Fuel** (**$9M**), **Grocery** (**$9M**), **Food** (**$8M**), and **Travel** (**$6M**).
* **High-Value Customer Segments:**
  * Customers aged **40–50** and **50–60** generate the highest revenue across age brackets.
  * **Female** customers (**$29.6M**) slightly outpace **Male** customers (**$25.8M**) in total revenue.
  * **Self-employed**, **Businessmen**, and **Blue-collar** workers are the top revenue-contributing occupations.
* **Geographic Concentration:** **TX, NY, and CA** lead all states in total transaction revenue.

---

## Actionable Recommendations

1. **Drive Digital & Chip Adoption:** Launch cashback or reward incentives on **Online** and **Chip** transactions to balance channel reliance away from traditional **Swipe** usage.
2. **Optimize Acquisition Spend:** Re-evaluate marketing spend on **Blue** cards (**$0.89M** acquisition cost) and test targeted upselling to convert high-income **Blue** cardholders to **Silver**, **Gold**, or **Platinum** tiers.
3. **Retention Focus:** Concentrate loyalty campaigns on the **40–50** age group, **High** salary tier, and **Self-employed / Businessmen** segments in **TX, NY, and CA**.

---

## Tech Stack & Data Architecture

* **Database:** PostgreSQL (`pgAdmin 4`) — Created `ccdb` database, defined relational tables (`cc_detail` and `cust_detail`), and automated bulk CSV ingestion using `COPY`.
* **Data Transformation:** Power Query — Cleaned data types, standardized headers, and handled incremental weekly updates (`cc_add.csv`, `cust_add.csv`).
* **Modeling & DAX:** Built calculated columns and measures for dynamic segmentation (`AgeGroup`, `IncomeGroup`), weekly indexing (`week_num2`), and Week-over-Week (WoW) revenue tracking.
* **Visualization:** Microsoft Power BI — Interactive slicers (`Quarter`, `Gender`, `IncomeGroup`, `Card_Category`, `Week_Start_Date`), KPI cards, combo charts, and demographic breakdowns.

---

## Key DAX Measures & Columns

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
    'public cust_detail'[income] >= 35000 && 'public cust_detail'[income] < 70000, "Med",
    'public cust_detail'[income] >= 70000, "High",
    "Unknown"
)
