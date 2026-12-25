# LLM and embedding model research

[Back to plan index](README.md)

Research date — 23 December 2026. Published API policies and limits change. Recommendations are conditional on account eligibility and later integration tests. No account has been created or key used in the planning task.

## Recommended online LLM

**GroqCloud with `openai/gpt-oss-120b` on its Free plan** is the primary proposal for development. It is an API-hosted open-weight model, accessed through a Groq API key. The model supports local function calls and JSON schema output. The provider documents free API rate limits and a separate paid Developer plan. The model card also quotes paid rates, so the project must confirm that the actual organization is on Free. [Model card](https://console.groq.com/docs/model/openai/gpt-oss-120b), [API quickstart](https://console.groq.com/docs/quickstart), [billing FAQ](https://console.groq.com/docs/billing-faqs).

The documented Free plan limits for the proposed model at research time are 10 requests/minute, 100 requests/day, 8,000 tokens/minute and 200,000 tokens/day. These limits are organization-scoped and can vary by actual account. API exhaustion returns 429. At two model calls per investigation, 100 requests permits at most 50 investigations per day before retries, token limits or other traffic. Check console limits before choosing the model. [Groq rate limits](https://console.groq.com/docs/rate-limits).

The quickstart describes API-key access, and billing documentation requires a payment method for the upgrade to Developer. This supports starting with the Free tier without paid billing. The current German sign-up flow and any account verification/card requirement could not be independently exercised. Confirm that no payment method or paid upgrade is required for the actual account. Germany-specific API eligibility lists were not found in the official materials inspected. Account availability and applicable terms are a phase 1 check. [Groq developer onboarding](https://console.groq.com/landing/hackathon), [service terms](https://console.groq.com/docs/legal/services-agreement).

Integrate through `langchain-groq` and `ChatGroq`. Test tool execution and output schema separately, as Groq currently documents restrictions on combining strict structured outputs with tool use and on parallel GPT-OSS tool calls. Keep the final synthesis call separate when necessary. Use low reasoning effort if quality permits, short outputs and explicit context budgets. [LangChain integration](https://docs.langchain.com/oss/python/integrations/chat/groq), [Groq structured output](https://console.groq.com/docs/structured-outputs), [tool use](https://console.groq.com/docs/tool-use/overview).

### Data handling

Model prompts should include public notice excerpts and minimized product details. Perform serial/batch comparison locally and send only the derived result. Groq states that inference input/output can be retained temporarily under certain conditions, for up to 30 days, and offers zero data retention controls. Its documented retained customer data location is the US. Review organization settings and terms before using real user data. [Groq data handling](https://console.groq.com/docs/your-data).

## Alternatives researched

| Option | Real API free access | Constraints and decision |
| --- | --- | --- |
| OpenRouter Free models | API access on its free plan, including explicit `:free` model variants. No credit purchase required for these variants. Published baseline 20 requests/minute and 50/day, failed calls count. | A viable secondary online option. Pin a currently available zero-cost model supporting tool calls and structured output, or use `openrouter/free` for discovery only. Free model roster, availability and response consistency vary. The free plan has no payment options. Germany sign-up eligibility remains unverified, and dedicated EU inference routing is a paid-plan feature. [Free catalog](https://openrouter.ai/collections/free-models), [pricing](https://openrouter.ai/pricing/), [router](https://openrouter.ai/openrouter/free/) |
| Google Gemini Developer API | Selected models have free input/output tokens for eligible projects. Germany is listed as a supported region. | Google terms restrict use to paid services when an API client is made available to users in the EEA, UK or Switzerland. Confirm whether private developer-only experiments are eligible. New eligible projects start free, with possible verification, and upgrade requires billing/prepay (typically $5). Quotas depend on model/project and may be zero. Check the actual rate-limit dashboard. Free access is therefore unsuitable as an assumed basis for an app made available to users in Germany. [Pricing](https://aistudio.google.com/docs/pricing), [billing](https://aistudio.google.com/docs/billing), [regions](https://aistudio.google.com/docs/available-regions), [rate limits](https://aistudio.google.com/docs/rate-limits), [terms](https://aistudio.google.com/docs/terms) |

Neither a consumer chatbot subscription nor a promotional credit balance establishes ongoing free API access. Both candidate free APIs are capacity-limited developer services. Confirm eligibility and account-level safeguards before real use. Avoid automatically switching to a paid model or route. If no suitable free account is available, choose the local model below or review a paid budget explicitly.

## Embedding model recommendation

**`intfloat/multilingual-e5-small`**, executed locally through Sentence Transformers, is proposed for semantic retrieval. It is MIT-licensed, supports multilingual text, outputs 384-number vectors and truncates inputs at 512 tokens. Both English and non-English descriptions can be retrieved; exact model search remains essential. [Publisher model card](https://huggingface.co/intfloat/multilingual-e5-small).

- Add the model's required `query: ` prefix for query strings and `passage: ` for evidence chunks, also for non-English text. Normalize embeddings and use cosine similarity.
- Chunk text by meaningful sections, starting at up to 400 tokenizer tokens including descriptive context, with small overlaps if needed. Keep model and unit conditions together. Store model revision and passage hashes.
- Start with CPU inference using small batches (e.g. 16–32). Benchmark PyTorch MPS on Apple Silicon only if supported and stable. No cloud embedding fees; disk, RAM, electricity and model download bandwidth still matter.
- A vector consumes 384 × 4 bytes = 1,536 bytes in float32. At 100,000 passages, raw vectors alone occupy approximately 154 MB before index graph and stored metadata overhead.
- Compare retrieval performance on the labelled corpus. If cross-language recall is weak, evaluate multilingual E5-base or another multilingual retrieval model. A change in model/revision requires re-embedding and reindexing all passages before activating the new index.

## Local LLM fallback

Ollama with `qwen3:8b` (quantized Q4_K_M, roughly 5.2 GB model download) is a reasonable candidate for 32 GB unified memory. Ollama supports local inference on Mac, and the model listing indicates tool use. The actual RAM requirement includes KV cache/context, inference buffers, OpenSearch and the operating system. Start with a 4–8k context and one request at a time. Measure latency and evidence quality on this specific M1 Pro. [Ollama model](https://ollama.com/library/qwen3:8b), [Ollama quickstart](https://docs.ollama.com/quickstart). LangChain lists ChatOllama as supporting tool calls and structured output, subject to model behavior. [LangChain integrations](https://docs.langchain.com/oss/python/integrations/chat).

Use the same response validation and evaluation tests for any provider. Enable a fallback only after it passes the required quality gates. If no validated model is available, use the rule-based result renderer.

## Costs and controls

| Component | Development expectation | Possible cost |
| --- | --- | --- |
| Python, LangChain OSS, OpenSearch self-hosted | Local open-source software | Electricity, disk and compute. Optional managed hosting would cost money. |
| Official public notice access | No API fee indicated in inspected public source documentation | Data transfer, storage and maintenance; investigate any actual access terms in phase 1. |
| Local embeddings | No token/API bill | Download, indexing time, RAM and disk. |
| Groq Free API | Within verified quota and account eligibility, $0 usage | If explicitly upgraded, model card lists $0.33 per million input tokens and $0.71 per million output tokens (including relevant reasoning tokens, verify billing details). |
| OpenRouter free variants | $0 token pricing | Paid routes/top-ups or region-specific tiers incur fees. |
| Local fallback | No hosted inference fee | Disk, electricity, hardware resources. |
| Optional tracing, cloud model hosting, managed search or public backend | Deferred | Paid plans can incur usage or infrastructure charges. |

Illustrative Groq paid calculation if the user later chooses it: 1,000 investigations averaging 5,000 input and 1,000 output tokens each would be about $2.36 USD at the model card rates, excluding extra calls, taxes, and changing prices. Free limits may prevent that workload from fitting into a short time.

Set a development budget of zero, cap attempts/tokens per request, log actual usage totals, back off on 429 and use the offline renderer on quota exhaustion. Do not link billing or prepay during a free-only experiment. Recheck pricing, account tier, region, model support, acceptable use and privacy before implementation and again before any release.
