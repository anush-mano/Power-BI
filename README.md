Summary page:

<img width="902" height="507" alt="image" src="https://github.com/user-attachments/assets/0d88f23a-13d7-4f37-a977-e963fe617b57" />

Tooltip:

<img width="485" height="288" alt="image" src="https://github.com/user-attachments/assets/dff88a71-2503-4eb7-8378-297da1c402bd" />

Detailed page:

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/61e02de0-9e3c-4f37-aeee-e5eabc7df223" />

📊 Power BI Sales Dashboard
📌 Objective

This dashboard provides a visual analysis of sales data, helping users understand:

Overall sales trends

Sales by region, category, and segment

Top customers and top-selling products

Key metrics like Total Sales, Total Orders, Average Order Value

📁 Dataset

The dataset used is train.csv, containing fields such as:

Order Date, Ship Date

Customer Info

Product Category & Sub-Category

Region, State, City

Sales

Segment

Additional columns created:

Order Year

Order Month

Order Month Name

🛠 Steps Performed

Imported dataset into Power BI

Cleaned & transformed data using Power Query

Created date-based columns

Designed Summary Page with KPI Cards, Line Chart, Column Charts, Slicers

Designed Detailed Page with Matrix Table, Donut Charts, Bar Charts, Map visual

📊 Key Visuals

Cards → Total Sales, Total Orders, AOV

Line Chart → Sales trend over time

Bar/Column Charts → Sales by Category, Region, State

Donut Charts → Segment-wise and Category-wise sales

Map Visual → City-wise sales

Table → Detailed order-level data

📐 Measures Used
Total Sales = SUM(train[Sales])
Total Orders = DISTINCTCOUNT(train[Order ID])
Avg Order Value = DIVIDE([Total Sales], [Total Orders])

🎯 Conclusion

The dashboard provides complete insight into:

High-performing regions, products, and segments

Customer purchasing patterns

Monthly/Yearly sales trends

It helps stakeholders analyze data easily and make data-driven business decisions.
