# Sales Insights - Data Analysis using Tableau and SQL

**This project provides sales insights for an India-based hardware company, utilizing Tableau and SQL for comprehensive data analysis.**

For more details, refer to the project documentation and data models included in this repository.

### About Project

- Performed sales insights analysis for an India-based hardware company.

- Developed ETL mappings using SQL to extract data from unstructured sources and transformed it to a staging area for data cleaning and star schema data modeling in Tableau.

- Developed a Tableau dashboard to perform analysis, producing quantitative visualizations to draw valuable insights based on different parameters affecting company performance year-over-year and provided business solutions.

## Technologies Used

* Advance Excel
* MySQL | SQL Server
* Tableau | Power BI
* Statistics

## Project Standards and Certifications

- Data Visualization with Tableau - Simplilearn
- Databases and SQL for Data Science with Python - IBM
- Statistics for Data Science with Python - IBM
- Data Visualization with Advanced Excel - PWC

## Project - India based Hardware company Sales Insights - Data Analysis performed on Tableau and SQL
  
### Tableau Dashboard Link

[View Live Dashboard](https://public.tableau.com/views/SalesInsights-DataAnalysisProject/Dashboard-RevenueAnalysis?:language=en-US&:display_count=n&:origin=viz_share_link)

### Problem Statements

The Sales Director requires visibility into the performance of the company across various Indian states to inform discount strategies and regional focus.

- Q1. Revenue breakdown by cities.
- Q2. Revenue breakdown by years and months.
- Q3. Top 5 customers by revenue and sales quantity.
- Q4. Top 5 Products by revenue.
- Q5. Net Profit and Profit Margin by Market.

### Approach - Project Planning and Aims Grid
  
#### 1. Purpose: What? Why? What do we want to achieve?
To unlock sales insights that were previously unavailable to the sales team for decision support and automate them to reduce manual time spent in data gathering.

#### 2. Stakeholders: Who will be involved?
- Sales Director
- I.T. Team
- Customer Service Team
- Data and Analytics Team

#### 3. End Result: What do we want to achieve?
An automated dashboard providing quick and latest sales insights in order to support data-driven decision making.

#### 4. Success Criteria: What will be our success criteria?
- Dashboards uncovering sales order insights with the latest data available.
- Sales team able to take better decisions and prove 10% cost savings of total spend.
- Sales analysts stop data gathering manually in order to save 20% of their business time and reinvest it in value-added activity.

### Data Analysis - Approach

The project follows a structured pipeline: Data Discovery -> Data Cleaning/ETL -> Data Modeling -> Dashboard Building -> Insights Generation.

### Setup Process
  
Step 1: Download the database files: db_dump.sql or db_dump.xlsx.

Step 2: Import the data into MySQL and perform ETL (Extract, Transform, Load) as required.

Step 3: Use Tableau Public or Tableau Desktop to perform the Data Analysis.
  
Step 4: Connect Tableau with the MySQL database or Excel source.
  
Step 5: Save the analysis file as .twb or .twbx.

## Data Analysis Using SQL
  
1. Show all customer records:
    `SELECT * FROM customers;`

2. Show total number of customers:
    `SELECT count(*) FROM customers;`

3. Show transactions for Chennai market (market code for Chennai is Mark001):
    `SELECT * FROM transactions where market_code='Mark001';`

4. Show distinct product codes that were sold in Chennai:
    `SELECT distinct product_code FROM transactions where market_code='Mark001';`

5. Show transactions where currency is US dollars:
    `SELECT * from transactions where currency="USD"`

6. Show transactions in 2020 joined by date table:
    `SELECT transactions.*, date.* FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020;`

7. Show total revenue in year 2020:
    `SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and transactions.currency="INR\r" or transactions.currency="USD\r";`
	
8. Show total revenue in year 2020, January Month:
    `SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and date.month_name="January" and (transactions.currency="INR\r" or transactions.currency="USD\r");`

9. Show total revenue in year 2020 in Chennai:
    `SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and transactions.market_code="Mark001";`

## Data Analysis Using Tableau 
  
### Tableau Public Dashboards: Revenue and Profit Analysis

#### Star Schema Design
The data model utilizes a star schema for optimized query performance and clear visualization structure, connecting fact tables with dimension tables for customers, products, and markets.

#### Revenue Analysis Dashboard
The dashboard provides a comprehensive view of revenue trends, allowing users to filter by region and time period to identify growth opportunities.

#### Profit Analysis Dashboard
This view focuses on bottom-line performance, highlighting profit margins across different market segments and identifying high-performing product categories.

## Project References

1. Tableau Project Dashboard: Sales Insights - Data Analysis using Tableau
2. MySQL Installation and Configuration Documentation
3. OLTP and OLAP Architectural Comparisons
4. Star Schema: Fact Table and Dimension Table Best Practices

## Related Data Projects

- Spotify Data Analysis using Python
- Statistics for Data Science using Python
- Python Lessons for Data Engineering
- Python Libraries for Data Science

## Maintainer

### Pranav Grover
**Data Analyst**

Results-driven Data Analyst with 3+ years of experience engineering ETL pipelines, building scalable dashboards, and translating large-scale data into actionable insights. Currently pursuing an MS in Business Analytics and AI at the University of Texas at Dallas (Expected May 2026).

- **Email:** pranavg0520@outlook.com
- **LinkedIn:** [linkedin.com/in/pranav-grover-utd](https://www.linkedin.com/in/pranav-grover-utd)
- **Skills:** SQL, Python, R, VBA, Tableau, Power BI, Snowflake

For any queries regarding this project or data analysis implementations, feel free to reach out via LinkedIn or Email.