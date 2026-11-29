# Legal and App Store risks: paid German-language sourdough app (recipes + own explainer videos), German sole proprietor, status Nov 2026

> Research notes, no legal advice. Research date: 29.11.2026. Method: web search (snippets) plus one full page fetch (Apple Review Guidelines). Several hosts (e-recht24.de, vatupdate.com) could not be fetched in this cloud session, so some findings rest on search snippets and secondary sources. Those are marked **[snippet only]**. Statements without a source are marked **[unverified]** or moved to Gaps.

## Risk register (overview; details and sources in the sections below)

| # | Risk | Norm | Likelihood / impact | Mitigation |
|---|---|---|---|---|
| R1 | Copying recipe texts, photos or videos from others (books, Plötzblog, YouTube) | § 2 Abs. 2, § 4, § 72, § 97 UrhG | medium / high (Abmahnung, damages, app takedown) | Own wording, own photos and videos only; take ideas and techniques (not protected), do not copy text, structure or images; keep a source log |
| R2 | Music, stock footage, fonts in videos without a suitable licence | UrhG; GEMA (sync rights) | medium / medium–high | Use only tracks or footage with a written licence that covers use "in a paid app" (not just YouTube or social media); archive licence PDFs; or no music at all |
| R3 | Health damage from instructions (raw dough, STEC/EHEC, allergens, gluten) | § 823 BGB (general tort, [unverified]); BfR recommendation | low / medium | Warnings based on BfR (don't eat raw dough, wash hands); state allergens (gluten, possibly sesame or nuts) per recipe as a courtesy; no health claims ("bekömmlich", "for coeliacs") |
| R4 | LMIV obligations | Reg. (EU) 1169/2011 | very low | LMIV applies to food business operators, and the app sells no food. Don't make nutrition or health claims |
| R5 | Product liability for the app as software (new ProdHaftG from 09.12.2026) | Directive (EU) 2024/2853; new ProdHaftG | low / medium | The app counts as a "product". Keep it stable and fix bugs quickly; content errors are probably not covered (see section 3, [unverified]) |
| R6 | Consumer-law obligations (withdrawal, updates under §§ 327 ff. BGB) | §§ 327, 327f, 327u BGB; Schedule 2 DPLA; Art. 28 VAT Directive | low / low–medium | Apple sells as commissionaire in its own name and handles the purchase and refunds. Plan updates anyway (iOS compatibility). The developer's exposure comes mainly via recourse under § 327u BGB (open question) |
| R7 | Trademark conflict with the app name | MarkenG §§ 4, 14, 5, 15 [unverified paragraph allocation] | unknown / high (rename, costs) | Search DPMA, EUIPO and the App Store before launch; check business names, which have no register; avoid names close to known brands or blogs (e.g. "Plötz…") |
| R8 | App Review rejection (4.2 minimum functionality, 4.3 spam, 3.1.x purchases, 5.1.x privacy) | Apple App Review Guidelines | medium / medium (delay) | Add real app functions (timer, feeding plan, baker's-percentage calculator, scheduling) rather than a "book"; IAP for unlocks; subscription only with continuously new content; privacy policy; disclose any AI or photo analysis and get consent if data leaves the device |
| R9 | People in videos (friends) without consent | § 22 KUG; Art. 6, 7 GDPR | low / medium (re-shoot) | Written consent that names the paid app, duration, editing and cutting, and fee; ideally only hands or no faces |

---

## 1. Copyright of recipes, texts, photos, videos (§ 2 UrhG)

### Takeaway
The idea and technique behind a recipe (ingredients, ratios, sequence) are not protected. A recipe *text* is protected only if it reaches the threshold of originality (Schöpfungshöhe, "kleine Münze"). Photos and videos of others are practically always protected, and collections can be protected as a whole. Rule of thumb: take ideas and techniques from books and YouTube, but write all text, photos and videos yourself.

### Cited Findings
- Recipes can be protected as literary works (Schriftwerke). The idea behind a recipe is not protected by copyright. **[snippet only]** — [e-recht24: Rezept & Urheberrecht](https://www.e-recht24.de/urheberrecht/8208-abmahnung-rezepte-kochbuch.html)
- In a case described there, 127 recipes plus images were copied from an online collection, and only 2 of the recipes reached the required threshold of originality. The article does not give the court or file number in the snippet. **[snippet only]** — [e-recht24](https://www.e-recht24.de/news/urheberrecht/8208-abmahnung-rezepte-kochbuch.html)
- Even if individual recipes written as bullet points are not protected, the collection can be (reference to § 4 UrhG). Food photos are protected as Lichtbildwerke or Lichtbilder even when the recipe itself is not. **[snippet only]** — [e-recht24](https://www.e-recht24.de/urheberrecht/8208-abmahnung-rezepte-kochbuch.html)
- Protection requires a "persönliche geistige Schöpfung" under § 2 Abs. 2 UrhG. The bar is low ("kleine Münze"), but without it there is no protection. — [Ferner Alsdorf: urheberrechtlicher Schutz](https://www.ferner-alsdorf.de/urheberrechtlicher-schutz/); [Haufe: Gestaltungshöhe/kleine Münze](https://www.haufe.de/id/beitrag/2-urheberrecht-b-gestaltungshoehe-schoepfungshoehe-kleine-muenze-HI15189318.html); [IHK Braunschweig: Urheberrecht](https://www.ihk.de/braunschweig/beratung-und-service/innovation/gewerbliche-schutzrechte/urheberrecht-4063362)

### Inferences
- Copying ingredient lists, hydration percentages and process steps (e.g. "Autolyse 30 min, Stockgare 4–6 h") as such is generally permissible. Copying the wording, the didactic structure, the photos or video stills of Plötzblog, books or YouTubers is not.
- A careful practice is to compile recipes from several sources, rewrite them in your own words and test them, and keep a short source log per recipe as evidence of independent creation.
- Do not take screenshots or clips from YouTube or Instagram, including as "examples". There is no easy quotation exception (§ 51 UrhG) for decorative use **[unverified, not researched in detail]**.

### Gaps
- No court decision (court, date, file number) on recipe copyright was found in full text. The e-recht24 case could not be fetched (host blocked).
- Database right (§§ 87a ff. UrhG) for recipe databases was not researched.

## 2. Music, fonts, stock footage in own videos (GEMA)

### Takeaway
"Royalty-free" does not mean "free for every use". For an app the licence must expressly cover use in a (paid) app. YouTube or TikTok libraries do not. According to GEMA, commercial videos also need synchronisation rights from the rights holder, not only GEMA performance rights.

### Cited Findings
- GEMA: if a video is not for private purposes, you need to acquire the synchronisation rights from the respective rights holders. — [GEMA: Upload music content to a video platform](https://www.gema.de/en/help/users/use-music/films-advertising-internet/upload-music-content-video-platform-youtube); [GEMA: Licence for music in videos](https://www.gema.de/en/musicusers/music-use-sound-carriers/videos)
- Platform music libraries (e.g. TikTok) may not be used outside the platform. Even with a licence, Content-ID claims, GEMA demands and missing attributions can occur. **[snippet only]** — [e-recht24: TikTok-Abmahnung](https://www.e-recht24.de/online-marketing/13550-tiktok-abmahnung.html); [Händlerbund: Abmahnung Musiknutzung](https://ohn.haendlerbund.de/recht/rechtsfragen/10000-euro-abmahnung-musiknutzung-tiktok-instagram)
- Unlicensed music can lead to Abmahnung, a cease-and-desist declaration and damages. — [Händlerbund: GEMA-Abmahnung](https://www.haendlerbund.de/de/leistungen/rechtssicherheit/hilfe-bei-abmahnung/abmahnanwaelte/abmahnung-gema); [WBS: Videos rechtssicher online stellen](https://www.wbs.legal/medienrecht/web-tv/videos-rechtssicher-online/)
- Epidemic Sound (vendor claim): commercial use is allowed with a subscription, YouTube use is not allowed under the free trial, and the music is "GEMA-free". **Vendor statement, unverified.** — [Epidemic Sound](https://www.epidemicsound.com/de/advertising/copyright-free-music-explained/)

### Inferences
- The simplest mitigation is no music at all, or one licence source whose terms name "apps / in-app content", with the licence certificate stored per track.
- Videos stay usable in the app even if a music licence subscription ends only if the licence grants perpetual rights for content published during the subscription. Check this in the terms **[unverified]**.
- Fonts: desktop font licences often exclude embedding in apps. Apple system fonts (SF Pro) are the safe choice **[unverified, no source found]**.

### Gaps
- No source found specific to font licensing or stock footage in iOS apps.
- No source on how GEMA treats music embedded in an app (as opposed to YouTube).

## 3. Food/health disclaimers, LMIV, product liability

### Takeaway
The main factual health risk is eating raw dough or flour (STEC/EHEC). The BfR expressly advises against it, so a warning in the app is cheap and useful. LMIV targets food business operators and is very probably not applicable to an app that sells no food. The new product liability law (in force 09.12.2026) covers software, but mainly for defects of the software itself.

### Cited Findings
- BfR opinion 004/2020 (20.01.2020) on Shiga-toxin-producing E. coli (STEC) in flour: STEC survive well in dry flour. The BfR advises against eating unbaked dough, especially for people with weakened immune systems and small children, and recommends washing hands after handling flour (FAQ status 15.01.2024). — [BfR FAQ: E. coli in Mehl und Teig](https://www.bfr.bund.de/fragen-und-antworten/thema/escherichia-coli-in-mehl-und-teig-was-ist-wichtig-fuer-einen-genuss-ohne-reue); [BfR: E. coli in Mehl – Quellen, Risiken, Vorbeugung](https://www.BFR.bund.de/cm/343/escherichia-coli-in-mehl-quellen-risiken-und-vorbeugung.pdf)
- LMIV applies to food business operators at all stages of the food chain where their activities concern the provision of food information to consumers. Bavarian enforcement guidance says the term presupposes a certain continuity and degree of organisation. — [LGL Bayern: LMIV FAQ](https://www.lgl.bayern.de/lebensmittel/kennzeichnung/lmiv_faq.htm)
- Product liability: Directive (EU) 2024/2853 must be transposed by 09.12.2026. The German government draft (BR-Drs. 775/25; BT-Drs. 21/4297) expressly includes software, e.g. applications, updates and AI systems, in the product concept. Free and open-source software outside commercial activity is excluded. Products placed on the market up to and including 08.12.2026 remain under the 1989 ProdHaftG. — [BR-Drucksache 775/25](https://dserver.bundestag.de/brd/2025/0775-25.pdf); [BT-Drucksache 21/4297](https://dserver.bundestag.de/btd/21/042/2104297.pdf); [IHK Köln: Neues Produkthaftungsrecht ab Dezember 2026](https://www.ihk.de/koeln/hauptnavigation/recht-steuern/neues-produkthaftungsrecht-ab-dezember-2026-7219976); [PwC: Einführung der Produkthaftung für Software](https://blogs.pwc.de/de/steuern-und-recht/article/253630/einfuehrung-der-produkthaftung-fuer-software/)
- The German draft implements the fully harmonised directive essentially 1:1, and questions on burden of proof and disclosure stay open. — [Taylor Wessing](https://www.taylorwessing.com/de/insights-and-events/insights/2025/09/referentenentwurf-des-neuen-produkthaftungsgesetz); [Börsen-Zeitung](https://www.boersen-zeitung.de/recht-kapitalmarkt/reform-der-produkthaftung-groesserer-anwendungsbereich-neue-risiken-und-viele-offene-fragen)

### Inferences
- The app is a "product" under the new law if placed on the market from 09.12.2026, including later updates. **Whether the law was actually promulgated was not verified** (latest source found: BT-Drs. of 25.02.2026).
- Recital 13 of Directive 2024/2853 says, as far as I recall, that information content (e.g. e-book content) is not a product in itself. If correct, faulty baking instructions would fall under general tort law (§ 823 BGB) rather than product liability **[unverified, recital not checked]**.
- LMIV: an app publisher is not a food business operator in the sense of Art. 3 Nr. 3 Reg. (EC) 178/2002 **[unverified, norm not checked]**. Allergen notes (gluten; possibly sesame, seeds, nuts) are still useful as a courtesy. Statements like "suitable for coeliacs" or "bekömmlicher" should be avoided, because health claims are regulated (Reg. (EC) 1924/2006 **[unverified, not researched]**).
- Suggested in-app warning: "Rohen Teig und rohes Mehl nicht verzehren (Empfehlung des BfR). Nach dem Umgang mit Mehl Hände waschen. Enthält Gluten." A disclaimer does not exclude liability for intent or gross negligence (§ 309 Nr. 7 BGB **[unverified]**), but it reduces the risk of misuse.

### Gaps
- Final promulgation date or Federal Law Gazette (BGBl.) reference of the new ProdHaftG was not found.
- No case law found on liability for faulty recipes or instructions.

## 4. Consumer law for digital content sold via the App Store

### Takeaway
Apple (in the EU: Apple Distribution International Ltd.) acts as commissionaire, i.e. sells in its own name for the developer's account. For VAT the CJEU confirmed in Xyrality (C-101/24, 09.10.2025) that the app store, not the developer, is treated as the supplier to the consumer. Under civil law the purchase contract is therefore very probably between Apple and the consumer, so Apple handles withdrawal and refunds. Whether the developer is itself the "Unternehmer" under §§ 327 ff. BGB vis-à-vis the consumer was not answered by any source. The more likely exposure is recourse under § 327u BGB.

### Cited Findings
- Schedule 2 of the Apple Developer Program License Agreement appoints Apple as the developer's agent or commissionaire for marketing and delivering apps. The exhibits define a commissionaire as an agent that concludes agreements in its own name, and appoint Apple Distribution International Ltd. for one group of regions. Apple alone collects end-user prices and remits taxes. **[snippet only; EU country allocation not confirmed]** — [Apple Schedule 2 and 3 (2025-10-08)](https://developer.apple.com/support/downloads/terms/schedules/Schedule-2-and-3-20251008-English.pdf); [Exhibits to Schedule 2 and 3 (2025-08-21)](https://developer.apple.com/support/downloads/terms/exhibits/Exhibits-to-Schedule-2-and-3-20250821-English.pdf)
- CJEU C-101/24 Xyrality (judgment 09.10.2025): service commission (Art. 28 VAT Directive) is possible even though later order confirmations named Xyrality as the supplier. Only the app store logo was visible during the purchase. Showing German VAT on order confirmations does not create a tax debt for the developer under Art. 203 VAT Directive. Follow-up decision: BFH 26.03.2026, V R 46/25. — [Grant Thornton](https://www.grantthornton.de/themen/2025/umsatzsteuer-eugh-urteil-xyrality-c-10124-zu-dienstleistungskommission-und-unzutreffendem-steuerausweis/); [KPMG](https://kpmg.com/de/de/home/themen/2025/11/eugh-ust-in-app.html); [EY](https://www.ey.com/de_de/insights/tax-law-magazine/app-store-oder-entwickler); [PwC NL](https://www.pwc.nl/en/insights-and-publications/tax-news/vat/cjeujudgmentonappstoresasvatcommissionaires.html); [BFH V R 46/25 (rewis)](https://rewis.io/urteile/urteil/mwn-26-03-2026-v-r-4625-xi-r-1020-v-r-4625-xi-r-1020/)
- §§ 327 ff. BGB require a contract between an Unternehmer and a Verbraucher. Apps count as digital content. Under § 327f BGB the Unternehmer must ensure that updates needed to keep the product in conformity are provided during the relevant period. — [§ 327f BGB (gesetze-im-internet)](https://www.gesetze-im-internet.de/bgb/__327f.html); [IHK Bodensee-Oberschwaben: Digitale Produkte](https://www.ihk.de/bodensee-oberschwaben/recht/werbung-und-vertrieb/online-handel/regeln-fuer-verbrauchervertraege-ueber-digitale-produkte-5353886)
- § 327u BGB: an Unternehmer who is liable to a consumer can claim recourse against its distribution partner up the chain, e.g. for refunds and remedy costs. Claims lapse after six months (§ 327u Abs. 2). Contrary agreements to the detriment of the Unternehmer are ineffective. — [IT-Recht-Kanzlei: Unternehmerregress](https://www.it-recht-kanzlei.de/unternehmerregress-2022-gesetzliche-neuerungen.html); [Härting: recourse within the updating obligation](https://haerting.de/en/insights/possibilities-of-recourse-against-distribution-partners-within-the-framework-of-the-new-updating-obligation-en/)
- Distribution via app stores raises special issues, including for withdrawal rights. **[snippet only]** — [e-recht24: Widerrufsrecht App-Kauf](https://www.e-recht24.de/ecommerce/10235-widerrufsrecht-app-kauf.html)

### Inferences
- Because Apple as commissionaire concludes the contract in its own name, Apple is very probably the consumer's contractual partner and the "Unternehmer" under §§ 327 ff. BGB. The developer would then be a distribution partner in the chain and exposed via § 327u recourse. **Inference by analogy to the VAT ruling, not confirmed by a civil-law source.** Xyrality is a VAT ruling and does not decide the civil-law question.
- Practical consequence: the developer does not need its own withdrawal policy or checkout. Updates for new iOS versions are still sensible (§ 327f reasoning, Apple's review requirements, reputation).
- Impressum (§ 5 DDG) and a privacy policy are still needed **[norm not researched in this pass]**.

### Gaps
- No German civil-law source (commentary or court) found on who is the § 327 Unternehmer for App Store sales.
- Apple's consumer terms (Apple Media Services Terms) on the 14-day withdrawal right were not fetched.

## 5. Trademarks ("Sauerteig-Playbook", "Plötzblog")

### Takeaway
No result found for "Plötzblog" in the DPMA register via web search. That proves nothing, because register searches have to be done in DPMA, EUIPO and TMview themselves, and unregistered business names and work titles (e.g. a blog name) are also protected. "Sauerteig-Playbook" was not checked against the registers.

### Cited Findings
- A web search found no DPMA entry for "Plötzblog" or for Lutz Geißler. The DPMA register (register.dpma.de) is a free database of national German trademarks. Business names are not recorded there. — [DPMAregister](https://register.dpma.de/DPMAregister/marke/register/3020110332665/DE?lang=en) (search entry point; the hits shown were unrelated marks); [IHK Gießen-Friedberg: Merkblatt Markenrecht](https://www.ihk.de/giessen-friedberg/geschaeftsbereiche/recht-und-steuern/recht/handel-gewerbe/markenrecht-wie-sichert-man-eine-marke-4052840); [ra-plutte: Rechtsirrtümer bei Markenanmeldungen](https://www.ra-plutte.de/top-10-rechtsirrtuemer-bei-markenanmeldungen/)

### Inferences
- Pre-launch check (Christian, about 30 min): (1) DPMAregister basic search for the word element, plus similar spellings, classes 9, 41 and 16; (2) EUIPO eSearch or TMview; (3) App Store and Google search for the name; (4) DENIC domain check. "Sauerteig" is descriptive and hardly distinctive. Distinctiveness would come from "Playbook", which is a common English term.
- Avoid references to "Plötz" or Plötzblog in the name, keywords or advertising. Comparative or associative use of known names carries Abmahnung risk (trademark, work title, name rights) **[unverified, norms not researched]**.
- Optional: register your own word mark at DPMA (fee about €290 for up to three classes, **[unverified, not researched]**).

### Gaps
- No actual register search for "Sauerteig-Playbook". Interactive register searches cannot be run with the tools available here.
- No source on work-title protection (Werktitelschutz) for blog names.

## 6. App Store Review Guidelines

### Takeaway
The biggest review risk for a content app is 4.2 (minimum functionality). A pure "book in an app" is meant for Apple Books. Real tools (timer, feeding and baking planner, calculator) mitigate this. All unlocks must use IAP (3.1.1). A subscription requires ongoing value (3.1.2(a)). AI or photo analysis that sends personal data to third-party AI needs explicit disclosure and consent (5.1.2(i)).

### Cited Findings (verbatim from the Apple guidelines page, fetched 29.11.2026; no update date visible) — [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- 4.2: "If your App doesn't provide some sort of lasting entertainment value or adequate utility, it may not be accepted. … Apps that are simply a book or game guide should be submitted to the Apple Books Store."
- 4.2.2: "Other than catalogs, apps shouldn't primarily be marketing materials, advertisements, web clippings, content aggregators, or a collection of links."
- 4.3(b): "Don't submit apps that are indistinguishable from what's already widely available." The examples (dating, flashlight, simple timers, etc.) do not include recipe apps.
- 3.1.1: "If you want to unlock features or functionality within your app, (by way of example: subscriptions, … access to premium content, or unlocking a full version), you must use in-app purchase." Include a restore mechanism for restorable purchases.
- 3.1.2(a): "you must provide ongoing value to the customer, and the subscription period must last at least seven days … examples … episodic content; … apps that offer consistent, substantive updates; access to large collections of, or continually updated, media content."
- 5.1.1(i): a privacy policy link is required in App Store Connect and inside the app, explaining what data is collected, retention and deletion, and how consent can be withdrawn.
- 5.1.1(ii): "Paid functionality must not be dependent on or require a user to grant access to this data."
- 5.1.2(i): "You must clearly disclose where personal data will be shared with third parties, including with third-party AI, and obtain explicit permission before doing so."
- 1.2: AI content creation apps are covered by the user-generated content rules.

### Inferences
- Recommended model: paid app or a one-time IAP unlock (fits "content sold once"). Offer a subscription only if new recipes or videos are released regularly, otherwise 3.1.2(a) risk and churn.
- Photo analysis of the crumb ("Krumenanalyse") on-device (Core ML or Vision) avoids 5.1.2(i). If a cloud AI is used, you need disclosure, an explicit opt-in and a privacy policy entry, and the project rule ("no server, no analytics") would be broken.
- Video hosting: videos bundled in the app or loaded via On-Demand Resources keep the app server-free. Embedded YouTube would make it close to a "web clipping" (4.2.2) **[inference]**.

### Gaps
- The remaining 14% of the guidelines page (after 5.2) was not read. No specific Apple rule on video courses was found.

## 7. People in videos (§ 22 KUG)

### Takeaway
Publishing recognisable people requires their consent (§ 22 S. 1 KUG). Consent can be implied, but can be revoked only for an important reason. Under the GDPR, however, consent can be withdrawn at any time (Art. 7 Abs. 3), and whether KUG takes precedence (Art. 85 GDPR) is disputed. So use written, specific consent, ideally combined with a contractual basis (fee, model release).

### Cited Findings
- § 22 S. 1 KUG consent can be given implicitly and can only exceptionally be revoked for an important reason (OLG Koblenz, summary by Rödl, 17.09.2024). — [Rödl & Partner](https://www.roedl.com/insights/aktuelle-entscheidung-olg-koblenz-widerruf-einwilligung-ausnahmefall/)
- KUG consent cannot simply be equated with GDPR consent, which is revocable at any time. It is unclear whether § 22 KUG counts as a rule under Art. 85 GDPR. Rödl reports precedence of KUG in media contexts (Art. 85 Abs. 2). — [Dr. Datenschutz: Schranken des Widerrufs nach § 22 KUG](https://www.dr-datenschutz.de/schranken-des-widerrufs-der-einwilligung-nach-§-22-kunsturhg/); [Rödl](https://www.roedl.com/insights/aktuelle-entscheidung-olg-koblenz-widerruf-einwilligung-ausnahmefall/)
- Art. 7 Abs. 3 GDPR: consent can be withdrawn at any time. Withdrawal does not affect the lawfulness of processing before the withdrawal. — [EDPB Guidelines 05/2020 on consent (DE)](https://edpb.europa.eu/sites/edpb/files/files/file1/edpb_guidelines_202005_consent_de.pdf)

### Inferences
- A written agreement per person should cover: the purpose (explainer videos in the paid iOS app "…", app marketing), the media, duration (indefinite), editing rights, a fee (even symbolic, which strengthens a contractual basis under Art. 6 Abs. 1 lit. b GDPR, **[unverified]**) and how to handle a withdrawal (removal with the next app update).
- Easiest mitigation: show only hands and dough, no faces, and no voices of third parties.

### Gaps
- No source specifically on model releases for commercial app videos.
