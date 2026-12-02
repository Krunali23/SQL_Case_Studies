# Healthcare SQL Case Study: Hospital Patient Analysis

## Project Overview

This project focuses on analyzing hospital patient data using SQL. It contains 1,000 patient records with information about age, gender, diseases, doctors, treatment costs, and cities.

The objective is to practice SQL queries and extract meaningful insights from healthcare data.

## Dataset Information

The dataset contains 1,000 records and 8 columns.

| Column Name | Description |
|---|---|
| Patient_ID | Unique ID of each patient |
| Patient_Name | Name of the patient |
| Age | Age of the patient |
| Gender | Gender of the patient |
| Disease | Disease diagnosed |
| Doctor | Assigned doctor |
| Treatment_Cost | Cost of treatment |
| City | Patient's city |

## Tools Used

- MySQL
- SQL
- MySQL Workbench

## SQL Concepts Covered

- CREATE DATABASE and CREATE TABLE
- INSERT INTO
- SELECT
- WHERE
- AND / OR
- IN Operator
- ORDER BY
- LIMIT
- Aggregate Functions: SUM, AVG, MAX, MIN
- GROUP BY
- HAVING
- Recursive CTE

## Business Questions

1. Display all records from the hospital patients table.
2. Find patients whose age is greater than 60.
3. Find female patients whose treatment cost is greater than 50,000.
4. Find patients who have Diabetes or Heart Disease.
5. Find patients from Mumbai, Pune, or Delhi.
6. Display the 10 patients with the highest treatment costs.
7. Calculate total, average, maximum, and minimum treatment costs.
8. Find the total treatment cost for each disease.
9. Find diseases whose total treatment cost is greater than 5,000,000.
10. Display the 5 patients with the highest treatment costs.

## Key Learning Outcomes

- Practiced SQL queries on a healthcare dataset.
- Learned to filter and sort patient records.
- Used aggregate functions to calculate treatment costs.
- Applied GROUP BY and HAVING to analyze disease-wise expenses.
- Generated 1,000 records using a recursive CTE.

## Project Files

- `healthcare_hospital_analysis.sql` – Contains database creation, table creation, data insertion, and all 10 SQL queries.

## Conclusion

This case study demonstrates the use of SQL for healthcare data analysis. It helps understand patient information, treatment expenses, and disease-wise cost analysis using fundamental SQL concepts.
