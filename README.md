# Sales Analysis Dashboard – Power BI

## 1. Project Overview

The **Sales Analysis Dashboard** is an interactive Power BI report built using the Superstore sales dataset. It provides an overview of sales performance, profitability, product categories, shipping methods, monthly and yearly trends, and state-level sales.

The supplied project files are:
- `Superstore.csv` – source dataset
- `Sales Analysis Dashboard.pbix` – Power BI report

## 2. Dataset Overview

The supplied CSV contains **9,994 rows** and **21 columns**.

### Dataset fields

| Field | Description |
|---|---|
| Row ID | Unique row identifier |
| Order ID | Order identifier |
| Order Date | Date the order was placed |
| Ship Date | Date the order was shipped |
| Ship Mode | Shipping method |
| Customer ID | Customer identifier |
| Customer Name | Customer name |
| Segment | Customer segment |
| Country | Country |
| City | City |
| State | State |
| Postal Code | Postal code |
| Region | Sales region |
| Product ID | Product identifier |
| Category | Product category |
| Sub-Category | Product sub-category |
| Product Name | Product name |
| Sales | Sales amount |
| Quantity | Quantity sold |
| Discount | Discount value |
| Profit | Profit amount |

### Data quality and coverage

- Records: 9,994
- Columns: 21
- Missing values: 0 in the supplied CSV
- Exact duplicate rows: 0
- Unique orders: 5,009
- Unique customers: 793
- Unique products: 1,862
- States represented: 49
- Cities represented: 531
- Order date range: 3 January 2014 – 30 December 2017

The dataset contains US Superstore transactions. The `Postal Code` field is numeric in the supplied file; if postal codes with leading zeroes are important, consider importing it as text.

## 3. Key Business Metrics

The following figures are calculated from the full supplied CSV, before any report filters are applied.

| Metric | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Total Quantity | 37,873 |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Profit Margin | 12.47% |
| Average Discount per row | 15.62% |

**Metric definitions**
- Total Sales: sum of `Sales`.
- Total Profit: sum of `Profit`.
- Total Quantity: sum of `Quantity`.
- Total Orders: distinct count of `Order ID`.
- Total Customers: distinct count of `Customer ID`.
- Profit Margin: total profit divided by total sales.
- Average Discount: average of the row-level `Discount` values. This is not a sales-weighted discount.

## 4. Current Power BI Report Structure

The supplied PBIX contains **one report page**, named `Page 1`, with the title **Sales Analysis Dashboard**. The report definition contains eight visual containers: one title text box, one multi-measure card visual and six charts.

| # | Visual title / purpose | Power BI visual | Fields used |
|---:|---|---|---|
| 1 | Sales Analysis Dashboard | Text box | Report title |
| 2 | KPI summary | Card visual | Total Orders, Total Sales, Total Profit, Profit Margin, Total Quantity |
| 3 | Sales by Region | Pie chart | Region; Total Sales |
| 4 | Sales & Profit by Year | Clustered column chart | Order Date (Year); Total Sales and Total Profit |
| 5 | Sales & Profit by Ship Mode | Clustered column chart | Ship Mode; Total Sales and Total Profit |
| 6 | Profit Margin by Category | Clustered bar chart | Category; Profit Margin |
| 7 | Sales & Profit by Month | Line chart | Order Date (Month); Total Profit and Total Sales |
| 8 | Top 10 States by Sales | Clustered bar chart | State; Total Sales |

The current report definition does not show a slicer visual. If slicers are desired, they can be added in Power BI for fields such as Order Date, Region, Segment, Category and Ship Mode.

## 5. Recommended DAX Measures

The PBIX visual definitions reference measures with the names below. The exact stored DAX expressions were not independently recovered from the semantic model, so these are recommended equivalent definitions. Create them using **Modeling → New measure**. The examples assume the table is named `Superstore`.

### Total Sales

```dax
Total Sales =
SUM(Superstore[Sales])
```

### Total Profit

```dax
Total Profit =
SUM(Superstore[Profit])
```

### Total Quantity

```dax
Total Quantity =
SUM(Superstore[Quantity])
```

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT(Superstore[Order ID])
```

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT(Superstore[Customer ID])
```

