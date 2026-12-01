# Maven Fuzzy Factory – Advanced Python Data Analysis

## Project Overview

An end-to-end e-commerce analytics project focused on transforming raw business data into actionable insights using Python.

This project analyzes the operational and commercial performance of Maven Fuzzy Factory, an e-commerce business, to understand customer purchasing behavior, marketing effectiveness, website engagement, 

product profitability, revenue trends, and refund performance.

Using Python and advanced data analysis techniques, the project investigates critical business questions and identifies opportunities to improve customer acquisition, conversion rates, retention, and overall business performance.

**Primary Objective:** Build a data-driven understanding of e-commerce performance by combining exploratory data analysis, customer analytics, marketing analysis, financial analysis, and business intelligence techniques.

---

## Business Problem Statement

Maven Fuzzy Factory needs to understand how effectively its website attracts visitors, converts them into customers, generates revenue, and retains existing customers.

The business also needs to identify:

- Which marketing channels generate the highest revenue?
- Which devices and landing pages deliver better conversion rates?
- Which products contribute the most revenue and gross profit?
- How effectively does the business retain existing customers?
- Where do visitors experience potential friction in the purchasing journey?
- Which products and periods demonstrate higher refund activity?
- How can customer purchasing behavior be used to improve revenue?

The objective is to answer these questions through structured Python analysis and provide actionable recommendations to support business decisions.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data analysis and business logic |
| Pandas | Data manipulation, cleaning and aggregation |
| NumPy | Numerical operations and customer segmentation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Development and execution environment |
| SQL Server | Relational data analysis in the broader project |
| Power BI | Business intelligence and dashboard reporting |

---

## Dataset Description

The analysis uses six interconnected datasets from the Maven Fuzzy Factory e-commerce database.

| Dataset | Business Purpose |
|---|---|
| `orders.csv` | Order transactions, revenue, COGS and profitability |
| `order_items.csv` | Individual products purchased within orders |
| `order_item_refunds.csv` | Refund transactions and refund amounts |
| `products.csv` | Product information and product-level analysis |
| `website_sessions.csv` | Website traffic, marketing channels, campaigns and devices |
| `website_pageviews.csv` | Website browsing activity and page-level engagement |

### Data Relationships

- Orders → Website Sessions
- Order Items → Orders
- Order Item Refunds → Order Items
- Website Pageviews → Website Sessions
- Order Items → Products

These relationships enable integrated analysis across marketing, website engagement, customers, orders, products and refunds.

---

## Project Workflow

### 1. Data Loading and Preparation

- Imported six business datasets into Google Colab using Pandas.
- Inspected dataset dimensions, column names and data types.
- Converted transaction timestamps into appropriate datetime formats.
- Prepared datasets for exploratory and advanced business analysis.

### 2. Data Quality Assessment and Validation

Performed structured data-quality checks to assess dataset reliability.

Key validation activities:

- Missing-value identification.
- Duplicate record detection.
- Primary-key uniqueness validation.
- Financial-value validation.
- Referential integrity checks across related datasets.
- Final dataset validation and business KPI preparation.

### 3. Exploratory Data Analysis (EDA)

Conducted comprehensive exploratory analysis across the six datasets.

**Orders Analysis**
- Order and revenue distribution.
- Financial outlier detection using the IQR method.
- Revenue, COGS and gross-profit correlation.
- Monthly order and revenue trends.
- Average Order Value (AOV).
- Month-over-month revenue growth.

**Order Items Analysis**
- Product-level sales performance.
- Item revenue and cost analysis.
- Product purchasing patterns.
- Product contribution analysis.

**Refund Analysis**
- Refund transaction distribution.
- Refund amount analysis.
- Product-level refund performance.
- Refund trends and patterns.

**Product Analysis**
- Product-level revenue and profitability.
- Product sales contribution.
- Gross-profit and gross-margin analysis.

