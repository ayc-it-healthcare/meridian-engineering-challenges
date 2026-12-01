# Meridian Catalog Search – Hybrid Retrieval API with an Evaluation Harness

**Area:** AI · Search / Retrieval

Customers rarely search a pharmacy storefront using exact product names. They type things like "something for a runny nose," "tylenol pm," or "non drowsy allergy," or they misspell brand names, and every pharmacy on Meridian carries a different catalog with different stock levels. Search that misses the right product loses the sale; search that surfaces the wrong product, or one the pharmacy doesn't carry, erodes trust. Your task is to build the search service that powers every Meridian storefront and to prove, with measurements, that it works.

## Core Requirements

1. **Catalog and tenancy.** Create a synthetic OTC catalog of at least 300 products with realistic attributes (brand, generic name, active ingredients and strengths, form, category, NDC-style identifiers, and label uses), and at least 3 pharmacies that each stock a different subset with their own prices and inventory. Results must only include products the requesting pharmacy carries.
2. **Hybrid retrieval.** Implement keyword (BM25) and vector retrieval (Qdrant or a similar vector database) and combine them with a fusion or re-ranking strategy. Handle misspellings, brand-to-generic matching (e.g., "Advil" → ibuprofen), and natural-language queries.
3. **Search API.** Build a FastAPI service with endpoints for search (with filters for category, form, price, and in-stock only), autocomplete, and similar products, using typed Pydantic request and response models and OpenAPI documentation.
4. **Safety in results.** Products that need special handling (for example, pseudoephedrine products kept behind the counter, or age-restricted items) must be labeled correctly in results, and the service must never present itself as giving medical advice.
5. **Evaluation harness.** Build a labeled set of at least 100 queries with relevance judgments, and report recall@10, MRR or nDCG, and p95 latency for keyword-only, vector-only, and hybrid retrieval. The harness should run with a single command so it can run in CI.
6. **Caching and performance.** Add a cache for repeated and near-duplicate queries, explain how you keep it correct when inventory changes, and report its effect on latency.

## Stretch Goals (Optional)

- An LLM-based query rewriter or re-ranker, with its impact measured by your harness.
- Inventory changes streamed into the index in near real time.
- A minimal search UI (any framework) that compares results from each retrieval method side by side.
- A GitHub Actions pipeline that fails the build if search quality drops below a threshold.

## What to Submit

- A GitHub repository with a README covering setup (ideally a single `docker compose up`), architecture, your retrieval and ranking decisions, and your AI Usage section.
- Your labeled query set and evaluation results (tables or charts in the README or a separate PDF).
- A 5–7 minute demo video walking through the service, example searches, and your evaluation results.
