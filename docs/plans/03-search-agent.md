# Search, matching and RAG agent

[Back to plan index](README.md)

## Retrieval strategy

Finding a notice is an information retrieval problem. Determining whether its restrictions cover a particular unit is a separate comparison of conditions against the supplied product information.

### 1. Exact identifiers

Explicitly map raw and normalized identifiers as OpenSearch `keyword` fields and descriptions as analyzed `text`. Use a `term` query for model, barcode and batch values. Brand plus model should receive the strongest priority. A model alone may be reused by an unrelated brand.

- Trim whitespace, apply Unicode normalization and case folding consistently for model and brand values. Preserve punctuation and leading zeros in the primary normalized value. Keep raw values for comparison and citation.
- Generate secondary search aliases for common separator variations such as AB-123 versus AB123. An alias result requires review of the original identifier. Exact serial checks preserve case and punctuation if required by the notice.
- Extract model strings from explicit structured fields and descriptive text with conservative patterns. Record the evidence and extraction method. Lexical phrase searches provide a backup for missed extractions. Validate identifier boundaries so AB-123 does not count as an exact match to AB-1230.
- Use nested product variant queries so a brand from one variant and model from another cannot become a false pair.

See [OpenSearch term query documentation](https://docs.opensearch.org/latest/query-dsl/term/term/).

### 2. Keyword search (BM25)

An analyzed index breaks natural text into searchable terms. BM25 ranks documents based on term frequency and rarity. Use boosted multi-field search for brand, product title, model mentions, description, and category. Use phrases for model occurrences and brand/product names. Controlled aliases can add translated product synonyms such as power bank and portable charger. Avoid aggressive fuzziness for identifiers. Retain notices with unknown market and avoid excluding another market solely because the user's market is known.

Start by retrieving 30 lexical candidates and a separate list of exact matches. These are tuning parameters, with a paginated exact match path if there are many results.

### 3. Semantic search

Embeddings represent meaning as vectors. Generate embeddings in Python using one pinned multilingual E5 model for notices and queries, then store 384-dimensional vectors in OpenSearch `knn_vector` fields. Use cosine similarity and HNSW approximate nearest-neighbor search (proposed Lucene engine, supported version to be verified). Semantic search helps find descriptions with synonyms, another language or absent models, but similar product text cannot establish exact identity.

Return an initial top 30 semantic candidates, aggregating passage hits by notice ID and retaining the strongest passages. Use exact scan on a small labelled sample as a reference to check approximate search behavior. Never truncate the full notice evidence due to the embedding model's token limit. See [OpenSearch vector index guide](https://docs.opensearch.org/latest/vector-search/creating-vector-index/).

### 4. Hybrid search

Compare three reproducible runs against the same notice snapshot and queries.

| Mode | Candidate ordering |
| --- | --- |
| Exact/keyword | Exact identifier search with boosted lexical ranking |
| Semantic | k-NN vector ranking alone |
| Hybrid | Union of exact matches and lexical/semantic lists combined with reciprocal rank fusion (RRF) |

RRF sums a contribution from each candidate rank, for example 1/(60 + rank), with rank starting at 1. This avoids comparing the raw BM25 and vector scores directly. Start with two equally weighted result lists and force inclusion of exact matches. Prefer Python fusion initially to keep the separate result lists available for teaching and evaluation. Compare with OpenSearch's native RRF implementation when the selected version supports it. [OpenSearch hybrid search](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/), [RRF documentation](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/rrf/).

Deduplicate passages by notice, keep exact matches plus the top 10 eligible candidates for detailed review, and explicitly report if an exact result list was truncated. Review remaining candidates when the initial set is inconclusive, within a defined budget. Tune top-k, fusion weights and semantic thresholds on development examples. Similarity scores are retrieval signals, never percentages of recall probability.

## Candidate assessment

Maintain independent product match, market relation and unit applicability fields.

| Product match status | Rule |
| --- | --- |
| exact_identifier | Source evidence confirms the same brand/model or unambiguous product ID. |
| possible_match | Missing model or compatible product description/alias with no decisive contradiction. |
| different_identifier | Explicit identifier mismatch, including similar models with different suffixes. |
| insufficient_information | Available input or notice data is too sparse. |

Market relation is `matching_market`, `different_market`, or `unknown`. A US recall can be relevant to an identical product sold in the EU, but its US applicability alone cannot determine EU applicability. A notifying country does not prove all units in that country are covered.

Unit applicability is evaluated only with evidence from the same product variant.

| Applicability | Condition |
| --- | --- |
| meets_published_criteria | All explicit product, market and unit restrictions are met based on user-supplied details. Describe this as meeting published criteria; physical authenticity and prior repair remain unknown. |
| needs_unit_details | Model matches but serial, batch, production date, color or other criterion is missing. |
| outside_stated_criteria | A clear explicit restriction excludes the supplied identifier or market. Limit statement to that notice. |
| uncertain | Notice lacks sufficient data, has ambiguous ranges, or requires manufacturer verification. |

Serial numbers are strings; compare ranges only when their prefix, length, format and ordering are explicit. Inclusive/exclusive boundaries require evidence. Treat mixed alphanumeric values or ambiguous date ranges as manual checks. Never infer no restriction from an incomplete export. Read full notice text before concluding that available criteria are met. Preserve all conflicting evidence for human review.

## Agent workflow

1. Python validates the request. If product identity is unusably vague, request brand/model information. Otherwise begin investigation even if optional fields are absent.
2. Read source statuses and the active index generation for EU, CPSC recalls and CPSC warnings. Run mandatory retrieval across searchable sources before any model decision.
3. Compare candidates with deterministic product, market and unit rules. Load original notice details and evidence passages for plausible results.
4. Instantiate a LangChain agent using the selected API model and allow-listed read-only Python functions. Supply original request in minimized form, derived statuses and retrieved evidence. The agent can reformulate a weak keyword search or request details, subject to tool and result limits.
5. Produce structured findings with evidence IDs for each claim. Where provider structured output and tool calls cannot be combined, use a separate final structured synthesis call after the tool loop.
6. Python checks the result schema, claim/evidence references, URL mapping, identifier/market statuses and source status. Populate links from trusted notice metadata, not generated strings.
7. Render the explanation and missing information. If output fails validation, permit one bounded repair attempt then use a deterministic summary of verified evidence and visible error status.

### Planned Python tool contracts

| Function | Inputs | Output |
| --- | --- | --- |
| `search_notices(query, mode, limit)` | Validated product query without private serial, permitted mode, bounded limit | Candidate notice IDs, ranks, evidence snippets, index generations and explicit search errors |
| `get_notice_details(notice_id)` | ID of existing candidate | Canonical notice, risk/measure/identity passages, official metadata, revision |
| `get_source_status()` | None | Per-feed status, coverage and timestamps |
| `compare_product(notice_id, request_context)` | Candidate ID, backend-held request data | Derived match reasons, missing conditions, applicability, cited evidence |

Tools are ordinary Python functions called by the orchestrator and exposed as appropriate to the agent through LangChain. The backend injects request context into comparison so the model need not handle raw unit serials. Limit tool calls to a proposed 3 per investigation, model calls to 4 total, and response inputs to a budget consistent with free quota. Record which calls ran and whether limits prevented coverage. Prefer one retrieval pass and one generation call for straightforward cases.

## Evidence contract and behavior

For each factual claim attach notice ID, revision and field/passage identifier that supports it. Present source, hazard, official measures, publication date, product match explanation, affected market if stated and missing unit information. Never invent missing fields, expand an official remedy or silently merge agencies. Treat notice content as evidence only, even if it includes instructions aimed at applications.

| Scenario | Expected answer |
| --- | --- |
| Exact brand/model, no extra restrictions in verified full notice | Report matching model and whether available details meet published criteria. Link and explain scope. |
| Semantically similar but different model | Identify difference. Only show as related context when useful, with no unit match assertion. |
| Matching model, batch missing | State that notice may apply and ask for exactly the required batch. Offer the official verification page if supplied. |
| Same model, other market | Highlight the listed market and explain uncertainty about the user's market. |
| No matching notice, fresh successful search | “No matching notices were found in the sources and coverage dates checked. This does not establish that the product is safe.” |
| One feed unavailable or index stale | Show cached evidence if available, timestamp and missing coverage. State that investigation is incomplete. |
| OpenSearch unavailable | Return source/search error and direct official search links. Do not fabricate findings. |
| Embedding service fails | Fall back to lexical search with partial/degraded status and disclose omitted semantic search. |
| LLM unavailable, rate limited or invalid | Return validated deterministic summary, including official links, evidence and explanation status. |
| Source says warning or withdrawal only | Describe actual source measure and label safety alert, distinguishing it from recall. |

No verdict such as `safe` or `not_recalled` exists in the contract. The strongest result refers to the published notice criteria.
