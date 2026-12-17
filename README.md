# Credit Card Financial & Customer Analytics Dashboard

An end-to-end **SQL + Power BI** analytics solution built to monitor credit card operations, track weekly revenue performance, and analyze customer demographics across **657K+ transactions** and **multiple card categories**.

---

## 📊 Dashboard Previews

### 1. Credit Card Transaction Report
Tracks overall revenue, interest earned, transaction volume, card category performance, and expenditure trends across quarters and payment modes.
![Transaction Report](images/transaction_report.jpg)

### 2. Credit Card Customer Report
Analyzes customer segments by age, income group, gender, marital status, education level, occupation, and geographic distribution.
![Customer Report](images/customer_report.jpg)

---

## 🎯 Business Objective
Stakeholders needed a centralized weekly reporting dashboard to:
- Monitor **KPI trends** (Revenue, Interest Earned, Transaction Amount, Transaction Count, Customer Satisfaction Score).
- Compare **card tier profitability** (Blue, Silver, Gold, Platinum) against acquisition costs.
- Identify **high-value customer demographics** and top-performing states to guide marketing and retention strategies.

---

## 🛠️ Tech Stack & Workflow
- **Database:** PostgreSQL (`pgAdmin 4`) — Schema design, bulk CSV ingestion (`COPY`), and incremental weekly data loading (`cc_add`, `cust_add`).
- **Data Cleaning & Transformation:** Power Query — Handled data types, standardized column naming, and created dynamic grouping columns.
- **Data Modeling & DAX:** Built calculated columns and measures for dynamic segmentation (`AgeGroup`, `IncomeGroup`), weekly aggregations (`week_num2`), and week-over-week (WoW) revenue tracking.
- **Visualization:** Microsoft Power BI — Interactive slicers (Quarter, Gender, Income Group, Card Category, Week Start Date), KPI cards, combo charts, and demographic breakdowns.

---

## 🗄️ Data Pipeline & SQL Setup
The project uses two relational tables stored in the `ccdb` PostgreSQL database:
- **`cc_detail`** — Transaction-level records including `Card_Category`, `Annual_Fees`, `Total_Trans_Amt`, `Total_Trans_Ct`, `Interest_Earned`, `Use_Chip`, `Exp_Type`, and `Delinquent_Acc`.
- **`cust_detail`** — Customer demographic attributes including `Customer_Age`, `Gender`, `Dependent_Count`, `Education_Level`, `Marital_Status`, `State_cd`, `Customer_Job`, `Income`, and `Cust_Satisfaction_Score`.

*(Full schema creation and `COPY` scripts are available in the `sql/` folder.)*

---

## 📐 Key DAX Calculations

```dax
-- Customer Age Segmentation
AgeGroup = SWITCH(
    TRUE(),
    'public cust_detail'[customer_age] < 30, "20-30",
    'public cust_detail'[customer_age] >= 30 && 'public cust_detail'[customer_age] < 40, "30-40",
    'public cust_detail'[customer_age] >= 40 && 'public cust_detail'[customer_age] < 50, "40-50",
    'public cust_detail'[customer_age] >= 50 && 'public cust_detail'[customer_age] < 60, "50-60",
    'public cust_detail'[customer_age] >= 60, "60+",
    "Unknown"
)

-- Income Group Segmentation
IncomeGroup = SWITCH(
    TRUE(),
    'public cust_detail'[income] < 35000, "Low",
    'public cust_detail'[income] >= 35000 && 'public cust_detail'[income] < 70000, "Med",
    'public cust_detail'[income] >= 70000, "High",
    "Unknown"
)

-- Total Revenue
Revenue = 'public cc_detail'[annual_fees] + 'public cc_detail'[total_trans_amt] + 'public cc_detail'[interest_earned]

-- Current Week Revenue
Current_week_Revenue = 
CALCULATE(
    SUM('public cc_detail'[Revenue]),
    FILTER(
        ALL('public cc_detail'),
        'public cc_detail'[week_num2] = MAX('public cc_detail'[week_num2])
    )
)
