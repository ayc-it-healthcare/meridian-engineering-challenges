# Meridian OTC Safety Check – Cart Screening for Pharmacist Review

**Area:** Data / AI · Research + Engineering

Customers who buy over-the-counter products on Meridian often take other medications too, and some combinations deserve a pharmacist's attention, for example two products that both contain acetaminophen, or a combined dose above a label's daily maximum. A pharmacist cannot review every cart, but Meridian can flag the ones that need a second look.

Your task is to research, build, and evaluate the screening step that flags carts for pharmacist review. The tool never gives medical advice to the customer and never tells anyone a combination is "safe"; it routes flagged orders to a pharmacist with a clear, sourced reason.

## Core Requirements

1. **Research brief.** In 2–3 pages, compare public sources of OTC label and ingredient data (for example openFDA drug labels, NLM RxNorm, and DailyMed): what each contains, licensing, update frequency, and limitations. Then define exactly which rules your checker covers (for example duplicate active ingredients, combined daily dose over the label maximum, and a small set of label warnings), with citations.
2. **Data pipeline.** A Python pipeline that pulls label data for at least 150 OTC products from a public source, normalizes active ingredients (names, strengths, and units), and stores them in PostgreSQL or SQLite with a documented schema.
3. **Screening API.** A REST API (Python FastAPI/Flask or Node.js) that takes a cart, and optionally a customer-entered list of current medications, and returns flags with a severity, a plain-language reason, and the label section each flag came from. Every flag must be traceable to its source.
4. **Evaluation.** Build a labeled test set of at least 40 synthetic carts with the flags you expect, report precision and recall, and analyze the cases your checker gets wrong. Use Python or R for the analysis.
5. **Pharmacist view.** A small React page showing the review queue of flagged carts, with each reason and its source, and actions to approve the order or contact the customer.
6. **Safety notes.** A short section on what the tool must never do, how flags are worded, and what happens when data is missing or a product cannot be matched.

## Stretch Goals (Optional)

- Fuzzy matching of customer-entered medication names (misspellings, brand vs. generic).
- An ML-assisted ingredient extractor for free-text labels, compared against your rule-based parser.
- Unit tests for every rule, and Docker Compose for the whole stack.

## What to Submit

- A GitHub repository with a README covering setup, your data sources and their licensing, your schema, your rule list, and your AI Usage section.
- A 5–7 minute demo video walking through your project.
- Your research brief and evaluation report (in the repository or as PDFs).

**Data note:** public drug label and ingredient data (for example from openFDA or DailyMed) is fine to use. Carts, customers, and medication lists must be synthetic.
