# Meridian Inventory Replenishment – Event-Driven Microservices in Spring Boot

**Area:** Backend · Distributed Systems

When OTC products sell out, a pharmacy loses the sale and some of the customer's trust, and a Meridian storefront that shows an item in stock when the shelf is empty is even worse. Each pharmacy on our platform needs inventory that updates as orders come in, warns staff before items run out, and makes reordering from wholesalers fast. Your task is to build this replenishment backend as a set of event-driven services.

## Core Requirements

1. **Services.** Build at least three Spring Boot services (for example, Inventory, Replenishment, and Purchase Orders), each with its own database schema (MySQL or PostgreSQL) and REST APIs documented with OpenAPI.
2. **Events.** When a Meridian order is placed, packed, or cancelled, publish events to Kafka; the Inventory service updates stock and emits low-stock events. Handle duplicate and out-of-order events safely with idempotent consumers, and explain your delivery guarantees.
3. **Replenishment logic.** Generate reorder recommendations per pharmacy and product using sales velocity, current stock, reorder point, supplier lead time, and minimum order quantities, and explain your formula.
4. **Purchase order lifecycle.** Model purchase orders as a state machine (Draft → Submitted → Acknowledged → Partially Received → Received, plus Cancelled), including partial deliveries that update inventory correctly.
5. **Security and tenancy.** JWT authentication with role-based access (pharmacy owner, technician, platform admin) and strict separation of each pharmacy's data.
6. **Testing and operations.** Unit and integration tests (e.g., Testcontainers for Kafka and the database), Docker Compose for the full stack, health checks, and centralized logs or metrics.

## Stretch Goals (Optional)

- A Flutter or React screen that shows low-stock alerts and lets an owner approve a purchase order with one tap.
- The outbox pattern or a saga to keep services consistent.
- Deployment to AWS (e.g., ECS with RDS and a managed Kafka service) using infrastructure-as-code.
- A load test showing throughput when hundreds of orders arrive at once.

## What to Submit

- A GitHub repository with a README covering setup, architecture and event-flow diagrams, key design decisions, and your AI Usage section.
- Your API documentation and a Postman collection or equivalent for trying the main flows.
- A 5–7 minute demo video following an order from placement through a low-stock alert to a received purchase order.
