# Meridian Pharmacy Console – Order Queue & AI-Assisted Product Listings

**Area:** Full Stack · LLM

When a pharmacy joins Meridian, its staff need one place to work: a live queue of incoming orders to accept, pack, and hand to drivers, and a fast way to get their OTC products listed. Writing hundreds of product listings by hand is one of the biggest onboarding bottlenecks.

Your task is to build the staff console, including an AI-assisted tool that drafts product listings for a staff member to review and approve.

## Core Requirements

1. **Stack and data model.** Next.js with TypeScript, tRPC, Prisma, and PostgreSQL. Model pharmacies, staff users with roles (owner and staff), products, inventory, orders, and order status history, and seed realistic synthetic data for at least two pharmacies.
2. **Order queue.** A staff view of incoming orders with server-enforced status transitions (new → accepted → packing → ready for pickup → handed to driver, plus cancel with a reason) that updates without a page reload (polling, server-sent events, or WebSockets).
3. **Multi-tenancy.** Staff can only see their own pharmacy's data. Enforce this in your tRPC procedures, not only in the UI, and include tests that prove it.
4. **AI-assisted listings.** Given a product name or UPC and pasted label text, use an LLM (OpenAI, Claude, or a local model, directly or through LangChain) to draft a listing (title, category, short description, active ingredients, warnings) returned as JSON and validated against a schema such as Zod. Drafts never go live automatically: a staff member reviews, edits, and approves each one. The draft must not invent ingredients or claims that are not in the label text; show how you check for this.
5. **Evaluation.** On at least 20 sample labels, report how often drafts needed edits and which fields were wrong, and what you changed in your prompt or validation as a result.
6. **Packaging.** Docker Compose or a one-command local setup, with seed data.

## Stretch Goals (Optional)

- Bulk CSV import with LLM-assisted category mapping.
- An audit log of who approved each listing and each order status change.
- End-to-end tests with Playwright.

## What to Submit

- A GitHub repository with a README covering setup, your data model, your multi-tenancy approach, your prompt and validation design, your evaluation results, and your AI Usage section.
- A 5–7 minute demo video walking through your project.
