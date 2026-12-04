# POWERBI-PROJECT
# Superstore Sales Analytics Using Power BI

## 📖 Project Overview
The Superstore Sales Analytics project uses Microsoft Power BI to analyze US Superstore sales data and identify meaningful business insights.
The project explores sales and profit performance, product and customer segmentation, shipping efficiency, delivery anomalies, and operational gaps. The analysis transforms a single-table raw dataset into a Star Schema model for accurate performance.
An interactive seven-page dashboard enables users to explore retail performance using KPIs, charts, matrices, and slicers. The key finding is a Same Day delivery anomaly where **83.67% orders were delivered late**.

## 🎯 Business Objectives
- Analyze sales and profit performance across categories, regions, and segments.
- Evaluate shipping efficiency and identify delivery anomalies in Same Day shipments.
- Understand customer behavior and segment-wise profitability.
- Monitor discount impact on profit margin and identify loss-making products.
- Create a Star Schema model to improve data accuracy and report performance.

## Tools and Technologies
- Microsoft Power BI
- Power Query
- DAX
- Data Modeling - Star Schema
- Data Cleaning and Transformation
- Interactive Data Visualization

## 📊 Dashboard Pages

### 1. Sales Analytics
**KPI**
- Total Sales
- Total Profit
- Total Quantity
- Total Orders
- Average Discount

**Visualizations**
- Sales by Category
- Sales by Sub-Category
- Yearly and Monthly Sales Trend
- Sales by Region
- Sales by Segment

**Objective:** Evaluate overall sales performance, category demand, and regional distribution.

### 2. Sales Sheet
**KPI**
- Total Orders
- Total Customers
- Total Products

**Visualizations**
- Detailed Sales Transaction Table
- Order Date vs Ship Date Matrix

**Objective:** Provide granular order-level data for auditing and validation.

### 3. Profit Margin Analysis
**KPI**
- Total Profit
- Profit Margin %
- Loss-Making Orders
- Average Profit per Order

**Visualizations**
- Profit by Category
- Profit by Sub-Category
- Discount vs Profit Scatter
- Profit by Region and State

**Objective:** Analyze profitability, identify loss-making products, and evaluate discount impact.

### 4. Customer Analysis
**KPI**
- Total Customers
- Total Profit by Customer
- Average Sales per Customer
- Top Customers

**Visualizations**
- Customers by Segment (Consumer, Corporate, Home Office)
- Profit by Segment
- Customers by Region
- Top 10 Customers by Profit
- Customer Details Matrix

**Objective:** Understand customer segmentation, high-value customers, and segment-wise profitability.

### 5. Shipping & Operations
**KPI**
- Total Orders by Ship Mode
- Average Delivery Days
- Total Shipping Cost
- Average Shipping Cost

**Visualizations**
- Orders by Ship Mode (Same Day, First Class, Second Class, Standard Class)
- Average Delivery Days by Ship Mode
- Shipping Cost by Ship Mode

**Objective:** Evaluate shipping efficiency and operational performance across ship modes.

### 6. Tooltips
**Objective:** Provide detailed tooltips for enhanced user experience across visuals.

### 7. Same Day Reality - Main Finding Page
**KPI**
- Total Same Day Orders - 2701
- Delivered Same Day (0 days) - 441 (16.33%)
- Late Delivery - 2260 (83.67%)
- Average Delay Same Day - 3.2 Days

**Visualizations**
- Actual Days Taken for Same Day Promise - Column Chart (0-7 days distribution)
- On Time vs Late - Donut Chart (16.33% vs 83.67%)

**Objective:** Expose delivery anomaly where Same Day promise fails.

## 🎛️ Interactive Slicers
- Year
- Month / Quarter
- Category
- Sub-Category
- Region
- State
- Segment
- Ship Mode

## 📐 KPI Definitions
- **Total Sales** - Sum of Sales amount
- **Total Profit** - Sum of Profit amount
- **Total Orders** - Count of unique Order IDs
- **Total Customers** - Count of unique Customer IDs
- **Average Discount** - Average discount percentage
- **Average Delivery Days** - Average of DELIVERY DAYS CORRECT
- **Delivery Days Correct** - DATEDIFF(Order Date, Ship Date, DAY)

## ❓ Business Questions
1. Which product categories generate the highest sales and profit?
2. Which sub-categories are most and least profitable?
3. Which ship mode is most used and which is fastest?
4. How much of Same Day delivery is actually Same Day?
5. Which region has highest sales and profit?

## 💡 Insights
1. **Same Day Scam:** Only 16.33% Same Day orders delivered on same day, 83.67% late, average 3.2 days.
2. **Product Performance:** Technology generates highest profit, Furniture faces losses.
3. **Profit Leakage:** Discount above 20% leads to negative profit.
4. **Regional Performance:** West leads in sales, Central lags in profit.
5. **Shipping Efficiency:** Standard Class most used, Same Day least reliable.

## ✅ Recommendations
1. Refund shipping cost for 2260 late Same Day orders.
2. Audit logistics partner for 4-5 days delays.
3. Cap discount at 15% for Furniture category.
4. Implement SLA monitoring for all Ship Modes.
5. Focus inventory planning on Technology and high-profit sub-categories.

## 📈 Expected Business Benefits
- Better visibility into profit leakage
- Improved understanding of operational gaps
- Data-driven pricing and discount strategy
- Better inventory and regional planning
- Improved customer trust by fixing delivery issues

## 🏁 Conclusion
The Superstore Sales Analytics project uses Power BI to transform raw superstore data into a Star Schema model and meaningful business insights. It analyzes sales, profit, product and customer performance, shipping efficiency, and exposes a critical operational anomaly in Same Day delivery where 83.67% orders are late despite premium charges. The project demonstrates how data modeling and visualization can support informed business decisions and enhance customer satisfaction.
