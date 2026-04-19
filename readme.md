# Retail Business Intelligence Lakehouse Dashboard

### End-to-End Databricks Retail Analytics Project

## Project Overview

India is one of the fastest-growing retail markets due to its large population and increasing consumer demand. However, many retail stores struggle to compete effectively because they lack proper data insights. Retail businesses often operate without understanding which products generate higher profits, where customers are concentrated, or which locations are ideal for opening new stores.

To solve this problem, this project builds a **Retail Business Intelligence Dashboard** using **Databricks Lakehouse Architecture**. The system transforms raw retail data into meaningful business insights that help retailers make data-driven decisions.

This project follows **Bronze → Silver → Gold architecture** and creates **Professional KPI dashboards** for executive decision making.

---

# Architecture

Source Data → Bronze Layer → Silver Layer → Gold Layer → Dashboard

### Bronze Layer

Raw retail dataset is ingested into Databricks without any transformation.
This layer stores original data for traceability and auditing.

Data includes:

* Customer data
* Orders data
* Products data
* Sales data
* Discount data

---

### Silver Layer

In this layer, data cleaning and transformation is performed.

Operations performed:

* Removed duplicates
* Handled null values
* Standardized columns
* Converted data types
* Cleaned discount values
* Validated customer information

Silver layer ensures **clean and structured data**.

---

### Gold Layer

Gold layer creates **Business Ready Tables** for Analytics.

This layer contains:

### Dimension Tables

#### Customer Dimension

gold_customer_dim

Contains:

* customer_id
* customer_name
* gender
* city
* state
* loyalty_points
* customer_status

Purpose:
Used to analyze customer behavior

---

#### Product Dimension

gold_product_dim

Contains:

* product_id
* product_name
* category
* sub_category
* brand

Purpose:
Used to analyze product performance

---

#### Date Dimension

dim_date

Contains:

* date
* month
* year
* quarter

Purpose:
Used for time-based analysis

---

### Fact Table

gold_fact_sales

Contains:

* order_id
* customer_id
* product_id
* sales_amount
* profit
* discount
* order_date
* city

Purpose:
Main transactional table for KPIs

---

# Key Business KPIs

The following KPIs are created in Gold Layer:

---

## Executive KPIs

• Total Revenue
• Total Profit
• Total Orders
• Total Customers
• Average Order Value
• Total Discount Given

---

## Sales Performance KPIs

• Monthly Sales Trend
• Revenue by Category
• Revenue by City
• Revenue by Product

---

## Customer Analysis KPIs

• Top Customers
• Customer vs Product Analysis
• Male vs Female Shopping Behavior
• Repeat Customers

---

## Product Performance KPIs

• Most Purchased Products
• Category Performance
• Profit Margin by Category
• Top Performing Products

---

## Discount Analysis KPIs

• Discount vs Sales
• Discount by Category
• Discount Impact on Profit

---

# Dashboard Design

The Dashboard is divided into **Professional Sections**

---

## Section 1 — Executive Summary

Displays high level KPIs:

• Total Revenue
• Total Profit
• Total Customers
• Total Orders
• Avg Order Value

---

## Section 2 — Sales Trends

Displays:

• Monthly Sales Trend
• Revenue Growth

Helps identify business growth patterns

---

## Section 3 — Product Insights

Displays:

• Category Performance
• Most Purchased Products
• Profit Margin by Category

Helps identify profitable categories

---

## Section 4 — Customer Insights

Displays:

• Top Customers
• Gender Shopping Behavior
• Customer Category Preference

Helps understand customer behavior

---

## Section 5 — Business Strategy Insights

Displays:

• Discount Analysis
• City Performance
• Profit by Region

Helps identify new store locations

---

# Business Value

This dashboard helps retailers:

✔ Identify best locations to open stores
✔ Understand high-profit categories
✔ Analyze customer behavior
✔ Track business growth
✔ Improve marketing strategy
✔ Optimize discount strategy

---

# Technologies Used

• Databricks
• PySpark
• SQL
• Delta Lake
• Lakehouse Architecture
• Databricks Dashboard

---

# Project Workflow

Step 1
Data Ingestion into Bronze Layer

Step 2
Data Cleaning in Silver Layer

Step 3
Business Table Creation in Gold Layer

Step 4
KPI Creation

Step 5
Dashboard Development

Step 6
Business Insights Generation

---

# Future Enhancements

• Real-time Data Integration
• Forecasting using Machine Learning
• Store Location Recommendation Model
• Customer Segmentation

---

# Conclusion

This project demonstrates how retail businesses can use **Databricks Lakehouse Architecture** to transform raw data into meaningful business insights. The dashboard enables retailers to make strategic decisions such as opening new stores, optimizing pricing strategies, and improving customer engagement.

