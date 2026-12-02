---
description: "02.12: every piece of content a V1 visitor needs, gathered in one place from the live pages on the home server, then sorted into pages — which pages earn search traffic, which only build trust, which repeat each other; recommends folding /faq and /o-nas into /jak-to-dziala and keeping /suchy-styczen and /slownik."
---

# V1 content and pages — what a visitor needs, and where it lives

**Answered 2026-12-02:** Paweł delegated all six questions; each went with its recommendation and was built the same day — see [[decisions/product/one-page-says-how-uni-works]]. Findings 2, 3 and 6 are fixed; 4 and 5 are settled by the same record; 7 (your read of the remaining pages) is still yours.

**Date:** 2026-12-02 · **Asked by Paweł:** do we need the FAQ, does it have SEO value, the same for Dry January; gather all V1 content in one place, then sort it into pages. · **Read from:** the rendered pages on the home server (v0.1.41), the templates, the sitemap, and the records faq-gets-its-own-page, dry-january-is-a-permanent-page, seo-cluster-entry-points and landing-page-copy-comes-from-the-data.

## The short answer

**The FAQ has no search value of its own, and in V1 it mostly repeats other pages.** Its questions are about UNI itself ("Dlaczego nie ma cen?", "Kto płaci?"); nobody types those into Google before they know UNI exists. Of its 14 answers, 5 repeat another page (what UNI is, where the data comes from, the badge, 0,0%, Dry January), and the rest are short "what isn't here and why" answers that fit in one section of /jak-to-dziala. Its own record already says what to do when it shrinks: "the block goes back inside /jak-to-dziala".

**Dry January is the opposite: it is the one static page with real outside search demand** ("suchy styczeń" and "dry january" are searched every winter in Poland, from people who have never heard of UNI). Keep it. The catch is timing, below: this January it will barely rank, wherever we are.

**Nothing has to be redirected.** Production is not live, so no address is indexed yet. A page removed now simply never existed; after launch the same change costs a 301 and a ranking that has to be moved.

## What a V1 visitor needs — the content, in one place

Taken from the mission (find a drink without alcohol you can order tonight) and from what the pages say today. The SEO column is the kind of search that leads there, not a measured volume: no keyword volumes exist for UNI yet (Keyword Planner per city is an open item since Session 3, and Search Console only starts after launch).

