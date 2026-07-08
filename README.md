# Regional Sales Performance Dashboard

## Overview
This project presents an interactive Power BI dashboard developed to analyze regional sales performance, profitability, sales targets, product returns, and operational efficiency.
The dashboard transforms raw business data into actionable insights, enabling management to monitor KPIs, evaluate regional performance, and make data-driven decisions.

## Business Problem

The organization manages sales across multiple regions and product categories, including Furniture, Office Supplies, and Technology. Although transactional data is available, reporting was fragmented across spreadsheets, making it difficult to answer critical business questions such as:

- Is the business growing compared to previous years?
- Are sales targets being achieved?
- Which regions and managers are performing well?
- Which product categories require attention?
- Are product returns increasing?
- Are delivery delays affecting customer satisfaction?

The objective was to replace manual reporting with an interactive Power BI dashboard that provides actionable business insights.

---

## Dataset

The dashboard is built using four datasets.

### Orders

Contains transactional sales information including:

- Order ID
- Order Date
- Ship Date
- Customer Details
- Region
- Product Category
- Product Name
- Sales
- Profit
- Quantity
- Discount

### Returns

Contains returned orders used to analyze:

- Returned orders
- Return trends
- Category-wise returns

### People

Maps Regional Managers to their respective regions for manager-wise performance analysis.

### Targets

Contains yearly sales targets for different product categories, enabling comparison between actual and target sales.

---

## Dashboard Pages

### Page 1 – Sales & Target Overview

Provides an executive summary of business performance including:

- Total Sales
- Total Profit
- Sales Growth (Year-over-Year)
- Profit Growth (Year-over-Year)
- Sales vs Target
- Regional Performance
- Monthly Sales Trend
- Category-wise Performance

### Page 2 – Returns & Delivery Analysis

Focuses on operational performance through:

- Total Returned Orders
- Returns by Category
- Average Delivery Delay
- Regional Manager Performance
- Product Return Analysis

---

## Key Business Insights

The dashboard helps management:

- Monitor overall business performance
- Compare current and previous year performance
- Evaluate regional sales
- Measure target achievement
- Analyze manager performance
- Identify underperforming categories
- Monitor product returns
- Analyze delivery delays
- Identify business risks requiring immediate action

---

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modeling
- Interactive Visualizations

---

## Repository Contents

```
sql-powerbi-sales/
│── Krishna_vamshi_DA_Assignment.pbix
└── README.md
```

---

## Dashboard File

The complete interactive dashboard is available in:

`Krishna_vamshi_DA_Assignment.pbix`

Open the file using **Microsoft Power BI Desktop**.

---

## Future Enhancements

- Publish dashboard to Power BI Service
- Add drill-through reports
- Implement Row-Level Security (RLS)
- Add forecasting and predictive analytics
- Automate data refresh

---

## Author

**Krishna Vamshi**
