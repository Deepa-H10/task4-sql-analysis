# 🗄 Task 4 - SQL for Data Analysis (PostgreSQL)

## 🎯 Objective
The goal of this task is to **create a PostgreSQL database**, insert sample e-commerce data, and write **SQL queries** to analyze business performance.  
This includes calculating total sales, profit, monthly trends, top customers, and creating views for reporting.

---

## 🏗 Steps Performed

### 1. Database Schema
Created normalized tables:
- **customers** – Customer details (name, city, signup date)
- **categories** – Product categories
- **products** – Product details with price and cost
- **orders** – Order headers (date, customer, ship mode)
- **order_items** – Order line items with quantity, sales, and profit

### 2. Sample Data
Inserted realistic sample data for 5 customers, 6 products, 8 orders, and 8 order items.

### 3. Analysis Queries
Implemented queries to answer key business questions:

1. **Total Sales, Profit, Quantity**
   ```sql
   SELECT SUM(sales) AS total_sales, SUM(profit) AS total_profit, SUM(quantity) AS total_quantity
   FROM order_items;
