# Phased implementation roadmap

[Back to plan index](README.md)

**Goal** — Deliver a reproducible local backend for evidence-supported electronic product recall investigations.

**Architecture** — Source adapters, canonical notice storage and independent search routines feed a bounded LangChain agent. Python maintains applicability checks and validates the response.

**Tech stack** — Python, OpenSearch, LangChain, local multilingual E5, proposed Groq Free API.

**Specification** — [Project scope](README.md), [architecture](01-architecture.md), [data](02-data-sources.md), [retrieval](03-search-agent.md), [models](04-models-costs.md), [evaluation](05-evaluation.md).

Each phase represents future implementation work. Checkboxes track completion. Suggested interfaces are logical signatures and types defined in the architecture/data documents. Within each phase, add the specified tests first, demonstrate the intended behavior fails where appropriate, implement the component, run the focused checks, and commit a reviewable change. Work sequentially where interfaces depend on earlier phases.

## Phase 0 — Review decisions and access feasibility

**Depends on** — Plan review and user input for product scope, dates, language, audience and budget.

- [ ] Agree on the initial scope and freshness threshold.
- [ ] Inspect the Safety Gate XML API instructions and export a small dated sample and report. Document verified endpoints, auth, date semantics, format, ID, archive and usage restrictions.
- [ ] Retrieve a small official CPSC recall sample through its documented API. Inspect warnings download separately and compare sample IDs and counts against official pages.
- [ ] Confirm Groq organization free-only status, Germany eligibility, model access, actual quotas and data settings. If unavailable, assess OpenRouter free or local fallback.
- [ ] Select and record compatible Python, OpenSearch ARM64 image, LangChain and embedding versions, with license and resource considerations.
- [ ] Choose a permitted initial import strategy for each feed, including manual import procedure if API automation is unavailable.

**Done when** — A developer has a verified acquisition route or explicit manual path for each required feed, real sample payloads, a dated source contract, agreed coverage expectations and a free or explicitly approved fallback model option. Any unsupported feed is marked as a known gap. A full two-source readiness claim requires both agencies to be operational.

## Phase 1 — Local foundation and canonical schema

**Depends on** — Phase 0 selections.

**Files** — Future `pyproject.toml`, local example config, `src/recalltrace/config.py`, `models.py`, `index.py`, and `tests/test_models.py`, `tests/test_index.py`.

- [ ] Define typed Notice, ProductVariant, Evidence, SourceStatus, InvestigationRequest, Finding and InvestigationResponse objects per the architecture and data documents.
- [ ] Establish reproducible local Python environment and local OpenSearch with persistent storage, explicit access settings and versioned mappings.
- [ ] Provide index creation, notice lookup by ID and explicit bulk write results. Plan interface `get_notice(notice_id: str) -> Notice` and `upsert_notices(notices) -> BulkWriteResult`.
- [ ] Test mapping types, nested product variants, missing fields, identifiers with leading zeros, and persistence across a service restart.

**Done when** — Local OpenSearch accepts and retrieves a fixture notice, including original official URL and multiple product variants. Invalid payloads produce clear errors. Configuration and secret handling are documented.

## Phase 2 — Official notice ingestion and update status

**Depends on** — Phases 0–1.

**Files** — Future `sources/safety_gate.py`, `sources/cpsc.py`, `ingestion.py`, `cli.py`, fixture files and `tests/test_ingestion.py`.

- [ ] Implement source-specific acquisition and parsing from verified contracts. Logical interface `fetch_records(window) -> SourceBatch`, `parse_records(batch) -> list[Notice]` for each public feed.
- [ ] Validate provenance, category classification, product identifier extraction and explicit notice measures. Preserve missing fields and full source text.
- [ ] Implement source snapshots, idempotent upserts, revisions and per-source update manifest. Interface `refresh_source(source, window) -> SourceStatus`.
- [ ] Backfill the agreed date range with overlap and checks on counts. Provide manual import mode. Verify sample notice URLs on the source portal.
- [ ] Implement daily refresh entry point, reconciliation and consistency checks before publication. Simulate malformed data, 429, partial bulk failure and failed refresh after a successful index.

**Done when** — Both agencies are represented by searchable canonical notices (including a distinct warnings feed), repeated imports avoid duplicates, updates preserve revision history, and failed/partial imports expose honest timestamps and coverage. If a feed remains inaccessible, proceed with a marked partial prototype and list the unresolved source gate.

## Phase 3 — Exact and keyword retrieval, matching rules

**Depends on** — Phases 1–2.

