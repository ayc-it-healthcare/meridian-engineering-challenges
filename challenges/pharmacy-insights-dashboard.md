# Meridian Pharmacy Insights – Sales & Delivery Analytics Dashboard

**Area:** Data / Analytics

Independent pharmacy owners rarely have time to dig through reports, but the right numbers at a glance can change how they run their business: which OTC products to stock more of, when to schedule an extra driver, and which neighborhoods wait too long for deliveries. Your task is to build the analytics dashboard each pharmacy sees inside Meridian.

## Core Requirements

1. **Data.** Design a MySQL (or PostgreSQL) schema and generate realistic synthetic data for at least 3 pharmacies over 6 months: orders, line items, products and categories, customers, deliveries, and drivers, including seasonal patterns (e.g., more cold-and-flu sales in winter).
2. **Metrics.** Define each metric precisely in your README and compute it with SQL: revenue and order volume over time, top products and categories, average order value, repeat-customer rate, busiest hours, average and 90th-percentile delivery time by area, and on-time delivery rate.
3. **API.** A REST API (Node.js/Express or Python) that serves these metrics with filters for date range and pharmacy, and ensures each pharmacy can only see its own data.
4. **Dashboard.** A React dashboard with KPI cards, time-series and bar charts, a table of products that are running low relative to their sales rate, and filters. It should be readable at a glance by a busy, non-technical pharmacy owner.
5. **Insights.** Write a one-page insights summary for one pharmacy that answers three business questions using your dashboard (e.g., "When should I add a second driver?").
6. **Packaging.** Docker Compose for the whole stack, with seed data loading automatically.

## Stretch Goals (Optional)

- A live order stream through Kafka that updates the dashboard in near real time.
- A simple demand forecast for the top 10 products.
- Export to PDF or CSV.
- An accessibility review of your charts (colors, labels, and screen-reader support).

## What to Submit

- A GitHub repository with a README covering setup, your data model, your metric definitions, and your AI Usage section.
- Your insights summary (in the README or as a separate PDF).
- A 5–7 minute demo video walking through the dashboard and your insights.
