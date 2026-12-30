# Nike Sales Performance & Business Analytics Dashboard

## Project Overview

The **Nike Sales Performance & Business Analytics Dashboard** is an interactive data analytics project developed using Microsoft Power BI. The project focuses on analysing Nike sales data to understand revenue performance, profitability, product trends, regional sales, customer behaviour and operational efficiency.

The dashboard transforms raw sales data into meaningful visual insights, helping users explore business performance through interactive charts, KPI cards, tables and slicers.

## Project Objectives

- Analyse overall sales and revenue performance.
- Evaluate business profitability and profit margins.
- Identify high-performing products and product categories.
- Compare sales performance across different regions and countries.
- Understand customer segments and sales channels.
- Analyse product returns and shipping performance.
- Present actionable business insights through interactive visualisations.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and data visualisation |
| Power Query | Data preparation and transformation |
| DAX | Calculated measures and KPI creation |
| Microsoft Excel | Dataset storage and initial data handling |
| GitHub | Project documentation and version control |

## Dataset Description

The project uses the original Nike sales dataset provided for the analysis.

- **Dataset format:** Excel (.xlsx)
- **Dataset file:** [Enter the exact Excel filename]
- **Data type:** Sales and business transaction data
- **Key attributes:** Order ID, Order Date, Region, Country, Product, Product Line, Main Category, Sales Channel, Customer Segment, Units Sold, Revenue, Profit, Returns and Shipping Days.

**Dataset statistics:**
- Total records: [Enter number of rows]
- Total columns: [Enter number of columns]
- Date range: [Enter start date – end date]

The original dataset is included in the `data` folder.

## Data Preparation

The dataset was imported into Power BI and prepared for analysis.

The preparation process included:

1. Importing the original Excel dataset.
2. Reviewing column names and data types.
3. Checking the Order ID field for missing values and duplicate identifiers.
4. Reviewing numerical and categorical attributes.
5. Preparing fields for sales, profitability, returns and shipping analysis.
6. Creating DAX measures for business performance indicators.

## Key Performance Indicators (KPIs)

The following DAX measures were created to evaluate business performance.

### 1. Total Revenue

Calculates the total revenue generated from sales.

```dax
Total Revenue =
SUM('Nike_Sales (2)'[Revenue_USD])
```

### 2. Total Profit

Calculates the total profit generated from sales.

```dax
Total Profit =
SUM('Nike_Sales (2)'[Profit_USD])
```

### 3. Total Units Sold

Calculates the total quantity of units sold.

```dax
Total Units Sold =
SUM('Nike_Sales (2)'[Units_Sold])
```

### 4. Average Order Value

Calculates the average revenue generated per distinct order.

```dax
Average Order Value =
DIVIDE(
    [Total Revenue],
    DISTINCTCOUNT('Nike_Sales (2)'[Order_ID]),
    0
)
```

### 5. Return Rate

Calculates the percentage of dataset records marked as returned.

```dax
Return Rate % =
DIVIDE(
    CALCULATE(
        COUNTROWS('Nike_Sales (2)'),
        'Nike_Sales (2)'[Returned] = "Yes"
    ),
    COUNTROWS('Nike_Sales (2)'),
    0
)
```

### 6. Average Shipping Days

Calculates the average shipping duration.

```dax
Average Shipping Days =
AVERAGE('Nike_Sales (2)'[Shipping_Days])
```

### 7. Profit Margin

Calculates the percentage of revenue retained as profit.

```dax
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Revenue],
    0
)
```

## Dashboard Preview

The Power BI dashboard is organised into three pages to provide a structured view of business performance.

### Page 1 – Nike Sales Performance

This page provides an overview of Nike's overall sales performance through KPI cards and sales visualisations.

**Key components:**
- Total Revenue
- Total Profit
- Profit Margin
- Total Units Sold
- Average Order Value
- Return Rate
- Average Shipping Days
- Sales performance visualisations
- Interactive slicers

![Nike Sales Performance](screenshots/dashboard.png)

### Page 2 – Nike Business Insights

This page focuses on identifying business trends and understanding product and regional performance.

**Key components:**
- Revenue by Country
- Revenue by Product Line
- Region Summary Table
- Returns by Main Category
- Profit by Main Category

![Nike Business Insights](screenshots/dashboard-page2.png)

### Page 3 – Nike Operations & Customer Insights

This page focuses on operational performance and customer-related analysis.

**Key components:**
- Operational performance analysis
- Customer segment insights
- Shipping-related analysis
- Sales and return-related insights

![Nike Operations & Customer Insights](screenshots/dashboard-page3.png)

## Interactive Features

The dashboard includes interactive slicers that allow users to explore the data dynamically.

Available filters include:

- Region
- Sales Channel
- Order Date
- Price Tier
- Customer Segment

Selecting different filters updates the relevant dashboard visuals and KPI values.

## Key Findings

The following findings should be completed using the actual dashboard results:

1. **Revenue Performance:** [Mention the highest-performing product category or product line.]
2. **Regional Performance:** [Mention the region or country with the strongest sales performance.]
3. **Profitability:** [Mention an important observation about profit or profit margin.]
4. **Customer Insights:** [Mention an observation about customer segments or sales channels.]
5. **Returns and Operations:** [Mention an observation about product returns or shipping performance.]

## Business Recommendations

Based on the insights identified through the dashboard, the following recommendations can be considered:

1. Focus on high-performing product categories and product lines to support revenue growth.
2. Review regional sales performance to identify opportunities for improving business performance.
3. Monitor product returns and shipping performance to identify areas for operational improvement.

## Project Structure

```text
nike-sales-performance-dashboard/
│
├── README.md
│
├── data/
│   ├── README.md
│   └── Original_Dataset.xlsx
│
├── dashboard/
│   └── Nike.pbix
│
└── screenshots/
    ├── README.md
    ├── dashboard.png
    ├── dashboard-page2.png
    ├── dashboard-page3.png
    └── dashboard.pdf
```

*Note: Replace `Original_Dataset.xlsx` with the exact filename of the Excel dataset uploaded to the repository.*

## How to Use

1. Open this GitHub repository.
2. Navigate to the `dashboard` folder.
3. Download the `Nike.pbix` file.
4. Open the file using Microsoft Power BI Desktop.
5. Interact with the dashboard using the available slicers and visualisations.

A PDF version of the dashboard is available in the `screenshots` folder for viewing.

## Limitations

- The analysis is based on the dataset available for this project.
- Dashboard results depend on the quality and completeness of the source data.
- The insights represent the data analysed and should not automatically be treated as predictions of future sales.
- The dashboard is designed for descriptive business analysis.

## Conclusion

The Nike Sales Performance & Business Analytics Dashboard demonstrates how business intelligence tools can transform sales data into meaningful insights.

By combining data preparation, DAX calculations and interactive Power BI visualisations, this project provides an organised view of sales performance, profitability, customer trends and operational efficiency.

**Project developed using Microsoft Power BI.**
