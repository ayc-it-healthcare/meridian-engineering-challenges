# Meridian Engineering Challenges

22 take-home engineering challenges written for the **AYC IT Healthcare** software engineering intern program (fall 2026).

Every challenge is set inside **Meridian**, our multi-tenant healthcare storefront and delivery platform. Each one was written for a specific candidate's background, so the set covers the whole stack, from embedded firmware and payments to retrieval evaluation and the OMOP clinical data model. The candidate's details have been removed; only the problems are published here.

**Author:** Youssef Dessouky, Co-Founder & CTO, AYC IT Healthcare

## How the challenges are built

Each challenge follows the same shape:

- **A real problem** a pharmacy or our platform team faces, in two or three sentences.
- **Six core requirements** that cover design, implementation, testing, and the hard edge cases (idempotency, tenancy, safety, failure modes).
- **Optional stretch goals** for candidates who finish early.
- **A fixed deliverable:** a GitHub repository with a README and an *AI Usage* section, plus a 5–7 minute demo video.

Healthcare rules apply throughout: synthetic data only, tenant isolation enforced on the server, and any AI feature must cite its sources, keep a human in the loop, and never give medical advice.

## Challenges

### Embedded / IoT
| Challenge | Highlights |
|---|---|
| [Cold-Chain Monitor](challenges/cold-chain-monitor.md) | ESP32/STM32 firmware, MQTT with no lost or duplicate readings, excursion alerts, battery life |
| [Smart Pickup Locker](challenges/smart-pickup-locker.md) | Lock controller firmware, single-use offline-verifiable codes, threat model, audit log |

### Backend & Distributed Systems
| Challenge | Highlights |
|---|---|
| [Delivery Operations API](challenges/delivery-operations-api.md) | Multi-tenant Postgres (RLS), order state machine, no-oversell concurrency test, live tracking, CI |
| [Payments with Stripe Connect](challenges/payments-stripe-connect.md) | Split payments, payment state machine, idempotent webhooks, reconciliation job |
| [Inventory Replenishment](challenges/inventory-replenishment.md) | Spring Boot microservices, Kafka, idempotent consumers, purchase-order lifecycle |
| [Notifications Service](challenges/notifications-service.md) | RabbitMQ, retries and dead-letter queues, Terraform, Grafana alerting |
| [Route Planner](challenges/route-planner.md) | Batching and routing heuristics, complexity analysis, evaluation against a baseline |

### Full Stack
| Challenge | Highlights |
|---|---|
| [Admin Console](challenges/admin-console.md) | Onboarding review workflow, verification checklist, JWT roles, GitHub Actions |
| [Pharmacy Console + AI Listings](challenges/pharmacy-console-ai-listings.md) | Next.js/tRPC/Prisma, tenant isolation tests, LLM-drafted listings with human approval |
| [Support Desk](challenges/support-desk.md) | Ticket lifecycle, response-time targets, reply templates, tests |

### Frontend & Mobile
| Challenge | Highlights |
|---|---|
| [Storefront Web](challenges/storefront-web.md) | Multi-tenant theming, WCAG 2.1 AA, Lighthouse ≥ 90, Playwright |
| [iOS Customer App](challenges/ios-customer-app.md) | SwiftUI, MVVM, privacy manifest, VoiceOver and Dynamic Type, XCUITest |
| [Android Customer App (Flutter)](challenges/android-flutter-customer-app.md) | Android 10–16 behavior differences, compatibility matrix, Material 3 |
| [Pharmacy Portal UX](challenges/pharmacy-portal-ux.md) | Personas, Figma design system, Next.js prototype, usability testing |

### AI & Machine Learning
| Challenge | Highlights |
|---|---|
| [Pharmacy Assistant (AI Agent)](challenges/pharmacy-assistant-ai-agent.md) | RAG with citations, tool use, safety guardrails, multi-agent design, 60-conversation eval |
| [Catalog Search (Hybrid Retrieval)](challenges/catalog-search-hybrid-retrieval.md) | BM25 + vectors, fusion, recall@10/nDCG harness in CI |
| [Delivery ETA Prediction](challenges/delivery-eta-prediction.md) | Simulator, time-based splits, prediction ranges, drift monitoring |
| [Supplier Invoice Ingestion](challenges/supplier-invoice-ingestion.md) | OCR + structured LLM output, confidence scoring, idempotent reconciliation |
| [OTC Safety Check](challenges/otc-safety-check.md) | openFDA/RxNorm pipeline, sourced flags, precision/recall on labeled carts |

### Data, Analytics & Health Informatics
| Challenge | Highlights |
|---|---|
| [OMOP Clinical Data Layer](challenges/omop-clinical-data-layer.md) | OMOP CDM v5.4, RxNorm mapping, re-runnable ETL, data-quality checks |
| [Pharmacy Insights Dashboard](challenges/pharmacy-insights-dashboard.md) | Synthetic seasonal data, SQL metric definitions, owner-facing dashboard |

### Security & Compliance
| Challenge | Highlights |
|---|---|
| [Audit Trail](challenges/audit-trail.md) | Hash-chained append-only log, signed checkpoints, anomaly detection, forensics exercise |

## Guidelines given to every candidate

- **Time:** two weeks.
- **AI tools are allowed.** We evaluate judgment, design decisions, and understanding, so every README includes an AI Usage section, and candidates walk through their work in a review call.
- **Data:** synthetic or sample data only. No real patient, customer, or pharmacy information.
- **Scope:** a well-built, well-documented core beats an unfinished attempt at everything.
- **What we look at:** completeness and correctness of the core requirements; code quality, structure, and documentation; the reasoning behind design decisions; and how clearly the candidate explains their work.

## Using these

You are welcome to use these challenges for practice or as portfolio projects. If you publish a solution, please don't present it as AYC IT Healthcare work.

© 2026 AYC IT Healthcare LLC. Shared for reference and practice.
