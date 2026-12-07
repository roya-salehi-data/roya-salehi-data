# Roya Salehi

## Projects

### PrismAI - HackApertus 2026

Invoice extraction and payment validation with Apertus.

- [Team repository](https://github.com/ahmadtabsho/basel-artificialy)
- [My independent data analysis and validation benchmark](https://github.com/ahmadtabsho/basel-artificialy/tree/data-analysis/src/invoice_analysis)
- [Detailed analysis report](https://github.com/ahmadtabsho/basel-artificialy/blob/data-analysis/src/invoice_analysis/FINAL_REPORT.md)

My contribution includes dataset analysis, deterministic validation rules, VAT reconciliation, reproducible evaluation, and documentation. The original benchmark achieved 97.20% balanced accuracy on ground-truth training extractions; the extension using saved VAT residuals achieved 100% on the same 400 training invoices. These are training benchmarks, distinct from an end-to-end evaluation or the team's public leaderboard score.

### RelocAIte - AI.Women, Hamburg

Built as a team project for **AI.Women in Hamburg**, RelocAIte is an AI-powered relocation, career and financial-readiness assistant for foreign professionals moving to Germany.

**The problem:** Visa requirements, employment contracts, housing documents, registration, insurance, taxes and deadlines are scattered across websites, emails and unfamiliar paperwork. Newcomers struggle to know where to start, what is missing and which information is current, leading to uncertainty, delays and missed financial opportunities.

**Our solution:** One personalized journey connects relocation preparation with the user's employment and financial context:

1. **Job Offer & Contract:** Upload or review an employment contract and confirm key facts.
2. **Visa Application:** Explore a potential route and build a checklist from the confirmed profile.
3. **Accommodation & Registration:** Prepare housing documents and understand Anmeldung.
4. **Compliance & Setup:** Prepare health-insurance, employment and tax-registration steps.
5. **Tax Refund & Benefits:** Identify relevant financial opportunities and track supporting expenses.

The prototype combines a **Journey Profile**, shared **Document Vault**, contextual AI assistant, contract analysis, visa preparation, financial assessment and official-source monitoring. It provides a clear starting point and sourced preparation guidance; it does not replace German authorities or professional legal, tax or immigration advice.

<details>
<summary><strong>Technology stack</strong></summary>

| Area | Technology | Use in the prototype |
| --- | --- | --- |
| Application | Next.js 16 App Router | Full-stack application and server-side API routes |
| Frontend | React 19, TypeScript 5 | Component UI, typed journey state and interactions |
| Styling | Tailwind CSS 4, CSS, Radix UI, Lucide icons | Responsive design and accessible interface controls |
| AI | OpenAI Responses API; default model `gpt-5-mini` | Contract extraction and contextual relocation assistance |
| Web data | Firecrawl API v2 | Manual monitoring of allowlisted official German sources for changed content |
| Rules | TypeScript rule engines and curated official-source snapshots | Visa preparation and financial-opportunity assessment |
| Persistence | Browser `localStorage` | Hackathon Journey Profile and document metadata without requiring an account |
| Quality | Node test runner via `tsx`, ESLint, TypeScript | Automated tests, linting and type checking |
| Collaboration | GitHub and Git | Source control, parallel team contributions and review |
| Deployment | Vercel-compatible Next.js build | Intended hosting path; environment variables stay server-side |

</details>

[Team repository - private; access required](https://github.com/yunielee-de/RelocAIte)

The repository is currently private and is available only to authorized collaborators.
