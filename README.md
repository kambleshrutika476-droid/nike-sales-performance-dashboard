#  Nike Sales Performance & Business Analytics Dashboard

An interactive sales analytics project built using **Microsoft Power BI** to explore sales performance, profitability, product categories, customer insights, and business operations.

---

##  Project Overview

Understanding sales performance is important for identifying business opportunities and improving decision-making.

For this project, I developed a three-page Power BI dashboard using Nike sales data. The dashboard brings together important business metrics and visualisations to make sales and operational performance easier to understand.

It allows users to explore different aspects of the business using interactive filters, KPI cards, charts, and tables.

##  Project Objectives

- Analyse overall sales and profit performance.
- Track important business KPIs.
- Understand revenue distribution across regions and sales channels.
- Compare product categories and pricing segments.
- Analyse customer and operational performance.
- Examine product returns and shipping efficiency.
- Present business insights through interactive visualisations.

##  Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and data visualisation |
| Power Query | Data preparation and transformation |
| DAX | Creating calculated measures and KPIs |
| Microsoft Excel | Source dataset |

##  Dataset Description

The project uses a Nike sales dataset containing information related to orders, products, revenue, profit, shipping, returns, regions, sales channels, and customer segments.

The dataset was imported into Power BI and used to build the dashboard and calculate the required business metrics.

##  Data Preparation

The following preparation activities were carried out before developing the dashboard:

- Imported the sales dataset into Power BI.
- Reviewed the available columns and data types.
- Checked order information and relevant data fields.
- Prepared the dataset for analysis.
- Created DAX measures for calculating business KPIs.
- Used the prepared data to develop interactive charts and visualisations.

##  Key Performance Indicators

Seven DAX measures were created to evaluate the sales and operational performance.

### 1. Total Units Sold

```dax
Total Units Sold =
SUM('Nike_Sales (2)'[Units_Sold])
```

Calculates the total number of units sold.

### 2. Total Revenue

```dax
Total Revenue =
SUM('Nike_Sales (2)'[Revenue_USD])
```

Calculates the total revenue generated from sales.

### 3. Total Profit

```dax
Total Profit =
SUM('Nike_Sales (2)'[Profit_USD])
```

Calculates the total profit generated.

### 4. Average Order Value

```dax
Average Order Value =
DIVIDE(
    [Total Revenue],
    DISTINCTCOUNT('Nike_Sales (2)'[Order_ID]),
    0
)
```

Calculates the average revenue generated per unique order.

### 5. Profit Margin %

```dax
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Revenue],
    0
)
```

Calculates the percentage of revenue represented by profit.

### 6. Return Rate %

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

Calculates the percentage of records marked as returned.

### 7. Average Shipping Days

```dax
Average Shipping Days =
AVERAGE('Nike_Sales (2)'[Shipping_Days])
```

Calculates the average number of days taken to ship orders.

---

##  Dashboard Preview
The Power BI report is organised into three pages, each focusing on a different area of business analysis.

### Page 1 – Nike Sales Performance

Provides an overview of sales performance through KPI cards and visualisations.

Main components:
- Total Revenue
- Total Profit
- Total Units Sold
- Average Order Value
- Profit Margin
- Return Rate
- Average Shipping Days
- Revenue by Sales Channel
- Revenue by Region
- Revenue by Main Category
- Revenue by Year and Month
- ![Nike Sales Performance](screenshots/dashboard.png)

### Page 2 – Nike Business Insights

Focuses on understanding business performance across regions, products, and sales categories.

Main components:
- Revenue by Country
- Revenue by Product Line
- Region-wise Revenue and Profit Summary
- Returns by Main Category
- Profit by Main Category
- ![Nike Business Insights](screenshots/dashboard-page2.png)

### Page 3 – Nike Operations & Customer Insights

Provides a closer look at customer-related and operational performance.
![Nike Operations & Customer Insights](screenshots/dashboard-page3.png)
This page helps explore customer segments, returns, shipping performance, and other operational patterns represented in the dashboard.

---
##  Key Findings

The dashboard provides several useful observations.

Based on the Page 1 screenshot with the selected **Asia Pacific & Latin America** region and **Wholesale** sales channel filters:

- Total revenue displayed was approximately **$17.31K**.
- Total profit displayed was approximately **$5.93K**.
- The displayed profit margin was **34.27%**.
- Footwear was the highest-revenue main category, contributing approximately **$12.0K**.
- The displayed return rate was **10.87%**, with average shipping time of **4.2 days**.

These values represent the selected dashboard filter context and should not be interpreted as overall dataset totals.

The other dashboard pages provide additional opportunities to examine country-wise performance, product lines, customer segments, returns, and operational trends.

##  Business Recommendations

Based on the metrics and analysis available in the dashboard, the following areas could be considered:

1. **Improve Sales Performance:** Monitor regional and sales-channel performance to identify areas with opportunities for growth.
2. **Focus on Profitability:** Track profit margins across products and business categories.
3. **Review Product Returns:** Examine return patterns across product categories to identify potential areas for improvement.
4. **Improve Shipping Efficiency:** Monitor shipping duration and identify opportunities to improve delivery operations.
5. **Understand Customer Segments:** Use customer segment analysis to better understand differences in purchasing patterns.

##  Interactive Features

The dashboard includes interactive slicers that allow users to explore the data based on:

- Order Date
- Region
- Sales Channel
- Price Tier
- Customer Segment

The charts and KPI cards respond to the selected filters, making it easier to compare different business areas.

##  Project Structure

```text

nike-sales-performance-dashboard/
│
├── README.md
│
├── data/
│   ├── README.md
│   └── Your_Original_Dataset.xlsx
│
├── dashboard/
│   ├── Nike.pbix
│   └── Nike_Sales_Dashboard.pdf
│
└── screenshots/
    ├── README.md
    ├── dashboard.png
    ├── dashboard-page2.png
    └── dashboard-page3.png

```

##  How to Use

1. Clone or download this GitHub repository.
2. Locate and download the Nike.pbix file from the repository.
3. Open the `.pbix` file using Microsoft Power BI Desktop.
4. Navigate through the three dashboard pages.
5. Use the available slicers to filter the data.
6. Explore the KPI cards, charts, and business insights.

##  Limitations

- The analysis is based on the dataset included in this project.
- The dashboard does not represent live Nike sales information.
- The accuracy of the insights depends on the information available in the source dataset.
- The analysis is limited to the available fields and reporting period.

## Conclusion

This project gave me an opportunity to apply Power BI, Power Query, DAX, and data visualisation concepts to a sales analytics scenario.

By organising the information into three interactive dashboard pages, I was able to explore different aspects of sales performance, profitability, customer insights, and business operations.

The project demonstrates how data can be transformed into meaningful visual insights that support better business understanding and decision-making.

---

**Project Name:** Nike Sales Performance & Business Analytics Dashboard

**Technology:** Microsoft Power BI

**Domain:** Data Analytics | Business Intelligence
