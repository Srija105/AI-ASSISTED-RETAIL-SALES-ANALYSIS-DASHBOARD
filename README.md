# AI-Assisted Retail Sales Analysis and Interactive Dashboard using Power BI

## Project Overview
This project analyses retail sales data and presents the results in an interactive Power BI dashboard. The dashboard helps a user review sales, profit, order quantity, product-category performance, monthly sales trends, and regional sales.

## Objective
To import, clean, transform, analyse, and visualise retail sales data using Power BI, with AI assistance where useful, and communicate business insights through an interactive dashboard.

## Tools Used
- **Power BI Desktop** – data transformation, modelling, calculations, and dashboard visuals
- **Microsoft Excel / CSV** – source dataset
- **AI assistance** – support for planning, understanding Power BI concepts, and drafting or checking calculations

## Dataset
The retail dataset is expected to contain these fields:

| Field | Description |
|---|---|
| Order ID | Identifier for an order |
| Order Date | Date on which the order was placed |
| Product Name | Name of the product |
| Product Category | Category of the product |
| Region | Sales region |
| Quantity | Number of units |
| Unit Price | Price per unit |
| Sales Amount | Sales value for the row |
| Profit | Profit earned for the row |

## Dashboard Contents
The dashboard screenshot includes:
- KPI cards for Total Sales, Total Profit, Total Orders, and Total Quantity
- A bar chart showing sales by product category
- A line chart showing sales by month
- A doughnut chart showing sales by region
- Product Category and Region slicers for interactive filtering

The displayed KPI values in a screenshot are examples from that report state. They may change when the dataset or filters change.

## Suggested DAX Measures
Create these measures after confirming that the table is named `Sales Table` and the column names match the dataset. If your table or column names differ, update the formulas.

```DAX
Total Sales = SUM('Sales Table'[Sales Amount])

Total Profit = SUM('Sales Table'[Profit])

Total Quantity = SUM('Sales Table'[Quantity])

Total Orders = DISTINCTCOUNT('Sales Table'[Order ID])
```

## How to Run the Project
1. Open Power BI Desktop.
2. Select **Home → Get data → Excel** (or **Text/CSV**) and choose the retail dataset.
3. In Power Query, check column names and data types.
4. Remove duplicate records where appropriate and handle missing or invalid values.
5. Set `Order Date` to Date; set `Quantity` to Whole number; and set `Unit Price`, `Sales Amount`, and `Profit` to suitable decimal or currency types.
6. Select **Close & Apply**.
7. Create the DAX measures listed above.
8. Add the KPI cards, category bar chart, monthly line chart, and regional doughnut chart.
9. Add Product Category and Region slicers.
10. Format titles, labels, number formats, and layout; test that slicers filter the visuals correctly.
11. Save the report as a `.pbix` file.

## Notes
- Check that `Sales Amount` is consistent with `Quantity × Unit Price` if that is how the source data defines sales.
- Use a proper date hierarchy or a month field based on `Order Date` for the monthly trend.
- The number of distinct orders is not necessarily the same as the number of rows or products.
- AI-generated suggestions should be checked against the actual data and Power BI results.

## Project Status
The supplied dashboard screenshot shows a report page with KPI cards, charts, and slicers. Update this README if you add more pages, measures, or visuals.

## Author
Add your name, department, college, and academic year here.
