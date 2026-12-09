
# Zomato | Restaurant Performance & Order Analytics

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Business Analytics](https://img.shields.io/badge/Business-Analytics-333333?style=flat-square)

## Executive Summary

An end-to-end business intelligence project analysing restaurant performance, customer demand, order value and delivery operations using MySQL and Power BI.

The project transforms 15,000 order records and 500 restaurant records into an interactive decision-support report, enabling stakeholders to evaluate geographic performance, identify high-performing restaurant partners, understand customer spending patterns and investigate relationships between delivery efficiency and restaurant ratings.

### Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Order Value | ₹15,573,886.64 |
| Total Orders | 15,000 |
| Total Restaurants | 500 |
| Average Order Value | ₹1,038.26 |
| Cities Covered | 5 |
| Analysis Period | January–December 2024 |

> The revenue metric displayed in the dashboard represents total order value, including applicable taxes and delivery charges. It should not be interpreted as Zomato's recognised corporate revenue or net earnings.

---

## Business Problem

Food delivery platforms operate across multiple geographic markets, restaurant networks and customer segments. Understanding how these factors contribute to business performance is essential for effective resource allocation, restaurant partnership management and operational planning.

This project addresses the following business questions:

- Which cities generate the highest order volumes and order value?
- How does restaurant availability vary across geographic markets?
- Which restaurants and areas contribute the highest sales?
- Is higher customer demand associated with higher average order value?
- What relationship exists between delivery time and restaurant ratings?
- How can interactive reporting support business performance monitoring?

---

## Tools & Technologies

| Tool | Application |
|---|---|
| MySQL | Database creation, data validation, joins and exploratory analysis |
| MySQL Workbench | Database management and SQL query execution |
| Microsoft Excel | Intermediate storage of the integrated dataset |
| Power Query | Data preparation and data type validation |
| Power BI | Interactive reporting and visual analytics |
| DAX | KPI calculations and dynamic aggregations |

---

## Project Workflow

```mermaid
flowchart TD
    A[Raw Orders CSV] --> C[MySQL Database]
    B[Raw Restaurants CSV] --> C
    C --> D[Data Quality Validation]
    D --> E[SQL Exploratory Analysis]
    E --> F[Data Integration - INNER JOIN]
    F --> G[Cleaned Excel Dataset]
    G --> H[Power Query]
    H --> I[DAX Measures]
    I --> J[Interactive Power BI Report]
    J --> K[Business Insights and Recommendations]
```

---

## Dataset Overview

The project uses two source datasets containing restaurant-level and order-level information.

| Dataset | Records | Granularity |
|---|---:|---|
| Zomato Orders | 15,000 | One record per order |
| Zomato Restaurants | 500 | One record per restaurant |
| Integrated Dataset | 15,000 | Order-level records with restaurant attributes |

### Orders Dataset

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| restaurant_id | Associated restaurant identifier |
| customer_id | Customer identifier |
| order_date | Date of order |
| order_time | Time of order |
| delivery_time | Delivery duration in minutes |
| total_cost | Total order value |
| item_count | Number of items ordered |
| payment_method | Payment method used |
| customer_rating | Customer rating for the order |

### Restaurants Dataset

| Column | Description |
|---|---|
| restaurant_id | Unique restaurant identifier |
| restaurant_name | Restaurant name |
| city | Restaurant location |
| area | Area category within the city |
| cuisine | Cuisine category |
| avg_rating | Average restaurant rating |
| total_ratings | Number of restaurant ratings |
| price_range | Restaurant pricing category |
| delivery_available | Delivery availability status |

---

## SQL Database Architecture

A relational database named `ZomatoDB` was created in MySQL using two tables:

- `zomato_restaurants`
- `zomato_orders`

The tables were connected through `restaurant_id`.

| Table | Primary Key | Foreign Key |
|---|---|---|
| zomato_restaurants | restaurant_id | — |
| zomato_orders | order_id | restaurant_id |

The database follows a one-to-many relationship, where one restaurant can receive multiple orders.

Primary and foreign key constraints were used to maintain entity integrity and referential integrity.

---

## Data Cleaning & Validation

Before performing business analysis, the source datasets were assessed for completeness, uniqueness and consistency.

| Validation Check | Result |
|---|---|
| Restaurant records | 500 |
| Order records | 15,000 |
| Duplicate primary identifiers | None identified |
| Duplicate rows | None identified |
| Missing values | None identified |
| Unmatched order records | 0 |
| Records after INNER JOIN | 15,000 |
| Order records retained | 100% |

### Data Quality Methodology

- Checked duplicate identifiers using GROUP BY and HAVING.
- Validated missing values across dataset columns.
- Applied primary and foreign key constraints.
- Preserved identifier fields as text to avoid treating them as numerical measures.
- Integrated restaurant and order information using an INNER JOIN.
- Compared source and joined record counts to confirm that no order records were lost.

No missing-value imputation or duplicate removal was required.

---

## SQL Analysis

SQL was used to perform exploratory analysis before developing the Power BI report.

### Analytical Techniques

- Relational database design
- Primary and foreign key constraints
- Data quality validation
- INNER JOIN
- GROUP BY and HAVING
- SUM, COUNT and AVG
- ORDER BY and LIMIT
- Top-N performance analysis

### Example: Geographic Demand Analysis

```sql
SELECT
    r.city,
    COUNT(o.order_id) AS total_orders
FROM zomato_orders o
INNER JOIN zomato_restaurants r
    ON o.restaurant_id = r.restaurant_id
GROUP BY r.city
ORDER BY total_orders DESC;
```

This query identifies the cities generating the highest customer order volumes.

### Example: Restaurant Performance Analysis

```sql
SELECT
    r.restaurant_id,
    r.restaurant_name,
    SUM(o.total_cost) AS total_order_value
FROM zomato_orders o
INNER JOIN zomato_restaurants r
    ON o.restaurant_id = r.restaurant_id
GROUP BY
    r.restaurant_id,
    r.restaurant_name
ORDER BY total_order_value DESC
LIMIT 5;
```

This query identifies the five highest-performing restaurants based on total order value.

The complete SQL workflow is available in the [SQL analysis script](sql/zomato_analysis.sql).

---

## Power BI Report

The integrated dataset was imported into Power BI, where data types were validated and business measures were developed.

The report consists of two complementary analytical pages designed to support executive monitoring and detailed operational analysis.

### Page 1 — Executive Dashboard

![Executive Dashboard](images/executive_dashboard.png)

The executive dashboard provides a consolidated overview of business performance through:

- Total order value
- Average order value
- Total orders
- Total restaurants
- Restaurant distribution by city
- Geographic order distribution
- Order value trends over time
- Area-level sales performance

### Page 2 — Restaurant Performance Analysis

![Restaurant Performance Analysis](images/restaurant_performance.png)

The second report page provides detailed performance analysis through:

- Top five restaurants by order value
- Delivery time versus restaurant rating analysis
- City-level performance heatmap
- Restaurant-wise sales performance summary
- Conditional formatting for performance comparison

### Interactive Features

- City-level filtering
- Area-level filtering
- Price-range filtering
- Dynamic KPI calculations
- Interactive visual exploration
- Conditional formatting
- Restaurant-level performance benchmarking

---

## KPI Methodology

| KPI | Calculation |
|---|---|
| Total Order Value | Sum of total_cost |
| Total Orders | Count of order identifiers |
| Total Restaurants | Distinct count of restaurant identifiers |
| Average Order Value | Total order value / Total orders |

These calculations support dynamic performance analysis when report filters are applied.

---

## Key Business Findings

### 1. Geographic Demand & Market Performance

| City | Restaurants | Orders | Order Share | Order Value | AOV |
|---|---:|---:|---:|---:|---:|
| Mumbai | 115 | 3,384 | 22.56% | ₹35.06 L | ₹1,036.00 |
| Bangalore | 109 | 3,300 | 22.00% | ₹34.35 L | ₹1,040.88 |
| Delhi | 93 | 2,857 | 19.05% | ₹29.54 L | ₹1,033.99 |
| Kolkata | 92 | 2,732 | 18.21% | ₹28.40 L | ₹1,039.50 |
| Chennai | 91 | 2,727 | 18.18% | ₹28.39 L | ₹1,041.13 |

Mumbai and Bangalore collectively account for 44.56% of total orders, making them the two largest markets by order volume in the dataset.

Mumbai leads in restaurant availability, order volume and total order value.

However, Chennai generates approximately 29.97 orders per restaurant compared with Mumbai's 29.43, illustrating why absolute demand should be evaluated alongside restaurant network size.

### 2. Customer Spending Patterns

Chennai records the highest average order value at ₹1,041.13, while Delhi records the lowest at ₹1,033.99.

The difference between the highest and lowest city-level average order values is only ₹7.14, representing less than 0.7% of the overall average.

This indicates that geographic differences in total order value are driven predominantly by order volume rather than substantial differences in customer spending per transaction.

### 3. Restaurant Performance

| Rank | Restaurant | Total Order Value |
|---:|---|---:|
| 1 | Restaurant_116 | ₹50,931.26 |
| 2 | Restaurant_262 | ₹48,860.24 |
| 3 | Restaurant_56 | ₹48,645.78 |
| 4 | Restaurant_27 | ₹48,562.10 |
| 5 | Restaurant_127 | ₹48,203.20 |

Although Restaurant_116 is the highest-performing restaurant, the five leading restaurants collectively contribute approximately 1.57% of total order value.

This indicates that sales are broadly distributed across the restaurant network rather than heavily dependent on a small number of partners.

### 4. Area-Level Performance

| Area | Approximate Order Value |
|---|---:|
| Area_A | ₹33.90 L |
| Area_B | ₹31.60 L |
| Area_D | ₹30.70 L |
| Area_C | ₹30.40 L |
| Area_E | ₹29.10 L |

Area_A records the highest total order value, while Area_E records the lowest.

Further analysis of order frequency, restaurant availability and average order value would help identify the underlying drivers of these differences.

Area labels represent categories in the supplied dataset and should not be interpreted as independently verified real-world neighbourhoods.

### 5. Delivery Efficiency & Restaurant Ratings

The scatter plot examines the relationship between average delivery time and average restaurant rating, segmented by price range.

The visual distribution indicates no clear linear relationship between delivery duration and restaurant ratings.

This suggests that delivery time alone is insufficient to explain differences in restaurant ratings.

Other factors, such as food quality, order accuracy, pricing and customer service, could be investigated in future analysis.

Correlation does not establish causation.

---

## Business Recommendations

| Business Finding | Recommended Action | Expected Business Benefit |
|---|---|---|
| Mumbai and Bangalore account for 44.56% of orders | Evaluate restaurant capacity and targeted growth opportunities | Better alignment of resources with demand |
| Average order value is consistent across cities | Test order-frequency and customer-retention initiatives | Potential sales growth |
| Lower absolute order volumes in some cities | Compare orders per restaurant before allocating promotional budgets | More efficient market development |
| Sales are broadly distributed across restaurants | Maintain a diversified restaurant partner network | Reduced dependency on individual partners |
| No clear linear relationship between delivery time and ratings | Investigate additional customer experience factors | Better understanding of satisfaction drivers |
| Differences in area-level order value | Evaluate local demand, restaurant availability and pricing | More targeted operational planning |

These recommendations represent opportunities for further evaluation rather than demonstrated business outcomes.

---

## Project Limitations

- The analysis is based on a supplied educational dataset and does not represent verified company-wide Zomato performance.
- Total order value does not represent net platform revenue or profitability.
- Restaurant operating costs, commissions and contribution margins are unavailable.
- Geographic comparisons do not account for population size or market penetration.
- Correlation analysis identifies associations rather than causal relationships.
- The report uses a static imported dataset rather than a live production database.

---

## Future Enhancements

Potential extensions include:

- Customer segmentation and RFM analysis
- Demand forecasting
- Restaurant-level delivery SLA analysis
- Customer retention and repeat-order analysis
- Profitability analysis using additional cost and commission data
- Automated database connectivity and scheduled report refreshes

---

## Repository Structure

```text
zomato-restaurant-order-analytics/
├── README.md
├── data/
│   ├── raw/
│   │   ├── zomato_orders.csv
│   │   └── zomato_restaurants.csv
│   └── processed/
│       └── zomato_cleaned_dataset.xlsx
├── sql/
│   └── zomato_analysis.sql
├── power-bi/
│   └── zomato_dashboard.pbix
└── images/
    ├── executive_dashboard.png
    └── restaurant_performance.png
```

---

## How to Explore This Project

1. Review the README for the business problem, methodology, findings and recommendations.
2. Explore the SQL script to understand database creation, validation and analytical queries.
3. Review the source and processed datasets, where available.
4. Open the Power BI report using Power BI Desktop on Windows.
5. If required, update the Excel source path in Power Query before refreshing the report.
6. Use the interactive filters to explore geographic and restaurant-level performance.

---

## Skills Demonstrated

**Technical Skills**

SQL · MySQL · Power BI · DAX · Power Query · Excel · Relational Databases · Data Validation · Data Integration · Data Visualization

**Analytical Skills**

Exploratory Data Analysis · KPI Development · Geographic Demand Analysis · Revenue Analysis · Performance Benchmarking · Correlation Analysis

**Business Skills**

Operational Analysis · Business Intelligence · Decision Support · Data Storytelling · Business Recommendations

---

## Conclusion

This project demonstrates an end-to-end business intelligence workflow, from relational database creation and data validation to interactive reporting and business interpretation.

By combining SQL and Power BI, the analysis provides a structured approach to understanding geographic demand, restaurant performance, customer spending and delivery operations.

The project highlights how analytical tools can transform transactional data into actionable insights that support operational and strategic decision-making.

---

## Project Attribution

Developed as part of the GUVI Business Analytics programme and adapted into a professional analytics portfolio project.

The analysis uses a supplied educational dataset and is not affiliated with or commissioned by Zomato.

---

## Author

**Vishnu Narayanan Girishbabu**

Business Analytics | Data Analytics | Operations & Supply Chain Management

[LinkedIn](https://www.linkedin.com/in/vishnu-narayanan-girishbabu-755905194/) | [GitHub](https://github.com/vishnungirish)
