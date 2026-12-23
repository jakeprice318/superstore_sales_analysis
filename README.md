# Superstore Sales Analysis

##  Project Overview
This project analyses retail sales data from a Superstore dataset to uncover trends in revenue, profit and product performance.

The goal was to simulate a real-world business scenario by:
- Cleaning raw data in Excel
- Performing analysis using SQL
- Building an executive dashboard in Tableau

---

##  Tools Used
- Excel (Data Cleaning & Transformation)
- MySQL (Data Analysis & Aggregations)
- Tableau Public (Dashboard & Visualisation)

---

##  Data Cleaning (Excel)
Key cleaning steps:
- Converted date columns to proper date format
- Extracted Year, Month, and Quarter
- Removed duplicates
- Standardised currency and percentage formats
- Checked for null values

Cleaned dataset saved as:
`cleaned_data/superstore_clean.csv`

---

##  SQL Analysis
Key business queries included:
- Total Sales & Total Profit
- Sales by Year
- Top Cities by Profit
- Top Subcategories by Profit

SQL file available here:
`sql_queries/superstore_analysis.sql`

---

##  Tableau Dashboard
The dashboard provides:
- KPI overview (Total Sales, Profit, Orders)
- Monthly sales trend
- Profit by subcategory
- Top performing cities

Dashboard file:
`tableau_dashboard/Superstore Dashboard.twbx`

Preview:

![Dashboard Screenshot](screenshots/Dashboard.png)

---

## Key Insights

- **Sales recovered strongly after an initial decline.** Total sales fell from $481,763.83 in 2014 to $464,426.18 in 2015, before increasing to $601,265.55 in 2016 and $724,994.51 in 2017. Overall, sales increased by approximately 50.5% between 2014 and 2017.

- **Profitability was concentrated in a small number of cities.** New York City generated the highest total profit at $61,624.13, more than double the profit recorded in Los Angeles ($29,807.11) and Seattle ($28,869.03). This highlights the importance of key geographical markets to overall profitability.

- **Copiers generated the highest profit despite lower sales than Phones.** Copiers produced $55,617.90 in profit from $149,528.01 in sales, compared with Phones, which generated $44,448.40 in profit from $329,753.14 in sales. This suggests that higher sales revenue does not necessarily translate into higher profit.

- **Product performance varied considerably across subcategories.** Copiers, Phones and Accessories were the three strongest profit generators among the results shown, while Paper and Binders generated lower total profits. This could help inform decisions around product mix and profitability analysis.

---

##  What This Project Demonstrates
- End-to-end data workflow (Excel → SQL → Tableau)
- Data cleaning and transformation skills
- SQL aggregation and grouping
- Dashboard design and storytelling
