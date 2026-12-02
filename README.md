# 🗄️ SQL Case Studies

![SQL](https://img.shields.io/badge/Language-SQL-blue)
![MySQL](https://img.shields.io/badge/Database-MySQL%208.0%2B-orange)
![Case Studies](https://img.shields.io/badge/Case%20Studies-5-green)
![Records](https://img.shields.io/badge/Records-5%2C000-lightgrey)

A collection of **5 industry-based SQL case studies** demonstrating data analysis, query writing and business insights across different domains. Each case study uses a self-generated dataset of **1,000 records** and answers **10 business questions**, from basic filtering to grouped aggregation.

---

## 📑 Table of Contents

- [Case Studies](#-case-studies)
- [Key Results at a Glance](#-key-results-at-a-glance)
- [SQL Concepts Covered](#-sql-concepts-covered)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)
- [Tools Used](#-tools-used)
- [Author](#-author)

---

## 🧩 Case Studies

Click a project name to open its full write-up with queries, outputs and insights.

| # | Case Study | Domain | Table | Focus |
|---|------------|--------|-------|-------|
| 1 | [🛒 E-Commerce Sales Analysis](./01-ecommerce-sales/README.md) | E-Commerce | `ecommerce_sales` | Order prices, category volumes, city split |
| 2 | [🏦 Finance / Banking Analysis](./02-finance-banking/README.md) | Banking | `bank_transactions` | Transaction values by account type |
| 3 | [🏥 Healthcare / Hospital Analysis](./03-healthcare-hospital/README.md) | Healthcare | `hospital_patients` | Treatment cost by disease, age and gender |
| 4 | [👥 HR / Employee Analysis](./04-hr-employee-analysis/README.md) | Human Resources | `employees` | Salary distribution by department |
| 5 | [🏪 Retail / Supermarket Analysis](./05-retail-supermarket/README.md) | Retail | `retail_sales` | Unit prices, category sales, store split |

---

## 📊 Key Results at a Glance

| Case Study | Headline Finding |
|------------|------------------|
| 🛒 E-Commerce | Laptops are the top-priced product (₹55,000); **Accessories** sell the most units (1,500). |
| 🏦 Finance | Total value moved is **₹4.92 crore**; Savings and Salary accounts carry about 60% of it. |
| 🏥 Healthcare | **Cancer** drives about 30% of the ₹8.2 crore treatment spend; three diseases make up roughly 60%. |
| 👥 HR | Total salary bill is **₹9.8 crore**; HR, Sales, Operations and Management average ₹106,000. |
| 🏪 Retail | **Personal Care** leads volume (1,500 units); average unit price is ₹288. |

---

## 🧠 SQL Concepts Covered

| Concept | Used For |
|---------|----------|
| `SELECT`, `FROM` | Retrieving data |
| `WHERE` | Filtering rows |
| `AND`, `OR`, `IN` | Combining and matching conditions |
| `ORDER BY`, `LIMIT` | Sorting and top-N analysis |
| `SUM()`, `AVG()`, `MAX()`, `MIN()` | Aggregate functions |
| `GROUP BY`, `HAVING` | Summarising and filtering grouped data |
| Aliases (`AS`) | Readable output columns |
| `CREATE DATABASE`, `CREATE TABLE`, `INSERT` | Database setup |
| `WITH RECURSIVE` (CTE), `CASE WHEN`, `DATE_ADD()` | Generating 1,000 rows of test data |

---

## 📂 Repository Structure

```
SQL_Case_Studies/
│
├── README.md
│
├── 01-ecommerce-sales/
│   ├── README.md
│   └── E-COMMERCE_SOLVED.sql
│
├── 02-finance-banking/
│   ├── README.md
│   └── FINANCE_SOLVED.sql
│
├── 03-healthcare-hospital/
│   ├── README.md
│   └── HEALTHCARE_SOLVED.sql
│
├── 04-hr-employee-analysis/
│   ├── README.md
│   └── HR_ANALYSIS_SOLVED.sql
│
└── 05-retail-supermarket/
    ├── README.md
    └── RETAIL_SOLVED.sql
```

---

## 🚀 How to Run

**Requirements:** MySQL 8.0 or higher (needed for `WITH RECURSIVE`) and any MySQL client such as MySQL Workbench.

**1. Clone the repository**
```bash
git clone https://github.com/Krunali23/SQL_Case_Studies.git
cd SQL_Case_Studies
```

**2. Run any case study**
```bash
mysql -u root -p < 03-healthcare-hospital/HEALTHCARE_SOLVED.sql
```
Or open the `.sql` file in MySQL Workbench and click Execute.

Each script creates its own database, so the five projects never conflict. Every script is self-contained: no CSV import is required.

---

## 🛠️ Tools Used

- **MySQL 8.0+**: database and query execution
- **MySQL Workbench**: query development and testing
- **Git & GitHub**: version control and portfolio hosting

---

## 👤 Author

**Krunali Pujari**
- 🐙 GitHub: [@Krunali23](https://github.com/Krunali23)
- 💼 LinkedIn: https://www.linkedin.com/in/krunali-pujari-ab6355343/

---

⭐ If you found this repository useful, consider giving it a star!
