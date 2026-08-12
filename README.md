# 🛒 Zepto E-commerce SQL Data Analyst Portfolio Project

This is a complete, real-world data analyst portfolio project based on an e-commerce inventory dataset scraped from [Zepto](https://www.zeptonow.com/) — one of India's fastest-growing quick-commerce startups. This project simulates real analyst workflows, from raw data exploration to business-focused data analysis.

This project is perfect for:

- 📊 Data Analyst aspirants who want to build a strong **Portfolio Project** for interviews and LinkedIn
- 📚 Anyone learning SQL hands-on
- 💼 Preparing for interviews in retail, e-commerce, or product analytics

---

## 📌 Project Overview

The goal is to simulate how actual data analysts in the e-commerce or retail industries work behind the scenes to use SQL to:

- ✅ Set up a messy, real-world e-commerce inventory database
- ✅ Perform **Exploratory Data Analysis (EDA)** to explore product categories, availability, and pricing inconsistencies
- ✅ Implement **Data Cleaning** to handle null values, remove invalid entries, and convert pricing from paise to rupees
- ✅ Write **business-driven SQL queries** to derive insights around **pricing, inventory, stock availability, revenue** and more

---

## 📂 Dataset Overview

The dataset contains information about products available on Zepto.

Each row represents a unique SKU (Stock Keeping Unit) for a product. Duplicate product names may exist because the same product can appear multiple times in different package sizes, weights, discounts, or categories.

### 📋 Columns

- **sku_id**: Unique identifier for each product entry
- **name**: Product name
- **category**: Product category such as Fruits & Vegetables, Snacks, Beverages, etc.
- **mrp**: Maximum Retail Price, originally stored in paise and converted to ₹
- **discountPercent**: Discount applied on MRP
- **discountedSellingPrice**: Final selling price after discount, converted to ₹
- **availableQuantity**: Units available in inventory
- **weightInGms**: Product weight in grams
- **outOfStock**: Boolean flag indicating stock availability
- **quantity**: Number of units per package

---

## 🛠️ Project Workflow

Here's a step-by-step breakdown of what was done in this project:

### 1. Database & Table Creation

Created a PostgreSQL table with appropriate data types for the dataset.

```sql
CREATE TABLE zepto (
    sku_id SERIAL PRIMARY KEY,
    category VARCHAR(120),
    name VARCHAR(150) NOT NULL,
    mrp NUMERIC(8,2),
    discountPercent NUMERIC(5,2),
    availableQuantity INTEGER,
    discountedSellingPrice NUMERIC(8,2),
    weightInGms INTEGER,
    outOfStock BOOLEAN,
    quantity INTEGER
);
```

### 2. Data Import

- Loaded the CSV dataset using pgAdmin's import feature.
- Imported the dataset into the PostgreSQL table.
- Handled CSV encoding issues where necessary.

### 3. 🔍 Data Exploration

Performed exploratory analysis to understand the dataset:

- Counted the total number of records in the dataset
- Viewed a sample of the dataset to understand its structure and content
- Checked for NULL values across all columns
- Identified distinct product categories
- Compared in-stock vs out-of-stock product counts
- Detected products appearing multiple times with different SKUs

### 4. 🧹 Data Cleaning

- Identified and removed rows where MRP or discounted selling price was zero
- Converted `mrp` and `discountedSellingPrice` from paise to rupees for consistency and readability
- Checked the dataset for missing and invalid values

### 5. 📊 Business Insights

The SQL analysis answers the following business questions:

- Found the **top 10 best-value products** based on discount percentage
- Identified **high-MRP products that are currently out of stock**
- Estimated **potential revenue for each product category**
- Filtered expensive products where **MRP > ₹500** with minimal discount
- Ranked the **top 5 categories offering the highest average discounts**
- Calculated **price per gram** to identify value-for-money products
- Grouped products based on weight into **Low, Medium, and Bulk** categories
- Calculated **total inventory weight per product category**

---

## 🧰 Tools Used

- **PostgreSQL**
- **pgAdmin 4**
- **SQL**
- **Microsoft Excel** for initial dataset inspection

---

## 📁 Project Structure

```text
Zepto-SQL-Analysis/
│
├── data/
│   └── zepto_data.csv
│
├── README.md
│
└── Zepto-SQL-Analysis.sql
```

---

## 🚀 How to Use This Project

### 1. Clone the repository

```bash
### 1. Clone the repository

**GitHub Repository:** [Zepto-SQL-Analysis](https://github.com/vinti-sai/Zepto-SQL-Analysis)

```bash
git clone https://github.com/vinti-sai/Zepto-SQL-Analysis.git
cd Zepto-SQL-Analysis
cd Zepto-SQL-Analysis
```

### 2. Open `Zepto-SQL-Analysis.sql`

This file contains:

- Table creation
- Data exploration
- Data cleaning
- SQL business analysis

### 3. Load the dataset into PostgreSQL

- Create a PostgreSQL database
- Open pgAdmin
- Create the required table
- Import `data/zepto_data.csv`
- Run the SQL queries from `Zepto-SQL-Analysis.sql`

### 4. Explore the analysis

Run the queries and examine the results to understand pricing, discounts, inventory, stock availability, and category-level insights.

---

## 🎯 Skills Demonstrated

- SQL
- PostgreSQL
- Data Cleaning
- Exploratory Data Analysis
- Aggregate Functions
- `GROUP BY`
- `CASE` statements
- Filtering and Sorting
- Business Analysis
- Inventory Analysis
- Data-driven Insights

---

## 📌 Project Purpose

This project was created as a practical SQL data analysis project to demonstrate the ability to work with a real-world-style e-commerce dataset, clean the data, perform exploratory analysis, and answer business questions using SQL.