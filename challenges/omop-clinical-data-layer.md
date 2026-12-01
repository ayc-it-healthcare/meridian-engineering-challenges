# Meridian Clinical Data Layer – OMOP CDM Database & ETL Pipeline

**Area:** Health Informatics · Data Engineering

Every order placed through Meridian produces data about customers, pharmacies, OTC products, and deliveries. We want that data stored in a standardized, interoperable structure that can support analytics, integrate with other healthcare systems, and power AI features in the future. To do this, we are adopting the OMOP Common Data Model (CDM), maintained by OHDSI. Your task is to design and build a working prototype of this data layer: take raw, Meridian-style operational data and transform it into an OMOP CDM v5.4 database in PostgreSQL.

## Core Requirements

1. **Synthetic source data.** Create a realistic source dataset in a Meridian "operational" format (CSV or JSON) with at least 3 pharmacies, 200 customers, 50 OTC products, and 1,000 orders with line items and delivery records. Products should carry real-world identifiers (e.g., NDC codes) so they can be mapped to standard vocabularies.
2. **OMOP database.** Stand up PostgreSQL with the official OHDSI OMOP CDM v5.4 schema and load the vocabulary tables you need from OHDSI Athena (e.g., RxNorm, NDC, Gender, Visit, Type Concept).
3. **ETL pipeline.** Build a Python pipeline that populates, at minimum, PERSON, OBSERVATION_PERIOD, LOCATION, CARE_SITE, PROVIDER, VISIT_OCCURRENCE, and DRUG_EXPOSURE. Map each product to a standard RxNorm concept, keep original values in the `_source_value` fields, and produce a report of anything that could not be mapped (concept_id 0). The pipeline should be re-runnable without creating duplicates.
4. **Non-clinical data.** OMOP was not designed for logistics. Decide how to handle delivery data such as drivers, routes, delivery status and timestamps, and payments (for example, separate operational tables linked by keys), and explain your reasoning.
5. **Data quality checks.** Implement automated checks (e.g., referential integrity, required fields, impossible or future dates, and mapping coverage percentage) and report the results.
6. **Analytics.** Write at least five SQL queries against the OMOP tables that answer practical business questions, such as top OTC ingredients by pharmacy and month, repeat purchase patterns, or average delivery time by area.

Tip: Athena vocabulary downloads require a free account and can take some time to be prepared, so request yours early.

## Stretch Goals (Optional)

- An LLM-assisted mapping tool that suggests standard concepts for unmapped products, with a confidence score and a human-review step.
- A small FastAPI service exposing 2–3 read endpoints on top of the OMOP database.
- A Docker Compose setup so the entire stack runs with a single command.
- Running the OHDSI Data Quality Dashboard against your database.

## What to Submit

- A GitHub repository containing your code and SQL, with a README covering setup instructions, an architecture overview, and your AI Usage section.
- An ER diagram and a source-to-OMOP mapping document (source field → OMOP table.column, with notes on your decisions).
- A 5–7 minute demo video walking through your pipeline, database, and queries.
