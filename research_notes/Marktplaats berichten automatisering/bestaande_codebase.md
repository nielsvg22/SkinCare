# Bestaande codebase-inventarisatie: Marktplaats / GoedGeplaatst infrastructuur

Repository geanalyseerd: `/home/user/iselectstore-marktplaats-` (Next.js app voor iSelectStore, Dutch reseller of second-hand Apple products).

Scope van dit document: puur codebase-analyse — wat bestaat er al dat hergebruikt kan worden voor een Marktplaats-berichten(chat)automatiseringsfeature. Geen speculatie over wat Marktplaats zelf (buiten deze code) wel/niet ondersteunt.

---

## 1. Officiële Marktplaats API-client: `lib/marktplaats/apiClient.ts`

Bron: `/home/user/iselectstore-marktplaats-/lib/marktplaats/apiClient.ts`

**Authenticatiemechanisme: OAuth2, niet session cookies, niet een "simpele" API key.**
- Twee grant-types tegen `auth.marktplaats.nl/accounts/oauth/token` (sandbox: `auth.demo.qa-mp.so/accounts/oauth/token`):
  - `exchangeClientCredentials(clientId, clientSecret)` (regel 98) — **client-credentials grant**, geeft alleen toegang tot publieke/client-scoped resources (categorieën, category-attributes). Kan GEEN advertenties plaatsen.
  - `exchangeAuthorizationCode(clientId, clientSecret, code, redirectUri)` (regel 111) — **authorization-code grant**, consented door de echte verkopersaccount. Dit levert een **USER access token**, vereist voor het plaatsen/bijwerken van advertenties.
  - `refreshUserToken(clientId, clientSecret, refreshToken)` (regel 129) — ververst het USER token.
- Comment bovenaan het bestand (regel 8-11) benadrukt expliciet: "a client-credentials token can only reach public/client-scoped resources. Placing or updating an advertisement requires a USER token (OAuth authorization-code flow, consented by the actual seller account) — see oauth.ts. Never assume otherwise."

**Endpoints die deze client ontsluit (allemaal expliciet in comments gedocumenteerd, geverifieerd tegen officiële docs op 2026-09-27):**
- `GET /v2/categories/{l1}/{l2}/attributes` → `fetchCategoryAttributes(l1, l2, accessToken)` (regel 60)
- `GET /v2/categories` → `fetchCategories(accessToken)` (regel 66)
- `POST /v2/advertisements` → `createAdvertisement(payload, userAccessToken)` (regel 72) — vereist USER token
- `GET /v2/advertisements/{itemId}` → `getAdvertisement(itemId, userAccessToken)` (regel 80)
- `DELETE /v2/advertisements/{itemId}` → `deleteAdvertisement(itemId, userAccessToken)` (regel 85) — sluit/verwijdert de ad

**Geen enkel messaging/chat-endpoint.** Er is geen `/conversations`, `/messages`, `/inbox` of vergelijkbaar pad in dit bestand of elders in `lib/marktplaats/`. De officiële Marktplaats API v2-client is hier uitsluitend categorie- en advertentiebeheer (CRUD op advertenties), geen berichtenverkeer.

## 2. `lib/marktplaats/connectionService.ts` — tokenopslag

- `getConnectionStatus()` (regel 21): leest de meest recente rij uit Postgres-tabel `marktplaats_connection` (environment, connected, last_successful_call_at, token_expires_at).
- `saveUserToken({ accessToken, refreshToken, expiresInSeconds, scope })` (regel 46): schrijft het OAuth USER-token (access + refresh) encrypted (placeholder base64 "encryptie", regel 10-19 — expliciet gemarkeerd als niet-productierijp: "Swap for a real KMS-backed encryption before production use with a live user token") naar `marktplaats_connection`.
- `getDecryptedUserToken()` (regel 60): haalt het token terug op voor gebruik door `apiClient.ts`-aanroepen.
- `markSuccessfulCall()` (regel 72): timestamp-bookkeeping.

