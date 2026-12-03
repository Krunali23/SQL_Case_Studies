# 🛒 E-Commerce Sales Analysis

![MySQL](https://img.shields.io/badge/Database-MySQL%208.0%2B-orange)
![Records](https://img.shields.io/badge/Records-1%2C000-lightgrey)
![Questions](https://img.shields.io/badge/Questions-10-blue)

> Order, product and category analysis of 1,000 e-commerce sales records using core SQL.

## 📌 Business Problem

An online electronics store wants to understand its order data: which products carry the highest prices, which categories sell the most units, and how orders are spread across cities.

## 🗂️ Dataset

Table: `ecommerce_sales` (1,000 rows, generated with a recursive CTE so the whole project is reproducible).

| Column | Type | Description |
|---|---|---|
| Order_ID | INT (PK) | Unique order number |
| Customer_ID | INT | Customer identifier (1000 to 1499) |
| Product | VARCHAR(100) | Product ordered (10 products) |
| Category | VARCHAR(50) | Product category (5 categories) |
| Quantity | INT | Units ordered (1 to 10) |
| Price | DECIMAL(10,2) | Unit price in INR (1,800 to 55,000) |
| Order_Date | DATE | Order date across 2025 |
| City | VARCHAR(50) | Customer city (10 cities) |

> ℹ️ **Data note:** Product and category labels are assigned by separate repeating cycles, so some pairings are not realistic (for example Smartphone falls under Computers and Mouse under Home Office). Each product always maps to the same single category.

## 🧠 Skills Demonstrated

`SELECT` · `WHERE` · `AND / OR` · `IN` · `ORDER BY` · `LIMIT` · Aggregate functions (`SUM`, `AVG`, `MAX`, `MIN`) · `GROUP BY` · `HAVING` · Column aliases · Recursive CTE (data generation)

## 🚀 How to Run

Requires **MySQL 8.0 or higher** (for `WITH RECURSIVE`).

```bash
mysql -u root -p < E-COMMERCE_SOLVED.sql
```

Or open `E-COMMERCE_SQL.sql` in MySQL Workbench and click Execute. Then verify:

```sql
USE ecommerce_task;
SELECT COUNT(*) AS Total_Records FROM ecommerce_sales;   -- expected: 1000
```

---

## ❓ Questions and Solutions

### Q1. View all orders

**Business question:** Show every record in the table.

```sql
SELECT * FROM ecommerce_sales;
```

**Output**

*1,000 rows returned. First 3 shown:*

| Order_ID | Customer_ID | Product | Category | Quantity | Price | Order_Date | City |
|---|---|---|---|---|---|---|---|
| 1 | 1007 | Laptop | Electronics | 4 | 55,000 | 2025-01-01 | Mumbai |
| 2 | 1014 | Smartphone | Computers | 7 | 35,000 | 2025-01-02 | Pune |
| 3 | 1021 | Headphones | Accessories | 10 | 2,500 | 2025-01-03 | Delhi |

**Insight:** The table holds 1,000 orders across 10 products, 5 categories and 10 cities.

---

### Q2. High-priced orders

**Business question:** Which orders have a price above ₹20,000?

```sql
SELECT *
FROM ecommerce_sales
WHERE Price > 20000;
```

**Output**

*500 rows returned. First 3 shown:*

| Order_ID | Customer_ID | Product | Category | Quantity | Price | Order_Date | City |
|---|---|---|---|---|---|---|---|
| 1 | 1007 | Laptop | Electronics | 4 | 55,000 | 2025-01-01 | Mumbai |
| 2 | 1014 | Smartphone | Computers | 7 | 35,000 | 2025-01-02 | Pune |
| 6 | 1042 | Monitor | Electronics | 9 | 22,000 | 2025-01-06 | Chennai |

**Insight:** Exactly half of all orders (500 of 1,000) are priced above ₹20,000, so the catalogue skews premium.

---

### Q3. Expensive Electronics orders

**Business question:** Which Electronics orders have a price above ₹30,000?

```sql
SELECT *
FROM ecommerce_sales
WHERE Category = 'Electronics'
  AND Price > 30000;
```

**Output**

*100 rows returned. First 3 shown:*

| Order_ID | Customer_ID | Product | Category | Quantity | Price | Order_Date | City |
|---|---|---|---|---|---|---|---|
| 1 | 1007 | Laptop | Electronics | 4 | 55,000 | 2025-01-01 | Mumbai |
| 11 | 1077 | Laptop | Electronics | 4 | 55,000 | 2025-01-11 | Mumbai |
| 21 | 1147 | Laptop | Electronics | 4 | 55,000 | 2025-01-21 | Mumbai |

**Insight:** All 100 matching orders are Laptops from Mumbai. Within Electronics, only Laptops are priced above ₹30,000.

---

### Q4. Orders from Mumbai or Pune

**Business question:** Show orders placed in Mumbai or Pune.

```sql
SELECT *
FROM ecommerce_sales
WHERE City IN ('Mumbai', 'Pune');
```

**Output**

*200 rows returned. First 3 shown:*

| Order_ID | Customer_ID | Product | Category | Quantity | Price | Order_Date | City |
|---|---|---|---|---|---|---|---|
| 1 | 1007 | Laptop | Electronics | 4 | 55,000 | 2025-01-01 | Mumbai |
| 2 | 1014 | Smartphone | Computers | 7 | 35,000 | 2025-01-02 | Pune |
| 11 | 1077 | Laptop | Electronics | 4 | 55,000 | 2025-01-11 | Mumbai |

**Insight:** Mumbai and Pune together account for 20% of orders, 100 each.

---

### Q5. Orders in three categories

**Business question:** Show orders in Electronics, Computers or Mobile.

```sql
SELECT *
FROM ecommerce_sales
WHERE Category IN ('Electronics', 'Computers', 'Mobile');
```

**Output**

*600 rows returned. First 3 shown:*

| Order_ID | Customer_ID | Product | Category | Quantity | Price | Order_Date | City |
|---|---|---|---|---|---|---|---|
| 1 | 1007 | Laptop | Electronics | 4 | 55,000 | 2025-01-01 | Mumbai |
| 2 | 1014 | Smartphone | Computers | 7 | 35,000 | 2025-01-02 | Pune |
| 4 | 1028 | Keyboard | Mobile | 3 | 4,500 | 2025-01-04 | Bangalore |

**Insight:** 600 orders (60%) fall in these three categories.

---

### Q6. Top 10 most expensive orders

**Business question:** Which 10 orders have the highest price?

```sql
SELECT Product, Order_ID, Price
FROM ecommerce_sales
ORDER BY Price DESC
LIMIT 10;
```

**Output**

| Product | Order_ID | Price |
|---|---|---|
| Laptop | 1 | 55,000 |
| Laptop | 11 | 55,000 |
| Laptop | 21 | 55,000 |
| Laptop | 31 | 55,000 |
| Laptop | 41 | 55,000 |
| Laptop | 51 | 55,000 |
| Laptop | 61 | 55,000 |
| Laptop | 71 | 55,000 |
| Laptop | 81 | 55,000 |
| Laptop | 91 | 55,000 |

**Insight:** All 10 are Laptop orders at ₹55,000, the highest price in the dataset.

> **Note:** 100 orders share the top price of ₹55,000, so which 10 rows MySQL returns is not guaranteed. Adding a tie-breaker (for example `ORDER BY Price DESC, Order_ID`) makes the result repeatable.

---

### Q7. Overall quantity and price statistics

**Business question:** What are the total quantity sold and the average, maximum and minimum price?

```sql
SELECT SUM(Quantity) AS Total_Quantity  FROM ecommerce_sales;
SELECT AVG(Price)    AS Average_Price   FROM ecommerce_sales;
SELECT MAX(Price)    AS Maximum_Price   FROM ecommerce_sales;
SELECT MIN(Price)    AS Minimum_Price   FROM ecommerce_sales;
```

**Output**

| Total_Quantity | Average_Price | Maximum_Price | Minimum_Price |
|---|---|---|---|
| 5,500 | 22,080 | 55,000 | 1,800 |

**Insight:** A total of 5,500 units were ordered at an average price of ₹22,080. The most expensive item costs about 30 times the cheapest (₹55,000 vs ₹1,800).

> **Note:** The four queries are combined into one result table here for readability. Total quantity uses `SUM(Quantity)`; `COUNT(Quantity)` would only return the number of rows (1,000).

---

### Q8. Total quantity by category

**Business question:** How many units were sold in each category?

```sql
SELECT Category, SUM(Quantity) AS Total_Quantity
FROM ecommerce_sales
GROUP BY Category;
```

**Output**

| Category | Total_Quantity |
|---|---|
| Accessories | 1,500 |
| Electronics | 1,300 |
| Mobile | 1,100 |
| Computers | 900 |
| Home Office | 700 |

**Insight:** Accessories sell the most units (1,500), more than twice as many as Home Office (700), even though every category has 200 orders. Differences come from units per order, not order count.

---

### Q9. Categories above 1,000 units

**Business question:** Which categories sold more than 1,000 units in total?

```sql
SELECT Category, SUM(Quantity) AS Total_Quantity
FROM ecommerce_sales
GROUP BY Category
HAVING SUM(Quantity) > 1000;
```

**Output**

| Category | Total_Quantity |
|---|---|
| Accessories | 1,500 |
| Electronics | 1,300 |
| Mobile | 1,100 |

**Insight:** Three categories cross 1,000 units: Accessories, Electronics and Mobile. Computers and Home Office stay below it.

---

### Q10. Top 5 orders with key details

**Business question:** Show the 5 highest-priced orders with ID, product, category, price and city.

```sql
SELECT Order_ID, Product, Category, Price, City
FROM ecommerce_sales
ORDER BY Price DESC
LIMIT 5;
```

**Output**

| Order_ID | Product | Category | Price | City |
|---|---|---|---|---|
| 1 | Laptop | Electronics | 55,000 | Mumbai |
| 11 | Laptop | Electronics | 55,000 | Mumbai |
| 21 | Laptop | Electronics | 55,000 | Mumbai |
| 31 | Laptop | Electronics | 55,000 | Mumbai |
| 41 | Laptop | Electronics | 55,000 | Mumbai |

**Insight:** The five highest-priced orders are all Laptops in Electronics, placed from Mumbai.

> **Note:** As in Q6, 100 orders tie for the top price, so the exact 5 rows returned may vary. Add `Order_ID` as a tie-breaker in `ORDER BY` for a repeatable result.

---

## 💡 Key Takeaways

- Laptops are the highest-priced product (₹55,000) and account for every order above ₹50,000.
- Half of all orders are priced above ₹20,000, so the catalogue skews premium.
- Accessories lead on volume (1,500 units), followed by Electronics (1,300) and Mobile (1,100).
- Every category has 200 orders, so volume differences come from units per order.

## 📁 Files

- [`E-COMMERCE_SQL.sql`](./E-COMMERCE_SOLVED.sql): table creation, data generation and all 10 queries

## 🛠️ Tools Used

MySQL 8 (MySQL Workbench)

[← Back to all case studies](../README.md)