### Profit Margin

```dax
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

Format Profit Margin as Percentage.

## 6. Visual Configuration Guide

### KPI Card

Add a Card visual and place these measures in it:
- `[Total Orders]`
- `[Total Sales]`
- `[Total Profit]`
- `[Profit Margin]`
- `[Total Quantity]`

### Sales by Region

- Visual: Pie chart
- Legend: `Region`
- Values: `[Total Sales]`

### Sales & Profit by Year

- Visual: Clustered column chart
- X-axis: `Order Date` → Year
- Y-axis: `[Total Sales]`, `[Total Profit]`

### Sales & Profit by Ship Mode

- Visual: Clustered column chart
- X-axis: `Ship Mode`
- Y-axis: `[Total Sales]`, `[Total Profit]`

### Profit Margin by Category

- Visual: Clustered bar chart
- Y-axis / Category: `Category`
- X-axis / Values: `[Profit Margin]`
- Sort by Profit Margin as appropriate.

### Sales & Profit by Month

- Visual: Line chart
- X-axis: `Order Date` → Month
- Y-axis: `[Total Profit]`, `[Total Sales]`

For a multi-year trend, use a continuous date axis or a Year-Month field so that January from different years is not combined into one category.

### Top 10 States by Sales

- Visual: Clustered bar chart
- Y-axis: `State`
- X-axis / Values: `[Total Sales]`
- Apply a Top N visual-level filter: Top 10 by `[Total Sales]`.
- Sort descending by `[Total Sales]`.

## 7. Dataset Highlights

### Sales by region

| Region | Sales | Profit |
|---|---:|---:|
| West | $725,457.82 | $108,418.45 |
| East | $678,781.24 | $91,522.78 |
| Central | $501,239.89 | $39,706.36 |
| South | $391,721.90 | $46,749.43 |

### Sales and profit by category

| Category | Sales | Profit |
|---|---:|---:|
| Technology | $836,154.03 | $145,454.95 |
| Furniture | $741,999.80 | $18,451.27 |
| Office Supplies | $719,047.03 | $122,490.80 |

### Annual sales and profit

| Year | Sales | Profit |
|---:|---:|---:|
| 2014 | $484,247.50 | $49,543.97 |
| 2015 | $470,532.51 | $61,618.60 |
| 2016 | $609,205.60 | $81,795.17 |
| 2017 | $733,215.26 | $93,439.27 |

### Top 5 states by sales

| State | Sales |
|---|---:|
| California | $457,687.63 |
| New York | $310,876.27 |
| Texas | $170,188.05 |
| Washington | $138,641.27 |
| Pennsylvania | $116,511.91 |

These are dataset-level summaries and will change when report filters are applied.

## 8. Suggested Enhancements

The following are optional improvements, not claims about the current PBIX:

1. Add slicers for Order Date, Region, Segment, Category and Ship Mode.
2. Add a map visual to explore sales by state or city.
3. Add a Top 10 Products by Sales chart.
4. Add a Sub-Category sales and profit comparison.
5. Add a discount-versus-profit analysis to identify products or categories with weak profitability.
6. Add a Year-Month date field for a correctly ordered monthly trend.
7. Format currency measures as dollars and Profit Margin as a percentage.
8. Use clear titles and consistent number formatting across all visuals.

## 9. Visualization
<img width="1320" height="735" alt="Screenshot 2026-12-19 204508" src="https://github.com/user-attachments/assets/f0b346bc-b461-479e-8237-7ab82e7ae191" />



## 10. Opening the Project

1. Open Power BI Desktop.
2. Select **File → Open report**.
3. Open `Sales Analysis Dashboard.pbix`.
4. If prompted for the data source, locate `Superstore.csv`.
5. Select **Transform data** to review data types and transformations if needed.
6. Select **Close & Apply** after making Power Query changes.
7. Refresh the report and verify the visuals.

## 11. Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV data source

## 12. Project Objective

The objective of this project is to convert transactional Superstore data into an interactive sales analytics report. The report helps users monitor sales, profit, quantity and orders, and explore business performance by region, year, shipping method, product category and state.
