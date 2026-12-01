# Meridian Pharmacy Assistant – Guard-Railed AI Agent for Customer Support

**Area:** AI · Agents / LLM Safety

Customers shopping on a Meridian storefront ask the questions pharmacy staff answer all day: Where is my order? Is this product in stock? What is the difference between these two allergy products? Are you open on Sunday? A well-built assistant can answer most of these instantly, but in healthcare it must also know its limits: it should never diagnose, recommend doses beyond what is printed on a product label, or stand in for the pharmacist. Your task is to build a customer-facing assistant for a Meridian pharmacy storefront that is genuinely helpful, grounded in real data, and safe by design.

## Core Requirements

1. **Knowledge base and retrieval.** Build a RAG pipeline over a synthetic pharmacy knowledge base: store information (hours, delivery area, policies) and an OTC catalog of at least 50 products with label-style details (active ingredients, uses, warnings, directions). Answers about products must cite the catalog entry they came from.
2. **Tool use.** Give the assistant tools that call a small mock Meridian API (FastAPI or Express) for order-status lookup (order number plus a verified email or phone), product availability, and store information. The assistant must never reveal one customer's order details to another.
3. **Safety guardrails.** Implement a policy layer that detects and correctly handles out-of-scope requests: symptom diagnosis, dosing beyond the label, prescription questions, emergencies (which must direct the user to 911 or emergency services), and prompt-injection attempts. Out-of-scope conversations should hand off through a "Talk to a pharmacist" escalation that creates a ticket with a conversation summary.
4. **Multi-agent design.** Structure the assistant as cooperating components (for example, a router, a retrieval agent, an order agent, and a safety reviewer), and explain why you split the responsibilities the way you did.
5. **Evaluation.** Build an evaluation set of at least 60 labeled conversations covering normal questions, tool-use cases, and adversarial or safety cases. Report answer accuracy, groundedness (answers supported by the retrieved source), escalation precision and recall, and latency, and show how one change you made improved the scores.
6. **Interface.** A simple web chat widget that could be embedded in a storefront, showing the sources behind each answer and the escalation flow.

## Stretch Goals (Optional)

- Run the assistant fully locally on an open-weight model and compare quality, latency, and cost against a hosted model.
- Fine-tune a small model with LoRA or QLoRA for intent routing or refusal behavior, and compare it with prompting alone.
- Arabic or Spanish language support with the same guardrails.
- Conversation analytics for pharmacy staff: top questions, escalation reasons, and unanswered questions.

## What to Submit

- A GitHub repository with a README covering setup, an architecture diagram, your guardrail design, and your AI Usage section.
- Your evaluation set and a results report (in the README or as a separate PDF).
- A 5–7 minute demo video showing normal questions, an order lookup, a safety refusal, and a pharmacist escalation.
