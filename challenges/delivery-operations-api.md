# Meridian Delivery Operations API – Orders, Dispatch & Real-Time Tracking

**Area:** Backend · DevOps

Behind every Meridian storefront is the system that actually gets products to customers: it accepts orders, keeps inventory accurate, assigns drivers, plans their routes, and keeps everyone updated as the delivery moves. Because many pharmacies share the platform, each pharmacy's data must stay completely separate from every other pharmacy's. Your task is to design and build the backend API for this order-to-doorstep flow and ship it the way a production service would be shipped: tested, containerized, and running through CI.

## Core Requirements

1. **Multi-tenant data model.** Design a PostgreSQL schema, managed through migrations, for pharmacies, OTC products and inventory, customers, orders and line items, drivers, and deliveries. Each pharmacy's data must be isolated from other pharmacies (enforced in the API layer or with PostgreSQL row-level security), and you should explain your approach.
2. **REST API with authentication.** Build the API in Node.js/Express with TypeScript or in FastAPI (your choice), with JWT authentication, role-based access for customers, pharmacy staff, drivers, and platform admins, and OpenAPI/Swagger documentation.
3. **Order lifecycle.** Model orders as a state machine (Placed → Accepted → Packed → Assigned → Picked Up → Delivered, plus Cancelled), rejecting invalid transitions and recording every status change in an audit log. Inventory must be updated atomically so that two simultaneous orders can never oversell the last unit of a product.
4. **Dispatch and routing.** Assign ready orders to available drivers based on distance and capacity, and for a driver carrying several orders, produce an efficient stop sequence. A simple heuristic (e.g., straight-line distance with nearest-neighbor ordering) is acceptable. Explain its trade-offs and what you would use in production.
5. **Real-time tracking.** Drivers post location updates, and customers and pharmacy staff receive live status and location updates with an estimated arrival time over WebSockets or Server-Sent Events.
6. **Testing and delivery.** Write automated unit and integration tests, including a concurrency test for the inventory rule above. Provide a Docker Compose setup for running everything locally, a seed script with synthetic data, and a CI pipeline (GitHub Actions or Jenkins) that runs the tests on every push.

## Stretch Goals (Optional)

- Deploy the service to AWS (e.g., EC2 or ECS with RDS) and document the setup, ideally as infrastructure-as-code.
- Use a real routing service (e.g., OSRM, Mapbox, or Google Routes) for travel-time-based ETAs.
- An analytics endpoint reporting average delivery time, on-time rate, and orders per pharmacy per day.
- A load test (k6 or Artillery) showing how the API behaves under 100+ concurrent orders.

## What to Submit

- A GitHub repository with a README covering setup (ideally a single `docker compose up`), an architecture diagram, an ER diagram, key design decisions, and your AI Usage section.
- Your API documentation (OpenAPI/Swagger link or file) and a Postman collection or equivalent for trying the main flows.
- A link to a passing CI run.
- A 5–7 minute demo video following one order from placement through dispatch to delivery, with live tracking.
