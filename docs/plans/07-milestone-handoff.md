# Milestone handoff for implementation

[Back to plan index](README.md)

This document breaks the proposed implementation into reviewable milestones for Gemini or another coding assistant. The [roadmap](06-roadmap.md) remains the detailed technical plan; this handoff changes the delivery order and granularity, not the intended end state. All milestones below are **not started**. Proposed choices and quality targets in the plan still require review and verification.

## How to use this handoff

1. Read [AGENTS.md](../../AGENTS.md), this handoff, and the linked technical documents relevant to the assigned milestone. Inspect the current repository and status before changing anything.
2. Work on the milestone the user assigns. Do not implement later milestones unless the user asks. Break a milestone into smaller changes if needed.
3. Before coding, identify any unresolved decisions or external access needed for the assigned work. Report blockers and make progress on independent work where possible. Do not claim an untested source or model is operational.
4. Keep changes focused and run the appropriate checks. At handoff, report what changed, the commands and results, any unverified behavior or blockers, and the next milestone. Update the status table only with evidence of completed work.
5. Use Conventional Commits as described in `AGENTS.md`. Commit or push only when requested or otherwise authorized. Do not store API keys, private data, or large raw snapshots in Git.

The user directs the work. Codex can prepare and review milestone handoffs; Gemini can implement an assigned milestone. Either assistant should explain uncertainties and preserve existing work.

## Development tools

- Use **uv** for the Python project, dependency management, and virtual environment. Commit the project metadata and lockfile when they are introduced.
- Use **Make** to provide documented, consistent entry points for common development tasks such as setup, testing, linting, and formatting. Make targets should delegate Python execution and dependency handling to uv.
- Use **Ruff** for Python linting and formatting. Configure it in the project metadata and run its checks through the documented Make targets.
- Define the actual commands and supported versions in milestone 1, verify them on the development environment, and document any prerequisites. These tools and commands are not yet set up in the repository.

## Milestones

