# Supermart Grocery Sales Dashboard

**Student:** Vishal  
**Tool Used:** Microsoft Power BI

## 1. Project Overview

The Supermart Grocery Sales Dashboard is an interactive Business Intelligence project developed to analyze grocery retail business performance.

The dashboard helps the management team monitor sales, profitability, product performance, discounts, and geographic performance through interactive visualizations and KPIs.

## 2. Dataset

**Dataset Name:** Supermart Grocery Sales - Retail Analytics Dataset

- Total Rows: [9995]
- Total Columns: [11]
- Date Range: [02/01/2015 – 30/12/2018]
- Data Format: CSV

The dataset contains grocery sales information used to analyze:

- Sales and Profit Performance
- Product Category and Sub-category Performance
- Discount Analysis
- Regional and City-wise Performance
- Monthly Sales and Profit Trends

## 3. Data Preparation

**Checks Performed:**
- Checked missing and blank values.
- Checked duplicate records.
- Verified column data types.
- Reviewed date and numerical fields.
- Checked data consistency.

**Fields and Transformations:**
- Prepared date fields for time-based analysis.
- Organized sales and profit data.
- Created required calculations and measures using DAX.

**Data Treatment:**
- Reviewed sales and profit records for consistency.
- Evaluated discount values for profitability analysis.
- [Mention any additional treatment actually performed.]

## 4. KPI Definitions

- **Total Sales:** [Total sales = SUM('Supermart Grocery Sales - Retail Analytics Dataset (2)'[Sales])]
- **Total Profit:** [Total Profit = SUM('Supermart Grocery Sales - Retail Analytics Dataset (2)'[Profit])]
- **Total Orders:** [Total Orders = DISTINCTCOUNT('Supermart Grocery Sales - Retail Analytics Dataset (2)'[Order ID])]
- **Profit Margin %:** [Profit Margin % = 
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)]
- **Average Discount:** [average Discount = AVERAGE('Supermart Grocery Sales - Retail Analytics Dataset (2)'[Discount])]

## 5. Dashboard Preview

![Supermart Grocery Sales Dashboard](screenshots/dashboard.png)

## 6. Key Findings

1.## 6. Key Findings

1. **Highest Sales Category:** Eggs, Meat & Fish is the top-performing category, generating total sales of **2.3M**.

2. **Highest Sales Region:** The West region records the highest sales, contributing **4.8M** in total sales.

3. **Lowest Profit Margin Sub-Category:** Spices has the lowest profit margin among the sub-categories, at **23.82%**, indicating an area that may require further profitability analysis.
## 7. Recommendations

1. Focus on high-performing product categories to improve overall sales.
2. Review low-profit products to identify opportunities for improving profitability.
3. Monitor regional performance and discount patterns to support better business decisions.

## 8. How to Use the Dashboard

The dashboard provides interactive filters and visualizations to explore business performance.

**Available Slicers:**
- **Year:** Filter data by year.
- **Month:** Analyze performance for a selected month.
- **City:** Explore city-wise sales performance.

Users can select different filter values to dynamically analyze sales, profit, products, and geographic performance.

## 9. Limitations

- The analysis is limited to the available dataset.
- The dashboard reflects historical sales data rather than real-time transactions.
- Business findings depend on the accuracy and completeness of the source data.
- Customer behavior and inventory analysis are outside the current dashboard scope.

---

**Project Developed By:** Vishal  
**Domain:** Data Analytics & Business Intelligence  
**Tool:** Microsoft Power BI