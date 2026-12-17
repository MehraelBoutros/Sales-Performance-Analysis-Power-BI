
# Customer & Sales Performance Analysis | Power BI

## Project Overview

An end-to-end Business Intelligence project focused on analyzing sales performance, customer behavior, product performance, geographic markets, and business trends using Microsoft Power BI.

The project covers 2,823 records, 307 orders, 92 customers, 19 countries, and 7 product lines.

The main objective is to transform raw sales data into meaningful business insights and actionable recommendations.

## Business Objectives

- Evaluate overall sales performance.
- Identify the highest-performing countries and product lines.
- Analyze customer revenue contribution.
- Identify top and bottom-performing customers.
- Examine sales trends across months, quarters, and years.
- Analyze deal-size distribution.
- Compare average MSRP across countries.
- Evaluate order and shipment performance.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Cleaning
- Data Transformation
- Data Validation
- Business Intelligence
- Data Visualization
- Business Analysis

## Project Workflow

### 1. Data Understanding

- Explored dataset structure and columns.
- Reviewed data definitions and business meanings.
- Identified the main analytical requirements.

### 2. Data Cleaning & Quality Validation

Data cleaning was performed using Power Query in Power BI.

- Validated column data types.
- Applied Trim to text columns.
- Identified missing values in four columns.
- Handled ADDRESSLINE2 using None.
- Handled STATE using Unknown.
- Handled POSTALCODE using Unknown.
- Derived missing TERRITORY values using COUNTRY information.
- Checked for duplicate records; no duplicates were identified.
- Performed data validation and consistency checks.

### 3. Data Transformation

Created additional columns to improve data usability:

- Calculated Sales: A separate calculated sales field created to investigate discrepancies between the original sales values and quantity-based price calculations.
- Full Customer Name: Combined first and last customer names into one field.

### 4. Exploratory Data Analysis

Analyzed:

- Geographic sales performance.
- Product line contribution.
- Customer revenue distribution.
- Top and bottom customers.
- Deal-size distribution.
- Monthly, quarterly, and yearly sales trends.
- Average MSRP by country.
- Shipment performance.

## Dashboard Pages

### Page 1: Sales Performance Overview

- Total Sales
- Total Orders
- Total Customers
- Total Quantity
- Sales by Country
- Sales by Product Line
- Sales by Customer
- Orders by Country and Deal Size

### Page 2: Sales Trends & Time Analysis

- Monthly Sales Trends
- Yearly Sales Performance
- Quarterly Sales Comparison
- Average Monthly Sales
- Shipped Products
- Interactive Filters

### Page 3: Customer & Pricing Analysis

- Top 5 Customers
- Bottom 5 Customers
- Customer Sales Details
- Average MSRP by Country
- Product Line and Country Filters

## Key Business Insights

- Total recorded sales: Approximately $10.03M.
- Total orders: 307.
- Total customers: 92.
- USA sales: Approximately $3.63M.
- Classic Cars generated approximately $3.92M.
- 2004 recorded the highest annual sales at approximately $4.72M.
- Q4 showed strong performance across complete years.

## Business Recommendations

- Strengthen relationships with high-value customers.
- Explore growth opportunities in leading markets.
- Prioritize high-performing product lines.
- Improve inventory planning based on seasonal patterns.
- Monitor shipment performance.
- Explore opportunities to increase average order value.

## Project Limitations

- The dataset does not contain cost or profit information.
- Customer acquisition cost is unavailable.
- 2005 represents a partial year.
- Revenue should not be interpreted as profitability.

## Repository Structure

- dashboard/: Power BI file and calculated column documentation.
- data/: Data cleaning documentation.
- reports/: Business insights report.
- screenshots/: Dashboard previews.

## Conclusion

This project demonstrates the process of transforming raw sales data into structured information, interactive visualizations, business insights, and recommendations that support data-driven decision-making.


## Dashboard Preview

### Sales Performance Overview
<img src="./screenshots/sales-overview.png.png" width="800">

### Sales Trends & Time Analysis
<img src="./screenshots/sales-trends.png.png" width="800">

### Customer & Pricing Analysis
<img src="./screenshots/customer-pricing.png.png" width="800">
