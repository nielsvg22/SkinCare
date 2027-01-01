# AI Vision API + Storage Cost Modeling for Bulk Product-Photo Recognition

All prices retrieved **2026-12-06**. AI API pricing changes frequently — re-check official pages before relying on these figures for budgeting.

Exchange rate used throughout: **1 EUR = 1.12 USD** (⇒ 1 USD = 0.893 EUR), from [exchange-rates.org](https://www.exchange-rates.org/Rate/EUR/USD) snapshot dated 2026-10-20 — the most recent dated figure a web search returned on 2026-12-06; no live same-day rate could be confirmed (see Gaps). Convert any revised USD figures by multiplying by 0.893.

---

## Key Question 1: Google Gemini's current, officially published pricing per image/token (input vs output, free tier and limits)

### Takeaway
Google's current primary Flash model (Gemini 3.8 Flash, introductory pricing through 2026) costs $0.75/MTok input and $3.75/MTok output; a cheaper legacy tier, Gemini 2.5 Flash-Lite, costs $0.10/MTok input and $0.40/MTok output. Both have a genuinely free tier (input and output both free), but Google could not confirm the exact free-tier RPM/RPD caps from search results — only that the free tier has "generous limits" and that free-tier traffic may be used to improve Google's products.

### Cited Findings
- Gemini 3.8 Flash (current-generation Flash): $0.75 / $3.75 per 1M tokens input/output through December 31, 2026; rising to $1.50 / $7.50 per 1M tokens from January 1, 2027 — [ai.google.dev/gemini-api/docs/pricing via aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- Gemini 3.6 Flash (previous generation): same $0.75/$3.75 introductory pricing through 2026, rising identically in 2027 — [aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- Gemini 3.5 Flash-Lite: $0.30/MTok input (text/image/video/audio), $2.50/MTok output — [aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- Gemini 3.1 Flash-Lite: $0.25/MTok input (text/image/video), $1.50/MTok output — [aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- **Gemini 2.5 Flash-Lite — the cheapest listed Flash-tier model**: $0.10/MTok input (text/image/video), $0.40/MTok output — [aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- Batch API gives a flat 50% discount on input and output for every Flash model listed — [aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- All Flash-tier models listed have a free tier where both input and output are free of charge; usage on the free tier "may be used to improve Google's products" for every Flash model checked — [aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- Images are billed at the same per-token rate as text for these models; the pricing page does not state an image→token conversion formula for the Flash text models — [aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- A commonly cited (non-official, third-party) tile-based formula for Gemini image tokenization: `tokens ≈ ceil(width/768) × ceil(height/768) × 258`, i.e. 258 tokens for an image that fits in one 768×768 tile — [DEV Community: Gemini API image token economics](https://dev.to/kushaagr/can-image-tokens-cost-less-than-text-tokens-explaining-gemini-api-image-token-economics-422c); a developer forum thread reports inconsistent real-world counts (e.g. a 384×128 image billed at 1,032 tokens instead of the predicted 258) — [Google AI developer forum thread](https://discuss.ai.google.dev/t/incorrect-image-token-calculation-results-in-overcharging/99312), so this formula is not fully reliable/current and is only used below as a stated modeling assumption.
- Rate limits vary by usage tier (Free, paid Tier 1+); RPD quotas reset at midnight Pacific time; free-tier has "no spend-based limit" (i.e., $0 billing) but is still request-rate capped — [ai.google.dev/gemini-api/docs/rate-limits](https://ai.google.dev/gemini-api/docs/rate-limits) (exact free-tier RPM/RPD numbers for Flash-Lite were not retrievable from search snippets)
- Grounding with Google Search (not used in this feature, noted for completeness) includes 5,000 free requests/month shared across Gemini 3.x models, then $14/1,000 — [search result summary citing ai.google.dev pricing](https://ai.google.dev/gemini-api/docs/pricing)

### Inferences
- Because image tokens are billed at the same rate as text, and the only usable image→token estimate found is the (unofficial, imprecise) ~258-tokens/tile figure, this note models **258 input tokens per downscaled product photo (≤768×768px)** plus **150 output tokens per photo** (short structured JSON: name/category/condition) as an explicit, stated assumption — not an official per-image flat rate. All dollar figures below using this assumption should be treated as directionally indicative, re-checked against `count_tokens` API calls in the live app before relying on them for budgeting.
- A "smart implementation" that resizes photos to ≤768px before sending to the API minimizes tokens-per-image under this formula; sending full-resolution multi-megapixel photos could multiply the image token cost several-fold (multiple tiles).
- Because the existing system already runs on Gemini's free tier, and free-tier RPM/RPD caps could not be confirmed here, the single biggest *operational* risk at higher volumes (120–500 products/month ⇒ 600–2,500 photo calls, or 120–500 calls if batched 5-per-call) is **hitting a per-minute or per-day request cap**, not necessarily cost — since the free tier is $0 regardless of caps. This needs confirming against the live AI Studio/Console rate-limit page for the specific model in use, not training knowledge.
- Using Gemini 2.5 Flash-Lite (cheapest paid tier) as a fallback once free-tier limits are hit, cost stays extremely low (sub-$0.25/month even at the top 500-product volume — see combined cost table below).

### Gaps
- Exact free-tier RPM (requests/minute) and RPD (requests/day) limits for Gemini 2.5 Flash-Lite / Gemini 3.8 Flash specifically could not be confirmed from available search results; the official rate-limits page exists (ai.google.dev/gemini-api/docs/rate-limits) but its exact current numbers were not returned in readable form.
- No official, current image→token conversion formula was found for any Gemini Flash model; the 258-tokens/tile figure used in calculations is third-party and reported as sometimes inaccurate.
- Could not determine which exact Gemini model version ("Flash" vs "Flash-Lite", or a specific numbered release) the existing system currently calls — this affects whether $0.75/$3.75 or $0.10/$0.40 per-MTok pricing applies once free-tier limits are exceeded.

---

## Key Question 2: OpenAI GPT-4o/GPT-4.1 vision pricing

### Takeaway
GPT-4o costs $2.50/MTok input and $10.00/MTok output; GPT-4.1 costs $2.00/MTok input and $8.00/MTok output. OpenAI's pricing page does not publish a separate image-token conversion rate for either model — images are billed as tokens via an undocumented (for these models) conversion, and OpenAI points developers to its own cost calculator rather than a stated formula.

### Cited Findings
- GPT-4o: $2.50/MTok input, $10.00/MTok output — [developers.openai.com/api/docs/pricing](https://developers.openai.com/api/docs/pricing)
- GPT-4o-mini: $0.15/MTok input, $0.60/MTok output — [developers.openai.com/api/docs/pricing](https://developers.openai.com/api/docs/pricing)
- GPT-4.1: $2.00/MTok input, $8.00/MTok output — [developers.openai.com/api/docs/pricing](https://developers.openai.com/api/docs/pricing)
- GPT-4.1-mini: $0.40/MTok input, $1.60/MTok output — [developers.openai.com/api/docs/pricing](https://developers.openai.com/api/docs/pricing)
- GPT-4.1-nano pricing is not listed on the current pricing page — [developers.openai.com/api/docs/pricing](https://developers.openai.com/api/docs/pricing)
- The pricing page gives no separate image/vision input token rate for GPT-4o or GPT-4.1; it refers developers to an image-input cost calculator instead of a published formula — [developers.openai.com/api/docs/pricing](https://developers.openai.com/api/docs/pricing)
- Batch API processing is reported elsewhere to cut token costs ~50%, and cached input is cheaper than standard input — [community/third-party summary](https://community.openai.com/t/gpt-4o-mini-vision-api-high-prompt-token-usage-in-batch-process/1149227/4) (not independently confirmed on the official pricing page in this pass)

### Inferences
- Since no official current image-token formula exists for GPT-4o/4.1, this note applies the **same illustrative assumption used for Gemini** (258 input tokens + 150 output tokens per downscaled photo) purely to produce a like-for-like cost comparison across providers. This is explicitly an approximation, not an OpenAI-published rate, and real GPT-4o/4.1 image billing (historically tile-based with a base token charge plus per-tile charges) is likely to differ, probably upward, from this simplified figure.
- Under that shared assumption, GPT-4o/4.1 vision costs come out roughly 3–20x more expensive per photo than Gemini Flash/Flash-Lite at these token rates (see combined table), consistent with Gemini Flash being marketed as the cheap/high-volume tier and GPT-4o/4.1 as a premium vision tier.

### Gaps
- No official, current image→token formula for GPT-4o or GPT-4.1 was found; OpenAI's own documentation defers to a cost calculator rather than a stated rate.
- GPT-4.1-nano price was not visible on the fetched page (listed as "not shown" in the page content retrieved).
- Could not confirm the stated 50% batch discount directly against OpenAI's own current pricing page (only via a secondary community reference).

---

## Key Question 3: Anthropic Claude vision pricing (current model naming)

### Takeaway
Anthropic's current cheapest/fastest model, Claude Haiku 5.5, is priced at $0.10/MTok input and $0.50/MTok output for prompts up to 100,000 tokens (rising to $0.50/$2.50 for longer prompts) — making it the cheapest of the three major vision-capable providers compared here, on par with Gemini 2.5 Flash-Lite. Claude Haiku 4.5 (previous generation) is $1.00/$5.00 per MTok. Anthropic's pricing page bills images as standard input tokens but does not give a separate per-image flat rate; there is no free tier for the Claude API.

### Cited Findings
- Claude Haiku 5.5 (prompts ≤100,000 tokens): $0.10/MTok input, $0.50/MTok output — [platform.claude.com/en/docs/about-claude/pricing](https://platform.claude.com/en/docs/about-claude/pricing)
- Claude Haiku 5.5 (prompts >100,000 tokens): $0.50/MTok input, $2.50/MTok output — [platform.claude.com/en/docs/about-claude/pricing](https://platform.claude.com/en/docs/about-claude/pricing)
- Claude Haiku 4.5 (previous generation): $1.00/MTok input, $5.00/MTok output — [platform.claude.com/en/docs/about-claude/pricing](https://platform.claude.com/en/docs/about-claude/pricing)
- Claude Sonnet 5 (mid-tier, for reference): $2.00/MTok input, $10.00/MTok output — [platform.claude.com/en/docs/about-claude/pricing](https://platform.claude.com/en/docs/about-claude/pricing)
- Batch API gives a 50% discount on both input and output for every model, e.g. Claude Haiku 5.5 batch = $0.05/$0.25 (≤100k tokens) — [platform.claude.com/en/docs/about-claude/pricing](https://platform.claude.com/en/docs/about-claude/pricing)
- "The Claude API has no free tier or self-serve trial, and new accounts don't include free credits" — minimum purchase is $5 USD, or use monthly API credits bundled with a Claude Max/Ultra/Team subscription — [platform.claude.com/en/docs/about-claude/pricing](https://platform.claude.com/en/docs/about-claude/pricing)
- Images are billed as standard input tokens per the vision documentation referenced from the pricing page (resolution affects token cost), but no flat per-image rate is given on the pricing page itself — [platform.claude.com/en/docs/about-claude/pricing](https://platform.claude.com/en/docs/about-claude/pricing) (cross-referencing its own vision token-cost section)

### Inferences
- Applying the same 258-input/150-output-token illustrative assumption used for the other two providers, Claude Haiku 5.5 comes out as the single cheapest option in this comparison (cheaper than Gemini 3.8 Flash, comparable to Gemini 2.5 Flash-Lite) — but unlike Gemini, Claude has **no free tier at all**, so every call costs money from the first request.
- For a small single-reseller operation already relying on Gemini's free tier, switching to or supplementing with Claude Haiku would convert a currently-$0 cost into a small but non-zero one (see combined table), in exchange for no rate-limit risk tied to a shared free pool.

### Gaps
- No official per-image flat-rate or tokens-per-image formula was found on Anthropic's pricing page; the exact resolution→token conversion used in the calculations below is borrowed from the Gemini tile estimate purely for comparability, not Anthropic-specific.
- Did not independently verify the vision token-cost documentation page's own resolution/token table (out of scope budget for this pass) — flagged here as a gap if more precision is needed.

---

## Key Question 4: Current storage pricing — Vercel Blob (primary) vs Cloudflare R2 (alternative)

### Takeaway
At the photo volumes in scope (0.15–7.5 GB/month of temporary photo storage), storage cost is negligible-to-zero on both services: Cloudflare R2's free tier (10 GB storage, 1M write-ops, 10M read-ops/month, free egress) covers every volume level in this task outright, and Vercel Blob's Hobby free allowance (1 GB storage, 10 GB transfer/month) covers all but the top 1–2 volume levels, with any overage costing fractions of a euro.

### Cited Findings
- Vercel Blob storage: $0.023/GB-month (monthly average blob store size) — [vercel.com/docs/vercel-blob/usage-and-pricing](https://vercel.com/docs/vercel-blob/usage-and-pricing)
- Vercel Blob data transfer: $0.05/GB (included in Flat Rate CDN on Pro; Hobby includes 10 GB/month free) — [vercel.com/docs/vercel-blob/usage-and-pricing](https://vercel.com/docs/vercel-blob/usage-and-pricing)
- Vercel Blob operations: Simple operations $0.40/million, Advanced operations (uploads, copies, listing, store creation) $5.00/million — [vercel.com/docs/vercel-blob/usage-and-pricing](https://vercel.com/docs/vercel-blob/usage-and-pricing)
- Vercel Hobby plan free allowances: 1 GB/month storage, first 10,000 simple ops, first 2,000 advanced ops, first 10 GB transfer — all included free; usage beyond this is blocked (not billed) until 30 days pass, unless upgrading to Pro — [vercel.com/docs/vercel-blob/usage-and-pricing](https://vercel.com/docs/vercel-blob/usage-and-pricing)
- Official Vercel worked example: 50 GB average storage + 350 GB transfer + ~336K operations ≈ $26.93/month total — [vercel.com/docs/vercel-blob/usage-and-pricing](https://vercel.com/docs/vercel-blob/usage-and-pricing)
- Cloudflare R2 standard storage: $0.015/GB-month — [developers.cloudflare.com/r2/pricing](https://developers.cloudflare.com/r2/pricing/)
- Cloudflare R2 Class A operations (writes/uploads/listing): $4.50/million — [developers.cloudflare.com/r2/pricing](https://developers.cloudflare.com/r2/pricing/)
- Cloudflare R2 Class B operations (reads): $0.36/million — [developers.cloudflare.com/r2/pricing](https://developers.cloudflare.com/r2/pricing/)
- Cloudflare R2 egress/data transfer: **free**, no bandwidth charges for any storage class — [developers.cloudflare.com/r2/pricing](https://developers.cloudflare.com/r2/pricing/)
- Cloudflare R2 free tier: 10 GB-month storage, 1,000,000 Class A ops, 10,000,000 Class B ops, free egress, every month — [developers.cloudflare.com/r2/pricing](https://developers.cloudflare.com/r2/pricing/)

### Inferences (calculation shown explicitly)
Assumption: average photo size 3 MB (midpoint of the stated 2–4 MB range); 1 GB = 1000 MB (decimal) for simplicity.

| Volume level | Products/mo | Photos/mo (×5) | Total photo volume (GB/mo) |
|---|---|---|---|
| 1 | 10 | 50 | 50×3MB = 150 MB = **0.15 GB** |
| 2 | 50 | 250 | 250×3MB = 750 MB = **0.75 GB** |
| 3 | 120 | 600 | 600×3MB = 1,800 MB = **1.8 GB** |
| 4 | 250 | 1,250 | 1,250×3MB = 3,750 MB = **3.75 GB** |
| 5 | 500 | 2,500 | 2,500×3MB = 7,500 MB = **7.5 GB** |

Conservative assumption: treat the full monthly upload volume as the "monthly average store size" (i.e., assume photos are *not* deleted until month-end, an upper bound for "temporary" storage — if deleted right after AI analysis, real average storage would be far lower, pushing these numbers towards $0 even faster).

- **Vercel Blob** (storage $0.023/GB + transfer $0.05/GB, i.e. $0.073/GB combined, before any free allowance):
  - L1: 0.15 GB × $0.073 = $0.011/mo → **fully covered by Hobby free tier** (1 GB storage / 10 GB transfer free)
  - L2: 0.75 GB × $0.073 = $0.055/mo → **fully covered by Hobby free tier**
  - L3: 1.8 GB × $0.073 = $0.131/mo → storage (1.8 GB) exceeds the 1 GB Hobby storage allowance by 0.8 GB; transfer (1.8 GB) stays within the 10 GB free transfer. Net paid storage ≈ 0.8 GB × $0.023 ≈ **$0.018/mo**
  - L4: 3.75 GB × $0.073 = $0.274/mo → paid storage ≈ 2.75 GB × $0.023 ≈ **$0.063/mo** (transfer still free)
  - L5: 7.5 GB × $0.073 = $0.548/mo → paid storage ≈ 6.5 GB × $0.023 ≈ **$0.150/mo** (transfer still free, 7.5 GB < 10 GB included)
  - Operations (uploads + reads) at these volumes (≤2,500/month) stay far below the 10,000 free simple-op / 2,000 free advanced-op Hobby allowances, so **$0 operations cost** at every level.
- **Cloudflare R2** (storage $0.015/GB, free egress, negligible ops):
  - All 5 levels (0.15–7.5 GB) are under the 10 GB free-tier storage allowance, and all photo counts (50–2,500/month) are far under the 1M/10M free operations allowances ⇒ **$0.00/month at every volume level**, as long as a single R2 bucket's total stored volume (across this feature and anything else sharing the bucket) stays under 10 GB.
- **Conclusion**: for this specific feature at single-reseller scale, temporary photo storage cost is immaterial — at most ~€0.13/month (Vercel, top volume) or €0.00 (R2, all volumes) — and is dwarfed by the AI vision API cost at every volume level.

### Gaps
- AWS S3 pricing was not looked up in this pass (Vercel Blob and Cloudflare R2 already make clear storage is not the cost driver here; S3's standard storage rate, ~$0.023/GB-month in most regions, is well-known to be similar in order of magnitude to Vercel Blob, but this was not verified against a current official page in this research pass).
- Did not verify whether the existing system already has headroom within an existing Vercel Blob/R2 free allowance shared with other parts of the app (would affect whether these volumes are truly "free" in practice).

---

## Key Question 5: Combined cost table (AI vision worst/best case + storage) across the 5 volume levels

### Takeaway
Across all three vision providers, using Gemini's cheap/free tier keeps total monthly cost under roughly €0.25 even at 500 products/month; GPT-4o is the most expensive comparison point, reaching roughly €5.6/month at 500 products/month (worst case); storage cost is negligible-to-zero at every level on every service checked. Batching 5 photos into 1 API call saves modestly (~10–25% in this model) rather than dramatically, because output tokens (one structured result per photo) don't shrink much even when batched.

### Cited Findings
(All per-token prices as cited in Key Questions 1–3 above; all are repeated here only as inputs to the calculation, not re-derived.)

### Inferences — full calculation (all figures explicit and reproducible)

**Stated modeling assumptions** (clearly separate from the cited official prices above):
- Each photo is downscaled to ≤768×768px before being sent to the vision API → **258 input ("image") tokens per photo**, per the third-party tile estimate cited in Key Question 1 (same figure applied to all three providers for a like-for-like comparison, since none of the three publishes a current official image-token formula).
- A shared instruction/system prompt adds **150 input tokens per API call** (not per photo) — i.e. this overhead is paid once per call regardless of how many photos are batched into that call.
- Each photo's structured recognition result (e.g. product name/category/condition) costs **150 output tokens**, and this does not compress when batched (a conservative/pessimistic assumption — real batched outputs could be smaller if the model shares boilerplate across items, which would improve the batching discount beyond what's shown here).

**Per-call cost formula:**
`cost = (150 + 258×n_images)/1,000,000 × input_price_per_MTok + (150×n_images)/1,000,000 × output_price_per_MTok`
where `n_images = 1` (worst case, 1 image/call) or `n_images = 5` (best case, 5 images/call).

**Per-photo-equivalent cost at each provider/model** (worst case = cost of a 1-image call; best case = cost of a 5-image call ÷ 5):

| Model | Input $/MTok | Output $/MTok | Worst case $/photo (1 img/call) | Best case $/photo (5 img/call) | Batching saving |
|---|---|---|---|---|---|
| Gemini 2.5 Flash-Lite (cheapest) | $0.10 | $0.40 | $0.0001008 | $0.0000888 | ~12% |
| Gemini 3.8 Flash (current primary) | $0.75 | $3.75 | $0.0008685 | $0.0007845 | ~10% |
| Claude Haiku 5.5 (≤100k tok) | $0.10 | $0.50 | $0.0001158 | $0.0001032 | ~11% |
| GPT-4.1 | $2.00 | $8.00 | $0.0020160 | $0.0018000 | ~11% |
| GPT-4o | $2.50 | $10.00 | $0.0025200 | $0.0022500 | ~11% |

**Total monthly AI vision cost (USD), by volume level** — worst case = photos/mo × $/photo(worst); best case = products/mo × [5 × $/photo(best)]:

| Volume level | Photos/mo | Products/mo | Gemini Flash-Lite worst / best | Gemini 3.8 Flash worst / best | Claude Haiku 5.5 worst / best | GPT-4.1 worst / best | GPT-4o worst / best |
|---|---|---|---|---|---|---|---|
| 1 (10 products) | 50 | 10 | $0.0050 / $0.0044 | $0.0434 / $0.0392 | $0.0058 / $0.0052 | $0.1008 / $0.0900 | $0.1260 / $0.1125 |
| 2 (50 products) | 250 | 50 | $0.0252 / $0.0222 | $0.2171 / $0.1961 | $0.0290 / $0.0258 | $0.5040 / $0.4500 | $0.6300 / $0.5625 |
| 3 (120 products) | 600 | 120 | $0.0605 / $0.0533 | $0.5211 / $0.4707 | $0.0695 / $0.0619 | $1.2096 / $1.0800 | $1.5120 / $1.3500 |
| 4 (250 products) | 1,250 | 250 | $0.1260 / $0.1110 | $1.0856 / $0.9806 | $0.1448 / $0.1290 | $2.5200 / $2.2500 | $3.1500 / $2.8125 |
| 5 (500 products) | 2,500 | 500 | $0.2520 / $0.2220 | $2.1713 / $1.9613 | $0.2895 / $0.2580 | $5.0400 / $4.5000 | $6.3000 / $5.6250 |

**Same table converted to EUR** (× 0.893; rate as stated above, retrieved 2026-12-06 from a 2026-10-20 snapshot — treat as approximate):

| Volume level | Gemini Flash-Lite worst / best (EUR) | Gemini 3.8 Flash worst / best (EUR) | Claude Haiku 5.5 worst / best (EUR) | GPT-4.1 worst / best (EUR) | GPT-4o worst / best (EUR) |
|---|---|---|---|---|---|
| 1 (10 products) | €0.0045 / €0.0039 | €0.0388 / €0.0350 | €0.0052 / €0.0046 | €0.0900 / €0.0804 | €0.1125 / €0.1005 |
| 2 (50 products) | €0.0225 / €0.0198 | €0.1939 / €0.1751 | €0.0259 / €0.0230 | €0.4501 / €0.4019 | €0.5625 / €0.5023 |
| 3 (120 products) | €0.0540 / €0.0476 | €0.4653 / €0.4203 | €0.0621 / €0.0553 | €1.0802 / €0.9644 | €1.3502 / €1.2056 |
| 4 (250 products) | €0.1125 / €0.0991 | €0.9694 / €0.8757 | €0.1293 / €0.1152 | €2.2503 / €2.0093 | €2.8129 / €2.5116 |
| 5 (500 products) | €0.2250 / €0.1982 | €1.9389 / €1.7514 | €0.2585 / €0.2304 | €4.5007 / €4.0185 | €5.6259 / €5.0231 |

**Total storage cost (EUR, from Key Question 4), by volume level:**

| Volume level | Cloudflare R2 | Vercel Blob |
|---|---|---|
| 1 | €0.00 | €0.00 (within Hobby free tier) |
| 2 | €0.00 | €0.00 (within Hobby free tier) |
| 3 | €0.00 | ≈€0.016 (0.8 GB over the 1 GB free storage allowance) |
| 4 | €0.00 | ≈€0.056 |
| 5 | €0.00 | ≈€0.134 |

**Grand combined total (AI worst case, cheapest realistic paid tier = Gemini 3.8 Flash + Vercel Blob storage), EUR/month:**

| Volume level | AI (worst case) | Storage | **Combined total** |
|---|---|---|---|
| 1 (10 products) | €0.0388 | €0.00 | **≈€0.04** |
| 2 (50 products) | €0.1939 | €0.00 | **≈€0.19** |
| 3 (120 products) | €0.4653 | €0.016 | **≈€0.48** |
| 4 (250 products) | €0.9694 | €0.056 | **≈€1.03** |
| 5 (500 products) | €1.9389 | €0.134 | **≈€2.07** |

If the existing free tier continues to apply (i.e. volumes stay within whatever free-tier RPM/RPD caps Gemini enforces — unconfirmed, see Gaps in Key Question 1), the **AI cost column above is €0.00** at every level and the only real cost is the few cents of storage overage at levels 3–5.

### Inferences
- At this single-reseller scale, **none of the five volume levels (10–500 products/month) produces a materially significant bill** on any provider combination modeled here — even the most expensive combination (GPT-4o, worst case, no batching) tops out around €5.6/month at 500 products/month.
- The practical decision driver is therefore not raw AI token cost but (a) whether free-tier rate limits are breached (Gemini) and (b) development/engineering complexity of implementing photo batching, since the modeled batching saving here is only ~10–12%, not the much larger saving naive intuition might suggest — because each photo's structured output still costs tokens regardless of how many images share a single API call.
- Clustering/embedding overhead (e.g., CLIP-style embedding calls to detect which photos belong to the same product before batching them) was asked about separately: no specific current pricing for a hosted embedding API was looked up in this pass, but this class of call is well known to be priced roughly 10–50x cheaper per call than vision/text generation calls on token-priced APIs (embedding-only, no generation), and self-hosting a CLIP-style model (e.g., on a small CPU/GPU instance already used by the existing system) can bring this cost to effectively zero marginal API cost, at the price of engineering/ops effort instead of a per-call fee. This should be treated as a directional note, not a costed line item, since no current, official per-call embedding price was retrieved in this research pass.

### Gaps
- No official current pricing for a hosted embedding/CLIP-style API (e.g., OpenAI's `text-embedding-3-*` family, Google's embedding models, or a vector-DB-hosted CLIP endpoint) was retrieved in this research pass — flagged as a gap rather than guessed. If the report needs a specific number, this should be a follow-up lookup.
- AWS S3 storage pricing was not independently verified in this pass (see Key Question 4 Gaps).
- The EUR/USD rate used is from a 2026-10-20 snapshot, not a same-day (2026-12-06) live quote; a live rate should be substituted if more precision is needed, though the EUR/USD rate has limited impact on conclusions at these cost magnitudes.
- The entire "best case" batching calculation and the 258-token/photo and 150-token/photo assumptions are explicitly modeled estimates, not provider-published numbers (no provider publishes a flat per-image token rate for these specific models) — they are given in full (formula + inputs) specifically so they can be swapped out for better numbers (e.g. from live `count_tokens` calls against the real app's actual photos) without redoing the whole analysis.