**Files** — Future `search.py`, `matching.py`, `tests/test_search.py`, `tests/test_matching.py`, `evaluation/` labels.

- [ ] Create the first labelled sample with source passages and exact, near-model, missing-model, unit restriction and market cases.
- [ ] Implement primary normalized and alias identifiers, BM25 ranking and exact evidence checks. Interface `search_notices(query, mode, limit) -> SearchResult`.
- [ ] Implement `assess_match(request, notice) -> Finding` for product, market and unit status, including manual verification rules.
- [ ] Preserve independent feed availability and actual coverage in status. Add deterministic answer for exact/missing cases and no results.
- [ ] Run baseline retrieval metrics and verify difficult identifier boundaries.

**Done when** — The backend returns official linked candidates for brand/model, avoids false exact matches for similar identifiers, distinguishes unit restrictions and markets, and handles successful empty and failed searches differently. Record lexical benchmark baseline.

## Phase 4 — Embeddings, semantic and hybrid retrieval

**Depends on** — Phase 3, model revision confirmed in Phase 0.

**Files** — Future `embeddings.py`, update `index.py`, `ingestion.py`, `search.py`, and retrieval evaluation files.

- [ ] Implement local model loading with `embed_passages(texts) -> vectors` and `embed_query(text) -> vector`, expected dimension 384 and normalized vectors.
- [ ] Store vector passages with stable context/revision, build an indexed generation and verify dimensions. Benchmark memory, index size and indexing throughput.
- [ ] Implement semantic candidate lookup and hybrid fusion in existing search interface. Keep exact candidates available regardless of semantic rank.
- [ ] Test cross-language search, lengthy notices, missing model, query embedding failure and model revision changes.
- [ ] Expand labelled dataset and compare exact/keyword, semantic and hybrid with shared snapshot and depth. Tune on development labels and freeze settings.

**Done when** — All three modes are reproducible, hybrid/lexical selection is justified by metrics, vectors work on M1 Pro environment and an embedding failure produces documented degraded search.

## Phase 5 — LangChain investigation and RAG

**Depends on** — Phases 3–4 and verified LLM access.

**Files** — Future `agent.py`, `investigation.py`, update `cli.py`, `tests/test_agent.py` and `tests/test_investigation.py`.

- [ ] Register permitted functions for notice search/details, source status and matching. Validate tool schemas and result sizes. Use separate structured synthesis where necessary.
- [ ] Implement `investigate(request: InvestigationRequest) -> InvestigationResponse`. Run mandatory cross-source retrieval and independently capture status, then provide evidence to the agent.
- [ ] Require evidence IDs per factual claim, use canonical link insertion, and preserve deterministic product/market/unit conclusions.
- [ ] Validate responses with schema and evidence checks. Reject unsupported assertions. Bound loops, costs, retries and output size. Provide the deterministic response fallback.
- [ ] Test exact notice, possible match, different market, warning, required batch, no match, unavailable feed and stale index. Test provider quota/error and prompt injection cases.

**Done when** — Local CLI returns a structured investigation with verified links, claim references, source timestamps, hazards/measures and missing details, and gracefully handles model failure without losing evidence.

## Phase 6 — Evaluation and readiness review

**Depends on** — Phases 1–5.

- [ ] Finish the labelled corpus, freeze a held-out split and run all retrieval variants with recorded settings.
- [ ] Run deterministic failure cases and link checks, then generation with retrieved evidence and gold evidence.
- [ ] Manually inspect claims and negative cases; calculate all metrics and compare to agreed acceptance gates.
- [ ] Re-run affected evaluations after any correction. Document measured resource usage, latency, limits, and error patterns.
- [ ] Review source coverage, refresh automation, privacy and model plan status with user. Document how to rebuild index and recover a failed import.

**Done when** — Evaluation report meets agreed gates or lists explicitly accepted limitations. No critical safety assertion, fabricated citation or misleading source status may remain in the release suite. A usable local investigation command, reproducible corpus and maintenance instructions are ready for a future interface planning task.

## Review focus across phases

- Model AB-123 versus AB-1230 and a brand collision → Phase 3 exact-match and hard-negative tests.
- Multi-model recall with a batch restriction on only one model → Phases 1 and 3 variant pairing and unit tests.
- CPSC warning and EU withdrawal with no consumer recall measure → Phases 2 and 5 classification/answer tests.
- A source update fails after a prior successful import → Phases 2 and 5 stale data and partial investigation tests.
- A notice passage includes untrusted instructions, or the model invents a source URL → Phases 5 and 6 evidence and tool-boundary tests.

All of these checks are planned for later work. The current planning deliverable consists of the Markdown documents.
