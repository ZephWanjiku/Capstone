---

# 📊 Sales Data Analysis Project

## 📌 Overview

This project analyzes sales performance across different **customer segments** and **shipping modes** using Python.
The goal is to identify key patterns that influence sales and provide actionable business insights for improving decision-making in marketing and logistics.

The dataset was originally messy and required significant cleaning and restructuring before analysis.

---

## 🎯 Objectives

* Analyze sales distribution across customer segments
* Evaluate performance of different shipping modes
* Understand the relationship between segment and shipping mode
* Identify key drivers of sales performance
* Provide business recommendations based on insights

---

## 📂 Dataset

* Source: Excel file (`1.-Badly-Structured-Sales-Data-1.xlsx`)
* Structure includes:

  * Customer Segment (Consumer, Corporate, Home Office)
  * Ship Mode
  * Order ID
  * Sales values

---

## 🛠️ Tools & Technologies

* Python 🐍
* Pandas (data cleaning & manipulation)
* NumPy (numerical operations)
* Matplotlib (visualization)
* Seaborn (heatmaps & analysis)

---

## 🧹 Data Cleaning Process

The dataset was initially unstructured. The following steps were performed:

* Loaded Excel file using Pandas
* Removed unnecessary aggregated columns
* Extracted structured records using loops
* Converted data into a clean DataFrame
* Removed "Grand Total" rows
* Standardized column names

---

## 📊 Analysis Performed

### 1. Sales by Customer Segment

```python
df.groupby('Segment')['Sales'].sum()
```

---

### 2. Sales by Shipping Mode

```python
df.groupby('Ship Mode')['Sales'].sum()
```

---

### 3. Segment vs Shipping Mode Analysis

```python
pd.pivot_table(
    df,
    values='Sales',
    index='Segment',
    columns='Ship Mode',
    aggfunc='sum'
)
```

---

### 4. Average Sales by Segment

```python
df.groupby('Segment')['Sales'].mean()
```

---

## 📈 Key Insights

### 🔹 Customer Segment Performance

* **Consumer segment** contributes the highest total sales overall
* Corporate and Home Office follow behind

### 🔹 Shipping Mode Impact

* Standard Class generates the highest sales compared to other shipping modes, making it the most effective delivery option in the dataset.
* Shipping preferences influence purchase behavior

### 🔹 Segment vs Shipping Relationship

* Consumer segment performs consistently across all shipping modes
* Other segments show more variation in sales behavior

---

## 📊 Visualizations

The project includes:

* Bar charts (Sales by Segment)
* Bar charts (Sales by Shipping Mode)
* Heatmap (Segment vs Ship Mode)
* Pie chart (Sales distribution)

---

## 💡 Business Recommendations

### ✔ Focus on Consumer Segment

* Increase marketing efforts
* Improve customer retention strategies

### ✔ Optimize Shipping Strategy

* Strengthen high-performing shipping modes
* Investigate underperforming delivery methods

### ✔ Improve Corporate & Home Office Sales

* Introduce targeted promotions
* Address barriers affecting purchase behavior

---

## ⚠️ Limitations

* Dataset required significant restructuring
* External factors (pricing, discounts) not included
* Results reflect historical patterns only

---

## 🚀 Key Skills Demonstrated

* Data cleaning & preprocessing
* Exploratory Data Analysis (EDA)
* Pivot tables & grouping operations
* Data visualization
* Business insight generation
* Python for real-world analytics

---

## 📌 Conclusion

This project demonstrates how raw, unstructured data can be transformed into meaningful business insights using Python.
The analysis highlights the importance of customer segmentation and shipping strategy in driving sales performance.

---

## 👤 Author

**Zephaniah Mwangi**
Data Analytics Learner | Google Data Analytics Certification (INCO Academy)

---

## ⭐ If you like this project

Feel free to:

* ⭐ Star the repository
* 🍴 Fork it
* 📊 Use it as a template for your own capstone project

---