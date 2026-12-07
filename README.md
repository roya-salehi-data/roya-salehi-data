# Roya Salehi

## Projects

### PrismAI | HackApertus 2026, Basel

Built for **Artificialy's challenge: "To Pay, or Not to Pay, that is the question"**.

AI-powered invoice extraction and payment validation. Apertus reads invoice fields; deterministic rules check them against company records and flag discrepancies.

**My contribution:** Data analysis, an eleven-rule validation engine, VAT reconciliation and reproducible benchmarks. The original ground-truth training benchmark reached **97.20% balanced accuracy**; adding saved VAT residuals reached **100% on the same 400 invoices**. These are training results, separate from the team's **1.00000 public Kaggle score**.

**Core stack:** Python, Apertus v1.5, RapidOCR, PyMuPDF, Pydantic, pandas and SQLite.

[Team repository](https://github.com/ahmadtabsho/basel-artificialy) | [My analysis](https://github.com/ahmadtabsho/basel-artificialy/tree/data-analysis/src/invoice_analysis) | [Full report](https://github.com/ahmadtabsho/basel-artificialy/blob/data-analysis/src/invoice_analysis/FINAL_REPORT.md)

### RelocAIte | AI.Women, Hamburg

An AI-powered assistant helping foreign professionals prepare for life and work in Germany. One personalized journey connects **employment contracts, visas, housing and Anmeldung, insurance and tax setup, and potential refunds and benefits**.

**Prototype features:** Journey Profile, Document Vault, contract analysis, contextual AI guidance and official-source monitoring. Preparation support, not a substitute for professional legal, tax or immigration advice.

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS, OpenAI Responses API (`gpt-5-mini`), Firecrawl and browser `localStorage`.

[Team repository (private; access required)](https://github.com/yunielee-de/RelocAIte)
