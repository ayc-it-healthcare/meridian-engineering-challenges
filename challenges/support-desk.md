# Meridian Support Desk – Customer Help Tickets Linked to Orders

**Area:** Full Stack

When a delivery is late or an item is missing, the customer needs a fast answer and the pharmacy needs to see the problem. Today that happens over scattered phone calls and emails.

Your task is to build Meridian's support desk: customers report an issue on an order, and support staff track it through to resolution. You may use any stack you are comfortable with (for example Python with Flask or Django, Node.js with Express, or Java with Spring Boot, with a plain HTML or React front end).

## Core Requirements

1. **Data model.** Design a relational schema (PostgreSQL, MySQL, or SQLite) for customers, orders, support tickets, ticket messages, staff users, and status history, seeded with synthetic data. Include a diagram in your README.
2. **Customer form.** A simple page where a customer picks one of their orders and an issue type (late delivery, missing item, damaged item, wrong item, billing question, or other), adds a description, and receives a ticket number and confirmation.
3. **Staff view.** A ticket list with filters (status, issue type, pharmacy, and age) and a ticket page showing the linked order and the conversation, where staff can reply, assign the ticket, and change its status (open → in progress → waiting on customer → resolved).
4. **Response targets.** Give each issue type a target response time (for example, 2 hours for a missing item) and highlight tickets that are close to or past their target.
5. **Reply templates.** Saved replies for common issues with placeholders such as the customer's name and order number.
6. **Tests and documentation.** Automated tests for the API and the status rules, and a README that a new support team member could follow to run and use the system.

## Stretch Goals (Optional)

- Email notifications on replies, sent to a local test inbox such as MailHog.
- A simple weekly report: tickets by type and average resolution time.
- Role-based access (support agent vs. pharmacy manager).
- Docker packaging.

## What to Submit

- A GitHub repository with a README covering setup, your data model and diagram, how to use the system, and your AI Usage section.
- A 5–7 minute demo video walking through your project.
