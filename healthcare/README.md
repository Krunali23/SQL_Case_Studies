# 🏥 Healthcare / Hospital Patient Analysis

![MySQL](https://img.shields.io/badge/Database-MySQL%208.0%2B-orange)
![Records](https://img.shields.io/badge/Records-1%2C000-lightgrey)
![Questions](https://img.shields.io/badge/Questions-10-blue)

> Patient, disease and treatment-cost analysis of 1,000 hospital records using core SQL.

## 📌 Business Problem

A hospital wants to know which patients and diseases drive treatment costs, how age and gender relate to high-cost care, and where its costliest cases come from.

## 🗂️ Dataset

Table: `hospital_patients` (1,000 rows, generated with a recursive CTE so the whole project is reproducible).

| Column | Type | Description |
|---|---|---|
| Patient_ID | INT (PK) | Unique patient number |
| Patient_Name | VARCHAR(100) | Patient name |
| Age | INT | Age in years (18 to 74) |
| Gender | VARCHAR(20) | Male or Female |
| Disease | VARCHAR(50) | Diagnosis (10 diseases) |
| Doctor | VARCHAR(100) | Treating doctor (8 doctors) |
| Treatment_Cost | DECIMAL(12,2) | Cost of treatment in INR |
| City | VARCHAR(50) | Patient city (10 cities) |

## 🧠 Skills Demonstrated

`SELECT` · `WHERE` · `AND / OR` · `IN` · `ORDER BY` · `LIMIT` · Aggregate functions (`SUM`, `AVG`, `MAX`, `MIN`) · `GROUP BY` · `HAVING` · Column aliases · Recursive CTE (data generation)

## 🚀 How to Run

Requires **MySQL 8.0 or higher** (for `WITH RECURSIVE`).

```bash
mysql -u root -p < HEALTHCARE_SOLVED.sql
```

Or open `HEALTHCARE_SOLVED.sql` in MySQL Workbench and click Execute. Then verify:

```sql
USE healthcare_task;
SELECT COUNT(*) AS Total_Records FROM hospital_patients;   -- expected: 1000
```

---

## ❓ Questions and Solutions

### Q1. View all patients

**Business question:** Show every record in the table.

```sql
SELECT * FROM hospital_patients;
```

**Output**

*1,000 rows returned. First 3 shown:*

| Patient_ID | Patient_Name | Age | Gender | Disease | Doctor | Treatment_Cost | City |
|---|---|---|---|---|---|---|---|
| 1 | Patient_1 | 25 | Male | Diabetes | Dr. Sharma | 75,000 | Mumbai |
| 2 | Patient_2 | 32 | Female | Hypertension | Dr. Mehta | 45,000 | Pune |
| 3 | Patient_3 | 39 | Male | Heart Disease | Dr. Patil | 125,000 | Delhi |

**Insight:** The table holds 1,000 patients across 10 diseases, 8 doctors and 10 cities.

---

### Q2. Senior patients

**Business question:** Which patients are older than 60?

```sql
SELECT *
FROM hospital_patients
WHERE Age > 60;
```

**Output**

*222 rows returned. First 3 shown:*

| Patient_ID | Patient_Name | Age | Gender | Disease | Doctor | Treatment_Cost | City |
|---|---|---|---|---|---|---|---|
| 7 | Patient_7 | 67 | Male | Arthritis | Dr. Kulkarni | 55,000 | Kolkata |
| 8 | Patient_8 | 74 | Female | Kidney Disease | Dr. Verma | 110,000 | Ahmedabad |
| 16 | Patient_16 | 67 | Female | Fever | Dr. Verma | 15,000 | Chennai |

**Insight:** 222 patients (22.2%) are above 60, a group that typically needs closer care planning.

---

### Q3. Female patients with high cost

**Business question:** Which female patients have treatment cost above ₹50,000?

```sql
SELECT *
FROM hospital_patients
WHERE Gender = 'Female'
  AND Treatment_Cost > 50000;
```

**Output**

*200 rows returned. First 3 shown:*

| Patient_ID | Patient_Name | Age | Gender | Disease | Doctor | Treatment_Cost | City |
|---|---|---|---|---|---|---|---|
| 8 | Patient_8 | 74 | Female | Kidney Disease | Dr. Verma | 110,000 | Ahmedabad |
| 10 | Patient_10 | 25 | Female | Pneumonia | Dr. Mehta | 85,000 | Nashik |
| 18 | Patient_18 | 18 | Female | Kidney Disease | Dr. Mehta | 110,000 | Ahmedabad |

**Insight:** 200 of the 500 female patients (40%) have high-cost treatment. In the same data, 400 of 500 male patients (80%) do, so high-cost care is skewed toward male patients because of the diseases they are assigned.

---

### Q4. Diabetes and heart disease

**Business question:** Which patients have Diabetes or Heart Disease?

```sql
SELECT *
FROM hospital_patients
WHERE Disease = 'Diabetes'
   OR Disease = 'Heart Disease';
```

**Output**

*200 rows returned. First 3 shown:*

| Patient_ID | Patient_Name | Age | Gender | Disease | Doctor | Treatment_Cost | City |
|---|---|---|---|---|---|---|---|
| 1 | Patient_1 | 25 | Male | Diabetes | Dr. Sharma | 75,000 | Mumbai |
| 3 | Patient_3 | 39 | Male | Heart Disease | Dr. Patil | 125,000 | Delhi |
| 11 | Patient_11 | 32 | Male | Diabetes | Dr. Patil | 75,000 | Mumbai |

**Insight:** 200 patients (20%) have one of these two chronic conditions, 100 each.

---

### Q5. Patients in three cities

**Business question:** Show patients from Mumbai, Pune or Delhi.

```sql
SELECT *
FROM hospital_patients
WHERE City IN ('Mumbai', 'Pune', 'Delhi');
```

**Output**

*300 rows returned. First 3 shown:*

| Patient_ID | Patient_Name | Age | Gender | Disease | Doctor | Treatment_Cost | City |
|---|---|---|---|---|---|---|---|
| 1 | Patient_1 | 25 | Male | Diabetes | Dr. Sharma | 75,000 | Mumbai |
| 2 | Patient_2 | 32 | Female | Hypertension | Dr. Mehta | 45,000 | Pune |
| 3 | Patient_3 | 39 | Male | Heart Disease | Dr. Patil | 125,000 | Delhi |

**Insight:** 300 patients (30%) come from these three cities.

---

### Q6. Top 10 costliest patients

**Business question:** Who are the 10 patients with the highest treatment cost?

```sql
SELECT *
FROM hospital_patients
ORDER BY Treatment_Cost DESC
LIMIT 10;
```

**Output**

| Patient_ID | Patient_Name | Age | Gender | Disease | Doctor | Treatment_Cost | City |
|---|---|---|---|---|---|---|---|
| 5 | Patient_5 | 53 | Male | Cancer | Dr. Joshi | 250,000 | Hyderabad |
| 15 | Patient_15 | 60 | Male | Cancer | Dr. Kulkarni | 250,000 | Hyderabad |
| 25 | Patient_25 | 67 | Male | Cancer | Dr. Sharma | 250,000 | Hyderabad |
| 35 | Patient_35 | 74 | Male | Cancer | Dr. Patil | 250,000 | Hyderabad |
| 45 | Patient_45 | 18 | Male | Cancer | Dr. Joshi | 250,000 | Hyderabad |
| 55 | Patient_55 | 25 | Male | Cancer | Dr. Kulkarni | 250,000 | Hyderabad |
| 65 | Patient_65 | 32 | Male | Cancer | Dr. Sharma | 250,000 | Hyderabad |
| 75 | Patient_75 | 39 | Male | Cancer | Dr. Patil | 250,000 | Hyderabad |
| 85 | Patient_85 | 46 | Male | Cancer | Dr. Joshi | 250,000 | Hyderabad |
| 95 | Patient_95 | 53 | Male | Cancer | Dr. Kulkarni | 250,000 | Hyderabad |

**Insight:** All 10 are Cancer patients with a treatment cost of ₹250,000, the highest in the dataset.

> **Note:** 100 patients share the top cost of ₹250,000, so which 10 rows MySQL returns is not guaranteed. Adding a tie-breaker (for example `ORDER BY Treatment_Cost DESC, Patient_ID`) makes the result repeatable.

---

### Q7. Overall treatment cost statistics

**Business question:** What are the total, average, maximum and minimum treatment costs?

```sql
SELECT SUM(Treatment_Cost) AS Total_Treatment_Cost   FROM hospital_patients;
SELECT AVG(Treatment_Cost) AS Average_Treatment_Cost FROM hospital_patients;
SELECT MAX(Treatment_Cost) AS Maximum_Treatment_Cost FROM hospital_patients;
SELECT MIN(Treatment_Cost) AS Minimum_Treatment_Cost FROM hospital_patients;
```

**Output**

| Total_Treatment_Cost | Average_Treatment_Cost | Maximum_Treatment_Cost | Minimum_Treatment_Cost |
|---|---|---|---|
| 82,000,000 | 82,000 | 250,000 | 15,000 |

**Insight:** Total treatment spend is ₹82 million, averaging ₹82,000 per patient. The costliest case is nearly 17 times the cheapest (₹250,000 vs ₹15,000).

> **Note:** The four queries are combined into one result table here for readability.

---

### Q8. Total cost by disease

**Business question:** How much does each disease cost the hospital in total?

```sql
SELECT Disease, SUM(Treatment_Cost) AS Total_Treatment_Cost
FROM hospital_patients
GROUP BY Disease;
```

**Output**

| Disease | Total_Treatment_Cost |
|---|---|
| Cancer | 25,000,000 |
| Heart Disease | 12,500,000 |
| Kidney Disease | 11,000,000 |
| Pneumonia | 8,500,000 |
| Diabetes | 7,500,000 |
| Arthritis | 5,500,000 |
| Hypertension | 4,500,000 |
| Asthma | 3,500,000 |
| Migraine | 2,500,000 |
| Fever | 1,500,000 |

**Insight:** Cancer costs ₹25 million, about 30% of all spend, even though it has the same number of patients (100) as every other disease. Cost per patient, not patient count, drives the difference.

---

### Q9. Diseases above ₹5,000,000

**Business question:** Which diseases have total cost above ₹5 million?

```sql
SELECT Disease, SUM(Treatment_Cost) AS Total_Treatment_Cost
FROM hospital_patients
GROUP BY Disease
HAVING SUM(Treatment_Cost) > 5000000;
```

**Output**

| Disease | Total_Treatment_Cost |
|---|---|
| Cancer | 25,000,000 |
| Heart Disease | 12,500,000 |
| Kidney Disease | 11,000,000 |
| Pneumonia | 8,500,000 |
| Diabetes | 7,500,000 |
| Arthritis | 5,500,000 |

**Insight:** Six diseases cross ₹5 million: Cancer, Heart Disease, Kidney Disease, Pneumonia, Diabetes and Arthritis. Asthma, Hypertension, Migraine and Fever stay below it.

---

### Q10. Top 5 patients with key details

**Business question:** Show the 5 costliest patients with ID, name, disease, doctor, cost and city.

```sql
SELECT Patient_ID, Patient_Name, Disease,
       Doctor, Treatment_Cost, City
FROM hospital_patients
ORDER BY Treatment_Cost DESC
LIMIT 5;
```

**Output**

| Patient_ID | Patient_Name | Disease | Doctor | Treatment_Cost | City |
|---|---|---|---|---|---|
| 5 | Patient_5 | Cancer | Dr. Joshi | 250,000 | Hyderabad |
| 15 | Patient_15 | Cancer | Dr. Kulkarni | 250,000 | Hyderabad |
| 25 | Patient_25 | Cancer | Dr. Sharma | 250,000 | Hyderabad |
| 35 | Patient_35 | Cancer | Dr. Patil | 250,000 | Hyderabad |
| 45 | Patient_45 | Cancer | Dr. Joshi | 250,000 | Hyderabad |

**Insight:** The five costliest patients are all Cancer cases in Hyderabad, treated by several different doctors, so the cost is tied to the disease rather than one doctor.

> **Note:** As in Q6, 100 patients tie for the top cost, so the exact 5 rows returned may vary. Add `Patient_ID` as a tie-breaker in `ORDER BY` for a repeatable result.

---

## 💡 Key Takeaways

- Cancer is the single biggest cost driver: ₹25 million, about 30% of the ₹82 million total.
- Heart Disease (₹12.5M) and Kidney Disease (₹11M) follow, so three diseases account for about 60% of spend.
- Every disease has 100 patients, so cost differences come from cost per case, not volume.
- Roughly 1 in 5 patients is above 60 years of age.

## 📁 Files

- [`HEALTHCARE_SOLVED.sql`](./HEALTHCARE_SOLVED.sql): table creation, data generation and all 10 queries

## 🛠️ Tools Used

MySQL 8 (MySQL Workbench)
