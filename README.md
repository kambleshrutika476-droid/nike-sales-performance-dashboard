# Nike Sales Performance & Business Analytics Dashboard

## 1. Project Overview

The **Nike Sales Performance & Business Analytics Dashboard** is an interactive data analytics project developed using Microsoft Power BI.

The project focuses on analysing Nike sales data to understand revenue performance, profitability, product trends, regional sales, customer behaviour and operational efficiency.

The dashboard transforms sales data into meaningful business insights through interactive visualisations, KPI cards, charts, tables and slicers.

## 2. Project Objectives

- Analyse overall sales and revenue performance.
- Evaluate business profitability and profit margins.
- Identify high-performing products and product categories.
- Compare sales performance across regions and countries.
- Understand customer segments and sales channels.
- Analyse product returns and shipping performance.
- Present business insights through interactive visualisations.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualisation |
| Power Query | Data preparation and transformation |
| DAX | KPI calculations and measures |
| Microsoft Excel | Dataset storage |
| GitHub | Project documentation and version control |

## 4. Dataset Description

The project uses the original Nike sales dataset for business performance analysis.

- **Dataset format:** Excel (.xlsx)
- **Dataset file:** [Insert exact Excel filename]
- **Data type:** Sales and business transaction data
- **Key attributes:** Order ID, Order Date, Region, Country, Product, Product Line, Main Category, Sales Channel, Customer Segment, Units Sold, Revenue, Profit, Returns and Shipping Days.

### Dataset Statistics

- **Total records:** To be confirmed from the original dataset.
- **Total columns:** To be confirmed from the original dataset.
- **Date range:** To be confirmed from the Order Date column.

The original dataset is included in the `data` folder.

## 5. Data Preparation

The dataset was imported into Microsoft Power BI and prepared for analysis.

The preparation process included:

1. Importing the original Excel dataset.
2. Reviewing column names and data types.
3. Checking the Order ID field for missing values and duplicate identifiers.
4. Reviewing numerical and categorical attributes.
5. Preparing fields for sales, profitability, returns and shipping analysis.
6. Creating DAX measures for business performance indicators.

## 6. Key Performance Indicators (KPIs)

The following DAX measures were created to evaluate business performance.

### Total Revenue

Calculates the total revenue generated from sales.

```dax
Total Revenue =
SUM('Nike_Sales (2)'[Revenue_USD])
```

### Total Profit

Calculates the total profit generated from sales.

```dax
Total Profit =
SUM('Nike_Sales (2)'[Profit_USD])
```

### Total Units Sold

Calculates the total quantity of units sold.

```dax
Total Units Sold =
SUM('Nike_Sales (2)'[Units_Sold])
```

### Average Order Value

Calculates the average revenue generated per distinct order.

```dax
Average Order Value =
DIVIDE(
    [Total Revenue],
    DISTINCTCOUNT('Nike_Sales (2)'[Order_ID]),
    0
)
```

### Return Rate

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

### Average Shipping Days

Calculates the average shipping duration.

```dax
Average Shipping Days =
AVERAGE('Nike_Sales (2)'[Shipping_Days])
```

### Profit Margin

Calculates the percentage of revenue retained as profit.

```dax
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Revenue],
    0
)
```

## 7. Dashboard Preview

The Power BI dashboard is organised into three pages.

### Page 1 – Nike Sales Performance

Provides an overview of overall sales performance through KPI cards and sales visualisations.

**Key components:**
- Total Revenue
- Total Profit
- Profit Margin
- Total Units Sold
- Average Order Value
- Return Rate
- Average Shipping Days
- Sales performance charts
- Interactive slicers

![Nike Sales Performance](screenshots/dashboard.png)

### Page 2 – Nike Business Insights

Focuses on business trends, product performance and regional sales.

**Key components:**
- Revenue by Country
- Revenue by Product Line
- Region Summary Table
- Returns by Main Category
- Profit by Main Category

![Nike Business Insights](screenshots/dashboard-page2.png)

### Page 3 – Nike Operations & Customer Insights

Focuses on operational performance and customer-related analysis.

**Key components:**
- Operational performance analysis
- Customer segment insights
- Shipping-related analysis
- Sales and return-related insights

![Nike Operations & Customer Insights](screenshots/dashboard-page3.png)

## 8. Interactive Features

The dashboard includes interactive slicers that allow users to explore the data dynamically.

Available filters include:

- Region
- Sales Channel
- Order Date
- Price Tier
- Customer Segment

Selecting different filters updates the relevant dashboard visuals and KPI values.

## 9. Key Findings

1. **Revenue Performance:** Metcon is the highest-revenue product line identified in the Revenue by Product Line visual.

2. **Regional Performance:** Regional findings can be explored using the Revenue by Country visual.

3. **Profitability:** Profit performance can be evaluated using the Profit by Main Category visual and the Profit Margin KPI.

4. **Customer Insights:** Customer segment performance can be explored using the customer-related visualisations on Page 3.

5. **Returns and Operations:** Product returns and shipping performance can be examined through the operational and return-related visuals.

## 10. Business Recommendations

Based on the analysis, the following general recommendations can be considered:

1. Monitor high-performing product lines to identify opportunities for continued revenue growth.
2. Evaluate regional sales performance to identify potential business opportunities.
3. Monitor product returns and shipping performance to identify areas for operational improvement.

## 11. Project Structure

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

*Note: Replace `Original_Dataset.xlsx` with the exact filename of the Excel dataset in the repository.*

## 12. How to Use

1. Open this GitHub repository.
2. Navigate to the `dashboard` folder.
3. Download the `Nike.pbix` file.
4. Open it using Microsoft Power BI Desktop.
5. Explore the dashboard using the available slicers and visualisations.

A PDF version of the dashboard is available in the `screenshots` folder.

## 13. Limitations

- The analysis is based on the dataset available for this project.
- Results depend on the quality and completeness of the source data.
- The dashboard provides descriptive analysis and does not guarantee future sales performance.
- The insights are limited to the attributes available in the dataset.

## 14. Conclusion

The Nike Sales Performance & Business Analytics Dashboard demonstrates how business intelligence tools can transform sales data into meaningful business insights.

By combining data preparation, DAX calculations and interactive Power BI visualisations, the project provides an organised view of sales performance, profitability, customer trends and operational efficiency.

**Developed using Microsoft Power BI.**