Dit is dus de enige plek waar een geldig USER OAuth-token bewaard wordt — **een toekomstige berichtenfeature die de officiële API zou gebruiken zou dit exacte token kunnen hergebruiken**, mits Marktplaats' API een messaging-scope/endpoint zou bieden (niet het geval in deze client, zie boven).

## 3. Publicatiepijplijn: `apiPublisher.ts`, `publishService.ts`, `orchestrator.ts`

Bron: zelfde directory.

- **`apiPublisher.ts`** (`MarktplaatsApiPublisher` klasse, regel 20): dunne wrapper rond `publishService.publishToMarktplaats`. Comment (regel 4-13) noemt dit expliciet "the FUTURE official API publication path" — bedoeld als enige plek om later de echte API aan te sluiten zodra Marktplaats API-toegang verleent. Benadrukt ook dat de Playwright-browsertest (`MarktplaatsBrowserTestPublisher`) hier NOOIT een vervanging voor mag zijn.
- **`publishService.ts`**:
  - `publishToMarktplaats(shopifyProductId, preview)` (regel 24): plaatst een advertentie (mock-modus genereert een nep-ID via `mock.ts`; productiemodus roept `createAdvertisement` aan met het opgeslagen USER-token), schrijft naar tabel `marktplaats_product`, logt naar `marktplaats_sync_log` via `logSync()`.
  - `checkForUpdates(shopifyProductId, preview)` (regel 58): vergelijkt een sync-hash om te detecteren of een gepubliceerde advertentie verouderd is geraakt (FASE 39).
  - `handleSoldOutOfStock(shopifyProductId)` (regel 74): bij voorraad=0 wordt de advertentie op `sold` gezet, en optioneel (afhankelijk van `sold_behavior`: manual/close_immediately/keep_days) verwijderd via `deleteAdvertisement`.
- **`orchestrator.ts`** (`buildProductPreview`, regel 68): bouwt de volledige, side-effect-vrije preview (titel, beschrijving, attributen, categorie-mapping, validatie, payload) die zowel de "Test Marktplaats mapping"-functie als de echte publish-stap gebruikt. `ProductPreview`-interface (regel 16) bevat géén enkel veld gerelateerd aan berichten/conversaties — uitsluitend advertentie-content (titel, beschrijving, prijs, afbeeldingen, attributen, categorie).

**Geen "nieuw bericht ontvangen" / "conversation"-concept aanwezig.** Niets in deze drie bestanden modelleert een inkomend bericht, een koper-verkoper-conversatie, of een notificatiehaakje daarvoor. Het enige "event"-achtige concept is de sync-hash/`update_required`-status voor prijs/titel-wijzigingen, niet voor berichten.

## 4. `lib/marktplaats/browserTest/` — Playwright browserautomatisering

Volledige directory gelezen: `session.ts`, `vncSession.ts`, `browserTestPublisher.ts` (1929 regels), `selectors.ts`, `remoteProxy.ts`, `status.ts`, `config.ts`, `imageStore.ts`.

### Wat het vandaag doet
Dit systeem navigeert **uitsluitend** naar `https://www.marktplaats.nl/plaats` (de advertentie-plaatsingswizard, configureerbaar via `MARKTPLAATS_BROWSER_PLACEMENT_URL`, zie `config.ts` regel 120) en vult daar het plaatsingsformulier in stap voor stap:
1. Stap 1: titel + categorie-cascade (`fillStepOne`, `selectCategoryAndAdvance` in `browserTestPublisher.ts`)
2. Stap 2: foto's uploaden (`uploadImages`), kernvelden (`fillCoreFields`), gestructureerde attributen (`fillStructuredFields`), verkopersvelden (`fillSellerFields`)
3. Optioneel: submit (hard geblokkeerd tenzij `MARKTPLAATS_BROWSER_ALLOW_SUBMIT=true`, zie `assertSubmitAllowed()` in `config.ts` regel 161)

Er is **geen enkele navigatie naar of interactie met een berichten/inbox-pagina** van Marktplaats in dit systeem. `selectors.ts` bevat alleen selectors voor het plaatsingsformulier (titel, beschrijving, prijs, categorie, afbeeldingen, en tientallen productattribuut-aliassen zoals opslagcapaciteit/batterijconditie/kleur). Geen enkele selector verwijst naar chat/bericht/inbox-UI-elementen.

