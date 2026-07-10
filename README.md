# E-Commerce Sales Analysis (SQL + Python)

An end-to-end data analytics project on the Olist Brazilian E-Commerce dataset. Raw CSVs are loaded into a MySQL database, then analyzed using SQL and visualized in Python to answer real business questions around sales, customer behavior, and revenue trends.

## Overview

This project simulates a common data analyst workflow: take messy, multi-table raw data, get it into a relational database, and pull out insights that a business team could actually use. It moves from simple counts and aggregations to more advanced analysis like moving averages, year-over-year growth, and customer retention.

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), sourced from Kaggle. It includes ~100k orders from 2016-2018 across customers, orders, order items, payments, products, sellers, and geolocation.

## Tech Stack

- **Python** – pandas, numpy
- **MySQL** – data storage and querying
- **mysql-connector-python** – Python-to-MySQL connection
- **Matplotlib & Seaborn** – data visualization

## Project Workflow

1. **Load data into MySQL** (`01_load_data.ipynb`)
   Reads all 7 CSV files, dynamically infers column data types, creates tables, and inserts the data into a MySQL database.

2. **Analyze with SQL + Python** (`02_analysis.ipynb`)
   Runs 15 SQL queries directly from Python, pulls the results into pandas DataFrames, and visualizes key findings.

## Key Findings

- **Top 10 product categories drove 79.78% of total revenue**, showing heavy concentration around a small set of categories.
- **Sales grew ~20% year-over-year from 2017 to 2018** (2016 was excluded from this comparison since it only captures a partial launch period, not a full year, which distorts growth calculations).
- **Only 2.3% of customers made a repeat purchase within 6 months** of their first order, a low retention rate typical of marketplace platforms with limited seller loyalty.
- Found a **weak negative correlation (-0.11)** between product price and purchase frequency.
- **49.4% of orders were paid using installment plans** (more than one installment).

## Business Questions Answered

**Basic**
- Unique cities where customers are located
- Number of orders placed in 2017
- Total sales per product category
- Percentage of orders paid in installments
- Number of customers per state

**Intermediate**
- Orders per month in 2018
- Average number of products per order, by customer city
- Percentage of total revenue by product category
- Correlation between product price and purchase frequency
- Total revenue per seller, ranked

**Advanced**
- Moving average of order values per customer
- Cumulative monthly sales per year
- Year-over-year sales growth rate
- Customer retention rate (repeat purchase within 6 months)
- Top 3 highest-spending customers per year

## Skills Demonstrated

- Multi-table joins across 5+ tables
- Window functions (`RANK`, `DENSE_RANK`, `LAG`, moving averages)
- CTEs for multi-step logic (retention analysis)
- Debugging real data issues (e.g., using `customer_unique_id` instead of `customer_id` to correctly identify repeat customers)
- Data cleaning and dynamic schema generation in Python
- Data visualization with Matplotlib and Seaborn

## How to Run

1. Clone the repo and install dependencies:
```bash
   pip install pandas numpy matplotlib seaborn mysql-connector-python python-dotenv
```

2. Create a MySQL database named `ecommerce` and download the dataset CSVs from Kaggle into a local folder.

3. Create a `.env` file in the project folder with your credentials:
- DB_HOST=localhost
- DB_USER=root
- DB_PASSWORD=your_password
- DB_NAME=ecommerce

4. Update the `folder_path` in `01_load_data.ipynb` to point to your local CSV folder, then run it to populate the database.

5. Run `02_analysis.ipynb` to execute the queries and generate the visualizations.

## Files

| File | Description |
|------|--------------|
| `01_load_data.ipynb` | Loads CSV data into MySQL tables |
| `02_analysis.ipynb` | Runs SQL queries and visualizes results |

## Notes

- This project uses direct SQL queries via Python rather than an ORM, to keep the SQL logic visible and reviewable.
- Database credentials are stored using environment variables (`.env`, excluded via `.gitignore`), never hardcoded.
