
# Superstore Retail Sales & Operational Performance Analysis

## Project Overview

This end-to-end business analytics project evaluates the financial, commercial and operational performance of a retail business to identify profitability drivers, operational risks and opportunities for business improvement.

The project demonstrates both technical data analytics capabilities and business analysis competencies, from data inspection and transformation to stakeholder reporting and actionable recommendations.

## Business Objectives

- Evaluate overall revenue, profit and profitability.
- Identify regional sales performance differences.
- Assess product category and subcategory profitability.
- Investigate the relationship between discounts and profitability.
- Identify sales trends and demand patterns.
- Evaluate shipping efficiency and customer shipping preferences.
- Assess order return patterns.
- Develop evidence-based business recommendations.

## Dataset

The analysis uses the Superstore sample retail dataset.

- Total transactional records: 10,194
- Unique orders: 5,111
- Data granularity: Order-line level
- Product categories: 3
- Geographical regions: 4

### Data Tables

- Orders
- Returns
- People

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data inspection, validation and cleaning |
| Power Query | Data transformation and integration |
| Power BI | Interactive dashboards and business intelligence |
| DAX | KPI calculations and analytical measures |
| Microsoft Word | Business reporting and documentation |
| GitHub | Portfolio publication and version control |

## Project Methodology

### 1. Data Inspection and Validation

- Assessed dataset structure and granularity.
- Validated unique record identifiers.
- Investigated missing values and duplicate records.
- Evaluated customer and product identifier consistency.
- Identified invalid transaction values.
- Investigated negative-profit transactions.
- Validated order and shipping dates.
- Documented records requiring further investigation.

### 2. Data Cleaning and Transformation

- Standardised text fields.
- Removed unnecessary whitespace.
- Assigned appropriate data types.
- Integrated Orders, Returns and People tables.
- Created shipping duration calculations.
- Validated transformed data.

### 3. KPI Development and Data Analysis

Developed analytical measures to evaluate financial and operational performance while accounting for the order-line granularity of the dataset.

### 4. Dashboard Development

Created two interactive Power BI dashboards:

- Executive Overview
- Operational Performance

Implemented interactive slicers and conducted quality assurance checks to validate metric consistency and dashboard functionality.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Revenue | $2.33M |
| Total Profit | $292.30K |
| Overall Profit Margin | Approximately 12.55% |
| Total Unique Orders | 5,111 |
| Average Shipping Duration | 3.6 days |
| Returned Orders | 296 |
| Order Return Rate | 5.79% |

## Executive Overview Dashboard

The Executive Overview dashboard provides insights into:

- Revenue and profitability
- Regional sales performance
- Product category profitability
- Subcategory performance
- Sales trends
- Discount and profitability relationships

![Executive Overview](Screenshots/Executive_Overview.png)

## Operational Performance Dashboard

The Operational Performance dashboard evaluates:

- Order volume
- Shipping lead times
- Shipping mode utilisation
- Regional shipping performance
- Order return rates
- Return trends

![Operational Performance](Screenshots/Operational_Performance.png)

## Key Business Insights

### Financial and Commercial Performance

- West generated the highest revenue, while South generated the lowest.
- Technology recorded the highest total profit among product categories.
- Furniture recorded the lowest category profit.
- Copiers were the most profitable subcategory.
- Machines recorded the lowest subcategory profit.
- Q4 2025 recorded the highest quarterly sales.
- Q1 2024 recorded the lowest quarterly sales.
- Discounts demonstrated a generally negative association with profitability, although the relationship varied across product subcategories.

### Operational Performance

- Standard Class was the most frequently used shipping mode.
- Same Day was the least frequently used shipping mode.
- Central recorded the longest average shipping duration.
- West recorded the shortest average shipping duration.
- Technology was associated with the highest order return rate.
- Office Supplies was associated with the lowest order return rate.
- 2025 recorded the highest annual order return rate.

### Cross-Functional Insights

Technology generated the highest total profit but was also associated with the highest order return rate, highlighting the importance of evaluating operational risks alongside financial performance.

West demonstrated both strong revenue performance and shorter shipping lead times, presenting an opportunity to investigate potentially replicable business practices.

These observations identify areas for further investigation rather than establish causal relationships.

## Business Recommendations

| Priority | Recommendation |
|---|---|
| High | Review discount strategies and promotional profitability |
| High | Investigate Furniture and Machines profitability |
| High | Investigate returned orders containing Technology products |
| Medium | Review Standard Class fulfilment processes |
| Medium | Investigate Central region shipping performance |
| Medium | Evaluate regional growth opportunities in South |
| Medium | Assess investment opportunities in profitable product segments |
| Medium | Validate seasonal demand patterns |
| Ongoing | Establish performance targets and monitor business KPIs |

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Inconsistent product identifiers and names | Flagged affected records for investigation |
| Multiple product lines per order | Used distinct order counts |
| DAX shipping duration errors | Restructured the calculation using order and shipping dates |
| Unexpected KPI values | Investigated unintended filter selections |
| Return rate inconsistencies | Reconciled returned orders against total unique orders |
| Missing return reasons | Documented analytical limitations |
| Multiple data sources | Integrated tables using Power Query joins |

## Analytical Limitations

- Product identifier inconsistencies may affect product-level reporting.
- Returns are recorded at order level rather than individual product level.
- Return reasons are unavailable.
- Actual delivery dates are unavailable.
- Shipping performance targets are unavailable.
- Business performance benchmarks are unavailable.
- Observed relationships do not establish causation.
- Some reported metrics are rounded.

## Skills Demonstrated

- Business analysis
- Data analysis
- Data quality assessment
- Data cleaning and transformation
- Data integration
- DAX and KPI development
- Financial and commercial analysis
- Operational performance analysis
- Business intelligence
- Dashboard quality assurance
- Data storytelling
- Stakeholder reporting
- Analytical problem-solving
- Business recommendations
- Technical documentation

## Future Enhancements

- SQL-based data analysis and reconciliation
- Customer segmentation
- Detailed discount threshold analysis
- Sales forecasting
- Product-level return analysis
- Customer retention analysis

## Conclusion

This project demonstrates the ability to transform raw retail data into meaningful business insights and actionable recommendations.

The analysis combines technical data preparation, interactive visualisation and commercial understanding to support evidence-based business decision-making.

## Author

Joy Sharon Mwende Kibaara

Business & Data Analytics Portfolio

December 2026
