# 🏦 Finance / Banking Transaction Analysis

![MySQL](https://img.shields.io/badge/Database-MySQL%208.0%2B-orange)
![Records](https://img.shields.io/badge/Records-1%2C000-lightgrey)
![Questions](https://img.shields.io/badge/Questions-10-blue)

> Transaction, account-type and city analysis of 1,000 bank transaction records using core SQL.

## 📌 Business Problem

A bank wants to analyse its transaction log: how much money moves through each account type, which transactions are the largest, and how activity splits across transaction types and cities.

## 🗂️ Dataset

Table: `bank_transactions` (1,000 rows, generated with a recursive CTE so the whole project is reproducible).

| Column | Type | Description |
|---|---|---|
| Transaction_ID | INT (PK) | Unique transaction number |
| Customer_ID | INT | Customer identifier (10000 to 10499) |
| Account_Type | VARCHAR(30) | Savings, Current, Salary or Business |
| Transaction_Type | VARCHAR(30) | Deposit, Withdrawal, Transfer, Payment or Investment |
| Amount | DECIMAL(12,2) | Transaction value in INR (12,000 to 95,000) |
| Transaction_Date | DATE | Transaction date across 2025 |
| Branch | VARCHAR(50) | Bank branch (8 branches) |
| City | VARCHAR(50) | Transaction city (10 cities) |

## 🧠 Skills Demonstrated

`SELECT` · `WHERE` · `AND / OR` · `IN` · `ORDER BY` · `LIMIT` · Aggregate functions (`SUM`, `AVG`, `MAX`, `MIN`) · `GROUP BY` · `HAVING` · Column aliases · Recursive CTE (data generation)

## 🚀 How to Run

Requires **MySQL 8.0 or higher** (for `WITH RECURSIVE`).

```bash
mysql -u root -p < FINANCE_SQL.sql
```

Or open `FINANCE_SQL.sql` in MySQL Workbench and click Execute. Then verify:

```sql
USE finance_task;
SELECT COUNT(*) AS Total_Records FROM bank_transactions;   -- expected: 1000
```

---

## ❓ Questions and Solutions

### Q1. View all transactions

**Business question:** Show every record in the table.

```sql
SELECT * FROM bank_transactions;
```

**Output**

*1,000 rows returned. First 3 shown:*

| Transaction_ID | Customer_ID | Account_Type | Transaction_Type | Amount | Transaction_Date | Branch | City |
|---|---|---|---|---|---|---|---|
| 1 | 10007 | Savings | Deposit | 75,000 | 2025-01-01 | Main Branch | Mumbai |
| 2 | 10014 | Current | Withdrawal | 25,000 | 2025-01-02 | MG Road Branch | Pune |
| 3 | 10021 | Salary | Transfer | 50,000 | 2025-01-03 | Market Branch | Delhi |

**Insight:** The table holds 1,000 transactions across 4 account types, 5 transaction types, 8 branches and 10 cities.

---

### Q2. High-value transactions

**Business question:** Which transactions have an amount above ₹50,000?

```sql
SELECT *
FROM bank_transactions
WHERE Amount > 50000;
```

**Output**

*400 rows returned. First 3 shown:*

| Transaction_ID | Customer_ID | Account_Type | Transaction_Type | Amount | Transaction_Date | Branch | City |
|---|---|---|---|---|---|---|---|
| 1 | 10007 | Savings | Deposit | 75,000 | 2025-01-01 | Main Branch | Mumbai |
| 5 | 10035 | Savings | Investment | 95,000 | 2025-01-05 | City Center Branch | Hyderabad |
| 8 | 10056 | Business | Transfer | 85,000 | 2025-01-08 | Camp Branch | Ahmedabad |

**Insight:** 400 transactions (40%) exceed ₹50,000. Half of them (200) are Investments.

---

### Q3. Large Savings account transactions

**Business question:** Which Savings account transactions are above ₹30,000?

```sql
SELECT Transaction_ID, Transaction_Type, Amount, Account_Type
FROM bank_transactions
WHERE Account_Type = 'Savings'
  AND Amount > 30000;
```

**Output**

*200 rows returned. First 3 shown:*

| Transaction_ID | Transaction_Type | Amount | Account_Type |
|---|---|---|---|
| 1 | Deposit | 75,000 | Savings |
| 5 | Investment | 95,000 | Savings |
| 13 | Transfer | 50,000 | Savings |

**Insight:** 200 Savings transactions (80% of the 250 Savings transactions) are above ₹30,000, spread evenly across Deposit, Investment, Transfer and Withdrawal (50 each).

---

### Q4. Deposits and investments

**Business question:** Which transactions are Deposits or Investments?

```sql
SELECT *
FROM bank_transactions
WHERE Transaction_Type = 'Deposit'
   OR Transaction_Type = 'Investment';
```

**Output**

*400 rows returned. First 3 shown:*

| Transaction_ID | Customer_ID | Account_Type | Transaction_Type | Amount | Transaction_Date | Branch | City |
|---|---|---|---|---|---|---|---|
| 1 | 10007 | Savings | Deposit | 75,000 | 2025-01-01 | Main Branch | Mumbai |
| 5 | 10035 | Savings | Investment | 95,000 | 2025-01-05 | City Center Branch | Hyderabad |
| 6 | 10042 | Current | Deposit | 15,000 | 2025-01-06 | Airport Branch | Chennai |

**Insight:** 400 transactions (40%) are money going into accounts or investments, 200 of each type.

---

### Q5. Transactions in three cities

**Business question:** Show transactions from Mumbai, Pune or Delhi.

```sql
SELECT *
FROM bank_transactions
WHERE City IN ('Mumbai', 'Pune', 'Delhi');
```

**Output**

*300 rows returned. First 3 shown:*

| Transaction_ID | Customer_ID | Account_Type | Transaction_Type | Amount | Transaction_Date | Branch | City |
|---|---|---|---|---|---|---|---|
| 1 | 10007 | Savings | Deposit | 75,000 | 2025-01-01 | Main Branch | Mumbai |
| 2 | 10014 | Current | Withdrawal | 25,000 | 2025-01-02 | MG Road Branch | Pune |
| 3 | 10021 | Salary | Transfer | 50,000 | 2025-01-03 | Market Branch | Delhi |

**Insight:** 300 transactions (30%) come from these three cities.

---

### Q6. Top 10 highest-value transactions

**Business question:** Which 10 transactions have the highest amount?

```sql
SELECT *
FROM bank_transactions
ORDER BY Amount DESC
LIMIT 10;
```

**Output**

| Transaction_ID | Customer_ID | Account_Type | Transaction_Type | Amount | Transaction_Date | Branch | City |
|---|---|---|---|---|---|---|---|
| 5 | 10035 | Savings | Investment | 95,000 | 2025-01-05 | City Center Branch | Hyderabad |
| 15 | 10105 | Salary | Investment | 95,000 | 2025-01-15 | Industrial Branch | Hyderabad |
| 25 | 10175 | Savings | Investment | 95,000 | 2025-01-25 | Main Branch | Hyderabad |
| 35 | 10245 | Salary | Investment | 95,000 | 2025-02-04 | Market Branch | Hyderabad |
| 45 | 10315 | Savings | Investment | 95,000 | 2025-02-14 | City Center Branch | Hyderabad |
| 55 | 10385 | Salary | Investment | 95,000 | 2025-02-24 | Industrial Branch | Hyderabad |
| 65 | 10455 | Savings | Investment | 95,000 | 2025-03-06 | Main Branch | Hyderabad |
| 75 | 10025 | Salary | Investment | 95,000 | 2025-03-16 | Market Branch | Hyderabad |
| 85 | 10095 | Savings | Investment | 95,000 | 2025-03-26 | City Center Branch | Hyderabad |
| 95 | 10165 | Salary | Investment | 95,000 | 2025-04-05 | Industrial Branch | Hyderabad |

**Insight:** All 10 are ₹95,000 Investment transactions from Hyderabad, on Savings or Salary accounts.

> **Note:** 100 transactions share the top amount of ₹95,000, so which 10 rows MySQL returns is not guaranteed. Adding a tie-breaker (for example `ORDER BY Amount DESC, Transaction_ID`) makes the result repeatable.

---

### Q7. Overall transaction statistics

**Business question:** What are the total, average, maximum and minimum transaction amounts?

```sql
SELECT SUM(Amount) AS Total_Transaction_Amount   FROM bank_transactions;
SELECT AVG(Amount) AS Average_Transaction_Amount FROM bank_transactions;
SELECT MAX(Amount) AS Maximum_Transaction_Amount FROM bank_transactions;
SELECT MIN(Amount) AS Minimum_Transaction_Amount FROM bank_transactions;
```

**Output**

| Total_Transaction_Amount | Average_Transaction_Amount | Maximum_Transaction_Amount | Minimum_Transaction_Amount |
|---|---|---|---|
| 49,200,000 | 49,200 | 95,000 | 12,000 |

**Insight:** Total transaction value is ₹49.2 million (₹4.92 crore), averaging ₹49,200 per transaction. The largest transaction is almost 8 times the smallest (₹95,000 vs ₹12,000).

> **Note:** The four queries are combined into one result table here for readability.

---

### Q8. Total amount by account type

**Business question:** How much money moves through each account type?

```sql
SELECT Account_Type, SUM(Amount) AS Total_Amount
FROM bank_transactions
GROUP BY Account_Type;
```

**Output**

| Account_Type | Total_Amount |
|---|---|
| Savings | 14,750,000 |
| Salary | 14,750,000 |
| Current | 9,850,000 |
| Business | 9,850,000 |

**Insight:** Savings and Salary accounts each carry ₹14.75 million, together about 60% of all value, even though every account type has 250 transactions. Higher average amounts, not volume, create the gap.

---

### Q9. Account types above ₹15,000,000

**Business question:** Which account types have a total transaction amount above ₹15 million?

```sql
SELECT Account_Type, SUM(Amount) AS Total_Amount
FROM bank_transactions
GROUP BY Account_Type
HAVING SUM(Amount) > 15000000;
```

**Output**

*Empty result (0 rows).*

**Insight:** No account type crosses ₹15 million. Savings and Salary come closest at ₹14.75 million.

> **Note:** An empty result is valid here. `HAVING` filters groups after aggregation, and no group meets the condition. Lowering the threshold to `14000000` would return Savings and Salary.

---

### Q10. Top 5 transactions with key details

**Business question:** Show the 5 highest-value transactions with ID, customer, type, amount, account type and city.

```sql
SELECT Transaction_ID, Customer_ID, Transaction_Type,
       Amount, Account_Type, City
FROM bank_transactions
ORDER BY Amount DESC
LIMIT 5;
```

**Output**

| Transaction_ID | Customer_ID | Transaction_Type | Amount | Account_Type | City |
|---|---|---|---|---|---|
| 5 | 10035 | Investment | 95,000 | Savings | Hyderabad |
| 15 | 10105 | Investment | 95,000 | Salary | Hyderabad |
| 25 | 10175 | Investment | 95,000 | Savings | Hyderabad |
| 35 | 10245 | Investment | 95,000 | Salary | Hyderabad |
| 45 | 10315 | Investment | 95,000 | Savings | Hyderabad |

**Insight:** The five highest-value transactions are all Investments in Hyderabad, made by different customers across Savings and Salary accounts.

> **Note:** As in Q6, 100 transactions tie for the top amount, so the exact 5 rows returned may vary. Add `Transaction_ID` as a tie-breaker in `ORDER BY` for a repeatable result.

---

## 💡 Key Takeaways

- Total value moved is ₹49.2 million, with an average ticket size of ₹49,200.
- Savings and Salary accounts carry about 60% of total value (₹29.5M of ₹49.2M).
- The largest transactions (₹95,000) are all Investments in Hyderabad.
- No account type exceeds ₹15 million, so Q9 returns no rows.

## 📁 Files

- [`FINANCE_SQL.sql`](./FINANCE_SQL.sql): table creation, data generation and all 10 queries

## 🛠️ Tools Used

MySQL 8 (MySQL Workbench)

[← Back to all case studies](../README.md)
