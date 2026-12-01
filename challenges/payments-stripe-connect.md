# Meridian Payments – Checkout, Pharmacy Payouts & Refunds with Stripe Connect

**Area:** Backend · Payments

When a customer checks out on a Meridian storefront, one payment has to be split between the pharmacy that fulfills the order, the delivery fee, and the platform. Then real life happens: an item turns out to be out of stock after payment, a customer cancels, or a webhook arrives twice. A payment system that gets stuck in a broken state costs real money and trust. Your task is to build Meridian's payments service using Stripe Connect in test mode.

## Core Requirements

1. **Onboarding and checkout.** Using Stripe test mode only, onboard at least two test pharmacies as connected accounts and implement checkout with PaymentIntents, splitting each payment between the pharmacy, a delivery fee, and a platform fee.
2. **Payment state machine.** Model each order's payment as an explicit state machine (e.g., Requires Payment → Authorized → Captured → Partially Refunded / Refunded, plus Failed), reject invalid transitions, and record every change in an audit log.
3. **Webhooks done right.** Verify webhook signatures, process events idempotently, and handle duplicate and out-of-order deliveries correctly.
4. **Refunds and adjustments.** Support full and partial refunds (for example, one out-of-stock item), adjusting the pharmacy's and the platform's shares correctly.
5. **Reconciliation.** A scheduled job that compares your database with Stripe, finds orders stuck in an inconsistent state, and either repairs them safely or flags them for review.
6. **API and tests.** A backend in Spring Boot, Node.js/Express, or FastAPI with JWT authentication and role-based access (customer, pharmacy staff, platform admin), OpenAPI documentation, and automated tests, including duplicate-webhook and failed-payment cases.

## Stretch Goals (Optional)

- Authorize at checkout and capture only when the order is packed, including handling an expired authorization.
- A pharmacy payout dashboard (web or React Native).
- Driver tips and how they flow through payouts.
- Docker Compose and a CI pipeline that runs your tests on every push.

## What to Submit

- A GitHub repository with a README covering setup, the architecture, a state-machine diagram, key design decisions, and your AI Usage section.
- Your API documentation and a Postman collection or equivalent for trying the main flows.
- A 5–7 minute demo video following one order through payment, a partial refund, and reconciliation.
