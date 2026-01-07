# Zepto Inventory Data Analysis (SQL Project)

## About the Project

This project focuses on **analyzing Zepto’s inventory dataset using SQL** to gain insights into product categories, pricing, stock availability, discounts, and inventory weight distribution.

The goal of this project is to:

* Practice **real-world SQL data analysis**
* Perform **data exploration, cleaning, and analytical queries**
* Extract **business-oriented insights** from an e-commerce inventory dataset

This project is inspired by a guided SQL data analysis tutorial and uses a publicly available dataset from Kaggle.

---

## 📊 Project Overview

In this project, we:

* Create a structured SQL table from a raw CSV dataset
* Explore the dataset to understand product distribution
* Analyze pricing, discounts, and stock availability
* Categorize products based on weight
* Calculate total inventory weight by category

The analysis answers practical business questions such as:

* Which products are out of stock?
* How are products distributed across categories?
* What discount trends exist?
* How much inventory weight does each category hold?

---

## 🗂 Dataset Overview

* **Source:** Kaggle
* **Dataset Name:** Zepto Inventory Dataset
* **File Used:**  `zepto_v3.csv`
* **Link:**
  👉 [https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset/data?select=zepto_v2.csv](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset/data?select=zepto_v2.csv)

### 📑 Dataset Columns

| Column Name              | Description                     |
| ------------------------ | ------------------------------- |
| `sku_id`                 | Unique product identifier       |
| `category`               | Product category                |
| `name`                   | Product name                    |
| `mrp`                    | Maximum Retail Price            |
| `discountPercent`        | Discount percentage             |
| `avaliableQuantity`      | Quantity available in stock     |
| `discountedSellingPrice` | Price after discount            |
| `weightInGms`            | Product weight in grams         |
| `outOfStock`             | Stock availability (True/False) |
| `quantity`               | Product quantity                |

---

## 🛠 Tools & Technologies Used

* **SQL (PostgreSQL compatible)**
* **Kaggle Dataset**
* **GitHub for version control**

---

## 🧠 Step-by-Step Code Explanation

### 1️⃣ Table Creation

```sql
DROP TABLE IF EXISTS zepto;

CREATE TABLE zepto (
    sku_id SERIAL PRIMARY KEY,
    category VARCHAR(120),
    name VARCHAR(150) NOT NULL,
    mrp NUMERIC(8,2),
    discountPercent NUMERIC(5,2),
    avaliableQuantity INTEGER,
    discountedSellingPrice NUMERIC(8,2),
    weightInGms INTEGER,
    outOfStock BOOLEAN,
    quantity INTEGER
);
```

✔ Ensures a clean table setup
✔ Defines proper data types for numerical and categorical fields

---

### 2️⃣ Data Exploration

Initial queries are used to:

* View sample records
* Understand column distributions
* Identify nulls or inconsistencies

Example:

```sql
SELECT * FROM zepto LIMIT 10;
```

---

### 3️⃣ Identifying Duplicate Products

```sql
SELECT name, COUNT(sku_id)
FROM zepto
GROUP BY name
HAVING COUNT(sku_id) > 1
ORDER BY COUNT(sku_id) DESC;
```

✔ Helps detect multiple SKUs for the same product
✔ Useful for inventory normalization

---

### 4️⃣ Stock Availability Analysis

```sql
SELECT name, category
FROM zepto
WHERE outOfStock = TRUE;
```

✔ Identifies unavailable products
✔ Useful for supply chain and restocking decisions

---

### 5️⃣ Pricing & Discount Analysis

```sql
SELECT name, mrp, discountedSellingPrice, discountPercent
FROM zepto
ORDER BY discountPercent DESC;
```

✔ Finds products with the highest discounts
✔ Helps evaluate promotional strategies

---

### 6️⃣ Weight-Based Product Categorization

```sql
SELECT DISTINCT name, weightInGms,
CASE 
    WHEN weightInGms < 10000 THEN 'Low'
    WHEN weightInGms < 50000 THEN 'Medium'
    ELSE 'Bulk'
END AS weight_category
FROM zepto;
```

✔ Groups products into **Low, Medium, and Bulk**
✔ Useful for logistics and warehouse planning

---

### 7️⃣ Total Inventory Weight per Category

```sql
SELECT category,
SUM(weightInGms * avaliableQuantity) AS total_weight
FROM zepto
GROUP BY category
ORDER BY total_weight DESC;
```

✔ Calculates total inventory load
✔ Helps in **warehouse capacity and transportation planning**

---

## 📈 Key Insights

* Certain categories hold significantly more inventory weight
* High discounts are often applied to bulk or slow-moving items
* Out-of-stock products can be quickly identified for restocking
* Weight categorization helps optimize logistics decisions

---

## 📚 References

* **YouTube Tutorial:**
  [https://www.youtube.com/watch?v=x8dfQkKTyP0&t=930s](https://www.youtube.com/watch?v=x8dfQkKTyP0&t=930s)

* **Dataset Source (Kaggle):**
  [https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset)


---

## 👤 Author

**Ye Htet Hein**
Data Analyst | SQL & Data Analytics Enthusiast

---
