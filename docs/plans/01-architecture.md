# Backend architecture

[Back to plan index](README.md)

## Components and responsibilities

| Component | Purpose | Proposed implementation |
| --- | --- | --- |
| Python | Control ingestion, validation, search, product matching and orchestration. | One package with separate modules for source adapters, search and investigation. |
| OpenSearch | Persistent searchable index with structured identifiers, text, filters and vectors. | Single node locally, with explicit mappings, persistent data volume and versioned indexes. |
| Embedding model | Converts text into numerical vectors representing meaning. | Python runs multilingual E5 locally for notices and queries. |
| LangChain | Connects the chat model and regular Python tools. | Use the provider integration and a bounded agent created with `create_agent`. |
| LLM | Explains relevant evidence in clear language and requests missing details when useful. | Online API via key, with a configurable model identifier. |
| RAG | Supplies retrieved official passages to the LLM at answer time. | Retrieve evidence, attach source IDs, generate structured claims, validate before returning. |

OpenSearch provides matching and vector retrieval. The LLM consumes selected evidence. Python handles the rule-based checks where an incorrect answer would have serious consequences. LangChain handles the interaction between the model and the allowed functions. See the [LangChain agent guide](https://docs.langchain.com/oss/python/langchain/agents) and [tool guide](https://docs.langchain.com/oss/python/langchain/tools).

## Data flow

```mermaid
flowchart TD
    EU[EU Safety Gate] --> I[Python import and validation]
    US[CPSC recalls and warnings] --> I
    I --> R[Raw snapshots and update manifest]
    I --> E[Local embedding model]
    I --> OS[(OpenSearch)]
    E --> OS
    Q[Investigation request] --> P[Python validation and normalization]
    P --> S[Exact, keyword and vector retrieval]
    S <--> OS
    S --> M[Candidate matching and evidence selection]
    M --> A[LangChain agent]
    A <--> L[Online LLM API]
    A --> T[Read-only Python notice tools]
    T --> OS
    A --> V[Response and evidence validation]
    M --> V
    R --> V
    V --> O[Investigation response]
```

Source updates are independent of investigation requests. Cache public notices locally so user searches do not require live calls to both agencies. An unavailable source can leave cached evidence searchable with an explicit stale/failed update status.

## Local development environment

- Select a supported Python version compatible with the intended libraries (proposed Python 3.12). Use uv to manage the project, virtual environment, and locked dependencies. Provide Make targets for common tasks and use Ruff for Python linting and formatting. Define and verify the exact commands during foundation setup.
- Use an official OpenSearch Docker image, checking that the chosen tag supports ARM64. Choose a maintained release with hybrid search support (2.19+ capability, prefer a supported 3.x release). Pin the exact image and client version together after validation.
- Start with one primary shard per index and zero replicas for a local single node. Set JVM heap initially to 2 GB and the container VM memory to 6–8 GB, then measure. Keep data persistent.
- Restrict OpenSearch to loopback with authentication. Store credentials in local environment variables. Keep source snapshots, model caches and index storage out of Git.
- Use Python's OpenSearch client for explicit queries and bulk indexing. Additional dependencies expected are an HTTP client, safe XML parsing, schema validation (Pydantic), Sentence Transformers and the LangChain provider integration. Add only when the corresponding phase needs them.
- Use a command-line investigation and refresh entry point during development. A future HTTP API can expose the same functions once its requirements are clear.
- OpenSearch Dashboards is optional for understanding mappings and debugging queries. A managed database, message queue, external task scheduler and cloud hosting can wait until the system needs them.

References — [OpenSearch Docker guide](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/docker/), [vector index guide](https://docs.opensearch.org/latest/vector-search/creating-vector-index/).

## Proposed file responsibilities for later implementation

These paths describe future code.

| Path | Responsibility |
| --- | --- |
| `src/recalltrace/models.py` | Validated notice, investigation, candidate, evidence and source status objects |
| `src/recalltrace/config.py` | Store configuration values and load environment secrets |
| `src/recalltrace/sources/safety_gate.py` | Import public EU XML/export records |
| `src/recalltrace/sources/cpsc.py` | Import CPSC recalls and warnings with distinct source types |
| `src/recalltrace/ingestion.py` | Snapshot, validate, synchronize, record manifests and upsert |
| `src/recalltrace/index.py` | OpenSearch mappings, indexing and lookup |
| `src/recalltrace/embeddings.py` | Local passage and query embeddings |
| `src/recalltrace/search.py` | Exact, BM25, vector and fusion candidates |
| `src/recalltrace/matching.py` | Compare brand, identifiers, market and unit restrictions |
| `src/recalltrace/agent.py` | LangChain tool registration and constrained evidence synthesis |
| `src/recalltrace/investigation.py` | Required retrieval, coverage, response validation and fallback |
| `src/recalltrace/cli.py` | Local import and investigation interface |
| `tests/fixtures/`, `tests/`, `evaluation/` | Sanitized source samples, deterministic tests and labelled experiments |

## Logical request and response contract

Request fields (strings preserve leading zeroes):

| Field | Required | Meaning |
| --- | --- | --- |
| brand, model | At least one of these or a product identifier | Raw label text |
| product_name, category, description | Optional | Search context, especially when model missing |
| gtin, serial, batch, production_date | Optional | Product identifiers and unit applicability |
| purchase_country | Optional | ISO country where obtained |
| language | Optional | Output language, default English |

A category-only input may request clarification. Preserve original input and limit field lengths. Never require users to submit private purchase records.

Response fields:

| Field | Contents |
| --- | --- |
| investigation_id, investigated_at | Local ID and UTC time |
| query_summary | Product details with unnecessary private identifiers omitted |
| search_status | complete, partial, unavailable, needs_information |
| source_statuses | Per source: retrieved/searchable state, date coverage, last successful import, attempt status, search modes used, limitations |
| findings | Notice ID, notice type, official URL, publication date, product match, unit applicability, market relation, reasons, hazards, measures, evidence references, missing details |
| summary | Evidence-supported explanation stamped with search scope |
| follow_up | Information required, agency/manufacturer links when present in notice |
| explanation_status | generated, validated fallback, or unavailable |

The orchestrator owns source status and link insertion. Never infer “complete” from agent behavior. Complete means all configured coverage and required retrieval were searched successfully with fresh data, subject to declared historical and source limits.

Security boundaries for the prototype: only ingest from configured official domains or explicitly imported official export files, parse as data with bounded sizes, validate URLs and tool arguments, keep tools read-only and disallow arbitrary URLs/commands. Never include a key in a prompt, output or trace. Source text can contain untrusted instructions. Keep user serial checks local; send the model only public evidence and derived applicability results. Log operational counts/errors with redacted input, and keep tracing local by default.
