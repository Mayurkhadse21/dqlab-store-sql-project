# 📊 DQLab Store Sales Analysis (SQL Project)

## 🔹 Overview
This project analyzes **DQLab Store sales data** using SQL queries to generate insights into sales performance, promotions, and customer behavior.  
It simulates the type of reporting and analysis done by business analysts in retail/e-commerce.

---

## 🔹 Objectives
The manager of DQLab Store wanted to answer these key questions:
1. What are the **order numbers and total sales** from 2009–2012 (finished orders only)?  
2. What is the **total sales per product sub-category** in 2011 vs 2012?  
3. What is the **burn rate of promotions by year**?  
4. Which **product sub-categories had the highest burn rate in 2012**?  
5. How many **customer transactions** happened each year?  
6. How many **new customers** were acquired each year?  

---

## 🔹 SQL Skills Used
- **Data cleaning**: Table renaming, filtering with `WHERE`  
- **Aggregations**: `SUM()`, `COUNT()`, `ROUND()`, `MIN()`  
- **Date functions**: `YEAR()`, `DATE_FORMAT()`  
- **Conditional aggregation**: `IF()` inside `SUM()` for pivot-style analysis  
- **Joins & Grouping**: `GROUP BY`, subqueries, CTE-style queries  

---

## 🔹 Key Insights
- **Sales & Orders**: Highest sales occurred in **2009**, while order counts generally increased slightly year over year.  
- **Product Performance**: Most sub-categories grew from 2011 to 2012, but some (Labels, Copiers & Fax, Tables) saw declines.  
- **Promotion Burn Rate**: Always above **4.5%**, meaning promotions were not efficient.  
- **Category Burn Rate**: Only a few products (Rubber Bands, Envelopes, Chairs, Telephones) kept burn rate below target.  
- **Customers**: Customer counts remained steady (~580–590 per year).  
- **New Customers**: Declined drastically, with only **11 new customers in 2012**.  

---

## 🔹 Results

📈 Insights show that although customer numbers were stable, sales growth stagnated, and promotion strategies were inefficient.
This suggests DQLab should revisit discount policies and focus on customer acquisition.

