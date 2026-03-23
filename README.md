# 📊 E-commerce Customer Segmentation & Revenue Analysis (RFM)

## 🧠 Project Overview

This project presents a complete **end-to-end data analytics case study** on an e-commerce dataset.
The goal is to transform raw transactional data into **actionable business insights** using Python.

We focus on:

* Understanding customer behavior
* Identifying high-value customers
* Analyzing revenue patterns
* Building a data-driven decision framework

---

## 🎯 Business Problem

The company is facing:

* Unstable revenue trends
* Low customer retention
* Inefficient marketing targeting

👉 **Objective:**
Develop a system to analyze customer behavior and generate insights to improve revenue and retention.

---

## 📂 Dataset

* Source: Online Retail Dataset (UCI / Kaggle)
* ~500,000 transactions
* Features include:

  * InvoiceNo
  * StockCode
  * Description
  * Quantity
  * InvoiceDate
  * UnitPrice
  * CustomerID
  * Country

---

## 🧹 Data Cleaning

Key steps:

* Removed rows with missing `Description` (<5%)
* Handled missing `CustomerID` by labeling as `"Unknown"`
* Treated negative `Quantity` as **returns (not errors)**
* Created new feature:

```python
df["TotalPrice"] = df["Quantity"] * df["UnitPrice"]
```

---

## ⚙️ Feature Engineering

Built customer-level metrics:

* Total Revenue per Customer
* Number of Orders (Frequency)
* Last Purchase Date (Recency)

---

## 📊 RFM Segmentation

Customers were segmented using:

* **Recency (R):** Days since last purchase
* **Frequency (F):** Number of purchases
* **Monetary (M):** Total spending

This allows classification into:

* 🟢 Loyal Customers
* 🟡 Potential Loyalists
* 🔴 At-Risk Customers
* ⚫ Lost Customers

---

## 📈 Key KPIs

* 💰 Total Revenue
* 🧾 Average Order Value (AOV)
* 👥 Number of Customers
* 🔁 Repeat Purchase Rate
* 💎 Revenue per Customer

---

## 🔍 Key Insights

### 1. Top Customers

* Top 10% of customers generate a large portion of total revenue
* Opportunity: implement **loyalty programs**

### 2. Product Returns

* Certain products show high return rates
* Possible issues:

  * Product quality
  * Misleading descriptions

### 3. Customer Retention

* Significant number of inactive customers (>180 days)
* Opportunity: targeted **re-engagement campaigns**

---

## 📊 Visualizations

The project includes:

* 📈 Revenue trends over time
* 🏆 Top products by revenue
* 🔁 High-return products
* 👥 Customer segmentation (RFM scatter plot)
* 🌍 Revenue by country
* 🔄 Repeat vs one-time customers

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 💡 Business Recommendations

* Focus marketing on **high-value (VIP) customers**
* Investigate and improve **high-return products**
* Launch campaigns targeting **inactive customers**
* Expand in **top-performing countries**

---

## 🚀 How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/ecommerce-customer-segmentation-rfm-analysis.git
```

2. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Run the notebook:

```bash
jupyter notebook
```

---

## 📌 Project Value

This project demonstrates:

* Real-world data cleaning decisions
* Business-oriented KPI design
* Customer segmentation using RFM
* Data storytelling through visualization

---

## 👤 Author

**Hussein Ali**
Aspiring Data Analyst | Industrial Data Science Student

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and feel free to connect!