| Milestone | Status | Outcome | Detailed plan |
| --- | --- | --- | --- |
| 0. Feasibility | Not started | Verify source access and agree on the first source and scope. | [Roadmap phase 0](06-roadmap.md#phase-0--review-decisions-and-access-feasibility), [sources](02-data-sources.md) |
| 1. Foundation | Not started | Reproducible Python and local OpenSearch setup. | [Roadmap phase 1](06-roadmap.md#phase-1--local-foundation-and-canonical-schema) |
| 2. First source | Not started | Import and inspect real notices from the selected source. | [Roadmap phase 2](06-roadmap.md#phase-2--official-notice-ingestion-and-update-status) |
| 3. Product matching | Not started | Search and assess product identifiers with deterministic rules. | [Roadmap phase 3](06-roadmap.md#phase-3--exact-and-keyword-retrieval-matching-rules), [matching](03-search-agent.md) |
| 4. First investigation | Not started | Run a local investigation with evidence and source status. | [Architecture](01-architecture.md), [matching](03-search-agent.md) |
| 5. Remaining sources | Not started | Add the other required feeds and report coverage separately. | [Sources](02-data-sources.md), [roadmap phase 2](06-roadmap.md#phase-2--official-notice-ingestion-and-update-status) |
| 6. Semantic search | Not started | Add local embeddings and compare retrieval modes. | [Roadmap phase 4](06-roadmap.md#phase-4--embeddings-semantic-and-hybrid-retrieval), [evaluation](05-evaluation.md) |
| 7. RAG explanations | Not started | Generate and validate explanations from retrieved evidence. | [Roadmap phase 5](06-roadmap.md#phase-5--langchain-investigation-and-rag), [models](04-models-costs.md) |
| 8. Evaluation and readiness | Not started | Measure quality, document limitations, and review readiness. | [Roadmap phase 6](06-roadmap.md#phase-6--evaluation-and-readiness-review) |

### 0. Feasibility

- Inspect a small CPSC recall sample, the separate CPSC warnings download, and EU Safety Gate access or exports. Record verified URLs, formats, access requirements, limitations, and sample provenance. Do not repeatedly request bulk data during exploration.
- Confirm the first product scope, coverage dates, audience and freshness expectations with the user. Check model account eligibility and quotas when access is available; never request or record API keys in the repository.
- Prefer CPSC for the first implementation if it is practical; choose EU first if verification shows it is the better available route. Document any unverified feed as a gap.
- **Done when:** the first source and permitted acquisition path are agreed, observed source contracts and gaps are recorded, and remaining decisions are visible. Live access may require user participation; do not invent results.

### 1. Foundation

- Set up the Python project with uv, a lockfile, Ruff linting and formatting, documented Make targets, configuration, meaningful basic checks, and a reproducible local OpenSearch service. Introduce only the schema needed for the first source while preserving provenance and product variants.
- **Done when:** documented setup and Make targets work, tests and Ruff checks pass, and a fixture notice with an official URL can be stored and retrieved. Record versions and any environment-specific limitations.

### 2. First source

- Implement acquisition or manual import for the source chosen in milestone 0. Parse real notices, retain official links and source identifiers, and record import status and coverage. Use small sanitized fixtures for repeatable tests.
- **Done when:** real sample records can be imported and inspected, repeat imports avoid duplicates, and failed or partial imports do not appear successful. Report actual coverage; one source is a partial prototype.

### 3. Product matching

- Add exact identifier and keyword retrieval plus deterministic brand/model comparisons. Preserve original identifiers and distinguish exact matches, possible matches, mismatches and insufficient information.
- **Done when:** real or fixture-backed examples are searchable and tests cover leading zeros, similar identifiers such as `AB-123` and `AB-1230`, and separate product variants. Do not infer unit applicability from a similar description alone.

### 4. First investigation

- Expose a local command that accepts product details and returns relevant findings, official links, required missing details, source coverage and failure or freshness status. Apply unit and market rules to the extent supported by verified evidence.
- **Done when:** a real example can be traced from input to official notice, and empty results are distinguishable from unavailable or stale data. State that no match does not establish safety. This milestone does not require an LLM.

### 5. Remaining sources

- Add the other agency and the distinct CPSC warnings feed using verified access paths, including a manual path if necessary. Preserve the differences between recalls, warnings and other measures.
- **Done when:** each configured feed has separate status, coverage and provenance, with tests for partial failures and representative records. An unavailable feed remains an explicit gap; do not claim full coverage.

### 6. Semantic search

- Add a pinned local embedding model and semantic retrieval; retain exact and keyword search. Compare lexical, semantic and hybrid retrieval on the same labelled data, including hard negatives and multilingual examples where available.
- **Done when:** results and resource use are measured, the selected approach is justified by evidence, exact matches are not lost, and an embedding failure produces a disclosed degraded result.

### 7. RAG explanations

- Verify the selected provider, model, account limits and data handling. Start with retrieval, deterministic matching and a bounded LLM explanation of selected official evidence. Validate structured claims and insert links from trusted source metadata. Keep unit identifiers local where possible.
- Provide a deterministic fallback for unavailable or invalid model responses. Evaluate whether tool-using agent behavior adds demonstrated value before introducing it; if needed, add bounded read-only tools and validation consistent with the detailed plan.
- **Done when:** evidence references and source status are checked, unsupported claims are rejected, privacy boundaries are tested, and model or quota failures return an honest fallback. The proposed Groq model is not assumed available until verified.

### 8. Evaluation and readiness

- Freeze and evaluate a labelled corpus, test retrieval and evidence-supported responses, inspect safety-critical errors, and document actual coverage, limitations, setup, recovery and measured performance. Use the proposed targets in the evaluation document only after agreement.
- **Done when:** agreed checks pass or unresolved limitations are explicitly documented for review, including inaccessible feeds and any unverified model or deployment assumptions. The result is a local backend ready for a separate interface decision.

## Handoff record

For each completed milestone, record the following in the implementation PR or a linked progress note:

```text
Milestone:
Outcome and relevant changes:
Checks run and results:
Real-source or model verification, with date and scope:
Limitations, decisions, and blockers:
Suggested next milestone:
```