**Website Sessions Analysis**
- Website traffic performance.
- Marketing channel analysis.
- Campaign-level traffic.
- Device-based traffic analysis.
- Referral-source performance.
- New and repeat session behavior.

**Website Pageviews Analysis**
- Overall website engagement.
- Page-level traffic performance.
- Monthly pageview trends.
- Session browsing depth.
- Pageview distribution.

### 4. Advanced Python Business Analysis

Applied advanced analytical techniques to answer business-critical questions.

| Analysis | Business Objective |
|---|---|
| Monthly Revenue Trend | Identify revenue growth patterns and fluctuations using a moving average |
| Marketing Channel Performance | Evaluate revenue contribution and conversion efficiency |
| Device-Wise Analysis | Compare desktop and mobile revenue and conversion |
| Landing Page Analysis | Identify high- and low-performing landing pages |
| Customer Cohort Retention | Understand repeat purchasing behavior across customer cohorts |
| Product Profitability | Identify products contributing the highest gross profit and margins |
| Refund Risk Analysis | Identify products with elevated refund rates |
| Customer Purchasing Behavior | Compare one-time and repeat customer performance |
| Time Between Purchases | Understand the average interval between first and second purchases |
| Traffic vs Revenue | Evaluate the relationship between website sessions and revenue |
| Monthly Growth Analysis | Calculate month-over-month order and revenue growth |
| Pareto Analysis | Understand revenue concentration across products |
| Monthly Refund Analysis | Monitor refund amounts and item refund rates |
| Conversion Funnel Analysis | Identify potential drop-offs across website page stages |
| Customer Revenue Segmentation | Compare customer groups based on purchasing frequency and revenue |

### 5. Data Visualization

Created business-focused visualizations using Matplotlib and Seaborn.

Key visualizations include:

- Monthly revenue and gross-profit trends.
- Marketing channel revenue comparisons.
- Device-wise conversion performance.
- Landing-page conversion analysis.
- Customer cohort retention heatmaps.
- Product profitability comparisons.
- Product refund-rate analysis.
- Website conversion funnel.
- Customer revenue segmentation.
- Pareto revenue contribution analysis.
- Monthly refund trends.

### 6. Final Data Validation

Performed additional validation before preparing business recommendations.

- Consolidated row counts, missing values and duplicate checks.
- Validated relationships between parent and child datasets.
- Prepared Python financial KPI baselines for SQL–Python comparison.
- Consolidated key business KPIs covering revenue, orders, customers, traffic, conversion and refunds.

---

## Key Business Insights

### 1. Marketing Channel Performance

- Google Search non-brand generated **18,822 orders** and approximately **$1.12 million in revenue**.
- Bing Search brand recorded the highest attributed campaign conversion rate of **8.86%**.
- Socialbook pilot recorded a conversion rate of only **1.08%**.
- Unattributed traffic generated approximately **$371,433 in revenue**.

**Recommendation:** Improve marketing attribution, investigate underperforming campaigns and evaluate acquisition effectiveness using ROAS and customer acquisition cost when advertising expenditure data 

becomes available.

### 2. Device Performance

- Desktop generated **27,805 orders** with an **8.50% conversion rate**.
- Mobile generated **4,508 orders** with a **3.09% conversion rate**.
- Desktop contributed approximately **$1.666 million in revenue**.
- Mobile contributed approximately **$273,000 in revenue**.

**Recommendation:** Investigate mobile checkout abandonment, improve mobile usability and conduct device-specific A/B testing.

### 3. Landing Page Performance

- `/lander-5` achieved the highest conversion rate at **10.17%**.
- `/lander-3` recorded the lowest conversion rate at **3.39%**.
- `/lander-2` generated approximately **$594,763 in revenue**.

**Recommendation:** Analyze landing-page design, user experience and traffic sources to identify opportunities to improve conversion performance.

### 4. Product Profitability

