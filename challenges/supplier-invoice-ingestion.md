# Meridian Supplier Invoice Ingestion – OCR/LLM Extraction & Inventory Reconciliation

**Area:** AI · Document Processing

Independent pharmacies restock OTC products from several wholesalers, and every delivery arrives with an invoice in a different format. Staff often type those line items into inventory by hand, which is slow and error-prone, and an inaccurate inventory count means a Meridian storefront shows products that aren't actually on the shelf. Your task is to build a pipeline that turns supplier invoices into verified inventory updates, with people reviewing anything the system isn't sure about.

## Core Requirements

1. **Synthetic invoices.** Generate at least 60 synthetic supplier invoices (PDFs and scanned-image style) from at least 3 fictional wholesalers with different layouts, including some with deliberate problems such as blurry scans, missing totals, and mismatched quantities.
2. **Extraction.** Build a Python pipeline that uses OCR (e.g., Tesseract) and structured LLM output (e.g., Pydantic-validated JSON) to extract the supplier, invoice number, date, line items (product, NDC/UPC, quantity, unit cost), and totals.
3. **Validation and confidence.** Implement checks (line items sum to the totals, products are known, unit costs are reasonable, duplicate invoices are detected) and a confidence score per field and per invoice. Anything below your threshold goes to a review queue instead of into inventory.
4. **Reconciliation.** Match invoices to open purchase orders, flag over- and under-shipments and price differences, and apply approved quantities to inventory atomically and idempotently, so re-processing the same invoice never double-counts stock.
5. **Review dashboard.** A simple web UI (any stack) where staff see each invoice next to its extracted fields, correct values, approve or reject, and view the audit trail of changes. Keep the inventory views fast, and explain the indexes and query patterns you chose.
6. **Evaluation.** Report field-level extraction accuracy across your invoice set, the share of invoices auto-approved versus sent to review, and how many of your seeded errors the validation caught.

## Stretch Goals (Optional)

- Compare at least two extraction approaches (e.g., OCR plus an LLM vs. a vision model) on accuracy, cost, and latency.
- Supplier-specific extraction rules learned from corrections made in the review UI.
- Email-in ingestion: forward an invoice to an address and have it processed automatically.
- Docker Compose and a CI pipeline that runs your evaluation on every push.

## What to Submit

- A GitHub repository with a README covering setup, an architecture diagram, your data model, your validation rules, and your AI Usage section.
- Your evaluation results (in the README or as a separate PDF).
- A 5–7 minute demo video following one invoice from upload through review to an inventory update.