### Zou het makkelijk uitgebreid kunnen worden naar de berichten-UI?
Technisch gezien: **ja, de onderliggende bouwstenen zijn generiek herbruikbaar**, al is er geen bestaand hook point:
- **Persistente, ingelogde browsercontext** (`session.ts`): één Playwright `BrowserContext` met een vast profiel (`profileDir`, `.playwright/marktplaats-profile`) blijft open op `globalThis` over meerdere runs heen — de Marktplaats-login (incl. 2FA "trust this device"-status) blijft bewaard. Dit betekent dat een berichtenfeature zonder opnieuw in te loggen gewoon een nieuwe tab (`context.newPage()`, zie `resolvePage()` in `browserTestPublisher.ts` regel 345) zou kunnen openen en naar `https://www.marktplaats.nl/mijn-marktplaats/berichten` (of vergelijkbaar) navigeren — dezelfde sessie, geen nieuwe selectorstrategie nodig voor login.
- **Login/MFA state machine** (`status.ts` regel 30, `browserTestPublisher.ts` `ensureLoggedIn()` regel 374 e.v.): volledig uitgewerkte flow `waiting_login → waiting_code → verifying_code → authenticated → running`, met drie manieren om in te loggen (env-var auto-login met cooldown van 15 minuten om account-blokkades te vermijden, regel 49 `session.ts`; handmatige invoer via admin-UI; of handmatig via de ingebedde noVNC-viewer). Dit is direct herbruikbaar voor elke nieuwe browserflow die ook moet inloggen.
- **Robuuste selector-strategie** (`selectors.ts`): een gelaagd systeem (label → role → testid → placeholder → CSS → XPath fallback, zie `SelectorCandidate`/`buildAttributeCandidates()`) specifiek gebouwd om met wisselende Marktplaats-DOM/labels om te gaan. Het patroon (niet de concrete selectors, want die zijn form-specifiek) is herbruikbaar als sjabloon voor messaging-UI-selectors.
- **Status/voortgang-tracking** (`status.ts`): `BrowserTestRun`-objecten met statusvelden, timing-instrumentatie (`recordTiming`/`timed()`), en een `stopRequested`-mechanisme voor coöperatieve annulering — generiek bruikbaar voor een messaging-polling/scraping-run.

### "Zichtbare, begeleide browsersessie die een mens kan meekijken" — BEVESTIGD aanwezig
Dit bestaat al, expliciet en uitgebreid gedocumenteerd als ontwerp-requirement, niet als toeval:
- `config.ts` regel 84-90: `novncUrl`/`novncPassword` — "noVNC viewer URL ... so the admin UI can embed the live browser directly instead of making someone open/copy a separate link — the main thing that made this unusable from a phone."
- `vncSession.ts`: kortlevende, eenmalig te gebruiken sessietokens (60 sec TTL) die het echte `VNC_PASSWORD` nooit laten rondreizen in URLs/browserhistorie — gebruikt door `app/api/marktplaats/browser-test/vnc-session/route.ts` en `.../vnc-proxy/[...path]/route.ts`.
- `remoteProxy.ts`: laat de browser-test-API-routes ook op Vercel draaien (waar Playwright zelf niet kan, geen display/ephemeral filesystem) door server-to-server te proxyen naar een Coolify-instance waar het wél draait — zodat de "Test op Marktplaats"-knop in de admin-UI altijd werkt, ongeacht host.
- `browserTestPublisher.ts` regel 243-248 en 209-219: de browser **blijft bewust open na afloop** voor handmatige inspectie ("Never close the browser on a normal finish: it must stay open for manual inspection"); alleen een expliciete gebruikersstop sluit het tabblad.
- Admin-routes die dit ontsluiten: `app/api/marktplaats/browser-test/{code,login,stop,vnc-proxy,vnc-session}`.

