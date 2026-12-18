# E-commerce Sales Funnel Analysis (SQL)

This repository contains a series of SQL queries written in **Google BigQuery** to analyze user behavior, conversion rates, traffic channels, and revenue metrics over a 30-day period.

## Project Structure

* `01_funnel_stages.sql` — Counts unique users at each stage of the sales funnel (from page view to purchase).
* `02_conversion_rates.sql` — Calculates step-by-step conversion rates and the overall funnel conversion rate.
* `03_funnel_by_source.sql` — Breaks down funnel performance across different traffic sources (e.g., organic, social, email).
* `04_time_to_conversion.sql` — Measures the average time it takes for a user to move from viewing a product to completing a purchase.
* `05_revenue_metrics.sql` — Calculates total revenue, average order value (AOV), revenue per buyer, and revenue per visitor.

## Key Findings

* **Checkout Performance:** Payment-to-purchase conversion is high (~92%), showing a smooth checkout experience without major technical bottlenecks. However, the view-to-cart rate is the lowest (~30%), suggesting room for improvement on product pages and search visibility.
* **Traffic Channels:** Social media generates high traffic volume, but its cart conversion rate is relatively low. Email marketing brings fewer visitors but converts significantly better (~63% view-to-cart), making it a high-priority channel for retention and lead capture.
* **Time to Purchase:** On average, converted users take about 24 minutes from their first view to purchase (11 minutes to add to cart and 13 minutes to complete the order).
* **Revenue & Acquisition:** Tracking Average Order Value (~$107) alongside Customer Acquisition Cost (CAC) helps evaluate whether paid advertising channels remain profitable.

## SQL Techniques Used

* Common Table Expressions (`CTE`)
* Conditional Aggregation (`COUNT(DISTINCT CASE WHEN ...)` and `SUM(CASE WHEN ...)`)
* Date and Time Functions (`TIMESTAMP_SUB`, `TIMESTAMP_DIFF`)
* Grouping and Sorting (`GROUP BY`, `ORDER BY`, `HAVING`)
