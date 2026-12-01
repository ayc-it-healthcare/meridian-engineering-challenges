# Meridian Delivery ETA Prediction – Model, API & Monitoring

**Area:** Machine Learning · MLOps

When a customer places an order on a Meridian storefront, the first thing they want to know is when it will arrive. A flat "30–60 minutes" estimate is often wrong, because delivery time depends on how busy the pharmacy is, how many orders a driver is carrying, distance, time of day, and weather. Your task is to build an ETA prediction service that gives customers a more accurate estimate at checkout and shows how well it holds up over time.

## Core Requirements

1. **Synthetic dataset.** Write a simulator that generates at least 20,000 historical deliveries across several pharmacies, driven by realistic factors (distance, preparation time, order size, time of day, day of week, weather, and driver load), and document the assumptions you built in.
2. **Exploration and features.** Perform exploratory data analysis and feature engineering, and explain which features matter and why.
3. **Modeling.** Train and compare at least four models, including a simple baseline (such as the median time by distance band), using time-based train, validation, and test splits. Report MAE, the share of deliveries predicted within ±10 minutes, and how often the estimate is too optimistic, since late deliveries frustrate customers more than early ones.
4. **Prediction ranges.** Return a range (e.g., "25–35 minutes") rather than only a single number, and measure how often actual delivery times fall inside it.
5. **API.** Serve the model through a REST API (Flask or FastAPI) with input validation, model versioning, and prediction logging to MongoDB or PostgreSQL.
6. **Monitoring.** Build a small report or dashboard comparing predictions with actual outcomes over time, and show that it detects drift when you simulate a change (for example, a rainy week or a newly onboarded pharmacy).

## Stretch Goals (Optional)

- Updated ETAs as the order moves through its statuses (Accepted, Packed, Picked Up).
- Explanations for individual predictions (e.g., SHAP values).
- An LLM-generated, customer-friendly message when an order is running late.
- A containerized deployment with a CI pipeline that retrains and evaluates the model.

## What to Submit

- A GitHub repository with a README covering setup, your data simulation, modeling decisions, results, and your AI Usage section, plus a notebook with your exploration and model comparison.
- API documentation with example requests.
- A 5–7 minute demo video walking through your data, model results, the API, and the monitoring view.
