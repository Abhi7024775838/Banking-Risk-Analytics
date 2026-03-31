# 📊 Banking Risk Analytics Project

---

## 📌 1. Project Overview
This project focuses on analyzing banking and customer data to understand financial risk and support better decision-making in loan approvals. It combines SQL, Python, and Power BI to create a complete data analytics workflow.

---

## 🎯 2. Objective
The main objective of this project is to:
- Analyze customer financial behavior
- Identify patterns in loans and deposits
- Help banks make informed lending decisions
- Reduce the risk of financial loss

---

## 🛠️ 3. Technology Stack

| Category            | Tools Used                      |
|--------------------|-------------------------------|
| Programming        | Python                         |
| Data Processing    | Pandas, NumPy                  |
| Visualization      | Power BI, Matplotlib, Seaborn |
| Database           | MySQL                          |

---

## 📂 4. Project Structure
Banking-Risk-Analytics/
│
├── data/
│ └── Banking.csv
│
├── notebooks/
│ └── banking_project.ipynb
│
├── sql/
│ └── sql.sql
│
├── dashboard/
│ └── Banking Dashboard.pbit
│
├── reports/
│ └── Banking Report.docx
│
├── requirements.txt
└── README.md

---

## 📊 5. Dataset Description
The dataset contains banking and client-related information such as:

- Client ID
- Bank Loans
- Business Lending
- Credit Card Balance
- Deposits (Savings, Checking, Foreign Currency)
- Income and Engagement Data

Multiple tables are interconnected using primary and foreign keys. :contentReference[oaicite:0]{index=0}

---

## 🧹 6. Data Preprocessing

The following transformations were performed:

- Created **Engagement Days** using date difference
- Added **Engagement Timeframe**
- Categorized income into **Income Bands** (Low, Mid)
- Derived **Processing Fees** based on fee structure
- Cleaned missing and inconsistent values

---

## 📈 7. Key KPIs

- **Total Clients**
- **Total Loan**
- **Bank Loan**
- **Business Lending**
- **Total Deposit**
- **Savings Account**
- **Checking Account**
- **Credit Card Balance**
- **Total Fees**
- **Engagement Length**

---

## 📊 8. Power BI Dashboards

The project includes:

1. Home Dashboard  
2. Loan Analysis Dashboard  
3. Deposit Analysis Dashboard  
4. Summary Dashboard  

### Key Insights:
- Loan distribution across customers
- Deposit behavior analysis
- Customer segmentation based on income
- Identification of high-value clients

---

## 🗄️ 9. SQL Setup

```sql
CREATE DATABASE banking_case;
USE banking_case;

SELECT * FROM banking;