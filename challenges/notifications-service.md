# Meridian Notifications Service – Event-Driven Order & Delivery Alerts

**Area:** Backend · Infrastructure

Every Meridian order sets off a stream of messages: a confirmation to the customer, a new-order alert to the pharmacy, "out for delivery" and "delivered" updates, and a heads-up when an item is out of stock. If these messages arrive late, arrive twice, or never arrive, customers start calling the pharmacy and trust drops. Your task is to build the notifications service that delivers these messages reliably across channels.

## Core Requirements

1. **Event ingestion.** Consume order and delivery events from a message broker (RabbitMQ preferred), published by a small mock order service that you create. Handle retries with backoff, dead-letter queues, and idempotency, so that a customer never receives the same message twice.
2. **Channels and templates.** Support email, SMS, and push notifications (mock providers or sandbox/test modes are fine), with templates per event type, per-pharmacy branding, and at least two languages.
3. **Preferences.** Customers choose their channels and quiet hours, and pharmacies configure which staff receive which alerts. The service must respect these preferences and include unsubscribe links where required.
4. **Preference center.** A small React and TypeScript app where customers and pharmacy staff manage their preferences and see their notification history and delivery status.
5. **Infrastructure.** Containerize the services, define the infrastructure as code with Terraform (LocalStack or the AWS free tier is fine), and run your tests (e.g., Vitest or Jest) in GitHub Actions.
6. **Observability.** Expose metrics (sent, failed, retried, and latency per channel), build a Grafana dashboard, and define at least one alert rule.

## Stretch Goals (Optional)

- Provider failover (e.g., switching SMS providers when one is failing).
- Digests that batch low-priority notifications.
- A load test showing behavior at 1,000+ events per minute.
- An accessibility review of the preference center.

## What to Submit

- A GitHub repository with a README covering setup, an architecture and message-flow diagram, key design decisions, and your AI Usage section.
- A screenshot of your Grafana dashboard and a link to a passing CI run.
- A 5–7 minute demo video following one order's notifications from placement to delivery, including a failure and retry.
