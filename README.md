# E-commerce Sales Funnel Analysis (SQL)

This repository contains a series of SQL queries written in **Google BigQuery** to analyze user behavior, conversion rates, traffic channels, and revenue metrics over a 30-day period.

#Project Structure

* `01_funnel_stages.sql` — Counts unique users at each stage of the sales funnel (from page view to purchase);
* `02_conversion_rates.sql` — Calculates step-by-step conversion rates and the overall funnel conversion rate;
* `03_funnel_by_source.sql` — Breaks down funnel performance across different traffic sources (e.g., organic, social, email);
* `04_time_to_conversion.sql` — Measures the average time it takes for a user to move from viewing a product to completing a purchase;
* `05_revenue_metrics.sql` — Calculates total revenue, average order value (AOV), revenue per buyer, and revenue per visitor.

#SQL Techniques Used

* Common Table Expressions (`CTE`)
* Conditional Aggregation (`COUNT(DISTINCT CASE WHEN ...)` and `SUM(CASE WHEN ...)`)
* Date and Time Functions (`TIMESTAMP_SUB`, `TIMESTAMP_DIFF`)
* Grouping and Sorting (`GROUP BY`, `ORDER BY`, `HAVING`)
