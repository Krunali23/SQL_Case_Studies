# 🏪 Retail / Supermarket Analysis

![MySQL](https://img.shields.io/badge/Database-MySQL%208.0%2B-orange)
![Records](https://img.shields.io/badge/Records-1%2C000-lightgrey)
![Questions](https://img.shields.io/badge/Questions-10-blue)

> Product, category and store analysis of 1,000 supermarket sales records using core SQL.

## 📌 Business Problem

A supermarket chain wants to understand its sales across stores: which products carry the highest prices, which categories sell the most units, and how sales are distributed across store locations.

## 🗂️ Dataset

Table: `retail_sales` (1,000 rows, generated with a recursive CTE so the whole project is reproducible).

| Column | Type | Description |
|---|---|---|
| Sale_ID | INT (PK) | Unique sale number |
| Product | VARCHAR(100) | Product sold (10 products) |
| Category | VARCHAR(50) | Product category (5 categories) |
| Quantity | INT | Units sold (1 to 10) |
| Unit_Price | DECIMAL(10,2) | Price per unit in INR (50 to 1,200) |
| Discount | DECIMAL(5,2) | Discount percentage (5 to 20) |
| Sale_Date | DATE | Sale date across 2025 |
| Store | VARCHAR(50) | Store location (8 stores) |

> ℹ️ **Data note:** Product and category labels are assigned by separate repeating cycles, so some pairings are not realistic (for example Milk falls under Beverages, Soap under Dairy and Shampoo under Grocery). Each product always maps to the same single category.

## 🧠 Skills Demonstrated

`SELECT` · `WHERE` · `AND / OR` · `IN` · `ORDER BY` · `LIMIT` · Aggregate functions (`SUM`, `AVG`, `MAX`, `MIN`) · `GROUP BY` · `HAVING` · Column aliases · Recursive CTE (data generation)

## 🚀 How to Run

Requires **MySQL 8.0 or higher** (for `WITH RECURSIVE`).

```bash
mysql -u root -p < RETAIL_SQL.sql
```

Or open `RETAIL_SQL.sql` in MySQL Workbench and click Execute. Then verify:

```sql
USE retail_task;
SELECT COUNT(*) AS Total_Records FROM retail_sales;   -- expected: 1000
```

---

## ❓ Questions and Solutions

### Q1. View all sales

**Business question:** Show every record in the table.

```sql
SELECT * FROM retail_sales;
```

**Output**

*1,000 rows returned. First 3 shown:*

| Sale_ID | Product | Category | Quantity | Unit_Price | Discount | Sale_Date | Store |
|---|---|---|---|---|---|---|---|
| 1 | Rice | Grocery | 4 | 1,200 | 5 | 2025-01-01 | Pune Central |
| 2 | Wheat Flour | Dairy | 7 | 450 | 10 | 2025-01-02 | Mumbai Central |
| 3 | Cooking Oil | Personal Care | 10 | 180 | 15 | 2025-01-03 | Delhi Market |

**Insight:** The table holds 1,000 sales across 10 products, 5 categories and 8 stores.

---

### Q2. High-priced items

**Business question:** Which sales have a unit price above ₹300?

```sql
SELECT *
FROM retail_sales
WHERE Unit_Price > 300;
```

**Output**

*300 rows returned. First 3 shown:*

| Sale_ID | Product | Category | Quantity | Unit_Price | Discount | Sale_Date | Store |
|---|---|---|---|---|---|---|---|
| 1 | Rice | Grocery | 4 | 1,200 | 5 | 2025-01-01 | Pune Central |
| 2 | Wheat Flour | Dairy | 7 | 450 | 10 | 2025-01-02 | Mumbai Central |
| 10 | Coffee | Food | 1 | 350 | 8 | 2025-01-10 | Mumbai Central |

**Insight:** 300 sales (30%) are priced above ₹300, split evenly across three products: Rice, Wheat Flour and Coffee (100 each).

---

### Q3. Bulk purchases of pricier items

**Business question:** Which sales have a quantity above 5 and a unit price above ₹200?

```sql
SELECT *
FROM retail_sales
WHERE Quantity > 5
  AND Unit_Price > 200;
```

**Output**

*200 rows returned. First 3 shown:*

| Sale_ID | Product | Category | Quantity | Unit_Price | Discount | Sale_Date | Store |
|---|---|---|---|---|---|---|---|
| 2 | Wheat Flour | Dairy | 7 | 450 | 10 | 2025-01-02 | Mumbai Central |
| 6 | Shampoo | Grocery | 9 | 250 | 5 | 2025-01-06 | Chennai Store |
| 12 | Wheat Flour | Dairy | 7 | 450 | 10 | 2025-01-12 | Bangalore Store |

**Insight:** 200 sales qualify, all of them Wheat Flour or Shampoo (100 each). These two products are sold in larger quantities than other high-priced items.

---

### Q4. Grocery and Beverages sales

**Business question:** Which sales are in the Grocery or Beverages category?

```sql
SELECT *
FROM retail_sales
WHERE Category = 'Grocery'
   OR Category = 'Beverages';
```

**Output**

*400 rows returned. First 3 shown:*

| Sale_ID | Product | Category | Quantity | Unit_Price | Discount | Sale_Date | Store |
|---|---|---|---|---|---|---|---|
| 1 | Rice | Grocery | 4 | 1,200 | 5 | 2025-01-01 | Pune Central |
| 4 | Milk | Beverages | 3 | 70 | 20 | 2025-01-04 | Bangalore Store |
| 6 | Shampoo | Grocery | 9 | 250 | 5 | 2025-01-06 | Chennai Store |

**Insight:** 400 sales (40%) fall in these two categories, 200 each.

---

### Q5. Sales in three stores

**Business question:** Show sales from Pune Central, Mumbai Central or Delhi Market.

```sql
SELECT *
FROM retail_sales
WHERE Store IN ('Pune Central', 'Mumbai Central', 'Delhi Market');
```

**Output**

*375 rows returned. First 3 shown:*

| Sale_ID | Product | Category | Quantity | Unit_Price | Discount | Sale_Date | Store |
|---|---|---|---|---|---|---|---|
| 1 | Rice | Grocery | 4 | 1,200 | 5 | 2025-01-01 | Pune Central |
| 2 | Wheat Flour | Dairy | 7 | 450 | 10 | 2025-01-02 | Mumbai Central |
| 3 | Cooking Oil | Personal Care | 10 | 180 | 15 | 2025-01-03 | Delhi Market |

**Insight:** These three stores account for 375 sales (37.5%), 125 each.

---

### Q6. Top 10 highest unit prices

**Business question:** Which 10 sales have the highest unit price?

```sql
SELECT *
FROM retail_sales
ORDER BY Unit_Price DESC
LIMIT 10;
```

**Output**

| Sale_ID | Product | Category | Quantity | Unit_Price | Discount | Sale_Date | Store |
|---|---|---|---|---|---|---|---|
| 1 | Rice | Grocery | 4 | 1,200 | 5 | 2025-01-01 | Pune Central |
| 11 | Rice | Grocery | 4 | 1,200 | 5 | 2025-01-11 | Delhi Market |
| 21 | Rice | Grocery | 4 | 1,200 | 5 | 2025-01-21 | Hyderabad Store |
| 31 | Rice | Grocery | 4 | 1,200 | 5 | 2025-01-31 | Nagpur Store |
| 41 | Rice | Grocery | 4 | 1,200 | 5 | 2025-02-10 | Pune Central |
| 51 | Rice | Grocery | 4 | 1,200 | 5 | 2025-02-20 | Delhi Market |
| 61 | Rice | Grocery | 4 | 1,200 | 5 | 2025-03-02 | Hyderabad Store |
| 71 | Rice | Grocery | 4 | 1,200 | 5 | 2025-03-12 | Nagpur Store |
| 81 | Rice | Grocery | 4 | 1,200 | 5 | 2025-03-22 | Pune Central |
| 91 | Rice | Grocery | 4 | 1,200 | 5 | 2025-04-01 | Delhi Market |

**Insight:** All 10 are Rice sales at ₹1,200 per unit, the highest price in the dataset.

> **Note:** 100 sales share the top price of ₹1,200, so which 10 rows MySQL returns is not guaranteed. Adding a tie-breaker (for example `ORDER BY Unit_Price DESC, Sale_ID`) makes the result repeatable.

---

### Q7. Overall quantity and price statistics

**Business question:** What are the total quantity sold and the average, maximum and minimum unit price?

```sql
SELECT SUM(Quantity)   AS Total_Quantity      FROM retail_sales;
SELECT AVG(Unit_Price) AS Average_Unit_Price  FROM retail_sales;
SELECT MAX(Unit_Price) AS Maximum_Unit_Price  FROM retail_sales;
SELECT MIN(Unit_Price) AS Minimum_Unit_Price  FROM retail_sales;
```

**Output**

| Total_Quantity | Average_Unit_Price | Maximum_Unit_Price | Minimum_Unit_Price |
|---|---|---|---|
| 5,500 | 288 | 1,200 | 50 |

**Insight:** A total of 5,500 units were sold at an average unit price of ₹288. The most expensive item (Rice, ₹1,200) costs 24 times the cheapest (Biscuits, ₹50).

> **Note:** The four queries are combined into one result table here for readability.

---

### Q8. Total quantity by category

**Business question:** How many units were sold in each category?

```sql
SELECT Category, SUM(Quantity) AS Total_Quantity
FROM retail_sales
GROUP BY Category;
```

**Output**

| Category | Total_Quantity |
|---|---|
| Personal Care | 1,500 |
| Grocery | 1,300 |
| Beverages | 1,100 |
| Dairy | 900 |
| Food | 700 |

**Insight:** Personal Care sells the most units (1,500), more than twice as many as Food (700), even though every category has 200 sales. Differences come from units per sale, not sale count.

---

### Q9. Categories above 1,000 units

**Business question:** Which categories sold more than 1,000 units in total?

```sql
SELECT Category, SUM(Quantity) AS Total_Quantity
FROM retail_sales
GROUP BY Category
HAVING SUM(Quantity) > 1000;
```

**Output**

| Category | Total_Quantity |
|---|---|
| Personal Care | 1,500 |
| Grocery | 1,300 |
| Beverages | 1,100 |

**Insight:** Three categories cross 1,000 units: Personal Care, Grocery and Beverages. Dairy and Food stay below it.

---

### Q10. Top 5 sales with key details

**Business question:** Show the 5 sales with the highest unit price, with ID, product, category, quantity, price and store.

```sql
SELECT Sale_ID, Product, Category, Quantity,
       Unit_Price, Store
FROM retail_sales
ORDER BY Unit_Price DESC
LIMIT 5;
```

**Output**

| Sale_ID | Product | Category | Quantity | Unit_Price | Store |
|---|---|---|---|---|---|
| 1 | Rice | Grocery | 4 | 1,200 | Pune Central |
| 11 | Rice | Grocery | 4 | 1,200 | Delhi Market |
| 21 | Rice | Grocery | 4 | 1,200 | Hyderabad Store |
| 31 | Rice | Grocery | 4 | 1,200 | Nagpur Store |
| 41 | Rice | Grocery | 4 | 1,200 | Pune Central |

**Insight:** The five highest-priced sales are all Rice in the Grocery category, sold across four different stores.

> **Note:** As in Q6, 100 sales tie for the top price, so the exact 5 rows returned may vary. Add `Sale_ID` as a tie-breaker in `ORDER BY` for a repeatable result.

---

## 💡 Key Takeaways

- Rice is the highest-priced item (₹1,200) and Biscuits the cheapest (₹50).
- Personal Care leads on volume (1,500 units), followed by Grocery (1,300) and Beverages (1,100).
- The average unit price is ₹288, far below the maximum of ₹1,200, so a few premium items stretch the price range.
- Pune Central, Mumbai Central and Delhi Market together account for 37.5% of sales.

## 📁 Files

- [`RETAIL_SQL.sql`](./RETAIL_SQL.sql): table creation, data generation and all 10 queries

## 🛠️ Tools Used

MySQL 8 (MySQL Workbench)

[← Back to all case studies](../README.md)
