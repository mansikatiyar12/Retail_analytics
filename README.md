# Retail_analytics
# Retail Sales Analytics

An end-to-end data analytics project exploring retail sales, product
performance, customer behaviour, and regional performance using **MySQL,
Python (Pandas), and Power BI**.

## Project Overview

The purpose of this project is to turn retail transaction data into
useful business insights. The workflow starts with data stored in MySQL,
uses Python and Pandas for extraction and preparation, and presents the
results in a four-page interactive Power BI report.

## Business Questions

-   How much net sales and estimated profit does the business generate?
-   How do sales change over time?
-   Which product categories and products contribute the most sales?
-   Which customers contribute the most revenue?
-   Which cities and states generate the highest sales?
-   What is the distribution of orders by status?

## Tools and Technologies

  Tool                           Purpose
  ------------------------------ ---------------------------------------------
  MySQL                          Store and query retail data
  Python                         Connect to MySQL and prepare data
  Pandas                         Inspect, clean, transform, and analyse data
  SQLAlchemy / MySQL Connector   Connect Python to MySQL
  Power BI Desktop               Build interactive dashboards
  GitHub                         Document and showcase the project

## Database Structure

The database contains five tables:

  -----------------------------------------------------------------------
  Table                               Description
  ----------------------------------- -----------------------------------
  `customers`                         Customer details, age, city, state,
                                      and signup date

  `products`                          Product name, category, brand,
                                      price, cost, and stock

  `orders`                            Order date, customer, status, sales
                                      channel, and shipping location

  `order_items`                       Products in each order, quantity,
                                      unit price, and discount

  `payments`                          Payment date, method, status, and
                                      amount
  -----------------------------------------------------------------------

The main relationships connect customers to orders, orders to order
items, and products to order items. Payments are associated with orders.

## Project Workflow

### 1. MySQL -- Data Storage and SQL

-   Connected to the `retail_analytics` database.
-   Worked with the five relational tables.
-   Retrieved records and inspected data using SQL.
-   Used joins when information from related tables was required.

### 2. Python and Pandas -- Data Extraction and Preparation

-   Connected Python to MySQL using MySQL Connector and SQLAlchemy.
-   Loaded SQL tables into Pandas DataFrames.
-   Checked table dimensions, column names, data types, missing values,
    and duplicate rows.
-   Inspected sample records using `head()`.
-   Prepared a sales dataset for Power BI.

### 3. Power BI -- Interactive Reporting

Created a four-page report using KPI cards, bar charts, line charts, a
donut chart, slicers, and a map visual.

## Power BI Dashboard

Add the four dashboard screenshots to the `images` folder using the
exact filenames below. They will then display automatically in this
README on GitHub.

### Page 1 -- Executive Overview

A high-level view of business performance, including total net sales,
total orders, average order value, estimated profit, sales trends, order
status distribution, category sales, and top products.

![Executive Overview]<img width="1373" height="778" alt="Screenshot 2026-12-09 123512" src="https://github.com/user-attachments/assets/2f7b6c85-ff49-4808-8300-16592020bbc2" />


### Page 2 -- Product Performance

Compares estimated profit across product categories and highlights
products generating the highest net sales. Category, date, and product
slicers support further exploration.

![Product Performance]<img width="1371" height="768" alt="Screenshot 2026-12-09 123530" src="https://github.com/user-attachments/assets/a9ee0610-c1b5-497e-928b-893d4f38ae0e" />


### Page 3 -- Customer Insights

Explores customer contribution to sales, customer distribution by city,
and repeat-customer information. Customer-level visuals help identify
valuable customer groups.

![Customer Insights]<img width="1373" height="767" alt="Screenshot 2026-12-09 123552" src="https://github.com/user-attachments/assets/dbd2d6e4-658b-448b-a867-bd26da34d46c" />


### Page 4 -- Regional Sales Performance

Compares sales across states and cities, displays geographic sales
distribution on a map, and shows regional sales trends over time.

![Regional Sales Performance]<img width="1371" height="772" alt="Screenshot 2026-12-09 123612" src="https://github.com/user-attachments/assets/6dd83c33-19b0-4e54-ace5-3bcec3751ac7" />


## Key Metrics

The report uses these measures:

-   **Total Net Sales:** Sum of the net sales amount.
-   **Total Orders:** Distinct count of order IDs.
-   **Average Order Value (AOV):** Total net sales divided by total
    orders.
-   **Estimated Profit:** Sum of estimated profit calculated for the
    sales records.

Current values displayed in the Power BI report:

  Metric                  Report value
  --------------------- --------------
  Total Net Sales              155.38M
  Total Orders                      4K
  Average Order Value           38.84K
  Estimated Profit              49.88M

These values may change when the source data, filters, or calculations
are updated. Confirm the dataset currency before adding a currency
symbol.

## Calculation and Data Notes

-   Net sales should account for quantity, unit price, and discount.
-   Cancelled and returned orders should be treated consistently with
    the project's sales definition. If they are excluded from the sales
    dataset, use a separate status-level source to report the full
    order-status distribution.
-   Estimated profit is based on sales value less product cost. It may
    exclude shipping, tax, marketing, salaries, and other operating
    expenses; it should not be presented as audited or actual net
    profit.
-   Do not directly join order-level payment amounts to order-item rows
    and then sum the payment amount. Orders can contain multiple items,
    which may duplicate payment values.

## Suggested Repository Structure

``` text
retail-sales-analytics/
├── README.md
├── images/
│   ├── 01-executive-overview.png
│   ├── 02-product-performance.png
│   ├── 03-customer-insights.png
│   └── 04-regional-performance.png
├── data/
│   └── sales_for_powerbi.csv
├── notebooks/
│   └── main.ipynb
└── sql/
    └── project_queries.sql
```

Only publish files you are comfortable making public. Do not upload
database passwords, private customer information, or other sensitive
data. If the dataset is synthetic, clearly mention that in the
repository.

## Learning Outcomes

Through this project, I practised:

-   Understanding relational databases and tables.
-   Retrieving data from MySQL using SQL.
-   Connecting MySQL with Python.
-   Working with Pandas DataFrames.
-   Performing basic data-quality checks.
-   Preparing data for business intelligence reporting.
-   Creating KPI measures and interactive Power BI visuals.
-   Communicating business findings through a multi-page dashboard.

## Conclusion

This project demonstrates a beginner-level end-to-end analytics
workflow: extracting retail data, inspecting and preparing it with
Python, and communicating business performance through Power BI
dashboards. It provided practical experience in moving from raw data to
clear, business-focused reporting.

------------------------------------------------------------------------

**Project:** Retail Sales Analytics\
**Tools:** MySQL \| Python \| Pandas \| Power BI
