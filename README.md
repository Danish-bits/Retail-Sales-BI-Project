# Retail Sales & Profitability Analysis

## Project Overview

This project uses Microsoft Power BI to explore retail sales and profitability. The dashboard summarizes sales, profit, profit margin, quantity sold, product-category performance, regional performance, shipping methods, and customer segments.

**Project type:** Business Intelligence (BI)  
**Tool:** Microsoft Power BI Desktop  
**Student:** Danish Ahmad  
**Student ID:** 15019  
**Program:** BS (Data Science), 7th Semester

## Business Questions

- Which region has the highest sales?
- Which product category contributes the most sales?
- Which product sub-category generates the highest profit?
- Which sub-category has the lowest profit?
- Which shipping method is associated with the most sales?
- Which customer segment generates the highest profit?

## Dashboard Features

- KPI cards for Total Sales, Total Profit, Profit Margin, and Total Quantity.
- Charts for Sales by Region, Profit by Sub-Category, Sales by Category, Sales by Ship Mode, and Profit by Segment.
- Interactive slicers for Region, Category, and Segment.
- Selecting a slicer filters the dashboard visuals and KPI cards.

## DAX Measures

```dax
Total Sales = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)

Total Quantity = SUM(Orders[Quantity])

Total Records = COUNTROWS(Orders)

Average Discount = AVERAGE(Orders[Discount])
```

## Dataset

The project uses a Sample Superstore CSV dataset. The columns used are:

- Ship Mode
- Segment
- Country
- City
- State
- Postal Code
- Region
- Category
- Sub-Category
- Sales
- Quantity
- Discount
- Profit

**Dataset note:** The version used in this project does not contain Order ID, Customer ID, Order Date, or Ship Date fields. Therefore, the analysis focuses on the available sales, profit, location, product, shipping, and segment fields. It does not claim to provide order-level, customer-level, or time-series analysis.

**Dataset source:** Add the exact download-page URL used for the CSV here before submission.

## Key Findings

The dashboard results recorded for this project are:

- Total Sales: approximately **$2.297 million**.
- Total Profit: approximately **$286.397 thousand**.
- Profit Margin: **12.47%**.
- Total Quantity: approximately **38 thousand**.
- Highest-sales region: **West**.
- Highest-sales category: **Technology**.
- Highest-profit sub-category: **Copiers**.
- Highest-sales shipping method: **Standard Class**.
- Highest-profit customer segment: **Consumer**.
- Lowest-profit sub-category: **Tables**. This is the lowest result among the sub-categories in the dashboard; it should not be described as a loss unless the actual profit value is below zero.

## Recommendations

- Study the practices and product mix contributing to the West region's leading sales, then compare them with other regions.
- Review Technology sales and inventory performance to understand its contribution to revenue.
- Investigate why Tables has the lowest profit and review its pricing, discounts, costs, and sales mix before making changes.
- Review the profitability of Copiers and determine whether its successful practices can be applied to other sub-categories.
- Continue monitoring shipping-method sales alongside delivery cost and service quality; sales volume alone does not establish shipping profitability.
- Review the Consumer segment's contribution and compare its needs with the Corporate and Home Office segments.

## Repository Contents

Add the final project files to this repository, for example:

```text
Retail-Sales-BI-Project/
├── README.md
├── SampleSuperstore.csv
├── Retail_Sales_Analysis.pbix
├── Retail_Sales_Profitability_Project_Report.docx
└── Dashboard_Screenshot.png
```

## How to View the Project

1. Download `Retail_Sales_Analysis.pbix` from this repository.
2. Open it in Microsoft Power BI Desktop.
3. Use the Region, Category, and Segment slicers to interact with the report.

## References

- Microsoft Power BI documentation: https://learn.microsoft.com/power-bi/
- Dataset source: add the exact page from which the Sample Superstore CSV was downloaded.
