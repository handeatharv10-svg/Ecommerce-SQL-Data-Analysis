# eCommerce SQL Data Analysis Project

## Project Overview
This project focuses on analyzing eCommerce data using Oracle SQL. It explores customer purchasing behavior, product performance, sales revenue, and order trends using SQL queries.

## Tools and Technologies
- Oracle Database
- Oracle SQL*Plus
- SQL

## Database Structure

The project contains three tables:

1. **Customers** – Customer details such as ID, name, and email.
2. **Products** – Product names, categories, and prices.
3. **Orders** – Order IDs, customer IDs, product IDs, and order dates.

## SQL Concepts Used
- CREATE TABLE
- INSERT INTO
- SELECT
- INNER JOIN
- GROUP BY
- HAVING
- ORDER BY
- Aggregate functions: SUM(), COUNT(), AVG()
- CASE statements
- Subqueries
- Date functions

## Business Analysis Tasks

### 1. Customer Analysis
- Find customers with more than two orders.
- Calculate total spending and order count for each purchasing customer.

### 2. Product Analysis
- Find products ordered more than twice.
- Calculate average product price by category.

### 3. Top-Selling Products
- Identify the top three products by total revenue.

### 4. Sales Trends
- Calculate monthly sales revenue.

### 5. Customer Segmentation
- Classify customers as High Value, Medium Value, or Low Value based on spending.

### 6. Average Order Value
- Calculate average product price per order for March 2024.

### 7. Cross-Table Analysis
- Display customer names, purchased products, and order dates.

## Dataset Summary

| Table | Records |
|---|---:|
| Customers | 3 |
| Products | 5 |
| Orders | 5 |

Total sample sales revenue: **1540**

## Key Findings
- Alice Smith generated the highest revenue (1050).
- Laptop was the highest-revenue product (900).
- Electronics had an average product price of approximately 466.67.
- Total sales revenue for March 2024 was 1540.
- Average order value was 308.

## Important Dataset Limitations
- Each order contains one product record.
- The dataset does not include a quantity column, so revenue calculations assume one unit per order.
- All orders are from March 2024, so the monthly analysis contains only one month.
- No customer or product meets the requirement of having more than two orders.

## Project Structure

```text
Ecommerce-SQL-Data-Analysis/
├── SQL/
│   ├── 01_Create_Tables.sql
│   ├── 02_Insert_Data.sql
│   ├── 03_Customer_Analysis.sql
│   ├── 04_Product_Analysis.sql
│   └── 05_Sales_Analysis.sql
├── Results/
│   └── Query_Screenshots/
└── README.md
```

## Conclusion
This project demonstrates practical SQL skills, including database creation, data insertion, joins, aggregations, filtering, sorting, and business analysis using Oracle SQL.