| # | Content | Where it is today | Search that leads here | Useful to whom |
|---|---|---|---|---|
| 1 | **Where**: venues near me, in my district, with this kind of drink | /, /mapa, /warszawa, district and category pages | **High.** Local and category intent: "piwo bezalkoholowe Mokotów", "drinki bez alkoholu Warszawa" | Everyone; this is the product |
| 2 | **What exactly**: a venue's alcohol-free drinks by category and style, 0,0% or ≤0,5%, strength unknown said plainly | /miejsce/… (venue page), /napoj/… (classic pages) | **High** for venue names and classics ("virgin mojito Warszawa") | Everyone |
| 3 | **Can I trust it**: venues come from public lists and their own websites, a person approves each one, the date it was last checked, the badge, how to report an error | /jak-to-dziala, /faq, home, /slownik, /o-nas — **said five times** | None (navigational) | First-time visitors, journalists, owners |
| 4 | **What the words mean**: bezalkoholowe vs 0,0%, dealkoholizacja, ABV, klasyk, autorski, wariant klasyka | /slownik, /faq (again) | **Medium**, informational: "czy piwo 0,0 ma alkohol", "piwo bezalkoholowe ile alkoholu", "dealkoholizacja" | Curious visitors; the page that links into the catalogue |
| 5 | **What isn't here and why**: no prices, no opening hours, no low-alcohol drinks, no paid placement, no app, one city so far | /faq only | None | Visitors who would otherwise think it is missing by mistake |
| 6 | **Why UNI exists, who runs it, and that it lectures nobody** (harm reduction: two 0% beers instead of a fourth is a success) | /o-nas, /faq, /suchy-styczen | None | Trust; journalists |
| 7 | **Contact**: an owner adds, corrects or removes a venue; data errors; GDPR requests and who the controller is | /kontakt, /faq, /o-nas | None | Owners; legally required |
| 8 | **Dry January**: what it is, why people do it, where to go, what to order | /suchy-styczen | **High, seasonal**: late December to end of January | The year's biggest seasonal audience |
| 9 | **Legal and transparency**: privacy policy, terms, the crawler (UNIbot) | /polityka-prywatnosci, /regulamin, /bot | None (the bot page is reached from UNIbot's user agent) | Legally required; site owners whose menus UNIbot reads |

## The page map I recommend for V1

| Page | Carries | In the nav? | Indexed? |
|---|---|---|---|
| **/** | 1, a short version of 3, the categories | Logo | Yes |
| **/mapa**, **/warszawa** and its district, category and district × category pages | 1 | "Lokale" | By the existing thresholds (city 20, district 3) |
| **/miejsce/…**, **/napoj/…** | 2 | — | Yes |
| **/jak-to-dziala** ("Jak działa UNI") | 3, 5, 6 — **absorbs /o-nas and the FAQ's own answers** | Yes | Yes |
| **/slownik** | 4 — the only place a definition lives; everyone else links | Footer | Yes |
| **/suchy-styczen** | 8 | Dec–Jan only, footer all year (the nav-versus-footer research) | Yes, all year |
| **/kontakt** | 7 | Yes | Yes |
| **/bot**, **/polityka-prywatnosci**, **/regulamin** | 9 | Footer | Bot and legal as today |
| ~~/faq~~, ~~/o-nas~~ | removed; their content moves as below | — | — |

The nav goes from six links (Lokale, Jak to działa, FAQ, O nas, Suchy styczeń, Kontakt) to three or four. Fewer, clearer doors for a first-time visitor on a phone.

**How /jak-to-dziala would read**, top to bottom, each section once: what UNI is and why (from /o-nas, harm reduction in two sentences); where the venues come from (lists, their own websites, a person approves); how to read a venue (tiles, 0,0% vs bezalkoholowe in one line with a link to the glossary, strength unknown); how fresh it is (the date, the badge, the threshold, said once); what isn't here and why (prices, hours, low-alcohol, paid placement, an app, cities); something wrong? (the venue-page button, the contact page). About the length of today's FAQ, and it replaces three pages.

## Page by page

**/faq — remove in V1.** No outside search demand; 5 of 14 answers repeat another page, which is the duplicate pattern its own record was written against; its record sets the rule for this case. Keep the answers that are not elsewhere (prices, hours, who pays, does UNI push abstinence, the app, cities) as the "what isn't here" section of /jak-to-dziala. Revisit when real questions arrive by email or the report button: the contact inbox becomes the FAQ's source, instead of questions we wrote ourselves.

**/o-nas — fold into /jak-to-dziala.** 257 words, no search value, and its three claims ("dane, nie opinie", no paid placement, dates shown) are already on /jak-to-dziala and the homepage. Its one distinct thing, the problem it starts from ("coraz więcej ludzi nie pije… restauracje nie nadążają"), becomes the first paragraph of /jak-to-dziala.

**/suchy-styczen — keep.** The only static page with real outside demand, and its record's reasoning holds (a permanent address accrues authority; a seasonal one starts from zero every year). Two problems, under "Found while reading".

**/slownik — keep, as the single home of definitions.** The informational queries ("czy 0,0 to zero alkoholu") are the one kind of content search that could bring people who aren't yet looking for a venue, and the page links into every category. The FAQ, /suchy-styczen and /jak-to-dziala should link to it instead of repeating 0,0% vs bezalkoholowe.

**/kontakt — keep.** Legally needed (the data controller, GDPR requests) and the owners' route while the owner panel is behind its switch.

**/jak-to-dziala — keep, grown as above.**

**/bot, legal pages — keep, unchanged.**

## Found while reading (not asked)

1. **Dry January will barely rank this January, whatever we do.** Its record says the page must be indexed "weeks before" the season, and searches start in the last week of December. Production isn't live on 02.12; a new domain submitted through Search Console gets indexed in days, but it doesn't rank in time. Its real value this winter is as the link you share (Instagram, TikTok, friends) and as a page that has been live through one season by next December. It should not decide the launch date.
2. **/suchy-styczen shows "0 pozycji" for an active venue (Moffo).** The number counts only catalogue products (`withCount('products')`), not house drinks or classics, so a venue whose alcohol-free drinks are its own shows nothing. The list is ordered by breadth, while the heading says "z najszerszą kartą", so it reads as a ranking that disagrees with its own numbers. A small fix: count everything the venue page counts.
3. **The map page says UNI covers low-alcohol drinks, and the glossary says it doesn't.** /mapa's description: "napoje bezalkoholowe **i niskoprocentowe**"; its hidden heading: "Mapa lokali **NoLo**". /slownik: "UNI obejmuje tylko pierwszą połowę… Napojów o obniżonej zawartości alkoholu tu nie ma." The glossary is right; the map's description and heading change.
4. **The badge is explained four times** (homepage, /jak-to-dziala, /faq, /slownik), each in slightly different words. Its target meaning also changes in V2 (07.10: a venue its owner manages counts as checked). One explanation, on /jak-to-dziala, means one place to change.
5. **Three freshness signals, each with its own number**: "Zaktualizowano X dni temu", "Aktualne" (90 days) and the badge (180 days). A first-time visitor cannot be expected to tell them apart. Worth deciding whether V1 needs all three on the public pages, and which of them a visitor can act on.
6. **The homepage description says "sprawdzane ręcznie".** Since the 01.12 copy fix the pages say a program reads the menu and a person approves each venue and line. "Ręcznie" isn't false, but it isn't the same sentence; the description should match /jak-to-dziala.
7. **Every static page is a draft written from the code** (07.10: public copy is a draft, like the privacy policy). This briefing sorts content into pages; the wording on each page still needs your read once the map is agreed, preferably with the static-copy-audit skill.

## Forward plan

1. **You:** answer the questions below. Nothing else waits on them except the copy work.
2. **Me, once answered:** move the content (the new /jak-to-dziala, /faq and /o-nas removed with their routes, nav, sitemap and tests, the FAQ record superseded and the Dry January record amended), fix findings 2, 3 and 6, and ship it as one tag on the home server.
3. **You:** read the pages that are left (/, /jak-to-dziala, /slownik, /suchy-styczen, /kontakt) on the home server. This replaces "read /jak-to-dziala and /faq" in the backlog.
4. **Then:** runbook 5.2, in stages (below), on the tag that carries this, and the production-day rehearsal on its empty database.

## Open questions

| # | Question | Recommendation |
|---|---|---|
| 1 | Remove /faq in V1 and move its own answers into /jak-to-dziala? | **Yes.** No search value, repeats other pages, its record's own fallback |
| 2 | Fold /o-nas into /jak-to-dziala? | **Yes.** No search value; its claims are already said twice elsewhere |
| 3 | Keep /suchy-styczen, live all year, in the nav only Dec–Jan? | **Yes.** The only static page people search for; build its authority for next year |
| 4 | Keep /slownik as the one home of definitions, linked from the others? | **Yes** |
| 5 | Which freshness signals stay public in V1: the date, "Aktualne" (90 days), the badge (180 days)? | **The date and the badge**; "Aktualne" says what the date already says. A decision, not a copy edit |
| 6 | Does Dry January move the launch date? | **No.** It won't rank this January either way; launch when the rehearsal passes |

*See also: [[decisions/product/faq-gets-its-own-page]] · [[decisions/product/dry-january-is-a-permanent-page]] · [[decisions/product/seo-cluster-entry-points]] · [[decisions/product/landing-page-copy-comes-from-the-data]]*