**Conclusie voor human-in-the-loop-ontwerp:** dit supervised-browser-concept (live meekijken via noVNC, handmatig inloggen/2FA-code invoeren via admin-UI, browser blijft open, coöperatieve stop-knop) is een **volwassen, productierijp patroon** dat vrijwel 1-op-1 herbruikbaar is voor een messaging-tool waarbij een mens conceptantwoorden op Marktplaats-berichten moet goedkeuren/verzenden via een begeleide browsersessie.

## 5. GoedGeplaatst: `lib/goedgeplaatst/*`

Bron: `client.ts`, `service.ts`, `mapper.ts`, `config.ts`, `types.ts`, `autoSync.ts`.

**Wat GoedGeplaatst is (puur op basis van deze code):** een derde-partij REST API (`docs.goedgeplaatst.nl/api/rest/v1/`) die als **advertentie-syndicatie/aggregatiedienst** fungeert — het laat je één advertentie aanmaken die GoedGeplaatst vervolgens naar meerdere marktplaatsen/portals doorzet (zie `GoedgeplaatstSettingsInput.portal`, `GoedgeplaatstStatus.portals` in `types.ts` regel 173-182, en `service.ts` "Publicatieverzoek verzonden naar Marktplaats" op regel 965). Authenticatie: pre-shared API-key in een (ongebruikelijke) header letterlijk genaamd `Authentication` (niet `Authorization`, zie `client.ts` regel 8-11, expliciet als opzettelijk gemarkeerd, "not a typo, do not fix").

- `client.ts`: generieke request-wrapper met rate limiting (token bucket, 3 req/s, burst 10), retries, en envelope-parsing (`{ result, errors, data }`).
- `service.ts` (45KB): hoogste-niveau service — concept-advertenties aanmaken (`createConceptAd`), verifiëren, publiceren naar portals (`publishAd`), conditie-synchronisatie.
- `mapper.ts`: vertaalt Shopify-productdata naar GoedGeplaatst-attributen/categorie.
- `config.ts`: `assertEndpointAllowed()` — whitelist van toegestane endpoints; bevat ook de opmerking dat `PUT /images/<adId>` *toevoegt* en `POST /images/` *vervangt*.

**Geen messaging-capability.** `types.ts` (volledig gelezen) bevat uitsluitend typen voor: advertenties (`GoedgeplaatstAd`, `GoedgeplaatstCreateAdInput`), afbeeldingen, categorieën, attributen, gebruikers (`GoedgeplaatstUser` — alleen een `userId`), en publicatiestatus per portal (`GoedgeplaatstPortalPublishState`). Geen `message`, `conversation`, `chat`, of `inbox` type. `GoedgeplaatstSettingsInput` heeft een `showcontact`-boolean (regel 54) — dit regelt alleen of contactgegevens zichtbaar zijn op de advertentie, geen berichtenfunctie.

**Conclusie:** GoedGeplaatst is in deze codebase uitsluitend voor advertentie-aanmaak/-syndicatie, géén messaging-laag. Een berichtenfeature kan hier niets uit hergebruiken behalve het generieke REST-clientpatroon (rate-limiting/retry/envelope-handling in `client.ts`) als architectuur-sjabloon.

## 6. Repo-brede zoekactie: "bericht", "message", "chat", "inbox", "conversation"

Uitgevoerd met `grep -rniE` over alle `.ts`/`.tsx`-bestanden (excl. `node_modules`/`.next`).