- Original Mr Fuzzy generated approximately **$1.21 million in revenue** and **$738,393 in gross profit**.
- Forever Love Bear generated approximately **$347,702 in revenue**.
- Birthday Sugar Panda generated approximately **$229,260 in revenue**.
- Birthday Sugar Panda recorded the highest product-level refund rate at **6.04%**.

**Recommendation:** Protect high-performing products, investigate elevated refund rates and monitor revenue, gross profit and refund performance together.

### 5. Customer Retention

- The business acquired **31,105 one-time customers**.
- Only **591 customers** made repeat purchases.
- Repeat customers generated approximately **$74,356 in revenue**.
- Average revenue per repeat customer was **$125.81**, compared with **$59.93** for one-time customers.
- The average time between the first and second purchase was approximately **35.16 days**.

**Recommendation:** Develop targeted customer re-engagement campaigns, personalized recommendations and retention strategies to encourage repeat purchases.

### 6. Website Conversion Funnel

- Total website sessions: **472,871**.
- Product detail page sessions: **210,214**.
- Cart page sessions: **94,953**.
- Purchase page sessions: **32,313**.
- The largest observed page-presence drop was between product detail and cart stages, at approximately **54.83%**.

**Recommendation:** Investigate product-page engagement, add-to-cart usability and checkout friction.

*Methodology note: These figures represent distinct sessions containing each page type. They are not a fully validated chronological funnel.*

### 7. Refund Performance

- Total refund transactions: **1,731**.
- Total refund amount: approximately **$85,338.69**.
- Birthday Sugar Panda recorded the highest product-level refund rate at **6.04%**.
- September 2014 demonstrated a noticeable increase in refund activity, with approximately **$11,700 in refunds**.

**Recommendation:** Investigate refund patterns at product and transaction levels, review customer feedback and monitor refund performance monthly.

---

## Business Recommendations

Based on the analysis, the following business actions are recommended:

1. **Marketing Optimization:** Allocate marketing resources based on revenue contribution and conversion efficiency.
2. **Mobile Conversion Improvement:** Investigate mobile-specific usability and checkout issues.
3. **Landing Page Optimization:** Use A/B testing to improve underperforming landing pages.
4. **Product Performance Management:** Prioritize high-profit products and investigate products with elevated refund rates.
5. **Customer Retention:** Develop targeted campaigns to convert one-time buyers into repeat customers.
6. **Website Experience:** Investigate potential friction in the transition from product browsing to cart activity.
7. **Refund Management:** Monitor product-level and monthly refund trends to identify potential operational issues.

---

## Key Skills Demonstrated

- Python for Business Analytics
- Data Cleaning and Data Preprocessing
- Exploratory Data Analysis (EDA)
- Pandas and NumPy
- Data Aggregation and Transformation
- Statistical Analysis and Outlier Detection
- Customer Cohort Analysis
- Customer Segmentation
- Marketing Analytics
- Conversion Rate Analysis
- Revenue and Profitability Analysis
- Refund Analysis
- Time-Series Analysis
- Data Visualization
- Data Quality and Referential Integrity Validation
- Business Insights and Data-Driven Recommendations

---

## Project Deliverable

**Python Analysis Notebook:** `Maven_Fuzzy_Factory_Python_Analysis.ipynb`

The notebook contains the complete Python workflow, including data preparation, exploratory analysis, advanced business analysis, visualizations, validation and business recommendations.

---

## Conclusion

This project demonstrates how Python can be used to transform raw e-commerce data into meaningful business intelligence.

By integrating marketing analytics, customer behavior, product profitability, website engagement and refund analysis, the project identifies actionable opportunities to improve acquisition efficiency,

increase conversion rates, strengthen customer retention and monitor financial performance.

The analysis demonstrates an end-to-end analytical approach: understanding business problems, preparing data, investigating patterns, validating results and translating findings into actionable business recommendations.

**The ultimate goal is not just to analyze data, but to help businesses make better decisions using data.**
