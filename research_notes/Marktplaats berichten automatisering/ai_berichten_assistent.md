# AI-assisted Marktplaats seller-outreach drafting for iSelectStore (Twan's style, human-reviewed drafts)

## Best current techniques for "style transfer" from a person's chat history, and practicality for a small business

### Takeaway
For a small operation sending tens of messages a day, the most practical approach is a persistent system prompt with explicit style guidelines plus a curated set of few-shot example messages (not raw fine-tuning or full RLHF) — academic evidence shows plain few-shot prompting alone is a weak way to capture an individual's implicit writing style, and richer "style-profile" extraction beats naive few-shot, but full fine-tuning/LoRA training is disproportionate engineering effort for modest volume.

### Cited Findings
- A 2025 study testing LLMs on 400+ real authors found LLMs "still struggle to imitate the implicit writing styles of everyday authors" from sample-based (few-shot-style) prompting, and the authors call for better personalization methods — [Catch Me If You Can? Not Yet (arXiv 2509.14543)](https://arxiv.org/html/2509.14543v1)
- A comparison of four inference-time personalization methods found a two-stage "extract an abstract style profile, then generate" approach scored 0.542 vs 0.433 for plain few-shot prompting on a style-match metric — [Theory-Grounded Evaluation Exposes the Authorship Gap in LLM Personalization (arXiv 2604.26460)](https://arxiv.org/pdf/2604.26460)
- A study on style adapters found that prompts loaded with many few-shot examples can degrade instruction-following ability — [StyleAdaptedLM (arXiv 2507.18294)](https://arxiv.org/html/2507.18294v1)
- One proven alternative trains style-specific LoRA adapters on a base/instruction-tuned model, merging them to preserve instruction-following while adding the target style — [StyleAdaptedLM (arXiv 2507.18294)](https://arxiv.org/html/2507.18294v1)
- The "TICL" method starts with few-shot in-context learning, then has the model generate output and critique its own stylistic fit iteratively, reporting win rates up to 91.5% against prior state-of-the-art on writing tasks including emails (LLM-as-judge pairwise comparison) — [arXiv 2502.08972](https://arxiv.org/pdf/2502.08972v1)

### Inferences
- For iSelectStore's volume (tens of conversations/day), a practical stack is: (1) a persistent system prompt encoding Twan's tone/register rules (formality, use of emoji, typical openers/closers, negotiation phrasing patterns in Dutch), derived by having a human or LLM summarize patterns from a sample of his past chats into an explicit "style profile" rather than dumping raw transcripts; (2) 5–15 curated few-shot examples of his real replies to similar situations (price haggling, battery-health questions, "is it nog beschikbaar" etc.), refreshed periodically; (3) optionally the TICL-style self-critique loop (draft → critique against style profile → revise) for an extra quality pass at minimal added cost given short message lengths.
- True fine-tuning or LoRA training is justified only if message volume grows substantially and/or the style-profile + few-shot approach plateaus — the engineering, data-curation, and retraining-maintenance overhead is hard to justify for "tens of conversations per day."

### Gaps
- No source directly tested this exact approach (persistent system prompt + style profile + few-shot) on Dutch-language, commerce-negotiation chat specifically; all cited studies are on English or general writing tasks. This is inferred, not proven for this exact use case.
- No data found on how many example messages are optimal for a single-person style-match task, or how quickly style profiles degrade/need updating over time.

## Realistic cost per message and monthly cost at 50–150 conversations/day

### Takeaway
For short conversational drafting (a few hundred tokens of context + a short reply), per-message API cost is consistently sub-cent across Anthropic, OpenAI, and open-weight-via-Groq options; at even the highest end of the stated 50–150 conversations/day range with multiple messages per conversation, realistic monthly spend lands in the low tens of dollars for frontier small/mid models, and under $10/month for the cheapest viable models — token pricing itself is not the limiting cost factor for this use case.

### Cited Findings
- Anthropic's official pricing page (fetched directly) lists, per million tokens, input/output: Claude Haiku 4.5 $1/$5; Claude Haiku 5.5 $0.10/$0.50 (for prompts ≤100k tokens, $0.50/$2.50 above that); Claude Sonnet 5 $2/$10 (confirmed as the permanent price, the planned Sept 2026 increase to $3/$15 was cancelled); Claude Sonnet 5.5/5.6 $2/$10; Claude Opus 5/5.5/5.6 $4–5/$20–25 — [Claude Platform pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Same source: prompt caching cache-hit reads cost as little as 0.025x–0.1x of base input price depending on model (e.g., $0.20/MTok cache-hit read on Sonnet 5.6 vs $2/MTok base input); Batch API gives a flat 50% discount on both input and output tokens — [Claude Platform pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- OpenAI's GPT-5 mini is reported (third-party aggregators, not Anthropic/OpenAI-equivalent first-party confirmation) at roughly $0.25/1M input and $2.00/1M output tokens standard, with cached input around $0.025/1M and batch pricing around $0.125/$1.00 — [economize.cloud](https://www.economize.cloud/resources/open-ai/pricing/gpt-5-mini/), [anotherwrapper.com](https://anotherwrapper.com/llm-pricing/gpt-5-mini-2025-08-07)
- Groq-hosted open-weight models are reported as: Llama 3.1 8B Instant ≈ $0.05/1M input, $0.08/1M output; Llama 3.3 70B Versatile ≈ $0.59/1M input, $0.79/1M output — [CloudZero Groq pricing blog](https://www.cloudzero.com/blog/groq-pricing/)
- OpenRouter's pricing for the same open-weight models varies by underlying provider rather than being fixed — [hostfleet.pages.dev comparison](https://hostfleet.pages.dev/openrouter-vs-together-vs-groq-vs-fireworks/)
- Google's Gemini Flash tier is reported at roughly $0.375/1M input (API, through end of 2026, rising to $0.75 on Jan 1 2027) with a 50% Batch API discount — [ai.google.dev pricing results](https://ai.google.dev/gemini-api/docs/pricing) (search snapshot, official page not directly confirmed in this research)

### Inferences
- A single reply-drafting call for this use case (system prompt/style profile ~1,000–2,000 tokens with caching, ad data ~200–400 tokens, conversation history ~300–800 tokens, output ~100–250 tokens) plausibly totals on the order of 1,500–3,000 billed input tokens and 100–250 output tokens per turn once prompt caching is used for the repeated style-profile/system-prompt portion.
- Rough order-of-magnitude cost per drafted reply: well under $0.01 on Claude Haiku 5.5, Claude Sonnet 5 (~$0.005–0.01 with caching), GPT-5 mini, or Gemini Flash; under $0.001 on Groq Llama 3.1 8B. Even at the upper end of the stated volume (150 conversations/day × perhaps 4–6 back-and-forth messages each = 600–900 drafts/day ≈ 18,000–27,000 drafts/month), monthly API spend would plausibly be in the $10–$150/month range on mainstream models (Sonnet/Haiku/GPT-5-mini/Gemini Flash) and a few dollars/month on Groq open-weight models — this is an estimate derived from the cited per-token rates, not a measured real-world bill, and actual token counts (especially with a long style profile or long ad descriptions) could push it higher.
- Prompt caching (Anthropic) or equivalent context-caching (Gemini) meaningfully reduces cost here because the style-profile/system-prompt is large relative to the variable per-message content and is reused across nearly every call — this is a clear lever to pull regardless of provider choice.

### Gaps
- No source gives an actual measured cost for a real-world short-form Dutch negotiation-chat drafting deployment; all cost figures here are derived/estimated from published per-token rates, not empirical billing data for this use case.
- OpenAI's and Google's official first-party pricing pages could not be directly fetched in this research (only third-party aggregator search snippets, which disagreed on some figures) — costs for GPT-5 mini and Gemini Flash should be verified against openai.com/api/pricing and ai.google.dev/gemini-api/docs/pricing before budgeting.

## Reliably extracting structured ad data (price, product, battery %, condition) to ground the AI's reply

### Takeaway
There is no public, documented official Marktplaats API for this; third-party scraper services (e.g., on Apify) claim to read Marktplaats' internal/public API and commonly expose price, price type, condition, and description fields, but condition/battery-specific fields are often blank or embedded only in free text, meaning a production system should treat scraped fields as unreliable and apply an LLM-based or rule-based extraction + verification layer on the ad's raw title/description before trusting any number.

### Cited Findings
- Multiple third-party scraper listings state there is no official public Marktplaats API, and that they scrape Marktplaats' internal API or public pages, data that "may change without notice" — [Apify marktplaats-scraper listings](https://apify.com/lowlanddata/marktplaats-scraper.md)
- Commonly exposed fields across scrapers: price (EUR) and price type (fixed/bidding/free), normalized condition categories (e.g. new/like_new/used), seller, location/GPS, images, posting date, and URL — [Apify bovi/marktplaats-listings-scraper](https://apify.com/bovi/marktplaats-listings-scraper), [Apify studio-amba/marktplaats-scraper](https://apify.com/studio-amba/marktplaats-scraper)
- Condition and delivery-method fields "may be empty if the seller didn't fill them in," and granular attributes (e.g., specific product details) may exist only embedded in the title/description text rather than as structured fields — [Apify scraper notes](https://apify.com/studio-amba/marktplaats-scraper)
- One provider notes a hard limit of 5,000 results per query on its API-backed scraper — [Apify listing](https://apify.com/abotapi/marktplaats-nl-scraper.md)
- On LLM-based extraction reliability generally: a financial-document extraction paper found requiring the model to return a verbatim supporting quote for each extracted numeric value, then mechanically verifying that quote appears in the source text, stops invented numbers, though it does not stop "Phantom Metrics" (a real number attached to a wrong/fabricated label) — [arXiv 2603.04663](https://arxiv.org/pdf/2603.04663)
- A structured-extraction pipeline for scientific data found schema-guided JSON outputs still contained errors (e.g., decimal-place mistakes), and mitigated this by re-submitting only the flagged field with explicit expected units/ranges for correction — [arXiv 2605.09927](https://arxiv.org/pdf/2605.09927)
- A web-data-extraction benchmark found structured formats like JSON give "more reliable paths to information" than unstructured formats, but format choice alone does not guarantee hallucination-free output — [NEXT-EVAL, arXiv 2505.17125](https://arxiv.org/pdf/2505.17125)

### Inferences
- A robust pipeline for iSelectStore would: (1) fetch the ad's raw title + description + any structured fields a scraper provides, (2) run an LLM extraction step constrained to JSON schema (price, battery %, product model, condition notes) that must also return a verbatim quote/snippet from the source text backing each field, (3) programmatically verify each quote appears in the source, discarding or flagging any field that fails verification, and (4) pass only the verified structured data (never free-text paraphrase) into the reply-drafting prompt, explicitly labeling it as "ground truth" so the model is steered away from inventing numbers.
- Given Marktplaats has no documented official API, the system's ad-scraping layer (whether self-built or via a third-party service) is itself a standalone technical and legal-compliance risk area (see below and ToS caveat), not just a data-quality issue.

### Gaps
- No source confirms whether Marktplaats' terms of service permit automated scraping/API access for this kind of business use; vendors explicitly disclaim responsibility and tell users to check ToS/GDPR themselves. This is a legal question outside the scope of pure technical feasibility research and was not resolved.
- No source documents Marktplaats exposing a battery-health field as structured data specifically for Apple products — battery percentage is very likely only ever present in free-text description/title, making the quote-verification extraction approach above important rather than optional.

## Best practices / existing tools for "AI drafts reply, human approves before sending" and human-edit rates

### Takeaway
This UX pattern ("always-draft, human reviews/edits/sends") is well-established in production products (Gmail's native AI drafting, Superhuman Auto Drafts, Intercom Fin's "Human in the Loop" confidence-threshold escalation), and the only concrete quantitative edit-rate data found is Superhuman's self-reported figures, which should be treated as directional marketing data rather than rigorously verified.

### Cited Findings
- Superhuman's co-founder stated in testing that 40% of auto-generated drafts were sent within a day, and of those, 60% went out with no manual edit; a secondary summary describes this as "60% sent unedited," though the two sources phrase the denominator differently and should be reconciled with the original announcement before being quoted as fact — [TechCrunch, Superhuman Auto Drafts](https://techcrunch.com/2026/07/14/superhumans-new-auto-draft-feature-almost-makes-me-like-ai-replies/), [Latent Space wiki summary](https://latent.space/wiki/superhuman-ddf4b158/)
- The same wiki summary reports users saved roughly nine minutes per draft — [Latent Space](https://latent.space/wiki/superhuman-ddf4b158/)
- Superhuman's product page confirms drafts sit in the thread awaiting human review/edit/send, never auto-sending — [Superhuman Email Assistant](https://superhuman.com/agents/email-assistant)
- A hands-on review notes the AI can be "too agreeable" (e.g., overly warm replies to low-quality inbound pitches), explicitly cited as the reason a human-approval step is kept — [TechCrunch review](https://techcrunch.com/2026/07/14/superhumans-new-auto-draft-feature-almost-makes-me-like-ai-replies/)
- Gmail's native AI drafts a reply from context and the user chooses to send, edit, or ignore it; Fortune reports Google's roadmap is moving toward "suggesting actions for approval" as models improve, implying today's baseline is already approval-gated — [Fortune interview with Gmail's Blake Barnes](https://fortune.com/2026/03/06/google-gmail-ai-inbox-blake-barnes-interview/)
- Intercom Fin assigns a confidence score (Low to Very High) to each answer it's about to send; if confidence falls below a business-configured threshold, Fin holds the answer and escalates to a human teammate instead of sending, passing full conversation history plus an AI-generated summary — [Intercom Help Center, Human in the Loop](https://www.intercom.com/help/en/articles/16198358), [Intercom security page](https://intercom.com/en/security)
- Intercom's guidance specifically warns against setting the threshold to catch everything with nobody monitoring the escalation queue, and recommends a named owner watching it — [Intercom Learning Center](https://www.intercom.com/learning-center/ai-human-collaboration-procedures-handoffs)

### Inferences
- For iSelectStore, the proven pattern to copy is: always generate a draft + (optionally) a suggested counter-offer number, present it inline for one-click approve/edit/send, and never auto-send — this mirrors Superhuman, Gmail, and Intercom Fin's common design, none of which auto-send to an external party without a human click.
- A confidence-threshold-style escalation (as in Intercom Fin) is a reasonable addition once usable volume exists: e.g., auto-flag-for-extra-scrutiny any draft that proposes a discount beyond a set percentage of asking price, rather than trying to build true model-confidence scoring from scratch.

### Gaps
- No independently audited (non-vendor) measurement of draft-edit rates was found for any of these tools; all figures are vendor self-reported or from hands-on reviews of vendor claims, not third-party academic/industry audits.
- No data found specifically for Front's AI features' edit rates — search did not surface this; treat as an unresearched gap.

## Known failure modes / risks of AI-drafted negotiation messages and mitigations

### Takeaway
The clearest documented evidence of risk comes from an academic benchmark of LLM buyer/seller negotiation agents, which found that weaker models systematically reach worse outcomes (including accepting below-cost prices and failing to reach agreement) due to limited numerical reasoning and instruction-following failures — reinforcing that any AI-proposed price/counter-offer must pass through a human or a hard rule-based guardrail before being sent, exactly as Intercom Fin and Superhuman do with confidence/approval gating.

### Cited Findings
- "The Automated but Risky Game" (arXiv 2506.00073) simulated LLM buyer and seller agents negotiating over real consumer products and found more capable models consistently secure better deals than weaker ones, raising concerns this could reinforce disparities between users of cheaper vs. more capable models — [arXiv 2506.00073](https://arxiv.org/html/2506.00073v1)
- Documented risks from that study: sellers accepting prices below cost, buyers overpaying (sometimes above retail), negotiations stalling without agreement, and "early concessions" where higher-budget agents compromise too readily instead of holding out for a better deal — [arXiv 2506.00073](https://arxiv.org/html/2506.00073v1)
- The paper's authors attribute these failures to "limited numerical reasoning and occasional failures in instruction-following," which they say exposes users to financial risk — [arXiv 2506.00073](https://arxiv.org/html/2506.00073v1)
- An outside researcher (Hancheng Cao), quoted by MIT Technology Review, cautions the experiments were run in simulated environments that "may not fully capture the complexity of real-world negotiations" — [MIT Technology Review](https://www.technologyreview.com/2025/06/17/1118910/ai-price-negotiation/amp/)
- Separately, existing production tools mitigate analogous risk not through negotiation-specific guardrails (none documented) but through generic human-approval gating: Intercom Fin's confidence threshold escalates uncertain answers to a human rather than sending them — [Intercom Help Center](https://www.intercom.com/help/en/articles/16198358)

### Inferences
- For iSelectStore, the single most important, evidence-backed mitigation is structural, not a clever prompt: never let the AI commit to a price or send a message autonomously — require human click-to-send for every message that contains or implies a financial commitment (price, discount, "deal"). This is consistent with every production pattern found (Superhuman, Gmail, Intercom Fin) and directly addresses the exact failure mode the negotiation-agent study documents (bad prices from limited numerical reasoning).
- A simple rule-based guardrail layer (e.g., hard-block or flag-for-extra-review any AI-suggested counter-offer below X% of the ad's listed price, or any draft that contains words suggesting "definitief akkoord"/firm agreement) is a lightweight way to catch the exact failure modes the academic paper found (below-cost acceptance, over-eager concession) without needing a trained confidence model.
- Sarcasm/hesitation misreading and "too pushy/rude" tone risks were not covered by any source found in this research; this should be treated as an unverified but plausible risk based on known general LLM weaknesses in tone calibration, not a documented finding.

### Gaps
- No source specifically documents AI misreading sarcasm or seller hesitation in a chat-negotiation context, nor rude/pushy tone failures in AI drafting tools — this is a plausible but unverified risk, not one this research found direct evidence for.
- No negotiation-specific guardrail research (e.g., a dedicated "price-sanity-check" module for AI negotiation agents) was found; mitigations cited above are inferred by analogy to general human-in-the-loop AI products, not validated for the negotiation use case specifically.

## Learning from accepted-vs-rejected draft history over time (feedback loop) — simplest viable version for a small team

### Takeaway
Full RLHF is explicitly described as too heavy for a small team (requiring large-scale training infrastructure and large human-labeling teams); the simplest viable version for iSelectStore is to log every accepted draft as a new few-shot/style-profile example (lightweight, no training needed) and only consider DPO-style preference-pair training on accepted-vs-rejected pairs if that plateaus.

### Cited Findings
- General RLHF sources describe full RLHF as "reasonably complicated" to implement at scale, typically requiring a large team of human labelers and a separate reward-model training loop — [SDSU CS668 lecture notes](https://eli.sdsu.edu/courses/spring26/cs668/notes/D20%20Reinforcement%20Learning%20&%20LLM.pdf)
- Direct Preference Optimization (DPO) trains directly on a static dataset of (chosen, rejected) response pairs, removing the need for a separate reward model and the full RL loop — a lighter-weight alternative than classic RLHF — [SDSU lecture notes](https://eli.sdsu.edu/courses/spring26/cs668/notes/D20%20Reinforcement%20Learning%20&%20LLM.pdf)
- A 2025 paper on customizing LLMs for specific tasks found that supervised fine-tuning (SFT) using instruction + human-written-response pairs can significantly optimize performance on customized downstream tasks, suggesting accepted drafts alone (used as supervised examples) can deliver meaningful gains before adding rejected-example preference training — [arXiv 2504.12501](https://export.arxiv.org/pdf/2504.12501)
- Nathan Lambert's RLHF book (as referenced in search results) states there is no universal, exact recipe for doing RLHF for a specific need, and notes a sizable industry exists specifically to sell RLHF-as-a-service, reinforcing that DIY full RLHF is a significant undertaking — [search result summary citing Lambert's RLHF book]

### Inferences
- Simplest viable version for iSelectStore, in increasing order of effort: (1) No training at all — just append each human-approved, lightly-edited draft to the rotating few-shot example set / style profile used in the prompt (zero ML infrastructure, immediate and cheap); (2) once enough volume accumulates, periodically run a hosted supervised fine-tuning job (most major providers, including Anthropic and OpenAI, offer hosted fine-tuning APIs) using only the accepted/approved final messages as target outputs; (3) only if that plateaus, build a DPO-style preference dataset from matched accepted-vs-rejected draft pairs for the same incoming message, which is a natural byproduct of a human-review UI that logs both the AI draft and the human's final sent version.
- Because DPO/SFT both require a structured log of (input context, AI draft, human-edited-or-approved final version), the most important immediate technical investment is not a training pipeline but instrumenting the review UI to reliably capture this triplet from day one — this makes any future fine-tuning option possible later without re-engineering data collection.

### Gaps
- No source gives a concrete minimum-viable dataset size (how many accepted/rejected examples) needed before SFT or DPO yields a noticeable quality improvement for a short-form conversational style-matching task — this figure was not found and would need to be determined empirically.
- No source addresses whether hosted fine-tuning (e.g., Anthropic's or OpenAI's fine-tuning APIs) is available/cost-effective at the very low volumes (tens of examples per week) a business like iSelectStore would initially generate — this is an open question for direct verification on each provider's current fine-tuning documentation and minimum-data requirements.

## Dutch-language quality note (cross-cutting; relevant to multiple questions above)

### Takeaway
Dutch-specific LLM evaluation lags far behind English and is mostly covered by older, narrower academic benchmarks rather than current head-to-head rankings of frontier commercial models (Claude/GPT/Gemini) on natural Dutch conversational writing — no study found directly ranks these three providers' newest models on Dutch chat/negotiation quality, so any claim about which provider is "best in Dutch" for this use case is currently unverifiable from available sources.

### Cited Findings
- DUMB (Dutch Model Benchmark, 2023) tested 14 pretrained models on nine tasks spanning low/medium/high-resource task types and proposed a "Relative Error Reduction" metric rather than simple mean accuracy — [arXiv 2305.13026](https://arxiv.org/pdf/2305.13026)
- Fietje, a 2.7B-parameter Dutch-focused model trained on 28 billion Dutch tokens, was reported by its own authors to "at times compete with models twice its size" — a self-reported result from the model's own paper, not an independent comparison — [arXiv 2412.15450](https://arxiv.org/html/2412.15450v1)
- ChocoLlama adapted Llama-2/Llama-3 to Dutch and was evaluated on translated benchmarks plus a new Dutch benchmark graded by GPT-4o as judge — an indirect, LLM-judged evaluation, not human-rated — [arXiv 2412.07633](https://arxiv.org/html/2412.07633v1)
- The Fietje paper's authors explicitly state that "Dutch, and many non-English languages, has been struggling with LLM evaluation" — [arXiv 2412.15450](https://arxiv.org/html/2412.15450v1)
- A 2026-era Dutch word-puzzle benchmark (TSW-NL, 222 puzzles) found the strongest closed models clearly exceed human-annotator scores but are "still quite far from perfect" — a narrow puzzle-solving task, not representative of conversational writing quality — [arXiv 2611.22935](https://arxiv.org/pdf/2611.22935)

### Inferences
- Given the absence of a reliable current head-to-head Dutch-quality comparison between Claude, GPT, and Gemini frontier models, the practical recommendation is to pilot-test the actual candidate model(s) directly on a sample of Twan's real Dutch negotiation messages and have a native Dutch speaker (Twan himself) rate naturalness/tone, rather than relying on any benchmark claim about which provider is "better in Dutch" — no source in this research supports a confident ranking.

### Gaps
- No current (2026) independent benchmark comparing Claude Sonnet/Opus, GPT-5-family, and Gemini Flash/Pro specifically on natural Dutch informal/commercial chat writing was found. The EuroEval/ScandEval Dutch leaderboard was identified as a resource to check directly but was not itself fetched/verified in this research — this is a concrete follow-up action, not a finding.
