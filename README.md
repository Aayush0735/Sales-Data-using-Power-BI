# 📊 Amazon Sales Insights Dashboard – Power BI

---

## 📌 Project Summary
This project showcases a dynamic sales analytics dashboard developed using Microsoft Power BI, focusing on Amazon sales data.

It converts raw transactional data into clear, actionable insights by visualizing key metrics such as revenue trends, order distribution, product performance, and regional sales patterns.

The dashboard is designed to help stakeholders make informed, data-backed decisions efficiently.

---

## 🎯 Project Goals

- Examine overall revenue performance
- Monitor total orders and units sold
- Understand distribution of order statuses
- Highlight high-performing product categories
- Compare B2B vs B2C sales segments
- Evaluate sales contribution across different states
- Track monthly sales growth and patterns

---

## 🛠 Tech Stack

- Microsoft Power BI Desktop
- Power Query Editor (for data transformation)
- DAX (Data Analysis Expressions)
- Data Modeling Techniques
- Interactive Dashboard Visuals

---

## 📂 Dataset Details

The dataset contains the following fields:

- Order Identifier
- Order Date
- Status of Order
- Product Category
- SKU Code
- Quantity Sold
- Revenue (Amount)
- Fulfillment Method
- Sales Channel Type
- Shipping City
- Shipping State
- Courier Delivery Status
- B2B Flag

---

## 🔧 Data Processing Workflow

- Loaded raw dataset into Power BI
- Performed data cleaning using Power Query Editor
- Eliminated null values and redundant columns
- Standardized data types (Date, Numeric fields)
- Built a structured data model for analysis

---

## 📊 Key DAX Calculations

```DAX
Total Revenue = SUM('Amazon'[Amount])

Order Count = DISTINCTCOUNT('Amazon'[Order ID])

Units Sold = SUM('Amazon'[Qty])

Cancelled Count =
CALCULATE(
    COUNT('Amazon'[Order ID]),
    'Amazon'[Status] = "Cancelled"
)