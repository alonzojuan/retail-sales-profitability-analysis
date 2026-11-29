# Retail Sales & Profitability Analysis

## Project Overview

This project analyzes retail sales and profitability using SQL and Tableau to identify underperforming product categories, geographic markets, and discounting strategies.

Using a dataset of 9,994 retail sales records, the analysis explores revenue, profit margins, regional performance, and the relationship between discounts and profitability.

The objective is to translate data-driven insights into actionable business recommendations that improve profitability and support strategic decision-making.

## Business Objectives

- Evaluate overall sales performance and profitability.
- Identify underperforming product categories and subcategories.
- Analyze geographic differences in revenue and profit margins.
- Investigate the relationship between discounting strategies and profitability.
- Identify opportunities to improve profitability through data-driven recommendations.

## Dataset

The analysis uses the Sample Superstore dataset, publicly available on Kaggle under a CC0 Public Domain license.

- **Total records:** 9,994
- **Total columns:** 13
- **Data format:** CSV
- **Geographic coverage:** United States
- **Product categories:** Furniture, Office Supplies, and Technology

The dataset includes sales, profit, quantity, discounts, customer segments, product categories, and geographic information.

**Source:** [Sample Superstore Dataset - Kaggle](https://www.kaggle.com/datasets/bravehart101/sample-supermarket-dataset)

### Data Limitations

- No unique order identifiers.
- No transaction dates for time-series analysis.
- No detailed breakdown of operating or distribution costs.
- Historical relationships between discounts and profitability do not establish causation.

## Tools & Skills

| Tool | Application |
|---|---|
| SQL (SQLite) | Data aggregation, filtering, and profitability analysis |
| Python (Pandas) | Data loading, validation, and database integration |
| Google Colab | Development and execution environment |
| Tableau Public | Interactive dashboards and data visualization |
| GitHub | Project documentation and version control |

### Analytical Skills

- Exploratory data analysis (EDA)
- KPI development and performance measurement
- Profitability and discount analysis
- Geographic and customer segment analysis
- Root cause investigation
- Data-driven business recommendations

## Analytical Process

### 1. Data Preparation and Validation
- Imported the CSV dataset using Python and Pandas.
- Loaded the data into a SQLite database.
- Validated record counts, revenue, profit, and profit margins.

### 2. Exploratory Data Analysis
- Calculated company-wide performance metrics using SQL.
- Evaluated profitability across product categories, subcategories, regions, states, and customer segments.
- Identified underperforming markets and products.

### 3. Root Cause Investigation
- Investigated Texas as the largest loss-generating state.
- Compared discount levels and profit margins across geographic markets.
- Examined profitability at different discount levels for Tables, Binders, and Appliances.

### 4. Data Visualization
- Developed an interactive Tableau dashboard to communicate business performance.
- Incorporated KPI cards, geographic maps, and profitability visualizations.
- Enabled geographic filtering for interactive analysis.

### 5. Business Recommendations
- Identified opportunities to improve profitability.
- Developed recommendations supported by historical data and acknowledged analytical limitations.

## Key Findings

### 1. Overall Business Performance

| KPI | Value |
|---|---:|
| Total Revenue | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Profit Margin | 12.47% |
| Total Sales Records | 9,994 |

### 2. Product Profitability

- Technology generated the highest total profit of approximately $145,455.
- Furniture accounted for 32.30% of total revenue but only 6.44% of total profit.
- Tables generated losses of $17,725.48, making them the least profitable product subcategory nationwide.

### 3. Geographic Performance

- The West region achieved the highest profit margin at 14.94%, while the Central region recorded the lowest at 7.92%.
- Texas generated the largest net loss of $25,729.36.
- Office Supplies was the largest contributor to Texas's losses, recording a negative profit margin of 41.77%.

### 4. Discount and Profitability Analysis

- Texas recorded substantially higher average discounts across all three product categories compared to the rest of the company.
- Binders and Appliances generated combined losses of $20,852.29 in Texas, with average discounts of 80%.
- Nationwide, discounts of 70–80% on Binders and Appliances generated combined losses of $47,140.14.
- Both subcategories remained profitable at observed discount levels of 0–20%.
- Binders recorded their highest total sales volume at a 20% discount while maintaining a 34.43% profit margin.

These findings suggest that aggressive discounting is a potential contributor to profitability challenges across multiple geographic markets.

## Business Recommendations

### 1. Optimize Discount Strategies
- Review discount policies of 70–80% for Binders and Appliances.
- Pilot lower discounts of 0–20% to evaluate their impact on profitability and customer demand.

### 2. Prioritize Underperforming Markets
- Prioritize Texas and Illinois for discount policy reviews.
- Benchmark pricing strategies against profitable markets such as California.

### 3. Improve Furniture Profitability
- Review pricing and discount strategies for Tables and Bookcases.
- Evaluate product-level costs and margins before making pricing adjustments.

### 4. Monitor Business Performance
- Track revenue, total profit, profit margins, and units sold following pricing adjustments.
- Establish category-specific profitability targets.
- Use controlled pricing experiments to evaluate the effectiveness of discount adjustments.

The proposed recommendations aim to improve profitability while maintaining customer demand and competitive pricing.

## Interactive Tableau Dashboard

An interactive Tableau dashboard was developed to visualize key performance indicators, product profitability, geographic performance, and discounting trends.

### Dashboard Features

- Revenue, profit, profit margin, and sales record KPIs.
- Profitability by product category and subcategory.
- Interactive state-level profitability map.
- Discount and profit margin analysis for Tables.
- Profit margin comparison across customer segments.
- Geographic filtering for interactive exploration.

**[View Interactive Tableau Dashboard](https://public.tableau.com/views/RetailSalesProfitabilityAnalysis_17958018314730/RetailSalesProfitabilityAnalysis)**

### Dashboard Preview

![Retail Sales & Profitability Dashboard](dashboard.png)
