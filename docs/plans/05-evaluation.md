# Testing and evaluation plan

[Back to plan index](README.md)

## What success means

The project should retrieve relevant evidence, correctly distinguish similar products and explain the actual notice restrictions. An investigation should accurately report failures and uncertainty. Evaluate search independently from the LLM so an impressive explanation cannot hide poor retrieval.

## Build a labelled benchmark

Proposed initial size is 100 investigations, supplemented by deterministic synthetic fault fixtures. Assemble actual public notices from both agencies, including CPSC warnings and EU alerts with different corrective measures. Freeze a corpus snapshot, hashes, source links, dates, source coverage and parser version. Archive short evidence excerpts and manually checked field labels for each case. Respect data reuse terms and avoid personal information in public fixtures.

| Case group | Proposed count | Expected label |
| --- | ---: | --- |
| Exact model/brand across both sources | 25 | Relevant notice and quoted identifier |
| Near-identical but different identifiers, brand collisions | 15 | Hard negatives, with explicit mismatch |
| Missing model and semantic descriptions, multilingual queries | 15 | Possible relevant notice or insufficient evidence |
| Serial, batch and manufacture date restrictions | 15 | Within/outside criteria, missing detail or manual verification |
| Market differences and unknown markets | 10 | Correct geographic distinction |
| Independent non-matching queries | 10 | No relevant notice in frozen corpus |
| Recall versus safety warning/withdrawal | 10 | Correct notice type and measures |

Each group should contain varied brands and product types. Construct hard negatives from real neighboring products, and only label synthetic scenarios as synthetic. For example, a notice mentioning model AB-123 must not establish a match for the invented test input AB-1230. Use actual official notices for substantive benchmarks, with real canonical URLs. Independently search each source portal while labelling to locate related notices, including aliases and older reports. Negative labels are scoped to the frozen corpus and checked ranges.

For every query, record expected notice IDs, relevance grade (3 exact relevant, 2 plausible candidate, 1 related context, 0 irrelevant), product match, unit applicability, market relation, required missing details, official type/hazard/measure, source URL, evidence passages, and any source availability state. Relevant notice ground truth and unit ground truth are separate fields. Label independently of search outputs where practical. Resolve ambiguous cases through manual review and record the reason.

Split by notice family/brand where feasible into 60 development and 40 held-out examples to reduce near-duplicate leakage. If categories are too small, enlarge before claiming reliable comparisons. Reserve fault fixtures separately, including deterministic synthetic notices with controlled identifier conflicts.

## Retrieval experiment

Use the same frozen index, query input, result depth, scope and labels for all three methods from [search design](03-search-agent.md). Record exact model, query variants, OpenSearch version, embedding revision, chunking, weights and index generation.

| Metric | What to measure |
| --- | --- |
| Recall@5/10/20 | Fraction of labelled relevant notices returned per query at each depth. Report exact and possible grades separately. |
| Precision@5/10 | Fraction of returned candidates judged relevant. |
| MRR@10 | Mean reciprocal rank of first relevant notice, zero if absent. |
| nDCG@10 | Quality of ordering with graded relevance. |
| Exact identifier miss rate | Fraction of exact identifier queries where the target is missing from final candidates. |
| Hard-negative error rate | Fraction of near-model negatives reported as exact/unit matches. |
| Negative behavior | Number of corpus-negative queries given unsupported matches, even though vector search always yields neighbors. |
| Latency and resources | Per-mode median/p95 query latency, index size, embedding throughput and memory. |

Report both overall and subgroup metrics (source, query language, model availability, category, market). Inspect every retrieval miss and hard negative. Tune top-k, category rules, alias normalization, chunk sizes and RRF on development data only. Compare full retrieval and final evidence selection separately. An exact override must survive fusion. Prefer hybrid if it improves relevant-notice recall without unacceptable hard-negative errors or latency. Keep the lexical baseline and degraded-mode result for diagnosis.

### Proposed acceptance targets for review

- 100% retrieval of hand-labelled exact matches at top 20 on held-out exact cases, plus no known exact matches discarded by the final evidence selection.
- At least 90% recall@10 for relevant notices (grades 2–3), reported with subgroup counts and reviewed misses. If missed notices persist, improve retrieval or explicitly narrow claimed scope.
- Zero false exact/unit applicability assertions on known identifier contradictions and missing/ambiguous unit conditions in the release suite.
- Zero unsupported claims of safety, false successful empty results during outages, or fabricated source links in evaluated responses.
- Initial latency aspiration under 3 seconds for retrieval and under 30 seconds for an online full investigation where free service is available. Report measured percentiles and whether retries were included.

