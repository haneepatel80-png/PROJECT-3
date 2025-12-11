# DAX Depo – Advanced Calculations Using DAX in Power BI

This project implements an advanced DAX-based data model in Power BI to analyze Sales and Returns using only Matrix visuals for output, as requested by senior leadership.

## Overview

The goal is to demonstrate how key business metrics, KPIs, and time-based insights can be produced using DAX alone (no custom visuals), focusing on calculated columns, measures, time-intelligence, and filter-context control applied over a Sales & Returns star-schema model.

## Data Model

Required tables (from provided dataset):

- `Sales_Fact`
- `Returns_Fact`
- `Customer_Dim`
- `Product_Dim`
- `Date_Dim`
- `Region_Dim`

Standard star-schema relationships are created, with `Sales_Fact` and `Returns_Fact` as fact tables linked to the dimension tables via key columns.

## Calculated Columns

Implemented in the model:

1. **Profit (Sales_Fact)**  
   - `Profit = SalesAmount - Cost`  
2. **ReturnFlag (Sales_Fact)**  
   - Text flag showing `"Returned"` or `"Not Returned"` based on whether a matching row exists in `Returns_Fact`.  
3. **Customer Full Name (Customer_Dim)**  
   - Concatenation of customer first and last name into a single full-name column.

## Core Measures

Created as DAX measures and stored in a dedicated Measure Table:

- **Total Sales** – Sum of sales amount.
- **Total Cost** – Sum of cost amount.
- **Total Profit** – Total Sales minus Total Cost.
- **Return Rate** – Percentage of items/orders returned.
- **Average Sale per Transaction** – Average sales per transaction/order.

## Quick Measures

Using Power BI Quick Measures:

- **Year-over-Year Sales Growth** – Comparison of sales vs prior year.
- **Current vs Previous Month Sales Difference** – Variance between current and prior month sales.

## Measure Management

- A **Dedicated Measure Table** is created to store and organize all DAX measures.
- Measures are grouped logically (Sales, Profitability, Returns, Time Intelligence, etc.) for easier maintenance.

## DAX Operators and Functions Used

Common DAX functions used across the model:

- **Aggregation**: `SUM`, `AVERAGE`, `MAX`
- **Counting**: `COUNT`, `DISTINCTCOUNT`
- **Conditional logic**: `IF`, `AND`, `OR`, `SWITCH`
- **Text**: `CONCATENATE`, `UPPER`, `LEFT`
- **Date**: `YEAR`, `MONTH`, `EOMONTH`

## Relationships and RELATED

- `RELATED()` is used in calculated columns and measures to bring attributes from dimension tables into fact-level calculations (e.g., pulling customer, product, or region attributes into `Sales_Fact`).

## Time Intelligence

Time intelligence measures are built over `Date_Dim`:

- **TOTALYTD()** – Year-to-date sales measures.
- **SAMEPERIODLASTYEAR()** – Last year’s values for the same period.
- **DATESINPERIOD()** – Rolling window measures (e.g., last 12 months).
- **Running Total** – Using `CALCULATE()` with `DATESBETWEEN()` for cumulative trends.

All these measures are used in Matrix visuals to analyze sales across months and years.

## Advanced Scenarios

- **Sales Range Categorization (SWITCH)**  
  - Uses `SWITCH()` to classify sales into ranges such as Low, Medium, and High.
- **Iterators**  
  - `SUMX()` and `AVERAGEX()` are used to compute row-by-row aggregations and more complex metrics over filtered tables.

## Reporting / Output

All outputs are delivered **only via Matrix visuals**, with results grouped by:

- Region
- Month (and other date levels)
- Product Category
- Customer Segment

The matrices show base metrics, profitability, returns behavior, time-intelligence metrics (YTD, YoY, rolling), and categorized sales ranges for detailed analytical review.

## How to Use

1. Open the `.pbix` file in **Power BI Desktop**.
2. Verify that all data sources (Sales_Fact, Returns_Fact, Customer_Dim, Product_Dim, Date_Dim, Region_Dim) are correctly loaded.
3. Review relationships in **Model View**.
4. Explore the **Measure Table** for all DAX definitions.
5. Use Matrix visuals in **Report View** to slice and analyze metrics by Region, Month, Product Category, and Customer Segment.
