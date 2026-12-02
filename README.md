# Zepto Data Analysis (SQL)

An exploratory data analysis (EDA) project examining Zepto's e-commerce product catalog, pricing strategies, discount structures, and inventory availability using SQL.

## 📌 Project Overview
Quick-commerce platforms rely heavily on inventory management, dynamic discounting, and category optimization. This project analyzes Zepto's product dataset to uncover key business insights, including:
- Identifying best-value products based on discount percentages and weight.
- Evaluating stock availability and revenue loss from out-of-stock high-MRP items.
- Calculating estimated revenue across different product categories.
- Segmenting products by weight categories (Low, Medium, Bulk) for logistics and packaging insights.

## 📂 Repository Structure
- `zepto_data_analysis.sql` — Complete SQL script containing table creation, data cleaning, and exploratory analysis queries.
- `zepto_v2.csv` — Raw product dataset containing category, product name, MRP, discount percentage, available quantity, discounted selling price, weight in grams, out-of-stock status, and quantity.
- `README.md` — Project documentation.

## 🛠️ Tools & Technologies
- **Database / Query Language:** SQL (PostgreSQL / MySQL compatible)
- **Dataset Format:** CSV

## 🔍 Key Analysis & SQL Techniques Used
- **Data Exploration & Cleaning:** Checking for null values, identifying duplicate product names, removing zero-price anomalies, and converting paise to rupees.
- **Aggregations & Grouping:** `SUM()`, `AVG()`, `COUNT()`, `GROUP BY`, and `ORDER BY` to evaluate category-wise revenue and inventory weight.
- **Conditional Logic:** `CASE` statements to categorize products into weight tiers (`Low`, `Medium`, `Bulk`).
- **Filtering & Ranking:** `WHERE`, `HAVING`, and `LIMIT` clauses to isolate top discounted items and high-value out-of-stock products.

## 🚀 How to Use
1. Clone or download this repository.
2. Import `zepto_v2.csv` into your preferred SQL database (e.g., PostgreSQL, MySQL, SQLite).
3. Open and execute the queries in `zepto_data_analysis.sql` step-by-step to reproduce the analysis.
