<img width="956" height="487" alt="Screenshot 2026-06-19 125027" src="https://github.com/user-attachments/assets/7c0b2a13-fc0c-4e07-8d38-c5698c877002" />




# Tableau-Superstore---Analytics-Dashboard-Analysis
The Superstore Analytics Dashboard project focuses on analyzing sales performance, profitability, customer segments, product contribution, and regional business trends using Tableau Public.

Project Name: Interactive Sales Performance & Business Insights Dashboard

Introduction

The purpose of this project is to provide meaningful business insights through interactive visualizations, KPI cards, and dynamic filters. The dashboard enables business users to monitor performance metrics and make data-driven decisions efficiently.

Data Source

File Type: Excel Dataset

Dataset Used: Sample Superstore Dataset

Number of Rows: 9,994

Columns: 21+

Key Attributes:

Order ID
Order Date
Ship Date
Customer ID
Customer Name
Segment
Country
City
State
Region
Category
Sub-Category
Product Name
Sales
Quantity
Discount
Profit
Returned Orders
People

Business Requirements

The dashboard was developed based on the following business questions:

What is the total sales generated?
What is the overall profit margin?
What is the return rate across orders?
Which categories contribute the most sales?
Which sub-categories perform best?
Which states generate the highest sales?
Which customer segments contribute the most revenue?
What are the top 5 performing products?
How do sales trends change over time?
How do filters impact business insights dynamically?

Key Performance Indicators (KPIs)

The following KPIs were identified and implemented:

Total Sales: Overall revenue generated.

Profit Margin: Total Profit / Total Sales.

Return Rate: Returned Orders / Total Orders.

Sales by Category: Category-level contribution analysis.

Sales by Sub-Category: Detailed product group performance.

Sales by State: Geographic performance analysis.

Sales by Segment: Customer segment contribution.

Top 5 Products: Highest-performing products based on selected metric.

Sales Trend: Monthly trend analysis over multiple years.

Data Cleaning and Preparation

Before building the dashboard, the following data preparation steps were performed:

Validated Sales and Profit Columns for consistency.

Checked Duplicate Order IDs.

Verified Null Values and missing records.

Merged Returns Table using Left Join on Order ID.

Integrated People Table for regional mapping support.

Created custom groups for product-level analysis.

Built calculated fields for KPI reporting.

Created parameter-based metric switching.

Dashboard Logic & Data Modeling

The dashboard was built using Tableau Public with advanced calculations and interactive logic.

Calculated Fields Created:

Profit Margin = SUM(Profit) / SUM(Sales)

Return Rate = COUNTD(Returned Orders) / COUNTD(Order ID)

Metric Parameter:
Sales / Profit / # Orders

Dynamic Metric Value calculation for all visuals.

Orders Count using FIXED LOD Expression:

{ FIXED [Customer ID] : COUNTD([Order ID]) }

Top N filtering for product ranking.

Action Filters for interactive drill-down.

Visualizations and Insights

The dashboard consists of:

KPI Overview:

KPI cards displaying Total Sales, Profit Margin, and Return Rate.

Sales by Category:

Bar chart showing category-wise performance.

Sales by Sub-Category:

Detailed horizontal bar chart with average reference line.

Sales by State:

Filled map showing state-level sales contribution.

Sales by Segment:

Donut chart representing segment-wise contribution.

Top 5 Products:

Highlight table showing top products by selected metric.

Sales Trend:

Line chart with trend line and min/max labels.

Interactive Features & User Experience Enhancements

To improve usability, the following features were implemented:

Dynamic Parameter Control:

Users can switch between Sales, Profit, and Orders.

Dashboard Action Filters:

Selecting category bars filters all other charts dynamically.

Year and Region Filters:

Allows drill-down and business segmentation.

Custom Dashboard Layout:

Professional UI with branding and aligned containers.

Trend Lines & Average Lines:

Used for trend analysis and benchmark comparison.

Interactive KPI Cards:

KPIs update dynamically based on filter selection.

Results & Business Impact

The dashboard provides key business insights:

Sales Analysis:

Identified top-performing categories and products.

Profitability Tracking:

Measured overall profit contribution and margins.

Return Analysis:

Tracked order returns to understand product issues.

Customer Segmentation:

Analyzed contribution from Consumer, Corporate, and Home Office.

Regional Insights:

Highlighted top-performing states and sales distribution.

Trend Analysis:

Tracked seasonal and monthly sales patterns.

Conclusion & Future Scope

This Tableau dashboard provides a complete business performance overview across sales, profits, customer segments, products, and regions.

It enables decision-makers to:

Track business KPIs

Monitor product and category performance

Analyze customer segments

Identify top-performing regions

Study sales trends and return behavior

Future enhancements could include:

Forecasting models

Customer retention analysis

Product recommendation insights

YoY growth comparison

Inventory optimization dashboards

Prepared By: Stella Rani L
Date: 06/19/2026
