# RecallTrace implementation plan

**Status** — Proposal for review, 23 December 2026.

**Goal** — Help people investigate whether an electronic product may be covered by an official recall or safety warning, using traceable evidence from the EU and US.

**Architecture** — A Python backend imports public notices into a local OpenSearch index. A multilingual embedding model supports semantic retrieval, and a bounded LangChain agent interprets the evidence using an online LLM. Python retains control of matching rules, source coverage, and response validation.

**Tech stack** — Python, uv, Make, Ruff, OpenSearch, LangChain, RAG, GroqCloud (proposed), multilingual E5 embeddings (proposed).

## Reading order

| Document | What it covers |
| --- | --- |
| [Architecture](01-architecture.md) | Components, planned modules, interfaces and data flow |
| [Data sources and ingestion](02-data-sources.md) | Official access methods, notice schema, synchronization and coverage |
| [Search, matching and agent](03-search-agent.md) | Retrieval algorithms, evidence rules, investigation workflow and response semantics |
| [Models and costs](04-models-costs.md) | Verified free API options, embedding choice, local fallback and budget |
| [Testing and evaluation](05-evaluation.md) | Labelled dataset, retrieval comparisons, correctness and failure tests |
| [Implementation roadmap](06-roadmap.md) | Ordered, independently checkable implementation phases |
| [Milestone handoff](07-milestone-handoff.md) | Staged implementation assignments and review checkpoints for coding assistants |

## Scope

- Electronic consumer products, including power banks, chargers, batteries, consumer devices and relevant electrical accessories.
- CPSC recalls and public product safety warnings, plus public EU Safety Gate alerts and their corrective measures.
- Brand, model, optional product category/description, barcode, serial/batch/production date and purchased market.
- Evidence explaining product relevance, applicability to a particular unit, hazards, markets, notice type, missing identifiers and official next steps.
- Explicit coverage, freshness, and uncertainty. A search with no matching notice provides no assurance of product safety.
- Backend, ingestion, retrieval, agent and evaluation. The future interface may use the request and response contract in the architecture document.
- Outside first-version scope are image recognition, automatic registration or claim submission, incident-report ingestion, manufacturer-specific integrations, frontend, notifications, and deployment.

## Decisions and assumptions

The technologies listed above except the providers/models are fixed by the project brief. All proposed settings, thresholds, file names and acceptance targets are starting points for review and evaluation.

- Development runs on a MacBook M1 Pro with 32 GB unified memory.
- Use one local Python process and one persistent, single-node OpenSearch instance. Prefer local embedding generation to protect the API allowance and reduce data transfer.
- Default to English responses and English notices where available. Retain original source text and support multilingual search.
- Use public source records, with a provisional initial backfill from 2015 onward, extending toward full available history where feasible. Show the actual date range and gaps.
- The system investigates published notices. Physical inspection, manufacturer authentication and verification of remediation remain external.
- A zero API spend development budget is proposed. Free API access depends on continuing provider eligibility and quotas.

## Questions to resolve before implementation

| Decision | Proposed starting point | Why input matters |
| --- | --- | --- |
| Electronic product boundary | Include powered devices, batteries, chargers, electrical consumer appliances. Review toys with electronics, e-mobility and medical devices separately. | Determines source categories and recall coverage. |
| Historical coverage | Start 2015 to present and include older alerts through a later backfill. | A narrower window can miss older recalls. |
| Audience and language | English, developer-only prototype in Germany, then reassess terms before wider access. | Affects privacy, provider terms and expectations. |
| Freshness target | Daily updates when the workstation is on, warn after 48 hours since successful update. | Determines acceptable stale results and update effort. |
| Model provider | Groq free plan after confirming account eligibility, with local fallback. | Free quotas, data transfers and quality may constrain use. |
| Unit identifiers | Keep serial/batch values request-local and evaluate them locally where possible. | Reduces disclosure and persistent storage of identifiers. |
| Evaluation | Proposed 100 labelled investigations and a held-out set. | Scope and minimum release criteria require agreement. |

## Recommended order

1. Confirm scope and verify actual source payloads and free model account eligibility.
2. Establish reproducible local infrastructure, schema and ingestion with official links.
3. Build deterministic lexical matching and source status handling.
4. Add local embeddings and compare retrieval methods.
5. Add LangChain and structured evidence explanations.
6. Evaluate against labelled notices and fault cases, then document readiness and limitations.

The [roadmap](06-roadmap.md) gives individual phase dependencies and completion checks. Source research is dated in the source and model documents. Live API credentials, downloads and implementation experiments are reserved for later phases.
