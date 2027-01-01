# Juridisch en privacy-risico van geautomatiseerde/AI-ondersteunde Marktplaats-berichten (iSelectStore)

> Let op / disclaimer: dit zijn researchnotities voor een interne advies-memo, géén formele juridische advisering. Waar mogelijk is onderscheid gemaakt tussen (a) expliciet bevestigd in een officiële bron, (b) redelijke inferentie, en (c) onbekend/onbevestigd.

## 1. Wat zeggen Marktplaats' Gebruiksvoorwaarden over automatisering?

### Takeaway
Marktplaats' eigen Algemene Voorwaarden verbieden expliciet het plaatsen van advertenties via geautomatiseerde systemen (alleen via de knop "Plaats Advertentie", tenzij Marktplaats dat toestaat, bv. voor API-partners) en verbieden ook het plaatsen van advertenties namens/in opdracht van derden. Ik kon geen clausule vinden die specifiek en expliciet "geautomatiseerd verzenden van chatberichten" noemt — dat is de belangrijkste hiaat in deze research. Marktplaats behoudt zich daarnaast het recht voor om koper-verkopercommunicatie te monitoren.

### Cited Findings
- Artikel 7.4 van de Algemene Voorwaarden van Marktplaats: advertenties mogen alleen via de knop "Plaats Advertentie" worden geplaatst; geautomatiseerd plaatsen is niet toegestaan, tenzij Marktplaats daarvoor uitdrukkelijk toestemming heeft gegeven (bijv. API-partners) — [Algemene voorwaarden Marktplaats (PDF)](https://www.marktplaats.nl/i/help/over-marktplaats/voorwaarden-en-privacybeleid/algemene_voorwaarden_marktplaats.pdf); samenvatting via geautomatiseerde zoekresultaten, **ik kon de PDF zelf niet als platte tekst extraheren (binaire/FlateDecode-stream), dus de letterlijke bewoording is niet door mij persoonlijk geverifieerd** — behandel dit artikelnummer en citaat als "waarschijnlijk correct, niet 100% geverifieerd".
- Artikel 7.5 (zelfde bron, eveneens niet zelf geverifieerd): advertenties plaatsen namens of in opdracht van derden is niet toegestaan.
- Een oud consumentenforum-bericht citeert Marktplaats' voorwaarden als volgt: Marktplaats behoudt zich het recht voor om de communicatie tussen koper en (potentiële) verkoper te monitoren en waar nodig stop te zetten — [Radar-forum](https://radar-forum.avrotros.nl/) (datum/versie onbekend, mogelijk verouderd).
- Marktplaats heeft een los spam-meldadres (spam@marktplaats.nl) voor het melden van spam/misbruik — [Marktplaats Responsible Disclosure](https://www.marktplaats.nl/i/help/veilig-en-succesvol/responsible-disclosure-program-english.dot.html).
- Het Responsible Disclosure-programma verbiedt het verstoren van systemen tijdens beveiligingsonderzoek en het schenden van het privacybeleid — zelfde bron.
- De privacyverklaring vermeldt dat Marktplaats geautomatiseerd patronen scant om systeemwaarschuwingen/fraudesignalen te genereren — [Marktplaats Privacyverklaring](https://www.marktplaats.nl/i/help/over-marktplaats/voorwaarden-en-privacybeleid/privacyverklaring/privacyverklaring.html).
- Marktplaats heeft zakelijke/business-klantenservice-kanalen apart van particuliere gebruikers (genoemd in een forumdiscussie, niet een officiële bron) — [Radar-forum](https://radar-forum.avrotros.nl/).

### Inferences
- Het verbod in art. 7.4/7.5 richt zich letterlijk op het *plaatsen van advertenties*, niet expliciet op het *versturen van chatberichten*. Het is een redelijke inferentie (géén bevestigd feit) dat Marktplaats een vergelijkbare "geen geautomatiseerde interactie zonder toestemming"-lijn zal hanteren voor messaging, gezien de geest van de bepaling en de algemene trend bij vergelijkbare platforms (zie sectie 2) om bots/agents te weren. Maar dit is niet met een letterlijke clausule te onderbouwen vanuit de gevonden bronnen.
- Het recht om communicatie te "monitoren en stop te zetten" impliceert dat Marktplaats zelf al (geautomatiseerd) buyer-seller chats scant — wat relevant is voor het risico dat geautomatiseerde/identieke berichten worden opgemerkt.
- Omdat Marktplaats onderdeel is van Adevinta/Adevinta-achtige structuur (internationale classifieds-groep), is het aannemelijk dat fraude-/misbruikdetectiesystemen vergelijkbaar zijn met die van zusterplatforms (bijv. Kleinanzeigen), maar dit is niet bevestigd.

### Gaps
- Geen letterlijke, door mij zelf geverifieerde brontekst van Marktplaats' voorwaarden kon worden geëxtraheerd (PDF niet als tekst leesbaar via de gebruikte tooling). De geciteerde artikelnummers 7.4/7.5 komen uit een samengevat zoekresultaat en moeten nog geverifieerd worden door de PDF handmatig te openen/kopiëren.
- Geen vindbare clausule specifiek over "browser-automatisering" (bijv. Selenium/Playwright), headless-browserdetectie, of een concreet bericht-volumelimiet per uur/dag voor zakelijke accounts.
- Onbekend of Marktplaats een aparte "zakelijke verkoper"-overeenkomst heeft met afwijkende (striktere of juist ruimere) regels over automatisering — dit verdient navraag bij Marktplaats Zakelijk/klantenservice zelf.

## 2. Gedocumenteerde patronen van wat accountschorsing triggert bij message-automatisering (Marktplaats, eBay Kleinanzeigen, Vinted)

### Takeaway
Er is geen officiële, gedetailleerde publieke documentatie (van Marktplaats of vergelijkbare platforms) die precies beschrijft welke signalen (identieke tekst, reactietijd, fingerprinting) tot een ban leiden. Wel is bevestigd dat (1) eBay in december 2025 expliciet voorwaarden heeft toegevoegd die bots/AI-agents verbieden bij interactie met de site/winkelwagen, en (2) Vinted op grote schaal accounts schorst via geautomatiseerde fraudedetectie, wat tot publieke klachten over onterechte bans heeft geleid.

### Cited Findings
- eBay heeft in december 2025 zijn gebruikersvoorwaarden/onderliggende code bijgewerkt met nieuwe richtlijnen over hoe webscrapers, LLM's en AI-agents de site mogen gebruiken, en blokkeert op cart.ebay.com alle geautomatiseerde agents behalve Google's shopping-bot — [CX Network: "eBay prohibits agentic commerce bots"](https://www.cxnetwork.com/artificial-intelligence/news/ebay-prohibits-agentic-commerce-bots/amp).
- Vinted: volgens een BBC-rapportage (samengevat door een secundaire bron) zeggen duizenden verkopers geschorst of permanent verbannen te zijn door geautomatiseerde fraudedetectie, zonder duidelijke uitleg; Vinted zegt zelf getrainde moderatieteams, meldingen van leden en detectietools te gebruiken, en dat beroep altijd door mensen wordt beoordeeld — [vibegraveyard.ai samenvatting van BBC-rapport](https://vibegraveyard.ai/story/vinted-automated-counterfeit-bans-genuine-sellers/).
- Een commerciële verkopersblog (Zipsale) noemt "dubbele detectie" en classificatie als zakelijke verkoper als veelvoorkomende triggers, en stelt dat hoge volumes, identieke items of catalogusachtige listings "commercial detection" kunnen triggeren — [zipsale.co.uk](https://www.zipsale.co.uk/blog/how-to-avoid-getting-banned-on-vinted-in-2026) — **dit is een commerciële, niet-officiële bron; behandel als ongeverifieerde claim**.
- Een leverancier van anti-detect browsers (gologin.com) claimt dat Vinted een gedragsprofiel opbouwt op basis van plaatsingssnelheid, foto-stijl, berichtpatronen, surfgedrag, tijd tussen sessies, en dat apparaat-fingerprints op een zwarte lijst kunnen komen — [gologin.com](https://gologin.com/blog/vinted-account-got-banned/) — **ongeverifieerde leveranciersclaim, niet onafhankelijk bevestigd**.
- Voor eBay Kleinanzeigen specifiek is geen bron gevonden die beschrijft hoe messaging-automatisering wordt gedetecteerd; wel meldt t3n dat ongeveer de helft van de klantenservice-verzoeken bij Kleinanzeigen gaat over account-overnames (niet over bot-messaging) — [t3n.de](https://t3n.de/news/kleinanzeigen-betrug-fake-zahlung-mitleidsstory-phishing-erkennen-1724757/).
- Voor Marktplaats zelf zijn alleen anonieme forumklachten over onverklaarde accountblokkades gevonden (Radar-forum, AVROTROS), zonder bevestiging van de precieze oorzaak — [Radar-forum](https://radar-forum.avrotros.nl/diversen-f1/account-geblokkeerd-op-marktplaats-t186347.html) — **anekdotisch, niet representatief of bevestigd**.

### Inferences
- De combinatie van signalen die door meerdere bronnen (zij het niet-officieel) wordt genoemd — identieke tekst naar veel ontvangers, ongewoon snelle reactietijden, hoog volume, en browserautomatiseringsfingerprints — is een plausibel, branchebreed patroon van fraude-/bot-detectiesystemen bij classifieds-platforms in het algemeen, maar is niet specifiek voor Marktplaats bevestigd.
- Omdat zowel eBay als Vinted recent (2025-2026) hun anti-bot/anti-agent-beleid hebben aangescherpt, is de trend bij grote marketplace-platforms richting strengere handhaving tegen automatisering; het is redelijk te veronderstellen dat Marktplaats (onderdeel van een vergelijkbare internationale classifieds-sector) een vergelijkbare of identieke koers volgt of zal volgen, maar dit is niet met een Marktplaats-specifieke bron te onderbouwen.

### Gaps
- Geen officiële, technische documentatie gevonden (van welk platform dan ook) die exact de drempelwaarden beschrijft (bijv. "X identieke berichten per uur = flag").
- Geen bevestigde informatie specifiek over Marktplaats se detectie van headless-browsers of scripted interactie met de chatfunctie.
- Onbekend of Marktplaats onderscheid maakt tussen "bot die berichten stuurt" versus "mens die AI-gegenereerde tekst kopieert en zelf verstuurt" — dit onderscheid is relevant voor iSelectStore's risicoafweging maar nergens expliciet beantwoord.

## 3. GDPR/AVG-verplichtingen bij opslag/verwerking van verkopers' chatberichten (incl. NAW-gegevens) en gebruik van LLM-API's

### Takeaway
Chatberichten van particuliere verkopers (met naam, adres, telefoonnummer) zijn persoonsgegevens onder de AVG; iSelectStore is dan verwerkingsverantwoordelijke en moet voldoen aan de kernbeginselen (rechtmatigheid/grondslag, doelbinding, minimale gegevensverwerking, opslagbeperking, beveiliging). Het doorsturen van die berichten naar een LLM-API (OpenAI, Google, Anthropic) is een (sub)verwerking door een derde partij en vereist een verwerkersovereenkomst (DPA) en een geldige overdrachtsgrondslag als de data buiten de EER wordt verwerkt.

### Cited Findings
- AVG Artikel 5(1)(c) (minimale gegevensverwerking): persoonsgegevens moeten toereikend, ter zake dienend en beperkt zijn tot wat noodzakelijk is voor het doel — [Europese Commissie, principes AVG](https://commission.europa.eu/law/law-topic/data-protection/rules-business-and-organisations/principles-gdpr).
- Voor rechtmatige verwerking van persoonsgegevens moet een grondslag bestaan; de AVG kent zes limitatieve grondslagen in art. 6 lid 1 — [Tweede Kamer-antwoorden, officielebekendmakingen.nl](https://zoek.officielebekendmakingen.nl/ah-tk-20222023-2735.pdf).
- De AVG is van toepassing als het bedrijf in de EER is gevestigd, of als het een dienstverlener in de EER is die namens een ander bedrijf gegevens verwerkt — [EDPB SME-gids (NL)](https://edpb.europa.eu/sme-data-protection-guide/data-protection-basics_nl).
- De Autoriteit Persoonsgegevens (AP) heeft meerdere meldingen ontvangen van datalekken doordat medewerkers persoonsgegevens deelden met een (publieke) chatbot/AI-tool, met het risico dat de aanbieder van die chatbot ongeautoriseerd toegang krijgt tot die data — [Binnenlandsbestuur.nl, samenvatting AP-uitspraken](https://www.binnenlandsbestuur.nl/digitaal/kunstmatige-intelligentie/ap-wil-duidelijke-afspraken-over-gebruik-van-chatbots-op).
- ACM en AP hebben gezamenlijke richtsnoeren/een opinie gepubliceerd over chatbots in klant-/burgercontact (mogelijk nog als concept) — [ACM/AP-leidraad chatbots (PDF)](https://www.acm.nl/system/files/documents/acm-ap-leidraad-chatbots-voor-burger-klantcontact.pdf); [ACM/AP-opinie chatbots klantenservice (PDF)](https://www.acm.nl/system/files/documents/opinie-acm-en-ap-chatbots-bij-klantenservice.pdf) — **ik heb de inhoud van deze PDF's niet zelf kunnen uitlezen; alleen het bestaan en onderwerp ervan is bevestigd, niet de specifieke aanbevelingen**.
- OpenAI biedt een Data Processing Addendum (DPA) aan voor API-gebruik waarin OpenAI optreedt als verwerker ("Data Processor") die data alleen verwerkt volgens instructies van de klant, met contractuele doorgifte van verplichtingen aan subverwerkers — [OpenAI DPA](https://openai.com/policies/data-processing-addendum/).
- Voor internationale doorgifte verwijst (een samenvatting van) de OpenAI-DPA naar EU Standard Contractual Clauses of een adequaatheidsbesluit onder AVG art. 45 — [samenvatting via iubenda.com](https://www.iubenda.com/en/blog/openai-gdpr-compliance/) — **ik heb de exacte DPA-clausuletekst niet zelf geverifieerd, alleen de samenvatting**.
- Een DPA alleen maakt het gebruik niet automatisch AVG-compliant: de klant blijft zelf verantwoordelijk voor een geldige grondslag, transparantie richting betrokkenen, en een beoordeling van welke data wordt verstuurd — [iubenda.com, samenvatting](https://www.iubenda.com/en/blog/openai-gdpr-compliance/).

### Inferences
- Voor iSelectStore is de meest waarschijnlijke grondslag voor het verwerken van verkopersberichten "gerechtvaardigd belang" (art. 6 lid 1 sub f AVG) — het voeren van aankooponderhandelingen is nodig voor de bedrijfsvoering — mits een belangenafweging (LIA) wordt gedaan en de verwerking niet verder gaat dan noodzakelijk. Dit is een inferentie; geen bron bevestigt specifiek dat dit de juiste grondslag is voor dít scenario.
- Standaard-mitigaties die in de AVG-praktijk breed worden aanbevolen (data-minimalisatie, opslagbeperking/retentietermijn, pseudonimisering/redactie van NAW-gegevens vóór verzending naar een LLM, een DPA met de LLM-aanbieder, gebruik van een EU-regio-eindpunt waar beschikbaar, en een verwerkingsregister) zijn relevant en toepasbaar, maar zijn algemene AVG-praktijk, niet Marktplaats- of AI-specifiek bevestigd in de gevonden bronnen.
- Het versturen van verkopers' privéberichten (met NAW-gegevens) naar een Amerikaanse LLM-aanbieder (OpenAI/Google) is een internationale doorgifte van persoonsgegevens van derden die niet zelf toestemming hebben gegeven voor AI-verwerking — dit verhoogt het risico-profiel t.o.v. het verwerken van alleen Twans eigen berichten (zie sectie 4), omdat de verkoper geen directe relatie met of wetenschap van de AI-verwerker heeft.

### Gaps
- Geen directe, door mij gelezen AP-uitspraak of -richtlijn specifiek over een webshop/reseller die koper-verkoperchats van een marktplaats opslaat en naar een AI-model stuurt.
- Inhoud van de ACM/AP-chatbotleidraad kon niet worden uitgelezen (alleen PDF-bestaan bevestigd) — dit zou in een vervolgstap gelezen moeten worden, want het is mogelijk de meest relevante Nederlandse officiële bron voor dit scenario.
- Onbekend of Marktplaats zelf contractuele beperkingen stelt aan het extern opslaan/verwerken van chatdata die via hun platform is verkregen (bijv. in de privacyverklaring of voorwaarden) — niet gevonden in deze zoekronde.

## 4. Juridisch/privacy-onderscheid tussen (a) AI leert van Twans eigen berichten, (b) AI analyseert/bewaart verkopers' berichten, en (c) AI stuurt autonoom berichten als "Twan" zonder AI-disclosure

### Takeaway
Er bestaat een reëel gradueel verschil in risico tussen deze drie scenario's, gebaseerd op algemene AVG-beginselen en de EU AI Act-transparantieverplichting (art. 50), al is er geen bron gevonden die dit exacte drieluik als zodanig behandelt — dit is grotendeels inferentie op basis van de onderliggende regelgeving.

### Cited Findings
- AVG Artikel 5(1)(c): verwerking moet beperkt zijn tot het doel — [Europese Commissie](https://commission.europa.eu/law/law-topic/data-protection/rules-business-and-organisations/principles-gdpr).
- EU AI Act art. 50-transparantieverplichtingen zijn van toepassing sinds 2 augustus 2026: aanbieders/gebruikers van AI-systemen moeten mensen laten weten dat zij met een AI-systeem communiceren, tenzij dit evident is uit de context; voor een chatbot moet die melding vóór of aan het begin van het gesprek worden gegeven, en een algemene voorwaarden-pagina of vage labeling volstaat niet — [artificialintelligenceact.eu, "The EU AI Act's Transparency Rules: A Practical Guide to Article 50"](https://artificialintelligenceact.eu/transparency-rules-article-50/); bevestigd door meerdere juridische bronnen, o.a. [Travers Smith](https://www.traverssmith.com/knowledge/knowledge-container/is-it-a-bot-eu-ai-act-transparency-rules-take-effect-2-august-2026/) en [Ropes & Gray](https://www.ropesgray.com/en/insights/viewpoints/102nfqm/you-talkin-to-me-operationalising-the-eu-ai-acts-transparency-obligations).
- Overtreding van de AI Act transparantieverplichtingen kan boetes opleveren tot €15 miljoen of 3% van de wereldwijde jaaromzet, wat hoger is — genoemd door één bron, niet kruisgecontroleerd met de Official Journal-tekst zelf — [bron uit zoekresultaat, niet met zekerheid herleid naar primaire tekst].
- Systemen die al op de markt waren, krijgen tot 2 december 2026 respijt voor specifieke machine-leesbare markeringsverplichtingen (AI Omnibus) — dit betreft het markeren van AI-gegenereerde content, niet de chatbot-disclosureplicht zelf — [meerdere bronnen, w.o. CMS Law](https://cms.law/en/gbr/legal-updates/eu-ai-act-transparency-real-world-examples).

### Inferences
- **(a) Twans eigen verstuurde berichten als trainings-/promptmateriaal:** dit is in de kern verwerking van Twans eigen werkproduct/arbeidsgerelateerde communicatie. Omdat Twan zelf (als werknemer) de auteur is en waarschijnlijk toestemming/wetenschap heeft binnen de arbeidsrelatie, is dit privacyrechtelijk het minst risicovolle scenario — al blijft het wél persoonsgegevens van Twan als natuurlijk persoon (zijn schrijfstijl/communicatiepatroon), dus een AVG-grondslag (gerechtvaardigd belang van de werkgever, met transparantie naar Twan) blijft nodig. Dit is inferentie, geen bevestigde bron.
- **(b) AI analyseert/bewaart verkopers' inkomende berichten:** dit is verwerking van persoonsgegevens van derden die geen arbeidsrelatie met iSelectStore hebben en vermoedelijk niet specifiek geïnformeerd zijn dat hun bericht door een AI-systeem wordt geanalyseerd/opgeslagen/doorgestuurd naar een externe LLM-provider. Dit is het scenario met het hoogste AVG-risico van de drie, vooral als er NAW-gegevens in de berichten staan en deze data buiten de EER wordt verwerkt zonder DPA/SCC's. Dit is inferentie op basis van algemene AVG-beginselen (transparantie, doelbinding, minimalisatie), niet een specifieke bevestigde uitspraak.
- **(c) AI stuurt autonoom berichten als "Twan" zonder AI-disclosure:** dit scenario combineert het AVG-risico van (b) met een apart, potentieel zwaarder wegend risico onder de EU AI Act art. 50 (sinds 2 augustus 2026 van kracht): als het systeem rechtstreeks met de verkoper (een natuurlijk persoon) communiceert als AI-systeem, moet dit worden medegedeeld tenzij het evident is uit de context — en het doen voorkomen dat de AI "Twan" is (menselijke identiteit), zonder disclosure, lijkt op gespannen voet te staan met die verplichting. Dit is een redelijke inferentie uit de Article 50-tekst zoals samengevat door juridische bronnen, maar geen bron behandelt dit exacte scenario (AI die zich voordoet als een specifieke naam/medewerker op een marketplace-chat).
- Samengevat (inferentie): risico-oplopend (a) < (b) < (c), waarbij (c) het enige scenario is dat zowel een AVG- als een (nieuw, sinds aug. 2026 geldend) AI Act-transparantierisico combineert.

### Gaps
- Geen bron gevonden die specifiek het gebruik van een werknemers eigen chatgeschiedenis als AI-trainingsmateriaal onder de AVG behandelt (bijv. of expliciete toestemming van de werknemer nodig is, gezien de ongelijke machtsverhouding werkgever-werknemer die toestemming als grondslag vaak problematisch maakt onder AVG-richtsnoeren van de AP — dit laatste is algemene AVG-kennis, niet in deze zoekronde met een bron bevestigd).
- Onbekend of "evident uit de context" (AI Act art. 50-uitzondering) van toepassing zou kunnen zijn op een marketplace-chat waar AI-gebruik door bedrijven steeds gangbaarder wordt — dit is een grijs gebied dat niet in de gevonden bronnen wordt geadresseerd.

## 5. Nederlandse consumentenbescherming / AI Act-disclosure bij AI-gebruik in communicatie met consumenten

### Takeaway
De EU AI Act Artikel 50-transparantieverplichting is sinds 2 augustus 2026 van kracht en vereist, kort gezegd, dat een natuurlijk persoon tijdig wordt geïnformeerd wanneer die met een AI-systeem communiceert, tenzij dit evident is. Een verkoper op Marktplaats die met "Twan" chat, zou dus — als de AI zelfstandig en zonder disclosure berichten verstuurt — binnen het bereik van deze verplichting kunnen vallen, al is dit niet met een Marktplaats-/consumentenmarktplaats-specifieke uitspraak bevestigd. Daarnaast bestaat gezamenlijke ACM/AP-aandacht voor chatbots in klantcontact, al kon de inhoud daarvan niet worden uitgelezen in deze ronde.

### Cited Findings
- AI Act art. 50 transparantieverplichtingen zijn volledig van kracht sinds 2 augustus 2026; dit werd niet meegenomen in het uitstel dat gold voor de hoog-risico-regels van Bijlage III onder de Digital Omnibus — [CSA Research Note](https://labs.cloudsecurityalliance.org/research/csa-research-note-eu-ai-act-article-50-transparency-20260729/); [Addleshaw Goddard](https://www.addleshawgoddard.com/link/ae9dac9c7cd84bf1b947362f70a602f1.aspx).
- De Europese Commissie heeft op 20 juli 2026 definitieve richtsnoeren over AI-transparantie gepubliceerd — genoemd in zoekresultaten, niet zelf geraadpleegd als primaire tekst.
- ACM en AP hebben samen een leidraad/opinie over chatbots in burger-/klantcontact gepubliceerd (mogelijk als concept) — [ACM/AP-leidraad (PDF)](https://www.acm.nl/system/files/documents/acm-ap-leidraad-chatbots-voor-burger-klantcontact.pdf).

### Inferences
- Omdat Marktplaats een consumentenmarktplaats is waarbij verkopers veelal particulieren (natuurlijke personen) zijn, valt communicatie met hen vermoedelijk onder de reikwijdte van de AI Act art. 50-verplichting zodra een AI-systeem zelfstandig (zonder mens die elk bericht goedkeurt/verstuurt) met hen communiceert. Zodra een mens (Twan) zelf op "verstuur" klikt na AI-hulp bij het opstellen van tekst, is het onderscheid tussen "AI-systeem dat met een persoon interageert" en "mens die AI gebruikt als schrijfhulpmiddel" relevant — en vermoedelijk gunstiger voor iSelectStore, al is dit niet expliciet bevestigd in een bron over dit precieze grensgeval.
- Een "human in the loop" die elk bericht bekijkt/verstuurt (in plaats van volledige autonome verzending) vermindert zowel het AI Act-risico als het Marktplaats-platformrisico (automatisering), en is daarom een redelijke gecombineerde mitigatie — inferentie, niet expliciet als zodanig in een bron bevestigd voor dit scenario.

### Gaps
- Geen directe bevestiging gevonden of, en hoe, Nederlandse consumentenbeschermingsregels (bijv. via de ACM) specifiek disclosure bij AI-gebruik in marketplace-chatcommunicatie vereisen, los van de AI Act zelf.
- De inhoud van de ACM/AP-leidraad over chatbots kon niet worden gelezen in deze research-ronde; dit zou de belangrijkste volgende stap zijn om deze vraag verder te beantwoorden.

## 6. Technische/operationele mitigaties die vergelijkbare bedrijven gebruiken

### Takeaway
Er is weinig tot geen officiële documentatie gevonden van concrete, geverifieerde technische mitigaties (zoals exacte berichten-per-uur-limieten) die bedrijven gebruiken om binnen platformregels te blijven; de gevonden claims komen vrijwel uitsluitend van commerciële/leveranciersbronnen (anti-detect-browservendors, reseller-blogs) en moeten als ongeverifieerd worden behandeld.

### Cited Findings
- Een leverancier van "anti-detect"-browsersoftware (gologin.com) claimt dat Vinted gedrag zoals plaatsingssnelheid, berichtpatronen en tijd tussen sessies profileert, en adviseert (impliciet als verkoopargument voor hun product) variatie in dit gedrag — [gologin.com](https://gologin.com/blog/vinted-account-got-banned/) — **leveranciersbron met commercieel belang; niet onafhankelijk bevestigd**.
- Een reseller-blog (Zipsale) noemt het vermijden van "catalogus-achtige" / identieke listings en volume als manier om "commercial detection" te ontlopen op Vinted — [zipsale.co.uk](https://www.zipsale.co.uk/blog/how-to-avoid-getting-banned-on-vinted-in-2026) — **zelfde voorbehoud: commerciële bron, niet geverifieerd**.
- Vinted stelt zelf dat beroep tegen schorsing altijd door mensen wordt beoordeeld (menselijke toetsing als achtervang, geen garantie tegen de geautomatiseerde eerste schorsing) — [samenvatting BBC-rapport via vibegraveyard.ai](https://vibegraveyard.ai/story/vinted-automated-counterfeit-bans-genuine-sellers/).

### Inferences
- Op basis van de AVG- en AI Act-analyse hierboven (secties 3-5) is de meest verdedigbare combinatie van mitigaties voor iSelectStore, als inferentie (niet als bevestigde externe praktijk): (1) altijd een mens die het uiteindelijke bericht bekijkt en verstuurt (geen volledig autonome verzending), (2) variatie/geen identieke tekst naar meerdere verkopers, (3) een realistisch, niet-overdreven reactietempo, (4) dataminimalisatie (geen onnodige opslag van NAW-gegevens uit verkopersberichten, of redactie vóór verwerking door een LLM), (5) een DPA met de gekozen LLM-aanbieder en voorkeur voor een EU-verwerkingsregio indien beschikbaar, en (6) interne transparantie/documentatie over de AI-werkwijze, mocht Marktplaats of een toezichthouder vragen stellen.
- Deze maatregelen zijn gebaseerd op algemene platform- en privacylogica, niet op bevestigde, geciteerde "best practices" van vergelijkbare bedrijven — dat laatste kon in deze researchronde niet specifiek onderbouwd worden.

### Gaps
- Geen bevestigde, niet-commerciële bron gevonden met concrete cijfers (bijv. "niet meer dan X berichten per uur") voor veilig gebruik van automatisering op classifieds-platforms.
- Geen voorbeelden gevonden van Nederlandse bedrijven (makelaars, resellers) die publiekelijk hebben gedocumenteerd hoe zij bot-assisted messaging combineren met platformcompliance — dit zou, indien relevant, in een aparte zoekronde (bijv. vastgoed-marketing-forums) verder onderzocht kunnen worden.