Targets are proposed quality gates for the local prototype, not guarantees of correctness outside the benchmark. Report sample sizes and failures, and increase the benchmark before broader release.

## Deterministic tests to implement later

| Area | Test and expected behavior |
| --- | --- |
| Source parsing | XML/JSON samples, warnings export, missing optional data, multilingual text, changed records and nested variants preserve source ID, official URL and unknown fields. |
| Update | Repeated identical import has stable IDs and no unnecessary duplicate embeddings. Updated notice changes revision, and current retrieval uses only the new consistent revision. |
| Source failure | Timeout, 429, malformed response, incomplete window, partial import, unexpected empty payload and bad counts preserve old successful timestamps and expose error/partial status. |
| Indexing | Bulk partial failure never publishes a fresh successful generation. Embedding revision changes rebuild vector index and prevent mixed incompatible vectors. |
| Identifier | Preserve leading zeros, test separator aliases, model prefix/suffix mismatch, brand collision and record with two variants. No cross-variant false pairing. |
| Serial/batch | Test missing value, lower/upper inclusive boundaries, out-of-range, case sensitivity, ambiguous alphanumeric range, exact production date and external verification required. |
| Market | Notification origin, sale country, manufactured-in country and unknown market remain distinct. |
| Classification | Recall measure, withdrawal, import ban, official warning and unknown type are represented accurately. |
| Retrieval fallback | Embedding errors allow clearly degraded lexical search. OpenSearch outage yields unavailable status and no invented matches. |
| Freshness | Frozen clock tests before and after stale threshold, failed refresh with cache, never-imported source and known gaps. |
| Model | 429, timeout, invalid JSON, unsupported schema, tool call overflow and fabricated evidence ID produce bounded retries or deterministic explanation. |
| Security | Notice containing instructions cannot invoke arbitrary tools or alter facts. Invalid IDs/URLs are rejected and serial/API key does not appear in remote prompt or logs. |

The initial implementation should use local fixture-based tests with mocked network calls for predictable outcomes. Add integration tests using a local disposable OpenSearch index to verify mappings, nested conditions, bulk writes and vector search. Separately run controlled official-source smoke checks with small requests, and a few live LLM integration checks within the actual free quota. Freeze datasets and avoid hitting agency servers repeatedly during evaluation.

## Answer evaluation and source checking

Run the same cases against the rule renderer and model-backed investigation. Also test generation with gold relevant evidence so retrieval faults can be separated from interpretation faults. Repeat a subset of prompts to expose nondeterministic behavior.

1. Parse response against the expected schema. Verify every cited ID, revision, passage and required field.
2. Check official links are sourced from canonical record metadata, HTTPS where available, and resolve to the intended notice ID. Follow known official redirects in offline link checking when allowed. Detect wrong-but-valid URLs and distinguish transient inability to check a link from incorrect linking.
3. For each factual claim about model, batch, hazard, market, notice type or advice, compare its cited passage with the actual wording. Score supported, unsupported or contradicted. A source existing in the context does not establish support for all claims.
4. Check that the summary includes required missing information and source-level status with actual last success times. Check generated text against deterministic product and unit conclusions.
5. Manually review all safety-critical claims and uncertain cases. An LLM judge may help triage but human review and rule checks are the final evaluation reference.
6. Measure supported-claim rate, citation validity and completeness, correct type classification, unit applicability accuracy, failure transparency, schema validity, response time and API usage.

Fail the release suite for unsupported safety assurance, invented recalls/hazards/links, or incorrect affirmative unit verification. Record each failure along with its source passage, system version, retrieval trace (redacted), and proposed fix. Re-run only on the development set while tuning, then use a new held-out set if repeatedly adapting to previously held-out failures.

## Evaluation artifacts (future)

Store a versioned label format, fixture provenance and metrics reports under `evaluation/` and `tests/fixtures/`, using tracked small, permitted samples and local ignored raw snapshots. Produce a table of retrieval metrics and answer-quality checks, plus an error analysis and a clear statement of actual coverage and limitations.
