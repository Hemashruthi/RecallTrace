# Official data sources, schema and ingestion

[Back to plan index](README.md)

Documentation checked 23 December 2026. The published interfaces and download options below were inspected via official pages. Actual ingestion, payload completeness, and credentials have not been tested.

## EU Safety Gate

The public alerts portal provides validated notifications on dangerous non-food products, and can include actions such as recalls, withdrawals, prohibitions and other measures. The public dataset is a subset of the authority system. Some information-only cases are excluded. [European Commission methodology and statistical tool](https://ec.europa.eu/safety-gate/screen/pages/statistical).

| Access option | Verified information and plan |
| --- | --- |
| Public alert search | The portal exposes search filters, individual downloads, and older alerts through archive/year options. Use it for manual cross-checks and identifying stable detail URLs. [Alert search](https://ec.europa.eu/safety-gate-alerts/screen/search?lang=en) |
| Public XML API | The interface lists date-range and web-report XML APIs. Prefer the public date-range method for synchronization if its contract works for independent developers, and the report method for backfill or comparison. [Report interface](https://ec.europa.eu/safety-gate-alerts/screen/webReport/detail/10000126?lang=en) |
| Export | XML and Excel export are exposed in the public report interface. Use exported XML as the ingestion fallback and Excel for manual auditing. |
| Weekly reports | Email subscriptions offer weekly alerts. Use as an optional way to identify missed updates. [Official description](https://ec.europa.eu/safety-gate/screen/pages/statistical) |
| Marketplace integration | A separate interoperable interface exists for registered online marketplaces. This project has no confirmed marketplace eligibility. [Regulation (EU) 2024/1459](https://eur-lex.europa.eu/eli/reg_impl/2024/1459/oj/eng) |

**Open issue:** The public portal exposes API options, but the exact generated request URLs, date semantics, response schema, authentication requirements, quotas, maximum window and completeness could not be established through the accessible documentation. Begin phase 1 by opening the XML API menu in the public portal and using its offered instructions/links. Verify a small date-range request, one report, archival coverage, and count/ID agreement against the portal and export. Record the observed contract. Consult the Commission if access or permitted automation remains unclear. Use manual exports until verified, with explicit coverage timestamps and no claim of automatic freshness.

Capture alert number, publication/update dates, product/category, brand, model/type, barcode, batch, production dates, original risk description, measures and country fields when available. Capture follow-up countries separately from the notifying country and manufacturing origin. Preserve public detail page or official PDF links obtained from the source. Map a notice to recall only when the measure explicitly says it is a consumer/end-user recall. A withdrawal from sale or import ban may be a safety alert without a recall. Multiple measures may coexist.

## US CPSC

CPSC publishes recalls and product safety warnings on its public website, with separate downloads and a recall REST API. [Recalls & Product Safety Warnings](https://www.cpsc.gov/Recalls), [CPSC Data](https://www.cpsc.gov/Data).

### Recall access

- REST base URI is `https://www.saferproducts.gov/RestWebServices/Recall`. The current linked reference is the 2017 v1.3 programmer guide. Public retrieval and XML/JSON responses are documented without API credentials. Date and update-date ranges, model and title searches are supported. Example query parameters are `format=json`, `RecallDateStart`, `RecallDateEnd`, `LastPublishDateStart`, `LastPublishDateEnd`, `ProductModel`, `RecallNumber`. Searches on text may match substrings, so apply precise matching locally. [Programmer guide](https://www.cpsc.gov/s3fs-public/RecallRetrievalWebServicesProgrammersGuide20171031.pdf).
- Initial history is available back to 1973 according to CPSC. For backfill, download the official complete recall export or request bounded date windows. Cross-check totals and selected records between the export and REST API. [CPSC announcement](https://www.cpsc.gov/Newsroom/News-Releases/2010/CPSC-Makes-Recall-Data-Available-Electronically-to-Businesses-3rd-Party-Developers).
- Use last-published date windows for incremental recall updates after verifying semantics and boundaries. Reconcile against complete exports periodically to catch corrections and omissions. Record the API record ID, recall number and source URL.
- API records have product, hazard, remedy, and company fields, though identifiers may be present only in descriptions or tables. A live sample API request was inaccessible through the research tool. Availability from the development machine, rate limits, pagination, maximum result size and exact export formats remain phase 1 checks.

### Product safety warnings

CPSC's public recall/warning page includes a separate all-warnings download. Plan a distinct adapter path and type, `cpsc_warning`. Obtain export using the website's documented download mechanism, record the actual URL and format, and compare the export with published warning pages. Full snapshot refresh is the initial update strategy for warnings. Use manual downloads if a stable permitted automated route is unavailable. Recall API coverage of warnings has not been verified, so it cannot substitute for the warnings adapter. CPSC describes weekly updates to its recall visualization dataset, with remedy changes potentially occurring daily. [CPSC public page](https://www.cpsc.gov/Recalls).

CPSC warnings may describe hazards or advise action even where a firm has not participated in a recall. Preserve source terminology. US jurisdiction is the search scope. A manufacturing country, US sale or additional country mentioned in a notice has a different meaning from an affected market.

## Electronics scope and coverage

Create a versioned category mapping after examining both feeds. Include electronics, electrical appliances/accessories, batteries and chargers. Electronics may appear in toys, tools or other categories, so use category plus product keywords and manual samples. Keep uncertain classifications searchable through an explicit category-unknown state. Start with a broad backfill inside the chosen date range, then label in-scope records locally to avoid accidental exclusion. Exclude unrelated products using reviewed rules, with false exclusions measured in evaluation.

## Canonical notice data model

One notice has one stable key, such as `source:native_id`. Keep source IDs and all official links even when agencies cover the same event. Support multiple variants within a notice.

| Field group | Proposed fields and representation |
| --- | --- |
| Identity | notice_id (keyword), source (cpsc_recall/cpsc_warning/eu_safety_gate), native_id, official_url, alternate_official_urls, notice_type (recall/safety_alert/unknown), title |
| Time | published_at, source_updated_at (nullable), fetched_at, indexed_at (UTC dates), verified snapshot ID |
| Product | products array (nested): product_name, brand_raw, brand_normalized, models_raw, models_normalized, identifier aliases, GTIN/UPC, product descriptions, category_raw, category_normalized |
| Restrictions | variant-specific serial/batch/date rules, raw restriction text, rule status (structured/requires_review/unknown), affected colors or other variants where stated |
| Risk/action | hazard text and category, measures array with source labels, remedy, consumer advice as published, contact and manufacturer verification URL when explicitly linked |
| Geography | notifying country, manufacturing country, affected markets (nullable), follow-up countries, geography evidence |
| Provenance | original language, raw snapshot reference and content hash, parser_version, extraction status, evidence spans by field, source revision |
| Retrieval | searchable concatenated text, embedding vector, embedding model revision and passage ID |

Use null for absent scalar fields and an explicit unknown state for missing collections where absence is ambiguous. Preserve source strings, case and leading zeros. Each extracted model/range must link to the original passage. Keep product models and restrictions paired with their actual product variant, so conditions from different variants cannot be combined. If a complex serial rule cannot be parsed reliably, keep its text and mark manual verification required.

Maintain a canonical notice index and, when needed, a passage index keyed by notice ID plus revision and passage ID. Short notices can use a single passage. Long notices split by product/measure/hazard sections with the title and relevant variant identity included. Never let chunking sever a model/range from its governing product. Keep raw text for traceable citations.

## Update procedure

1. Start a source-specific run, allocate snapshot ID, record attempt timestamp and requested coverage window.
2. Fetch bounded records using timeout and exponential backoff for transient errors. Respect Retry-After, use low concurrency (start at one request per source), and avoid repeated large downloads.
3. Store original payload and manifest under local ignored data storage. Hash it and retain the acquisition URL/date and row count. Reject unexpected HTML, invalid XML/JSON, suspicious empty feeds or incomplete windows.
4. Parse with safe XML settings, validate required identifiers and links, deduplicate by native key, quarantine malformed records and record category/extraction counts. Treat missing optional fields as unknown.
5. Normalize and derive search fields and evidence spans. Bulk upsert changed records using hashes. Recompute embeddings only for changed passages. A parser or model revision triggers staged reindexing.
6. Verify counts, document versions, lookup of sampled notices and search visibility. Publish a consistent generation per source using an index alias swap or another verified atomic publication mechanism. Preserve the prior successful generation on failure. Delete records only after explicit removal or verified complete reconciliation, never because a partial request omitted them.
7. Mark last successful update only when the intended batch is validated, committed and searchable. Failed/partial runs keep their error status and old successful timestamp. Keep previous snapshot available for recovery.

### Proposed cadence and status

- Initial backfill 2015–present pending user review, with per-source earliest/latest covered date, missing windows and archive handling recorded. Expand historical data as resources permit.
- Daily source refresh while workstation is on. CPSC overlap of 7 days for updated recalls and periodic full reconciliation. EU use overlapping date-range retrieval if verified, plus a periodic archival/report reconciliation to catch late changes.
- Require per-source run metadata including last attempt, last success, requested and actually verified ranges, source-provided newest date, index generation, record counts, errors and quarantined counts.
- Freshness threshold proposed at 48 hours since last valid synchronization. Do not equate newest recall date with update time: a successful refresh may have no new notices.
- On failed updates, continue using last-known data if index is available and identify the stale/partial coverage. Never convert access failure into an empty successful dataset. Manual imports must report their capture date, import date and covered range.

Manufacturer serial verification is handled by displaying the specific manufacturer page/contact listed in the official notice. Only automatically apply serial/batch rules when all conditions are clearly stated and locally verifiable. No general manufacturer API is assumed.
