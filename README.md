# E-Commerce-Sales-Analysis-using-SQL

SQL-based exploratory and analytical study of an online retail transaction dataset, built with DB Browser for SQLite. The project moves from data cleaning through basic, intermediate, and advanced analysis, including RFM customer segmentation, cohort analysis, and Pareto (80/20) analysis.

# 1. Files

FileDescription - Dataset.csv
Raw transaction-level sales data (source table for online_retail)ecommerce_analysis.sqbpro
DB Browser for SQLite project file containing all SQL queries, organized into tabs

# 2. Dataset

Each row is one product line item from a customer invoice.

ColumnDescriptionInvoiceNoUnique invoice/transaction numberStockCodeUnique product codeDescriptionProduct nameQuantityUnits purchasedInvoiceDateDate and time of transactionUnitPricePrice per unit (£)CustomerIDUnique customer identifier (blank for guest/unregistered orders)CountryCustomer's country

# 3. Key stats:


541,909 transaction line items
4,372 unique customers
38 countries (dominated by the United Kingdom, ~91% of rows)
135,080 rows with a missing CustomerID
Date range: Dec 1, 2010 – Dec 9, 2011


# Getting Started


# Install DB Browser for SQLite.
Open ecommerce_analysis.sqbpro (it expects an ecommerce_analysis.db in the same folder — see Setup below).
Import Dataset.csv as a table named data, then run the rename query in the notebook (see Data Cleaning) to rename it to online_retail.
Run any query tab to reproduce the analysis.


# Setup: loading the CSV into SQLite

sql-- Import Dataset.csv via File > Import > Table from CSV file... naming the table "data"
-- Then rename it:
ALTER TABLE data RENAME TO online_retail;

-- Add a derived revenue column used throughout the analysis:
ALTER TABLE online_retail ADD Revenue DECIMAL(12,2);
UPDATE online_retail SET Revenue = Quantity * UnitPrice;

# Analysis Structure

The .sqbpro file's Execute SQL tab contains four query sets:

# 1. ANALYSIS 1 — Cleaning, Feature Engineering & Core Metrics


Data cleaning: row counts, null CustomerID check, duplicate invoice/stock-code detection, invalid transactions (Quantity <= 0 or UnitPrice <= 0)
Feature engineering: Revenue = Quantity * UnitPrice
Basic analysis: total revenue, total orders, average order value, total customers, revenue by country
Intermediate analysis: top 10 products by revenue, monthly revenue trend, top 10 customers by revenue
Advanced analysis: Customer Lifetime Value (CLV), running revenue (window function), customer purchase frequency, top 3 customers per country (DENSE_RANK)


# 2. RFM CUSTOMER SEGMENTATION

Segments customers by Recency, Frequency, Monetary value (recency measured against 2011-12-10, the day after the dataset's last transaction):


Champion — recent (≤30 days), frequent (≥10 orders), high spend (≥£5,000)
Loyal Customer — recent (≤60 days), frequent (≥5 orders)
At Risk — inactive for 90+ days
Regular Customer — everyone else


# 3. COHORT ANALYSIS

Groups customers by their first purchase month (cohort) and tracks how many customers from each cohort remain active in subsequent months — a standard retention/cohort matrix.

# 4. PARETO ANALYSIS

Tests the 80/20 rule: ranks customers by revenue, computes a running revenue total via window function, and calculates cumulative % of total revenue contributed — showing what share of customers drive the bulk of revenue.

# Techniques Used


Common Table Expressions (CTEs)
Window functions: SUM() OVER(), DENSE_RANK() OVER (PARTITION BY ... ORDER BY ...)
Date functions: strftime(), JULIANDAY()
Aggregate functions with GROUP BY / HAVING
CASE WHEN for segmentation logic


# Notes


Some queries include a MySQL-equivalent (DATE_FORMAT) alongside the SQLite version (strftime) for reference, since SQLite and MySQL handle dates differently.
Rows with a missing CustomerID are excluded from customer-level analyses (RFM, cohort, CLV, Pareto) but included in overall revenue/order totals unless a query filters them out.
