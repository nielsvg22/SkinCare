# AI Vision Models for Used-Device Attribute Recognition (iSelectStore use case)

*Research conducted/checked 2026-12-06. Pricing and model availability change frequently for all vendors below; every figure is dated to the source it was pulled from.*

## Key Question 1 — Documented accuracy for structured visual data extraction (model/storage/color, battery %, cosmetic damage): vendor claims vs. independently verified

### Takeaway
No vendor (OpenAI, Google, Anthropic) publishes a benchmark specifically for "read phone model/storage/color from a product photo," "read battery health % from a settings screenshot," or "grade cosmetic damage." All three general vision capabilities are documented only qualitatively (vision/OCR "guides"), not with accuracy numbers. The only numeric, independently-checkable accuracy data found is from a tangential academic benchmark (medical-image text redaction, not consumer electronics or battery screens) and from scattered anecdotal forum reports — neither qualifies as a validated benchmark for this use case.

### Cited Findings
- OpenAI's vision capability is documented at platform.openai.com/docs/guides/vision only as a feature guide (what it can do, token/sizing rules); no accuracy/benchmark numbers are published there — confirmed by the pricing-page fetch, which likewise contains no accuracy claims, only token pricing — [OpenAI developer pricing page](https://developers.openai.com/api/docs/pricing)
- A general vendor-style claim ("GPT-4o can read data from charts, interpret trends... with good accuracy for standard chart types") appears only in third-party marketing-adjacent blogs with no stated test methodology, not in OpenAI's own docs — [99helpers blog](https://99helpers.com/blog/how-accurate-is-chatgpt/gpt-4o), [Tom's Guide informal test](https://www.tomsguide.com/ai/chatgpt/i-put-chatgpts-new-vision-feature-to-the-test-with-7-prompts-the-result-is-mindblowing)
- An OpenAI community forum thread reports user-perceived OCR/vision accuracy degrading over time ("not reading as accurately as it used to"), which is anecdotal, undated to a specific model version, and not a controlled benchmark — [OpenAI community thread](https://community.openai.com/t/did-something-change-in-ocr-performance/1254775)
- No search turned up any controlled test of GPT-4o, Gemini, or Claude specifically reading iOS "Battery Health"/"Batterijconditie" or macOS "About This Mac" battery percentage screenshots; this appears to be an untested scenario in public literature.
- The closest available quantitative benchmark is an arXiv paper (Nov 2025) benchmarking GPT-4o, Gemini 2.5 Flash, and Qwen2.5-VL-7B for **finding burned-in identifying text in medical radiology images** (not consumer device photos/screenshots), reporting instance-level recall of 96.7–99.3% for GPT-4o and Gemini 2.5 Flash depending on dataset/setup — see Key Question 4 for the full table, since this paper is most relevant there — [arXiv 2511.02014v2](https://arxiv.org/html/2511.02014v2)
- Salesforce's Einstein OCR model card reports general OCR/entity-recognition F1 scores of 79.61 (research benchmark) and 85.78 (fixed-vocabulary) for serial-number-type fields, but this is a different, older, non-LLM OCR product, not GPT-4o/Gemini/Claude — [Salesforce Einstein OCR model card](https://developer.salesforce.com/docs/analytics/einstein-vision-language/guide/einstein-ocr-model-card.html)

### Inferences
- Because no vendor publishes task-specific accuracy for consumer-electronics attribute extraction, any accuracy figure iSelectStore might see in marketing material (OpenAI, Google, Anthropic blogs) should be treated as unverified until tested on iSelectStore's own photo set.
- Cosmetic-damage grading (task 3) is the least likely of the four tasks to have any benchmark precedent at all — it is a subjective, fine-grained visual judgment task with no standard ground truth, unlike OCR-style tasks (battery %, IMEI) which at least have a "correct" text string to check against.
- Given the complete absence of a public benchmark, a feasibility report should recommend iSelectStore run its own small labeled test set (e.g., 50–100 photos/screenshots per task) against each candidate model before committing, rather than relying on vendor claims.

### Gaps
- No task-specific accuracy numbers for phone/tablet/laptop model+storage+color recognition from photos, from any vendor or independent source.
- No task-specific accuracy numbers for battery-health-percentage reading from iOS/macOS screenshots, from any vendor or independent source.
- No task-specific accuracy numbers (or even a defined methodology) for cosmetic-damage/scratch grading from photos.
- Unclear whether any independent VLM benchmark leaderboard (e.g., a public OCR/structured-extraction leaderboard) covers consumer-electronics nameplate/settings-screen reading; this would need a further, more targeted search of benchmark aggregators (e.g., Hugging Face leaderboards) than time allowed here.

---

## Key Question 2 — Structured JSON output (strict schema mode) support and real-world reliability

### Takeaway
All three vendors (OpenAI, Google Gemini, Anthropic Claude) now support some form of JSON-schema-constrained output, but the enforcement mechanism and strictness differ: OpenAI's "strict mode" is the most rigorously server-enforced; Gemini supports only a subset of JSON Schema (rejecting `oneOf`, type-arrays, `$ref`); Claude's approach is split between a newer native structured-output/JSON-schema response format and the older, still-common pattern of forcing a tool call with an `input_schema`. Even "strict" modes can still return a refusal or a truncated/non-schema-valid response, and schema validity never guarantees semantic correctness (e.g., a model can emit a perfectly-shaped but hallucinated battery-health value).

### Cited Findings
- OpenAI strict mode "bans several JSON Schema features" and requires every property be listed as `required` (optional fields must be modeled as nullable types) — [dev.classmethod.jp comparison article](https://dev.classmethod.jp/en/articles/llm-structured-output-openai-gemini-claude-comparison/)
- Gemini's structured-output validator supports only a subset of JSON Schema and rejects `oneOf`, type-arrays, and `$ref` (constructs OpenAI's strict mode also bans), while accepting some looser shapes OpenAI strict refuses — [DEV Community structured-output comparison](https://dev.to/rosgluk/structured-output-comparison-across-popular-llm-providers-openai-gemini-anthropic-mistral-and-k26)
- Claude: one source states Claude has "native structured outputs" with a JSON-schema response format introduced in late 2025 (`output_format` / `type: "json_schema"`); Anthropic's own structured-outputs doc confirms a `output_config.format` parameter with `type: "json_schema"`, and notes that changing the JSON schema structure invalidates prompt caching (changing only `name`/`description` does not) — [Anthropic structured outputs docs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs), [Claude structured-outputs announcement](https://claude.com/resources/articles/structured-outputs-on-the-claude-developer-platform)
- A competing/older source describes Claude as having "no global JSON mode" at all, requiring a forced tool call (`tool_choice` + `input_schema`) instead — this directly **contradicts** the native-structured-output claim above; the discrepancy likely reflects the older (pre-native-support) pattern still being documented/used in parts of the ecosystem — [DEV Community comparison](https://dev.to/rosgluk/structured-output-comparison-across-popular-llm-providers-openai-gemini-anthropic-mistral-and-k26) (contradicted by [Anthropic's own docs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs))
- Anthropic's structured-outputs standard JSON Schema support has limitations, e.g. requiring `additionalProperties: false` for objects — [Anthropic structured outputs docs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- Across providers, "even strict mode can return a refusal or truncated output that is not schema-valid, and a schema-valid response is not guaranteed to be semantically correct" — [DEV Community comparison](https://dev.to/rosgluk/structured-output-comparison-across-popular-llm-providers-openai-gemini-anthropic-mistral-and-k26)

### Inferences
- For iSelectStore's structured extraction use case (model/storage/color/battery%/damage tags as JSON fields), OpenAI's strict mode is probably the most dependable for *shape* reliability, but none of the three guarantee *content* reliability — a separate validation layer (e.g., regex-check storage capacity against a known enum of {64,128,256,512,1024}GB) will still be needed regardless of vendor.
- Given the contradictory claims about Claude's JSON mode found in secondary sources, iSelectStore's engineering team should verify directly against Anthropic's current docs/API version before building on a specific mechanism, since documentation appears to have changed recently (late 2025 per one source).

### Gaps
- No independently measured "schema-compliance rate in practice" (e.g., % of calls returning fully valid JSON on the first try) was found for any vendor on a vision+structured-output task specifically; all discussion found is about text-only structured outputs.
- Could not confirm from official Anthropic docs alone whether the forced-tool-call approach is now deprecated/legacy versus the native JSON-schema response format being the recommended path — would need a direct read of Anthropic's current API reference changelog.

---

## Key Question 3 — Current, officially documented pricing per image/token (as of 2026-12-06)

### Takeaway
All three LLM vendors bill vision input as tokens (not flat per-image fees), with image token counts varying by resolution/detail setting; OCR-specific services (Google Cloud Vision, AWS Textract) bill per image/page instead. Below are the clearest figures obtained directly from official vendor pages, each dated to the fetch; several pages did not fully load the needed table in this session, so some rows are marked unconfirmed/best-available.

### Cited Findings
**OpenAI** (checked 2026-12-06 via `developers.openai.com/api/docs/pricing`, which is where `platform.openai.com/docs/pricing` now 301-redirects):
- gpt-4o: $2.50 / 1M input tokens, $1.25 / 1M cached input, $10.00 / 1M output — [OpenAI developer pricing page](https://developers.openai.com/api/docs/pricing)
- gpt-4o-mini: $0.15 / 1M input, $0.075 / 1M cached input, $0.60 / 1M output — [same page]
- gpt-4.1: $2.00 / 1M input, $0.50 / 1M cached input, $8.00 / 1M output — [same page]
- gpt-4.1-mini: $0.40 / 1M input, $0.10 / 1M cached input, $1.60 / 1M output — [same page]
- gpt-4.1-nano pricing was not shown on the fetched page content.
- No flat per-image price exists; images are billed as input tokens, with the token count depending on resolution/detail level. OpenAI's own guidance points users to an "image input cost calculator" rather than publishing per-image dollar figures — [OpenAI developer pricing page](https://developers.openai.com/api/docs/pricing); corroborated by a third-party cost-of-tokens guide noting the same resolution/detail-dependent formula (dated, "early 2025" figures, should be re-verified) — [community.openai.com cost discussion](https://community.openai.com/t/api-ai-computer-vision-pricing-models-compared-visually/1372291)
- Note: by Dec 2026 the official pricing page also lists newer flagship models beyond GPT-4.1 (e.g., "gpt-6.2" variants at $8.00/$40.00 and $2.00/$10.00 per 1M input/output), confirming OpenAI has moved past GPT-4o/4.1 as its top-tier offering, though GPT-4o/4.1 remain listed and purchasable — [OpenAI developer pricing page](https://developers.openai.com/api/docs/pricing)

**Google Gemini** (checked 2026-12-06; `ai.google.dev/gemini-api/docs/pricing` redirects to `aistudio.google.com/docs/pricing`):
- Gemini 2.5 Pro (per a TechCrunch report on launch pricing, corroborated by a Google pricing snapshot found in search): $1.25 / 1M input tokens and $10 / 1M output tokens for prompts ≤200K tokens; $2.50 / 1M input and $15 / 1M output for prompts >200K tokens; batch pricing roughly half ($0.625 input / $5 output) — [TechCrunch](https://techcrunch.com/2025/04/04/gemini-2-5-pro-is-googles-most-expensive-ai-model-yet/) — **this figure was not confirmed directly against the live aistudio.google.com page in this session and should be re-verified**
- Gemini 2.5 Flash (standard tier, post-GA pricing per search aggregation): $0.30 / 1M input tokens (text, image, video), $1.00 / 1M for audio, $2.50 / 1M output — **also not directly confirmed on the live page in this session**
- Gemini 2.5 Flash-Lite (directly fetched from `aistudio.google.com/docs/pricing`): $0.10 / 1M input tokens for text/image/video, $0.30 / 1M for audio; output $0.40 / 1M including thinking tokens; batch pricing is half that — [Google AI Studio pricing page](https://aistudio.google.com/docs/pricing)
- Gemini 2.5 Flash Image (directly fetched): text/image input $0.30 / 1M tokens; image *output* priced per-image at $0.039/image (up to 1024×1024px, ≈1,290 tokens/image), batch $0.0195/image; **this model is flagged on Google's own page as deprecated, shutting down March 15, 2027**, with Google recommending "Gemini 3.1 Flash Lite Image" as the replacement — [Google AI Studio pricing page](https://aistudio.google.com/docs/pricing)
- This confirms Google has already moved to a "Gemini 3.x" generation by the Dec 2026 check date; the RFP's framing around "current Flash/Pro versions" should account for Gemini 3 already existing, not just 2.5.
- A 1024×1024 image consumes approximately 1,290 input tokens on Vertex AI's Gemini models (vs. an older, likely outdated figure of ~258 tokens/image from a developer forum) — [Google Cloud Vertex AI pricing (zh-CN mirror)](https://cloud.google.com/vertex-ai/generative-ai/pricing?hl=zh-cn)

**Anthropic Claude** (checked 2026-12-06; `anthropic.com/pricing` redirects to `claude.com/pricing`):
- The direct fetch of claude.com/pricing returned only consumer subscription plans (Free/Pro/etc.), not API per-token rates; the API rate table lives at `claude.com/pricing#api` or `platform.claude.com/docs/en/about-claude/pricing`, which this session could not fully load.
- Per a quote attributed to Anthropic's own pricing page in search results: Claude Sonnet 5's introductory rate of $2/$10 per million input/output tokens "is now the standard price," and a scheduled increase to $3/$15 planned for Sept 1, 2026 was cancelled — [search result citing platform.claude.com pricing page content]
- Third-party aggregators (not official, and disagreeing with each other) suggest, as of roughly Oct 2026: Claude Haiku ~$0.10–$1 / 1M input, ~$0.50–$5 / 1M output depending on version; Claude Opus ~$4–$5 / 1M input, ~$20–$25 / 1M output; a top-tier "Fable" model ~$10 / 1M input, ~$50 / 1M output — [Finout Anthropic pricing blog, Oct 2026](https://www.finout.io/blog/anthropic-api-pricing), [Eesel Anthropic pricing blog, Sept 2026](https://www.eesel.ai/blog/anthropic-api-pricing) — **both are secondary sources and disagree with each other on exact model-version-to-price mapping; treat as directionally indicative only, not authoritative**
- Image/vision tokens: images count as ordinary input tokens; a rough legacy estimate was tokens ≈ (width_px × height_px)/750, but Anthropic's French-locale vision docs note that current high-resolution models (named "Opus 4.7/4.8" and two "5"-series models in that doc) can use up to ~3× more image tokens than earlier models (4,784 vs. 1,568 tokens per image) — [Claude vision docs, FR locale, via search snippet](https://platform.claude.com/docs/fr/build-with-claude/vision)
- A third-party estimate (May 2026) put a typical phone product photo at ~6,636 image tokens on Claude — unverified, directional only.

**Google Cloud Vision OCR** (checked 2026-12-06; page fetch was truncated, figures below are from training-data recollection flagged explicitly as such, NOT independently confirmed this session):
- Historically: first 1,000 units/month free; ~$1.50 per 1,000 units for 1,001–5,000,000 units/month; ~$0.60 per 1,000 units for 5,000,001–20,000,000; custom pricing above that. `TEXT_DETECTION` and `DOCUMENT_TEXT_DETECTION` both billed as text-detection units. **These figures could not be confirmed against the live cloud.google.com/vision/pricing page in this session (page content was truncated on fetch) and must be re-verified before use in a feasibility report.**

**AWS Textract** (checked 2026-12-06, directly fetched from aws.amazon.com/textract/pricing, US West Oregon rates):
- Detect Document Text (plain OCR): $0.0015/page for first 1M pages/month, $0.0006/page after — [AWS Textract pricing page](https://aws.amazon.com/textract/pricing/)
- Analyze Document add-ons (per page, first 1M/month): Tables $0.015; Forms $0.05; Signatures $0.0035; Queries $0.015; Tables+Queries $0.020; Forms+Tables+Queries $0.070; Custom Queries $0.025 (all with lower post-1M rates) — [same page]
- AnalyzeID (identity-document extraction) pricing was not shown on the fetched page content; search results suggest a historical free-tier allowance of 100 pages/month but could not confirm the current per-page paid rate — [AWS Textract pricing search results]
- PII detection is not a listed Textract feature/price on the pricing page itself; AWS points toward Amazon Comprehend (a separate, separately-priced service) for PII/entity detection on extracted text — [AWS Textract pricing page + search corroboration]

**Tesseract**: open-source, self-hosted, no vendor pricing (compute cost only) — not independently re-verified this session since this is a well-known fact, not a claim needing a citation.

### Inferences
- For a small reseller's batch of a few hundred to a few thousand photos/screenshots per month, OCR-only costs (Google Cloud Vision, AWS Textract) are an order of magnitude cheaper per unit (~$0.0006–$1.50 per 1,000 units/pages) than full vision-LLM calls, but LLM vision calls are needed anyway for tasks 1 and 3 (model/color/damage recognition), which plain OCR cannot do. A hybrid approach (OCR for battery-% screenshots and IMEI/serial text; a vision LLM for model/color/damage) may be the most cost-effective architecture, but this is an inference, not something any source states directly.
- Pricing pages for all three major LLM vendors are moving targets (new model generations already superseding GPT-4.1 and Gemini 2.5 as of Dec 2026); any final feasibility report must re-check live pricing pages at write time rather than relying on this snapshot.

### Gaps
- Could not independently confirm current Gemini 2.5 Pro/Flash *text* per-token pricing directly from Google's own live page in this session (only Flash-Lite and the deprecated Flash-Image variant were directly fetched); figures given are from secondary aggregation and need re-verification.
- Could not independently confirm current Claude Sonnet/Opus/Haiku per-token API pricing directly from Anthropic's own live pricing page in this session (page returned only consumer subscription tiers on fetch); figures given are from secondary, mutually-disagreeing aggregator blogs and need re-verification directly against platform.claude.com/docs/en/about-claude/pricing.
- Could not confirm current Google Cloud Vision OCR pricing directly from the live page (fetch was truncated); figures given are flagged as potentially outdated recollection, not a citation.
- Could not confirm AWS Textract AnalyzeID (identity-document) per-page price or whether Amazon Comprehend's PII-detection pricing should be added for IMEI/serial redaction workflows.
- No official per-image flat-rate pricing exists at any of the three major LLM vendors — all bill by token — so "price per image" always depends on image resolution/detail setting and cannot be quoted as a single number without specifying that setting.

---

## Key Question 4 — Realistic latency per image/batch call

### Takeaway
No official vendor documentation found in this research gives latency SLAs or benchmark figures per image for vision calls; this remains essentially undocumented by all three vendors. No further source was found beyond general knowledge that batch APIs (available from OpenAI, Google, and Anthropic) trade latency (hours, not seconds) for roughly 50% cost savings, which is confirmed in principle by the batch-pricing rows seen in Key Question 3.

### Cited Findings
- Google's Gemini 2.5 Flash-Lite and Flash-Image batch pricing is exactly half of standard/synchronous pricing — [Google AI Studio pricing page](https://aistudio.google.com/docs/pricing) — this confirms batch mode exists and is cheaper, but the page gives no turnaround-time figure.
- Gemini 2.5 Pro batch pricing ($0.625 input / $5 output per 1M tokens vs. $1.25/$10 standard) is reported by a secondary aggregator, again with no latency figure — [search aggregation, unverified against live page]

### Inferences
- Because no vendor publishes per-image latency numbers, iSelectStore cannot plan pipeline throughput from documentation alone and would need to measure real round-trip latency empirically against its own account/region/rate-limit tier before committing to a synchronous (real-time) vs. batch (overnight) import architecture.

### Gaps
- No official latency figures (p50/p95 response time per image, or per-batch-job turnaround time) were found for OpenAI GPT-4o/4.1, Gemini 2.5/3, or Claude vision calls.
- No data found on Google Cloud Vision OCR or AWS Textract latency per page/image from official docs in this session.
- This entire key question is effectively unanswered from public vendor documentation and would need direct empirical testing (not further web research) to resolve.

---

## Key Question 5 — Published research/benchmarks/vendor documentation on IMEI/serial-number detection and redaction via vision models or OCR: solved, partially solved, or untested? (recall/false-negative focus)

### Takeaway
This is a **partially-solved-at-best, and essentially untested for this exact use case** problem. No vendor or independent benchmark exists for IMEI/serial-number detection-for-redaction specifically. The single closest academic benchmark found — PHI (protected health information) redaction in medical images using GPT-4o and Gemini 2.5 Flash — shows recall in the 94–99% range depending on model/dataset, meaning even the best setups still *miss* roughly 1–3% of sensitive text instances (and up to ~14–16% for a weaker open model), and the paper's authors explicitly warn that general vision-language models are "not specifically trained for multi-object localization," which "increases the risk of incomplete text detection." A 1-3%+ miss rate is a real, documented recall gap — not a solved problem — and translates directly to a non-trivial number of IMEI/serial numbers leaking onto public listings at any meaningful volume.

### Cited Findings
- No OpenAI, Google, or Anthropic documentation addresses IMEI or serial-number detection/redaction as a named capability or feature; this was confirmed by direct searches turning up no vendor pages on the topic.
- AWS Textract's pricing/feature pages do not list PII detection as a Textract feature at all; AWS directs PII/entity-detection needs to the separate Amazon Comprehend service, which has its own (unconfirmed in this session) pricing — [AWS Textract pricing page](https://aws.amazon.com/textract/pricing/)
- The most relevant available quantitative study is an arXiv paper (Nov 2025) on redacting burned-in PHI in medical radiology images using GPT-4o, Gemini 2.5 Flash, and Qwen2.5-VL-7B in a localize→extract→classify pipeline, tested on two datasets (RadPHI-test, 1,000 synthetic images; MIDI, 550 images with denser text) — [arXiv 2511.02014v2](https://arxiv.org/html/2511.02014v2)
  - Recall (instance-level, averaged over 5 runs): GPT-4o 98.8%/99.3% (RadPHI-test, two pipeline setups) and 98.5%/97.7% (MIDI); Gemini 2.5 Flash 96.7%/97.2% (RadPHI-test) and 98.8%/98.5% (MIDI); Qwen2.5-VL-7B 94.3%/95.3% (RadPHI-test) and 85.8%/84.3% (MIDI) — derived false-negative rates range from ~0.7% (best GPT-4o case) to ~15.7% (worst Qwen case) — [same source]
  - Documented failure modes directly causing missed detections: very small text (under ~12px) hurts recognition for both GPT-4o and Gemini; digit misreads can turn an identifying string into something that doesn't look identifying (e.g., a date misread so it no longer parses as PHI); API errors/hallucinations/parsing failures also cause silent drops, "especially on MIDI" — [same source]
  - The paper's authors explicitly state general LMMs are "not specifically trained for multi-object localization," which "increases the risk of incomplete text detection in medical images" — directly supporting skepticism that a model "reading" a number correctly once is not the same as "catching" every instance that needs redacting — [same source]
  - The paper does not separately report localization-only recall (it reports combined localize+extract+classify recall), so the true "did we even find the region containing the number" miss rate could be lower (worse) than the headline recall number suggests, since classification errors could mask localization successes or vice versa — [same source]
- No benchmark, paper, or dataset specific to **IMEI numbers** or **device serial numbers** (as opposed to medical PHI, or general OCR) was found in this research. Roboflow Universe hosts several "serial number detection" computer-vision datasets/models, but none publish accuracy figures in the pages found — [Roboflow Universe search results, various dataset pages]
- Salesforce's Einstein OCR (a non-generative, non-LLM commercial OCR product) names "serial number" as a use case category but reports only general entity-recognition F1 (79.61 research-benchmark, 85.78 fixed-vocabulary), not a redaction-recall figure, and is a different product class from GPT-4o/Gemini/Claude — [Salesforce Einstein OCR model card](https://developer.salesforce.com/docs/analytics/einstein-vision-language/guide/einstein-ocr-model-card.html)

### Inferences
- The PHI-redaction paper is the best available proxy evidence, but it is a proxy, not direct evidence: medical imprint text (date stamps, patient ID overlays burned directly into pixel data, usually high-contrast) is not the same visual problem as an IMEI/serial printed on a product label, sticker, or shown in a phone Settings screen (different fonts, glare, angle, partial occlusion, small print). The 1–3% miss rate found there should be treated as a *floor*, not a realistic expectation, for iSelectStore's messier real-world photos.
- Because no source reports localization-only recall, and because the paper's own authors flag multi-object localization as a general LMM weakness, it is reasonable to infer that a single-pass "ask the vision model to find and redact the IMEI" approach will under-perform a purpose-built text-localization step (e.g., a dedicated OCR/detection model first, then masking by bounding box) — this is an inference built from the paper's stated caveats, not a tested recommendation.
- Given that even the best documented recall (~99%) still implies roughly 1-in-100 misses, and that IMEI/serial leakage is a genuine privacy/security requirement (per the task brief), a single-model/single-pass pipeline is very unlikely to be an acceptable sole safeguard; a defense-in-depth design (e.g., multiple independent passes/models cross-checked, deterministic regex pattern-matching on any OCR'd text as a backstop for IMEI's known 15-digit Luhn-checkable format, plus a mandatory human review step before any photo goes live) would be a reasonable recommendation to a feasibility report, though this exceeds what the available evidence has directly "solved."

### Gaps
- No benchmark, paper, or vendor documentation was found that tests IMEI or serial-number detection/redaction directly (as opposed to the medical-PHI proxy study).
- No data found on false-negative/miss rates specifically for text-on-a-label-or-sticker-in-a-product-photo (the iSelectStore scenario) as opposed to burned-in digital text overlays (the medical-imaging scenario) — these are visually different problems and the gap matters for risk assessment.
- No vendor (OpenAI moderation API, Google Cloud DLP, AWS Comprehend/Textract PII features) was found to publish a recall/false-negative figure for any PII-detection feature as applied to images; Google Cloud DLP and OpenAI's moderation API were not directly investigated for image-based redaction features in this session due to time/tool-call constraints — this is a meaningful gap a follow-up researcher should close (specifically: does Google Cloud DLP have an image-de-identification / "image redaction" feature with documented accuracy, and does it cover alphanumeric serial-style strings rather than just named-entity PII like names/addresses?).
- No information was found on whether any vendor's moderation/PII tooling is tuned for alphanumeric identifier strings (IMEI, serial numbers) at all, as opposed to named entities (names, emails, phone numbers, credit cards) which is what most PII-detection products are built and benchmarked for; this is a strong candidate explanation for why no redaction-recall benchmark exists for this specific string type, and should be flagged prominently in the final feasibility report as "essentially untested, treat as unsolved."
