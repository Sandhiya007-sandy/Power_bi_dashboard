# Power_bi_dashboard
This project analyzes the Adventure Works dataset to understand global sales performance across different countries, regions, products, and time periods. Using Power BI, I built an interactive dashboard that provides a complete overview of sales, profit, customer count, production cost, and order trends.
# 📊 Adventure Works Sales Dashboard  
### Data Analytics Project | Power BI | Excel | SQL

---

## 📘 Overview

This project presents a **Sales Analytics Dashboard** created using the Adventure Works dataset. The dashboard provides meaningful business insights by visualizing sales trends, profit distribution, production cost, customer base, and order performance across multiple countries and regions.

The primary objective of this project is to transform raw data into actionable insights for management decision-making.

---

## 🚀 Key Features

### ✔️ **Total Performance Metrics**
- **Total Sales:** 29.36M  
- **Total Profit:** 12.08M  
- **Total Customers:** 18,470  
- **Total Orders:** 60,398  
- **Total Production Cost:** 17.27M  

---

## 📈 Dashboard Insights

### **1️⃣ Year-wise Sales Performance**
Bar chart showing total sales from 2010–2014.

### **2️⃣ Monthly Sales Trend**
Colored combo chart representing monthly revenue distribution.

### **3️⃣ Quarterly Contribution**
Doughnut chart showing Q1–Q4 sales share.

### **4️⃣ Profit Trend Over Time**
Line chart showcasing month-wise profit changes.

### **5️⃣ Region-wise Sales Analysis**
Bar chart showing performance across regions like Australia, Northwest, Canada, Germany, France, etc.

### **6️⃣ Country-wise Total Sales Table**
Ranked table showing total sales for:
- United States  
- Australia  
- United Kingdom  
- Germany  
- France  
- Canada  

---


## 📂 Dataset

The Adventure Works dataset is a sample business dataset provided by Microsoft, containing:
- Sales data  
- Product details  
- Geography data  
- Customer records  
- Production & cost information  

---

## 📊 Skills Demonstrated

- Data Cleaning & Transformation  
- Data Modeling  
- DAX Calculations  
- Dashboard Design  
- KPI Development  
- Business Insights Generation  

---

## 📌 Key DAX Measures Used

```DAX
Total Sales = SUM(FactInternetSales[SalesAmount])
Total Profit = SUM(FactInternetSales[Profit])
Total Orders = COUNT(FactInternetSales[SalesOrderNumber])
Total Customers = DISTINCTCOUNT(FactInternetSales[CustomerKey])

