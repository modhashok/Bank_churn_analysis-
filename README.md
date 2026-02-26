# Bank Customer Financial Behavior & Risk Intelligence

### Advanced SQL-Based Banking Analytics Project

## Executive Summary

This project delivers a structured financial and behavioral analysis of retail banking customers using **Microsoft SQL Server**. The objective is to transform raw customer-level credit data into actionable business intelligence that supports risk management, customer segmentation, and strategic decision-making.

Rather than limiting the scope to churn identification, this analysis focuses on broader financial performance indicators including credit utilization patterns, income-based segmentation, loyalty measurement, and high-value customer identification.

The outcome demonstrates how SQL can be leveraged not just for querying data, but for building a comprehensive financial insight framework.



## Business Context

Retail banks operate in a highly competitive environment where:

* Customer acquisition costs are significantly higher than retention costs
* Credit risk must be continuously monitored
* High-value clients must be nurtured
* Dormant or high-risk accounts must be detected early

Banks collect structured customer data, but without analytical processing, the data lacks strategic value.

This project addresses that gap by designing SQL-driven analytics that translate transactional and demographic data into business intelligence.



## Analytical Objectives

The project was designed around five core objectives:

1. **Customer Portfolio Overview**
   Establish baseline KPIs to understand the size, structure, and financial composition of the customer base.

2. **Credit Utilization & Risk Profiling**
   Identify customers with elevated financial risk based on utilization ratios.

3. **Demographic & Income Segmentation**
   Classify customers by age, income, marital status, and card category to enable targeted strategies.

4. **High-Value & VIP Identification**
   Detect financially strong and long-tenured customers for premium engagement.

5. **Financial Behavior Analysis**
   Examine balance patterns, credit limits, and dependency metrics to assess overall financial health.


## Technical Environment

* **Database System:** Microsoft SQL Server
* **Primary Table:** `bank_churn_data`
* **Query Language:** T-SQL
* **Methodology:** Aggregation, segmentation, derived metrics, ranking logic



## Core KPIs Developed

The analysis begins with executive-level performance indicators:

* Total Customer Count
* Average Credit Utilization Ratio
* Average Credit Limit
* Average Customer Age

These metrics provide a structural understanding of the portfolio before deep-dive segmentation begins.


## Advanced Segmentation Analysis

### 1. Card Category Distribution

Evaluates product-tier distribution across the customer base.
Business implication: Identifies concentration of premium vs. standard card holders.

### 2. Income-Based Financial Strength

Average balance grouped by income bracket reveals purchasing power and investment potential.

### 3. Age Group Segmentation

Customers classified into strategic age brackets:

* 18–25
* 26–35
* 36–45
* 46–55
* 56+

This supports lifecycle-based financial product design.

### 4. Marital Status Analysis

Provides insight into spending behavior and potential financial commitments.


## Credit Risk Intelligence Framework

A structured **Risk Classification Model** was implemented using utilization ratios:

* **High Risk:** Utilization > 80%
* **Moderate Risk:** 50–80%
* **Low Risk:** Below 50%

This enables:

* Early intervention strategies
* Credit exposure monitoring
* Financial distress detection

Additionally, the project identifies:

* Top 10 highest credit utilization customers
* Customers with high credit limits but low balance usage
* Long-tenure customers (loyalty-based segmentation)


## Business Value Delivered

This project supports strategic banking decisions in the following areas:

### Risk Management

Proactively identifies over-leveraged customers before potential default.

### Revenue Optimization

Recognizes underutilized high-credit customers suitable for upselling.

### Customer Retention

Highlights long-term customers for loyalty rewards and retention programs.

### Strategic Marketing

Enables demographic and income-targeted campaigns.

### Portfolio Optimization

Provides executive-level visibility into credit exposure distribution.


## SQL Techniques Demonstrated

This project showcases strong command of:

* Aggregate functions (COUNT, AVG, ROUND)
* Conditional logic (CASE statements)
* Grouped segmentation (GROUP BY)
* Ranking & filtering (TOP, ORDER BY)
* Derived metric calculations
* Risk classification logic

The implementation emphasizes clarity, efficiency, and business alignment rather than purely academic querying.


## Scalability & Automation Potential

This analytical framework can be extended by:

* Integrating live banking transaction feeds
* Creating stored procedures for automated KPI refresh
* Connecting to Power BI or Tableau dashboards
* Incorporating predictive modeling (churn forecasting, default prediction)
* Building a real-time credit risk monitoring pipeline

With real-time data integration, this model can evolve into a dynamic financial intelligence system.


## Key Takeaways

This project demonstrates:

* Strong financial domain understanding
* Business-driven analytical thinking
* Advanced SQL competency
* Ability to convert raw data into strategic insights

It reflects a data analyst mindset that bridges technical capability with financial decision-making impact.


## Author

Ashok Modh
Canada

