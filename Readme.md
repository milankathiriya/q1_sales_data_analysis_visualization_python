# 📊 Q1 Sales Data Analysis

An end-to-end **Exploratory Data Analysis (EDA)** project that uncovers actionable insights from Q1 sales data using **Python**, **Pandas**, and **Data Visualization**. This repository showcases data cleaning, statistical summaries, trend analysis, and business-focused insights with clear visuals.

---

## ✨ Highlights

* 🧹 Robust **data cleaning** and preprocessing
* 📈 Insightful **visualizations** (time series, product & geography)
* 🧠 Business-ready **insights** for decision-making
* 📓 Clean, reproducible **Jupyter Notebook** workflow

---

## 🧰 Tech Stack

* **Python 3.x**
* **NumPy** – numerical operations
* **Pandas** – data manipulation & analysis
* **Matplotlib** & **Seaborn** – data visualization
* **Jupyter Notebook** – interactive analysis

---

## 📁 Project Structure

```text
├── Q1_Sales_Data.ipynb     # Main analysis notebook
├── q1_sales_data.csv      # Dataset (referenced in notebook)
├── assets/                # Exported charts & screenshots
│   ├── sales_trend.png
│   ├── top_products.png
│   ├── geo_insights.png
│   └── customer_behavior.png
└── README.md              # Project documentation
```

> 💡 *Charts in the `assets/` folder are exported from the notebook for quick viewing on GitHub.*

---

## 📌 Problem Statement

Analyze Q1 sales data to:

* Understand overall sales and revenue distribution
* Identify **top-performing products**
* Track **sales trends over time**
* Derive **geographical insights**
* Explore **customer behavior patterns**

---

## 🔄 Workflow Overview

### 1️⃣ Data Loading

* Loaded the dataset using `pandas.read_csv()`
* Initial inspection to understand schema and data quality

### 2️⃣ Data Cleaning 🧹

* Checked missing values using `isna().sum()`
* Imputed missing **Sales** and **Revenue** using mean values
* Ensured consistency and readiness for analysis

### 3️⃣ Summary Statistics 📊

* Generated descriptive statistics to understand:

  * Central tendencies
  * Spread and variability
  * Outliers and distributions

### 4️⃣ Top-Performing Products 🏆

* Aggregated sales by product
* Identified high-revenue contributors

![Top Products](assets/top_products.png)

### 5️⃣ Sales Performance Over Time 📈

* Time series analysis to observe trends and seasonality
* Visualized sales movement across Q1

![Sales Trend](assets/sales_trend.png)

### 6️⃣ Geographical Insights 🌍

* Compared regional performance
* Highlighted strong and weak markets

![Geographical Insights](assets/geo_insights.png)

### 7️⃣ Customer Behavior Analysis 👥

* Analyzed purchasing patterns
* Identified behavior trends useful for targeting and retention

![Customer Behavior](assets/customer_behavior.png)

---

## 📊 Key Insights

* 📌 A small subset of products contributes a significant share of total revenue
* 📌 Sales show clear temporal trends within the quarter
* 📌 Certain regions consistently outperform others
* 📌 Customer purchase behavior reveals opportunities for segmentation

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy pandas matplotlib seaborn
```

### Run the Notebook

```bash
jupyter notebook Q1_Sales_Data.ipynb
```

---

## 📈 Business Impact

This analysis helps stakeholders:

* Optimize inventory for high-performing products
* Plan region-specific marketing strategies
* Forecast demand using observed trends
* Make data-driven decisions with confidence

---

> **Made with ❤️ using Python & Data Analytics**
