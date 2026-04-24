📊 Sales Data Analysis Project (Pandas + Matplotlib)
📌 Overview

This project performs exploratory data analysis (EDA) on a sales dataset using Python.
It includes data cleaning, time series analysis, category comparison, and visualization using charts.

🛠️ Technologies Used

Pandas
Matplotlib
NumPy (optional)
📁 Dataset Features

Typical columns used:

order_date – Date of order
ship_date – Shipping date
sales – Sales amount
category – Product category
region – Sales region
customer_name – Customer info
🔄 Project Workflow
1. Data Loading
Load CSV file using Pandas
Inspect data using .head() and .info()
2. Data Cleaning
Convert date columns to datetime format
Handle missing values if any
Create new features like month_year
3. Time Series Analysis 📈
Group sales by time (daily / monthly / quarterly)
Identify trends and seasonality
Find best performing month and day
4. Category Analysis 📊
Group sales by category
Compare performance using bar charts
Show percentage share using pie chart
5. Data Visualization 📉
✔ Line Chart (Trend)
Sales over time (daily/monthly)
✔ Bar Chart (Comparison)
Category-wise sales comparison
✔ Pie Chart (Distribution)
Sales share by category
