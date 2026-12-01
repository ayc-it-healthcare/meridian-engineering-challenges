# Meridian Route Planner – Delivery Batching & Route Optimization Engine

**Area:** Algorithms / Backend

Each Meridian pharmacy runs a small number of drivers, and every trip that leaves the store costs driver time. Grouping nearby orders into one run and choosing a good stop order can cut delivery times and costs, but only if the plan still meets promised delivery windows and handles items that cannot wait, such as refrigerated products.

Your task is to build the engine that plans a pharmacy's delivery runs.

## Core Requirements

1. **Problem model.** Define the inputs and outputs: orders with locations, promised delivery windows, and flags (for example, refrigerated items must arrive within 60 minutes of pickup); drivers with shift times and capacity; and the pharmacy location. Document your assumptions.
2. **Travel times.** Build a travel-time matrix, either from straight-line distance with an average speed or from a free routing source such as OSRM with OpenStreetMap data, and explain the trade-off you chose.
3. **Algorithm.** Implement a batching and routing approach in Python, Java, or TypeScript, for example a greedy construction followed by an improvement step such as 2-opt or local search. Explain its time complexity and how it scales with the number of orders.
4. **Baseline and evaluation.** Compare your planner against a simple baseline (one order per trip, in arrival order) on synthetic scenarios of 10, 50, and 200 orders: total driving time, late deliveries, and average delivery time. Present the results in a table or chart.
5. **API.** A REST endpoint that accepts the open orders and available drivers and returns a plan (runs, stop order, and an ETA for each stop), plus a re-plan endpoint for when a new order arrives mid-shift.
6. **Tests.** Unit tests for the core constraints: no driver over capacity, refrigerated deadlines respected, and every order either assigned or explicitly reported as unassignable with a reason.

## Stretch Goals (Optional)

- A map view of a plan (for example with Leaflet).
- A comparison against Google OR-Tools on the same scenarios.
- Handling a driver who goes offline mid-run.
- Docker packaging.

## What to Submit

- A GitHub repository with a README covering setup, your problem model, your algorithm and its complexity, your evaluation results, and your AI Usage section.
- A 5–7 minute demo video walking through your project.