**Resultaat: geen halfgebouwde of verlaten Marktplaats-berichtenfeature gevonden.** Alle treffers voor "message" binnen `lib/marktplaats/` en `lib/goedgeplaatst/` zijn generieke foutmelding-/logvelden (`Error.message`, `logSync({ message })`, `GoedgeplaatstApiError`). Treffers voor "chat"/"inbox" elders in de repo zijn niet-gerelateerd:
- "chat" komt alleen voor als onderdeel van "chat-completions"-API-eindpunten van AI-providers (OpenAI/Groq/OpenRouter — tekst-/vision-generatie, niets met Marktplaats-chat te maken).
- "inbox" komt alleen voor in `app/api/tiktok/callback/route.ts` en `lib/tiktok/connect.test.ts` — dit is een TikTok OAuth-scope (`video.upload`/inbox-upload-toestemming voor TikTok's eigen concept-inbox), volledig losstaand van Marktplaats.
- Geen treffers voor "conversation" buiten de AI-context hierboven.

## 7. AI/LLM-providerinfrastructuur die een berichten-opstel-feature kan hergebruiken

Twee parallelle, onafhankelijke provider-abstractielagen bestaan al, beide met hetzelfde ontwerp (fallback-keten, env-var-gestuurde configuratie, geen hardcoded providerkeuze):

### a) `lib/ai/*` — Vision (foto-analyse voor productherkenning)
- `visionProviderFactory.ts` `createVisionProviderFromEnv()` (regel 38): bouwt een fallback-keten. Standaardprovider: Gemini (regel 39-41, "its free tier's rate limits are far more forgiving"). Config via env: `AI_PROVIDER` (default `gemini`), met concrete providers:
  - `gemini` → `GEMINI_API_KEY`, model default `gemini-3.8-flash`
  - `groq` → `GROQ_API_KEY`, model default `qwen/qwen3.8-27b`
  - `openai` → `AI_API_KEY`, model default `gpt-4o`
  - `openrouter` → `OPENROUTER_API_KEY`, model default `google/gemma-4-31b-it:free`
- `FallbackVisionProvider` (`fallbackVisionProvider.ts`): probeert volgende provider in de keten bij rate limit/outage/timeout/server error.
- Interface `VisionProvider.analyzeImage(input: VisionAnalysisInput)` (`types.ts` regel 39) — providers zijn uitwisselbaar zonder dat de aanroepende service/UI wijzigt.
- Dit is een **vision/image**-pijplijn (foto → gestructureerde productvelden), niet direct tekstgeneratie, maar toont wel het providerabstractiepatroon.

### b) `lib/contentEngine/textProviders/*` — Tekstgeneratie (voor blogartikelen)
- `factory.ts` `buildContentTextProvider()` (regel 16): bouwt eveneens een fallback-keten, maar nu voor **platte tekstgeneratie** via `TextProvider.generate(prompt: string): Promise<string>` (`types.ts`, zeer eenvoudige interface — precies wat een berichten-conceptopsteller nodig zou hebben).
  - Hergebruikt standaard dezelfde env-vars als de vision-feature (`GEMINI_API_KEY`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `AI_API_KEY`), met optionele `CONTENT_`-specifieke overrides (`CONTENT_AI_PROVIDER`, `CONTENT_GEMINI_API_KEY`, enz.) zodat het los geconfigureerd kan worden — zie comment regel 1-6.
  - Concrete implementaties: `GeminiTextProvider` (eigen Gemini-REST-aanroep) en `OpenAiCompatTextProvider` (gedeelde implementatie voor elk OpenAI-compatibel chat-completions-eindpunt: Groq `https://api.groq.com/openai/v1/chat/completions`, OpenRouter `https://openrouter.ai/api/v1/chat/completions`, OpenAI `https://api.openai.com/v1/chat/completions`).
  - `FallbackTextProvider`: zelfde fallback-patroon als bij vision.

**Voor een message-drafting AI-feature is dit het meest direct herbruikbare onderdeel van de hele codebase**: `buildContentTextProvider()` levert kant-en-klaar een `TextProvider` met `.generate(prompt)` — simpelweg een prompt met het binnengekomen koopbericht + productcontext samenstellen en doorsturen zou vrijwel zonder nieuwe infrastructuur werken. Geen vooraf gedefinieerde "messaging"-promptsjablonen zijn aangetroffen (die bestaan niet — dit zou nieuw werk zijn), maar wel het volledige prompt-versturen/fallback/foutafhandelings-skelet.

## 8. Postgres-schema: wat al bestaat, wat ontbreekt

Bron: `/home/user/iselectstore-marktplaats-/scripts/setup-db.sql` (regel 1-140).

Bestaande Marktplaats/GoedGeplaatst-gerelateerde tabellen:
| Tabel | Doel |
|---|---|
| `marktplaats_connection` | OAuth-tokens (access/refresh, encrypted), environment, connectiestatus |
| `marktplaats_category_mapping` | Shopify product type → Marktplaats L1/L2-categorie |
| `marktplaats_attribute_mapping` | interne veldnaam → Marktplaats-attribuutsleutel per categorie |
| `marktplaats_attribute_cache` | gecachte categorie-attributen (TTL-based) |
| `marktplaats_product` | koppeling Shopify-product ↔ Marktplaats-advertentie-ID, status, sync-hash, sold_behavior |
| `marktplaats_sync_log` | audit log van elke publish/update/delete-actie |
| `marktplaats_integration_test` | bookkeeping voor testadvertenties |
| `goedgeplaatst_product_link` | koppeling Shopify-product ↔ GoedGeplaatst ad-ID, per environment |
| `goedgeplaatst_sync_log` | audit log voor GoedGeplaatst-acties |

**Geen enkele tabel modelleert een bericht, conversatie, koper-identiteit, of chatgeschiedenis.** Alles is gericht op advertentie-levenscyclus (plaatsen/bijwerken/sluiten) en categorie/attribuutmapping.

**Implicatie voor een messaging-feature:** er is géén herbruikbare tabel voor binnenkomende berichten/conversaties — dit zou volledig nieuw schema vereisen, bijvoorbeeld iets als `marktplaats_conversation` (conversatie-ID, koper-referentie, advertentie-ID-koppeling naar `marktplaats_product`, laatst-gezien-timestamp) en `marktplaats_message` (conversatie-ID, richting in/uit, body, AI-conceptstatus, verzonden-op). Wel herbruikbaar als patroon: de bestaande `*_sync_log`-tabellen tonen de conventie voor audit-logging (action/api_operation/http_status/message/created_at) die een messaging-audit-trail op dezelfde manier zou kunnen volgen, en `marktplaats_product.shopify_product_id` zou de foreign key zijn om een conversatie aan een specifiek product/advertentie te koppelen.

---

## Samenvatting voor de latere aanbeveling

1. **Officiële API-route voor berichten: niet beschikbaar in deze client.** `apiClient.ts` dekt alleen categorieën en advertentie-CRUD; geen conversatie/bericht-endpoint is ooit geïmplementeerd of zelfs maar voorzien in commentaar.
2. **GoedGeplaatst: evenmin een messaging-laag** — puur advertentie-syndicatie naar meerdere portals.
3. **Geen halfgebouwde messaging-poging gevonden** in de hele repo (grep op bericht/message/chat/inbox/conversation leverde alleen generieke foutmeldingsvelden en ongerelateerde TikTok/AI-chat-completions-treffers op).
4. **Het sterkste herbruikbare fundament is de Playwright-browserautomatisering** (`lib/marktplaats/browserTest/`): een productierijpe, reeds geteste "supervised browser" (persistente ingelogde sessie, noVNC-livebeeld voor een mens, handmatige 2FA-invoer via admin-UI, coöperatieve stop, robuuste multi-strategie-selectors) die nu alleen de plaatsingswizard bedient maar architecturaal direct uitbreidbaar is naar Marktplaats' berichten/inbox-UI — mits nieuwe selectors voor die specifieke pagina's worden toegevoegd (die bestaan nog niet).
5. **AI-tekstgeneratie-infrastructuur is klaar voor hergebruik**: `buildContentTextProvider()` (`lib/contentEngine/textProviders/factory.ts`) geeft een kant-en-klare, fallback-fähige `TextProvider.generate(prompt)`-abstractie over Gemini/Groq/OpenRouter/OpenAI — ideaal voor het opstellen van conceptantwoorden op koopberichten, zonder nieuwe providerintegratie.
6. **Database-schema heeft geen messaging-tabellen** — dit vereist nieuw schema, maar kan qua conventie (audit-logtabellen, product-ID-koppeling) aansluiten bij de bestaande `marktplaats_*`/`goedgeplaatst_*`-tabellen.
