# Meridian Admin Console – Pharmacy Onboarding Review & Platform Operations

**Area:** Full Stack · DevOps

Before a pharmacy can sell on Meridian, our operations team reviews its application: business details, pharmacy license, owner information, delivery area, and storefront setup. Once the pharmacy is live, the same team needs to see how every pharmacy is doing and act quickly when something goes wrong. Your task is to build the internal admin console our team uses to onboard pharmacies and run the platform day to day.

## Core Requirements

1. **Data model and API.** Design a PostgreSQL schema, managed through migrations, for pharmacies, applications, documents, reviewers, and status history, and build a REST API in FastAPI, Flask, Node.js, or Spring Boot with OpenAPI documentation.
2. **Onboarding review workflow.** An application moves through states (Submitted → In Review → Needs More Info → Approved or Rejected → Live, plus Suspended). Reviewers can request more information with comments, and must give a reason to approve or reject; every change is recorded in the status history.
3. **Verification checklist.** Each application has a checklist (license number format and expiration date, matching business name, required documents uploaded, delivery radius set), with automatic checks where possible and manual checks where not. An application cannot be approved while a required check is failing.
4. **Admin dashboard.** A React and TypeScript interface with a review queue (filters, sorting, search, and time-in-queue indicators), an application detail page, and a platform overview built on seeded data (pharmacies by status, orders per day, and pharmacies that need attention).
5. **Security.** JWT authentication with roles (reviewer, operations lead, read-only), with permissions enforced on the server, not just hidden in the UI.
6. **Testing and delivery.** Automated API tests, Docker Compose for local setup with seed data, and a GitHub Actions pipeline that runs the tests on every push.

## Stretch Goals (Optional)

- Mock email notifications to applicants when their status changes.
- License-expiration monitoring that flags live pharmacies before their license expires.
- Bulk actions and CSV export.
- An audit-log viewer for admin actions.

## What to Submit

- A GitHub repository with a README covering setup, an ER diagram, a state diagram, key design decisions, and your AI Usage section.
- A link to a passing CI run.
- A 5–7 minute demo video taking one application from submission to Live.
