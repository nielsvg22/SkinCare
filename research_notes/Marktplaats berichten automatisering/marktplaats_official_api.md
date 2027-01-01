# Marktplaats.nl Official API, Messaging/Chat Access, and Automation Rules

## Does Marktplaats offer any official public/partner API that includes messaging/chat endpoints?

### Takeaway
Marktplaats' public REST API (api.marktplaats.nl, v1/v2) is documented for ad management only (create/update/delete/list ads you own) and does **not** expose a general buyer-seller chat/messaging endpoint. However, Marktplaats does operate a separate, contract-gated "LMS" (Lead Management System) API that includes a genuine two-way chat capability tied to leads — but it is framed around professional "Dealer" (mobility/car) sellers and requires a direct commercial agreement with Marktplaats, not self-service signup. For a general second-hand-goods reseller like iSelectStore, there is no confirmed, self-serve official messaging API.

### Cited Findings
- The official Marktplaats API docs (api.marktplaats.nl/docs/v2/overview.html) describe it as "a RESTful API to place ads on Marktplaats, 2dehands.be or 2ememain.be," with responses in JSON/UTF-8; through it "you only have access to your own ads" — [api.marktplaats.nl v2 overview](https://api.marktplaats.nl/docs/v2/overview.html)
- The v2 API's navigation/endpoint categories are: Ads (advertisements, features, renewal, statistics, transactions), Images, Categories, Bids (Bids, Bid, **Ask Bidder Question**), Users, Orders, Search/Location, Authentication, Webhooks, **LMS Services** — no "messaging," "chat," or "conversations" section appears — [api.marktplaats.nl v2 overview](https://api.marktplaats.nl/docs/v2/overview.html)
- Authentication for the main API uses OAuth2, and the platform served (Marktplaats NL vs 2dehands/2ememain BE) is tied to which URL is used — cross-posting between the two isn't supported — [api.marktplaats.nl v2 overview source](https://api.marktplaats.nl/docs/v2/_sources/overview.rst.txt)
- There is one "communication-adjacent" endpoint in the general API: `POST /v2/advertisements/{itemId}/bids/{bidId}/actions/ask-bidder-question`. It lets an ad owner send a one-off message to a **bidder** (not a general chat/inbox), requires a `message` string and a `phoneNumber`, and is described on the page as sending "an e-mail to the bidder" — there is no reply/thread/read capability documented. Errors include `validation-failure` (400), `unauthorized` (403), `asq-not-sent` (500) — [api.marktplaats.nl Ask Bidder Question](https://api.marktplaats.nl/docs/v2/ask-bidder-question.html)
- Separately, Marktplaats documents an **LMS (Lead Management System) service** with three components: a Lead delivery webhook, a "Bidirectional communication chat API" (two-way chat), and a Chat webhook service for push notifications of new messages — [api.marktplaats.nl LMS overview](https://api.marktplaats.nl/docs/v2/lms-communication-api.html)
- The LMS Bidirectional Communication API is described as "a pull-based chat API for lead management systems" that connects to the Marktplaats (NL)/2dehands/2ememain (BE) chat conversations of "your sellers." Conversations link a seller, a buyer, and an advertisement, starting from a lead. Documented capabilities: retrieve all conversations for your sellers, send new messages as the seller, mark conversations as read, toggle e-mail notifications for chat messages to sellers, manage Chat Message Webhook subscriptions (push instead of polling), and manage Lead Delivery Webhook config — [api.marktplaats.nl LMS index](https://api.marktplaats.nl/docs/v2/lms/index.html)
- Access to the LMS API "requires a contract" — "You contact MP/TWH to discuss options, and after the paperwork, their technical team provides your API setup information." Each end-user (seller) must grant OAuth-style permission once, after which access tokens can be renewed indefinitely. A sandbox environment exists for integration testing. The Lead Delivery Webhook documentation frames the feature around "Dealer" sellers, defined as professional sellers focused on mobility products (cars); it is not explicitly stated whether the chat API itself is similarly restricted to automotive/dealer accounts — [api.marktplaats.nl LMS index](https://api.marktplaats.nl/docs/v2/lms/index.html)
- The API's GitHub repository (ecg-marktplaats/marktplaats-api) is described as hosting documentation and tracking "public issues and feature requests" — [GitHub: ecg-marktplaats/marktplaats-api](https://github.com/ecg-marktplaats/marktplaats-api)
- A third-party vendor page (Zunapro, a marketplace integration agency) claims that after a "Zakelijk" (business) application is approved, the merchant receives "a Zakelijk account ID, API client key and API client secret" — this is an unverified, non-primary marketing claim and was not corroborated on any marktplaats.nl domain — [Zunapro](https://www.zunapro.com/netherlands/en/marketplace/marktplaats) (unconfirmed, third-party source, not Marktplaats itself)
- No standalone "developer.marktplaats.nl" portal surfaced in search; the actual technical documentation lives at api.marktplaats.nl/docs/v1 and /v2 — [api.marktplaats.nl v1 overview](https://api.marktplaats.nl/docs/v1/overview.html)

### Inferences
- The general-purpose ads API is aimed at high-volume listing management (dealers, classifieds aggregators), not at conversational outreach; "Ask Bidder Question" is the closest thing to programmatic buyer contact in the open docs, but it only targets existing bidders on a specific bid, needs a phone number, and is a one-shot notification, not a chat thread — it would not support iSelectStore's outreach-to-sellers use case (cold-contacting sellers of items, not responding to bids on iSelectStore's own listings).
- The LMS Bidirectional Chat API is technically the "real" messaging API, but given its documented framing around dealer/lead-based conversations (likely built for car dealerships using lead-gen tools) and its contract-based, sales-negotiated access, it is very unlikely a small non-automotive reseller could obtain messaging-API access through a standard signup process; this would need direct outreach to Marktplaats to confirm eligibility.
- Because iSelectStore's use case is outbound first-contact messaging to private sellers (not replying to inbound leads on its own ads), even the LMS chat API may not fit its workflow, since it's modeled around sellers' own conversations/leads rather than an account proactively messaging third-party listings.

### Gaps
- Whether the LMS chat API is formally restricted to automotive/mobility "Dealer" accounts or is available to general goods resellers is not stated in the public docs — requires direct confirmation from Marktplaats/Adevinta.
- Whether LMS chat access allows a seller's system to *initiate* outbound messages to browse/contact other sellers' ads (vs. only responding within conversations tied to leads on the account's own ads) is not documented.
- No pricing, minimum volume, or onboarding requirements for LMS API access were found.
- Could not verify the Zunapro claim about a "Zakelijk" account including API credentials against any official Marktplaats source.

## Is there a documented daily/hourly limit on messages a single account can send?

### Takeaway
No official, numeric, documented limit on messages-per-day was found anywhere — not in Marktplaats' own help center/terms snippets, nor in Dutch seller forums. This appears to be an undocumented/algorithmic anti-spam control rather than a published policy.

### Cited Findings
- A direct search for "marktplaats bericht limiet per dag" returned no official Marktplaats source stating a numeric cap; the only "daily limit" hit was unrelated — Marktplaats Pro/Admarkt advertising daily budget ("Maximaal budget per dag"), which concerns ad spend, not messages — [Woosa help article on Marktplaats Pro daily budget](https://help.woosa.com/en/articles/322870-maximum-daily-limit) (confirms this is about budget, not messaging — explicitly NOT the answer to the question)
- Radar-forum (consumer program AVROTROS Radar) threads describe users whose accounts were blocked, sometimes repeatedly, with no official reason given by Marktplaats, and community speculation that "automated" moderation systems may be over-triggering on innocent behavior — [Radar forum: "Mijn Marktplaats-account is zomaar geblokkeerd"](https://radar-forum.avrotros.nl/viewtopic.php?p=2924224) (forum chatter, unconfirmed/anecdotal)
- A Circuitsonline forum thread discusses how technically easy it is to script mass "is dit nog te koop?" (is this still for sale?) messages to classified ads — confirming the practice is technically feasible and discussed among Dutch users, but without any quoted Marktplaats rule or limit — [Circuitsonline forum thread](https://www.circuitsonline.net/forum/view/message/2360587) (forum chatter, unconfirmed)

### Inferences
- The absence of any published numeric limit, combined with multiple anecdotal reports of sudden/unexplained account blocks, suggests Marktplaats likely uses an undisclosed, dynamic/algorithmic fraud-and-spam detection system (similar to most large marketplaces) rather than a fixed public quota — but this is an inference, not a confirmed fact.

### Gaps
- No confirmed number (e.g., "max X berichten per dag") was located in Marktplaats' help center, terms, or Dutch forums/Facebook groups (Facebook groups were not indexed/searchable via the tools available in this session).
- Could not confirm whether message limits differ for "Zakelijk" (business) vs. private accounts.

## What do Marktplaats' Terms of Service say about automated use, bots, scraping, or automated messaging?

### Takeaway
Search snippets confirm Marktplaats' general terms restrict automated **posting of ads** (you may not place ads via an automated system except through the official "Plaats Advertentie" flow, unless Marktplaats has given explicit permission — which includes an exception for approved "API partners"). However, full primary-source text on bots/scraping/automated *messaging* specifically could not be extracted — the official terms PDF is compressed (non-extractable by the fetch tool used) and the help-center HTML page failed to render in this session.

### Cited Findings
- Search-result snippets of Marktplaats' terms state: it is "not permitted to place ads on the platform via an automated system, or in any other way than via the 'Plaats Advertentie' button, unless Marktplaats has given permission" — [Algemene voorwaarden Marktplaats (PDF)](https://www.marktplaats.nl/i/help/over-marktplaats/voorwaarden-en-privacybeleid/algemene_voorwaarden_marktplaats.pdf) (quoted via search snippet; full PDF text could not be decompressed/read directly in this session)
- The terms snippets reference "API partners" as a named exception category to rules on posting ads for third parties — implying Marktplaats does formally recognize and contractually manage a class of approved API partners — [search snippet re: Marktplaats terms](https://www.marktplaats.nl/i/help/over-marktplaats/voorwaarden-en-privacybeleid/) (snippet-level; not independently verified against full text)
- Marktplaats' privacy statement mentions a chatbot is used on the platform and that "more about AI use is in the terms of use" — implying there is a dedicated AI/automation section in the terms not surfaced by these searches — [marktplaats.nl privacyverklaring](https://www.marktplaats.nl/i/help/over-marktplaats/voorwaarden-en-privacybeleid/privacyverklaring/privacyverklaring.html) (snippet-level)
- Marktplaats' privacy statement also states Marktplaats itself automatically scans for (fraud/risk) patterns to generate system warnings and tips — this describes Marktplaats' own backend automation, not a user-facing rule — (snippet-level, same source)
- Direct attempts to fetch the full terms text failed in this session: the PDF returned only compressed/unreadable streams, and help.marktplaats.nl/s/article/gebruiksvoorwaarden returned a client-side error page ("Sorry to interrupt"/"CSS Error") rather than rendered content — [algemene_voorwaarden_marktplaats.pdf](https://www.marktplaats.nl/i/help/over-marktplaats/voorwaarden-en-privacybeleid/algemene_voorwaarden_marktplaats.pdf); [help.marktplaats.nl gebruiksvoorwaarden](https://help.marktplaats.nl/s/article/gebruiksvoorwaarden)

### Inferences
- Given the explicit ban on automated *ad posting* outside the official flow (absent a permission/API-partner exception), it's reasonable to infer Marktplaats' terms likely apply an analogous or even stricter stance toward automated *messaging* to other users (unsolicited bulk contact is a common anti-spam/anti-fraud concern on classifieds platforms), but this was not found as an explicit quoted clause and must be treated as unconfirmed.

### Gaps
- Exact Dutch clause text banning/restricting bots, scraping, or automated messaging could not be retrieved — the primary source PDF is compressed and the HTML help article failed to render in this session. A follow-up attempt with a different fetch method (e.g., downloading the PDF and extracting text locally, or using Google's cached/text view of the help article) is recommended before finalizing any compliance conclusion.
- The referenced "AI use" section of the terms (mentioned in the privacy statement) was not located/read.

## Are there known cases of accounts being suspended/banned for automated/bulk messaging or scraping?

### Takeaway
No confirmed, specific, named case of a Marktplaats account ban explicitly attributed (by Marktplaats or in news coverage) to automated/bulk messaging or scraping was found. Available evidence is limited to anecdotal consumer-forum (Radar) complaints about unexplained account blocks in general, and one unrelated news item about a mass technical block of accounts.

### Cited Findings
- Multiple Radar-forum (AVROTROS consumer program) threads describe individual users whose Marktplaats accounts were blocked "without explanation" ("zonder opgave van redenen") — none of the examined threads name bulk/automated messaging or scraping as the stated cause; Marktplaats support reportedly did not give concrete reasons — [Radar forum: "Levenslang verbannen van Marktplaats"](https://radar-forum.avrotros.nl/overig-juridisch-financieel-f93/levenslang-verbannen-van-marktplaats-t196321.html); [Radar forum: "Mijn Marktplaats-account is zomaar geblokkeerd"](https://radar-forum.avrotros.nl/viewtopic.php?p=2924224) (anecdotal, unconfirmed root cause)
- A 2019-era NLTimes article reports "Thousands of Marktplaats accounts blocked after malfunction" — this describes a technical glitch, not enforcement against automation/scraping, and is unrelated to the question but shows Marktplaats has a history of blunt, broad account-blocking incidents — [NLTimes](https://nltimes.nl/node/46303)

### Inferences
- The pattern of "blocked without stated reason" complaints is consistent with (but does not prove) an automated fraud/spam-detection system that may flag bulk-messaging-like behavior; without a case explicitly linking a ban to bulk messaging/scraping, this remains speculative.

### Gaps
- No Tweakers.net-specific threads on this topic surfaced in search (the query may need to be run directly on tweakers.net's own forum search, which wasn't accessible as a distinct source here).
- No Dutch tech news (Tweakers, Emerce) articles specifically about Marktplaats cracking down on automation/bot messaging were found.
- Facebook seller groups were not accessible/searchable with the tools available in this session.

## Does Marktplaats support a webhook/notification mechanism for incoming messages?

### Takeaway
Yes, but only within the separate, contract-gated LMS (Lead Management System) API — not as part of the open/public advertisement API. The general public API does list a generic "Webhooks" section, but its scope (ads-related events vs. messages) was not confirmed in this session.

### Cited Findings
- The LMS service explicitly includes a "Chat webhook service," described as providing "webhook-based notifications for chat" and letting the integrator "manage subscriptions to the Chat Message Webhook, which pushes new messages to you so you don't have to poll" — [api.marktplaats.nl LMS overview](https://api.marktplaats.nl/docs/v2/lms-communication-api.html); [api.marktplaats.nl LMS index](https://api.marktplaats.nl/docs/v2/lms/index.html)
- This Chat Message Webhook is part of the same contract-gated LMS offering described above (requires a commercial agreement with Marktplaats and per-user OAuth consent) — see findings under Question 1 — [api.marktplaats.nl LMS index](https://api.marktplaats.nl/docs/v2/lms/index.html)
- The general v2 API navigation independently lists a "Webhooks" entry alongside Ads/Images/Categories/etc., but its specific scope (e.g., ad status changes vs. messages) was not examined in this session — [api.marktplaats.nl v2 overview](https://api.marktplaats.nl/docs/v2/overview.html)

### Inferences
- There is no evidence of an email-based "forward the message content" notification mechanism that could be parsed as a lightweight integration path; Marktplaats' own notification emails for new chat messages (a known consumer-facing feature — referenced by the iCulture article title about Marktplaats messaging improvements) may or may not include full message text, which would determine whether email-parsing is a viable unofficial integration route. This was not confirmed in this session.

### Gaps
- Whether Marktplaats' standard "you have a new message" e-mail notification includes the message body/content (which would make email-parsing a viable read-only integration) was not confirmed — would need a direct test with a live Marktplaats account or a close reading of a sample notification email.
- Scope/detail of the general-API "Webhooks" section (separate from LMS) was not examined.

## Is there a "zakelijk" (business) account tier with different API/messaging capabilities?

### Takeaway
Marktplaats does have a "Zakelijk" (business) account type (confirmed by its existence in forum discussion about converting private→business accounts and in vendor integration material), but no official Marktplaats source was found confirming that Zakelijk status alone grants API or messaging capabilities beyond the standard public ads API. A third-party vendor's unverified claim suggests Zakelijk approval can include API credentials, but this was not corroborated on marktplaats.nl.

### Cited Findings
- A Radar-forum thread title references converting a Marktplaats account "van prive naar [zakelijk]" (from private to business), confirming the existence of a distinct business account type, though the thread content itself was not examined in depth — [Radar forum thread title](https://radar-forum.avrotros.nl/webwinkels-f69/archief-omzetten-marktplaatsaccount-van-prive-naar-t190907.html) (title-level only)
- A third-party agency page (Zunapro) claims that after a "Zakelijk" application is approved, the merchant receives "a Zakelijk account ID, API client key and API client secret" — this is a vendor marketing claim, not a primary Marktplaats source, and was not cross-verified — [Zunapro](https://www.zunapro.com/netherlands/en/marketplace/marktplaats) (unconfirmed)
- Separately, "Admarkt" is referenced as a related but distinct Marktplaats advertising product requiring its own account, per a Woosa help article — this appears to be about paid promotion, not messaging — [Woosa: "Do I need an Admarkt account with Marktplaats"](https://help.woosa.com/en/articles/31464-do-i-need-an-admarkt-account-with-marktplaats) (tangential)

### Inferences
- It is plausible that "Zakelijk" status is a prerequisite for applying for API access (including the general ads API and possibly LMS), since professional/high-volume use is generally what such programs are designed for, but no official source confirms this tier structure explicitly, nor that it changes messaging-specific capabilities.

### Gaps
- No official Marktplaats page defining the Zakelijk account tier's exact benefits (API access, messaging limits, etc.) was retrieved in this session.
- Whether Zakelijk accounts have higher or different messaging limits than private accounts is unconfirmed — tied to the same gap noted under Question 2 (no limits were documented for any account type).
