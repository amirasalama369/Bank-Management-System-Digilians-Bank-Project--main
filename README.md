# 🏦 Digilians Bank — Full-Stack Banking System

> **Term 2 Capstone Project · Digilians Data Track**  
> A production-grade banking management system built on a real SQL Server database with 38,838 records — featuring a luxury dark UI, 10 advanced SQL queries, Power BI dashboard, and complete EDA reports.

---

## 📸 Preview

| App UI | Power BI Dashboard | ERD |
|--------|--------------------|-----|
| ![App](digilians_bank_app%20(2)%20-%20Copy.html) | ![Dashboard](Dashboard.png) | ![ERD](ERD.png) |

---

## 🚀 Live Demo

Open `digilians_bank_app (2) - Copy.html` directly in any browser — no server required.

**Sample Login IDs** (from the left panel in the app):
- Try any `CUS...` customer ID with its 4-digit PIN

---

## ✨ Features

### 📱 App Screens (7 screens)
| Screen | Description |
|--------|-------------|
| **Splash** | Animated brand intro |
| **Login** | PIN auth with 3-attempt lockout → sets `is_active = 0` |
| **Home / Dashboard** | Balance card, credit score, debt gauge, recent transactions |
| **Transfer Center** | Real-time fund transfers between accounts |
| **Financial Services** | Loan calculator (monthly installment, total interest) |
| **My Insights** | Spending analytics using SQL Window Functions |
| **SQL Solutions** | Live viewer for all 4 SQL query files |

### 🗄️ Database (SQL Server)
- **12 normalized tables** — branches, employees, customers, accounts, cards, merchants, transactions, loans, loan_payments, services, customer_services
- **38,838 real records** across all tables
- Full **ACID-compliant** transactions
- **Foreign key constraints** with ON DELETE/UPDATE cascade rules

### 📊 SQL Queries (10 advanced queries)
| # | Query | Techniques Used |
|---|-------|----------------|
| Q1 | Customer Master View | `LEFT JOIN`, `GROUP BY`, `ISNULL` |
| Q2 | Account Portfolio View | Multi-table `JOIN` |
| Q3 | Monthly Transaction Summary | `CASE WHEN`, `FORMAT`, date range filtering |
| Q4 | Customer Statement View | 3-table `JOIN`, date filtering |
| Q5 | Top 10 Customers by Activity | `ROW_NUMBER()`, `DENSE_RANK()` window functions |
| Q6 | Branch Performance View | `LEFT JOIN`, `ISNULL`, `SUM` aggregation |
| Q7 | Top 10 Employees by Activity | Multi-join, `TOP N` |
| Q8 | Service Adoption View | `STRING_AGG()`, `COUNT(CASE WHEN)` |
| Q9 | Inactive Accounts | `DATEDIFF`, `HAVING`, `MAX` |
| Q10 | Suspicious Transactions | Correlated subquery, `AVG + 3×STDEV` anomaly detection |

---

## 🗂️ Project Files

```
📁 Bank-Management-System-Digilians-Bank-Project--main/
├── 🌐 digilians_bank_app.html          # Main app (full version)
├── 🌐 digilians_bank_app (1).html      # Version 1
├── 🌐 digilians_bank_app (2) - Copy.html  # Version 2 (lightweight)
├── 🗄️ Database creation.sql            # DDL — CREATE TABLE statements
├── 🗄️ Insertion codes.sql              # Bulk INSERT — 38,838 records
├── 🗄️ Question codes.sql               # 10 advanced SQL queries
├── 📊 Dashboardd.pbix                  # Power BI dashboard file
├── 🖼️ Dashboard.png                    # Dashboard screenshot
├── 🖼️ ERD.png                          # Entity Relationship Diagram
├── 🖼️ Schema.png                       # Database schema diagram
├── 📄 EDA1_Bank.pdf                    # Exploratory Data Analysis report 1
├── 📄 EDA1_Report.pdf                  # EDA report (copy)
├── 📄 EDA2_report.pdf                  # Exploratory Data Analysis report 2
├── 📄 Digilians_Bank_Charts_orange.pdf # Orange data charts
├── 📄 SQL_Questions.pdf                # SQL questions document
├── 📊 Digilians-Bank-Project (3).pptx  # Full project presentation
├── 📊 Digilians_Slides.pptx            # Summary slides
├── 📗 dataclean bank.xlsx              # Cleaned dataset
└── 🍊 Orange bank data.ows             # Orange Data Mining workflow
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Database** | Microsoft SQL Server |
| **Analytics** | Power BI, Orange Data Mining |
| **Data** | Excel (cleaned dataset — 38,838 rows) |
| **Typography** | Plus Jakarta Sans, JetBrains Mono |
| **Design** | Dark luxury UI, gold accent system |

---

## 🗃️ Database Schema

```
branches ──< employees
branches ──< accounts ──< cards
customers ──< accounts ──< transactions >── merchants
                                       >── employees
customers ──< loans ──< loan_payments
customers ──< customer_services >── services
                                >── employees
```

> Full ERD available in `ERD.png`

---

## 💻 SQL Highlights

```sql
-- Q10: Suspicious Transaction Detection
SELECT * FROM (
    SELECT t.transaction_id, c.first_name + ' ' + c.last_name AS CustomerName,
        CASE
            WHEN t.amount_usd > (SELECT AVG(t2.amount_usd) + 3 * STDEV(t2.amount_usd)
                                 FROM transactions t2
                                 JOIN accounts a2 ON t2.account_id = a2.account_id
                                 WHERE a2.branch_id = b.branch_id)
             AND t.amount_usd > a.balance_usd * 0.8
            THEN 'High amount + Large debit'
            -- ...
        END AS FlagReason
    FROM transactions t
    JOIN accounts a ON t.account_id = a.account_id
    JOIN customers c ON a.customer_id = c.customer_id
    JOIN branches b ON a.branch_id = b.branch_id
) flagged
WHERE FlagReason IS NOT NULL
ORDER BY transaction_date DESC;
```

---

## 📈 Key Metrics

| Metric | Value |
|--------|-------|
| Total Records | 38,838 |
| Database Tables | 12 |
| SQL Queries | 10 |
| App Screens | 7 |
| Foreign Keys | 11 |
| Window Functions Used | ROW_NUMBER, DENSE_RANK, LAG, AVG OVER |

---

## 🚀 How to Run

1. **App only** → Open any `.html` file in a browser
2. **Full database** → Run in SQL Server Management Studio:
   - `Database creation.sql` first
   - Then `Insertion codes.sql`
   - Then `Question codes.sql`
3. **Power BI** → Open `Dashboardd.pbix` in Power BI Desktop

---

## 👩‍💻 Built by

**Metra** — Digilians Data Track, Term 2

---

*Built with SQL Server · Power BI · Vanilla JS · 38,838 real records*
