# Supermarket Sales Analysis | Python & Power BI

## 1. Project Overview

This project focuses on analyzing supermarket sales data to evaluate business performance, understand customer purchasing behavior, and identify actionable business insights.

The project follows an end-to-end data analysis workflow, using Python for data exploration and statistical analysis, and Power BI for interactive data visualization and business intelligence reporting.




## 2. Dataset Description
**Source:** [Google Drive – Data Cleaning 3](https://drive.google.com/drive/folders/1i89UDyGHrTsuUEV9V_LJdo02KVxyDho1)
The dataset contains 1,000 transactions collected across three supermarket branches over a three-month period (January–March 2019).

It includes 17 columns covering:

- Branch and product information.
- Customer demographics and purchasing behavior.
- Sales, quantities, and financial variables.
- Payment methods and customer ratings.
- Transaction dates and times.

## 3. Business Objectives

The main objectives of this analysis are to:

- Evaluate sales performance across branches and product lines.
- Understand customer purchasing behavior.
- Analyze payment method preferences.
- Identify daily, hourly, and monthly sales trends.
- Evaluate customer satisfaction.
- Examine financial variables and profitability.
- Generate actionable insights to support data-driven decision-making.

## 4. Key Performance Indicators (KPIs)

Five KPIs were selected to evaluate overall business performance:

| KPI                       | Formula                            |
| ------------------------- | ---------------------------------- |
| Total Revenue             | SUM(Total)                         |
| Total Transactions        | COUNT(Invoice ID)                  |
| Total Quantity Sold       | SUM(Quantity)                      |
| Average Order Value (AOV) | Total Revenue / Total Transactions |
| Average Rating            | AVERAGE(Rating)                    |

## 5. Tools & Technologies

- **Python:** Data analysis and statistical exploration.
- **Pandas & NumPy:** Data manipulation and numerical analysis.
- **Matplotlib:** Data visualization.
- **Jupyter Notebook:** Exploratory data analysis.
- **Power BI:** Interactive dashboards and business intelligence reporting.
- **DAX:** KPI calculations and analytical measures.
- **Power Query:** Data transformation and preparation.

## 6. Data Analysis Workflow

### 6.1 Python – Exploratory Data Analysis (EDA)

Python was used to perform data exploration and statistical analysis.

Key activities included:

- Data inspection and quality assessment.
- Data cleaning and preparation.
- Descriptive statistical analysis.
- Univariate and bivariate analysis.
- Distribution and skewness analysis.
- Correlation analysis.
- Outlier detection and investigation using the IQR method.
- Data visualization.

### 6.2 Power BI – Interactive Dashboard

An interactive Power BI report was developed, consisting of four main pages:

**1. Sales Performance Overview**

- Overall business performance.
- KPI monitoring.
- Sales comparison across branches and product lines.

**2. Sales Diagnostics Analysis**

- Detailed sales performance analysis.
- Comparison across business dimensions.
- Analysis of customer, product, and payment behavior.

**3. Time Analysis**

- Monthly, daily, and hourly sales trends.
- Revenue, transaction, and quantity analysis.
- Month-over-month performance analysis.

**4. Business Recommendations**

- Three key business recommendations based on analytical findings.
- Actionable strategies for inventory management, product performance, and branch performance.
- Practical suggestions to support business decision-making.

**Interactive Features:**

- Dynamic KPI cards.
- Interactive slicers and filters.
- Custom tooltips.
- Drill-through analysis.


  ## Dashboard Preview

### Sales Performance Overview
![Sales Overview](screenshots/sales-overview.png)

### Sales Diagnostics
![Sales Diagnostics](screenshots/sales-diagnostics.png)

### Time Analysis
![Time Analysis](screenshots/Tooltip-Time-analysis+KPI.png)

### Business Recommendations
![Time Analysis](screenshots/Top-3-Business-Recommendations.png)

## 7. Key Business Insights & Recommendations

### 7.1 Branch Performance

**Key Insights:**

- Branch C generated the highest revenue, while Branch A and Branch B recorded nearly identical revenue.
- Branch C achieved the highest revenue despite selling fewer units than Branch A.
- Branch C also recorded a higher Weighted Average Selling Price and Average Order Value (AOV), indicating differences in product mix and purchasing patterns across branches.

### 7.2 Product Performance

**Key Insights:**

- Food and Beverages generated the highest revenue among all product lines.
- Health and Beauty recorded the lowest revenue.
- Revenue differences between product lines were relatively small.
- Product line performance varied across branches, with each branch performing better in certain product categories.

### 7.3 Customer Behavior

**Key Insights:**

- Normal customers generated slightly higher total revenue than Members.

### 7.4 Payment Behavior

**Key Insights:**

- Ewallet generated the highest revenue among the available payment methods.

### 7.5 Time Analysis

**Key Insights:**

- Revenue declined by 16.40% in February compared with January, then recovered by 12.59% in March.
- Average Order Value continued to decrease across both periods.
- The March revenue recovery was primarily driven by an increase in transaction volume rather than higher spending per transaction.

### 7.6 Top 3 Business Recommendations

Based on the findings of this analysis, the following recommendations are proposed to improve business performance and support better decision-making.

#### 1. Improve Inventory Management and Product Performance

**Recommended Actions:**

- Monitor sales and inventory levels to avoid stock shortages.
- Allocate inventory based on product demand and sales patterns.
- Investigate customer demand, product availability, and pricing in Health and Beauty before considering promotional strategies.

#### 2. Optimize Product and Branch Performance

**Recommended Actions:**

- Identify the best-performing product lines in each branch and investigate the reasons behind their success.
- Analyze product placement, customer demand, and purchasing patterns across branches.
- Share knowledge and best practices between branches.
- Investigate the factors contributing to differences in selling prices and Average Order Value across branches.
- Identify successful practices that could be adapted to improve the performance of other branches.

#### 3. Increase Sales Value and Improve Customer Purchasing Behavior

**Recommended Actions:**

- Investigate the factors behind the February revenue decline and monitor monthly sales trends.
- Track transaction volumes and Average Order Value to better understand changes in revenue.
- Explore cross-selling and product bundling strategies to increase Average Order Value.
- Evaluate the effectiveness of the membership program and identify opportunities to increase purchasing activity among Members.
- Maintain convenient digital payment options and investigate differences in purchasing patterns across payment methods.

## 8. Key Statistical Findings

- Financial variables exhibited positively skewed distributions.
- Nine upper outliers were identified using the IQR method and retained after investigation because no obvious data errors were found.
- Gross Margin Percentage remained constant at 4.76% across all transactions.

## 9. Project Structure

```text
supermarket-sales-analysis/
│
├── README.md
│
├── python-analysis/
│   └── Supermarket Sales Data Analysis – (EDA, Data Cleaning & Statistical Analysis).ipynb
│
├── power-bi-dashboard/
│   └── Supermarket Sales – Interactive Dashboard.pbix
│
└── screenshots/
    ├── Tooltip-Time-analysis.png
    ├── Top-3-Business-Recommendations.png
    ├── sales-diagnostics.png
    └── sales-overview.png

```

## 10. Conclusion

This project demonstrates an end-to-end data analysis workflow, combining Python for exploratory and statistical analysis with Power BI for interactive business intelligence reporting.

By transforming raw sales data into meaningful business insights and recommendations, the project highlights how data analysis can support business performance evaluation and data-driven decision-making.

## 11. Author

**Nacera Benali**

&#x20;Data Analyst&#x20;
