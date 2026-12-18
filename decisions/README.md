# Decisions Log

Decision records for UNI, split into two tracks:

- **`adr/`** — Architectural Decision Records: technical and structural choices, numbered sequentially
- **`product/`** — Product decisions: venue logic, scoring, UI behaviour, category rules; descriptively named

## Record header

Every record opens with `**Date:**`, `**Status:**`, `**Executed:**` and `**Area:**`; ADR-001 to ADR-008 predate that header and carry the `**Executed:**` line under their Status heading. **Status** says what was decided; **Executed** says whether it has happened, because the two age independently and a record cannot otherwise tell "decided and not done" from "decided and done". Adopted 2026-09-14, and back-filled into every record the same day after checking each one against the code.

`**Executed:**` takes one of these forms:

- a date, or `yes — verified in the code <date>` — done. **A file or behaviour in the tree that contradicts a record marked done is a regression to investigate.**
- `no` — decided and not done. **The record is a task.**
- `partly — <what is missing>` — the missing part is the task.
- `standing rule` — nothing to execute once; the record constrains future work.
- `superseded — <by what>` or `not applicable in V1 — <why>`.

When the work lands, the line changes in the same commit as the code.

## Superseded — the rule that costs the most when it lapses

**A decision revised anywhere is amended in its own record, in the same commit that revises it.** A revision recorded only in a journal, a checklist or a roadmap document does not count, however clearly it is written there.

When a record is overridden, it gains a line directly under `**Executed:**`:

```
**Superseded:** 2026-08-18 by <what and where> — <one line on what changed>
```

The superseding decision links back, so the pair can be read in either direction.

**Why this exists.** Between 16.08 and 30.08 the owner panel acquired three positions — a record saying it stays live, a journal saying it is built but not exposed, and a checklist item saying it stays live after all. None of the three marked the others superseded. On 16.09 the oldest was read as current, and a security recommendation was built on it that would have locked every venue owner out of `/panel`. Four days earlier the same pattern produced a question raised as open that `repository-migration.md` had answered on 31.08, naming the two files it concerned.

Both cost a session. The failure is never the revision — it is that the original record stays silent about having been revised, and the original is what the next reader finds. **A record that has been overridden and does not say so is worse than no record**, because it is read with the confidence a record earns.

Adopted 2026-09-16.

## ADRs — Architecture

| ID | Decision | Status |
|---|---|---|
| ADR-001 | [[decisions/adr/ADR-001 Venue Name Column]] | Decided: plain string for V1 |
| ADR-002 | [[decisions/adr/ADR-002 Venue Seeding]] | **Superseded 11.11** by ADR-012: automated sourcing with approval |
| ADR-003 | [[decisions/adr/ADR-003 Analytics Architecture]] | Decided: own event capture + optional PostHog |
| ADR-004 | [[decisions/adr/ADR-004 Scoring Simplification]] | Decided: binary checkmark, no tiers |
| ADR-005 | [[decisions/adr/ADR-005 Layout Architecture]] | Decided: 60/40 desktop, FAB toggle mobile |
| ADR-006 | [[decisions/adr/ADR-006 No Reviews V1]] | Decided: flagging only, no reviews |
| ADR-007 | [[decisions/adr/ADR-007 No Social Media]] | **Superseded 10.09 / 18.09:** faceless brand accounts on Instagram and TikTok; the face-and-lifestyle ban lives in faceless-brand |
| ADR-008 | [[decisions/adr/ADR-008 Categories Over Weights]] | Decided: 6 flat categories, no scoring multipliers |
| ADR-009 | [[decisions/adr/ADR-009 AI Scraping Protection]] | Decided: 4-layer protection, implemented |
| ADR-010 | [[decisions/adr/ADR-010-migration-squash]] | Decided: one migration per table, 27 files; **revisited 12.09** — schema dump deleted, five later migrations folded in, test guards it |
| ADR-011 | [[decisions/adr/ADR-011-reserved-top-level-paths]] | Decided: static top-level paths reserved; a city slug may not take one, guarded at the model and by a test that walks the router |
| ADR-012 | [[decisions/adr/ADR-012-automated-venue-sourcing]] | Decided 11.11: candidates found and menus read automatically (Brave, Warsaw permit list), first-party only, opt-outs honoured; nothing publishes without approval. Supersedes ADR-002's manual enrichment. **Amended 01.12:** Google through Bright Data as a second search for both sources (templates carry an engine; source B's Brave misses), results never stored, 4,500 requests a month at most (`v0.1.31`); Bing measured (+2 sites in 40, 54 s a query) and kept off · **Amended 01.12:** Overture as a source of places, a list's website checked before any search |

## Product Decisions

| File | Decision | Status |
|---|---|---|
| [[decisions/product/the-v1-privacy-policy-is-polish-and-for-visitors-only]] | V1 policy in Polish, Poland only, no owner section, written from the code; PostHog 30 days; no address, no age section, mailbox 12 months after close; Anthropic Ireland under SCCs, PostHog Inc. under the DPF | Decided 18.12; on the home server as v0.1.56; PostHog DPA to sign |
| [[decisions/product/the-offer-history-keeps-what-a-drink-was]] | The history keeps a product's name and category from that day, every confirmation, and a removal from each venue when a product is deleted | Decided and built 17.12, not deployed |
| [[decisions/product/demand-is-counted-once-when-it-is-chosen]] | A category or filter is counted once, when chosen or arrived with; unticking is not recorded; every list event keeps all filters and the venues shown; demand by city, not district | Decided and built 17.12, not deployed |
| [[decisions/product/a-search-belongs-to-the-city-its-map-shows]] | With no city chosen, the city on the visitor's map, marked as such; never the default city | Decided and built 17.12, not deployed |
| [[decisions/product/the-site-is-closed-until-launch]] | One nginx password in front of production until launch day; /bot, /up and static files open; the panel on admin.undernoinfluence.pl over Tailscale only | Decided, in the playbook 17.12; runs at the first provision |
| [[decisions/product/php-is-limited-per-visitor]] | nginx limits PHP requests to 5 a second per visitor (burst 30, 4 at once, 429), IPv6 per /64, Tailscale and static files exempt; PHP-FPM 20 processes; no Cloudflare in V1 | Decided, in the playbook 16.12; runs at the first provision |
| [[decisions/product/an-owner-photo-is-a-small-raster-image]] | An owner's label photo is JPEG, PNG or WebP, at most 8 MB, on the private disk; SVG refused | Decided and built 16.12 |
| [[decisions/product/the-drink-page-answers-where-to-order]] | A classic's page: one header, then "Gdzie zamówić w {miasto}" and a short list of venues with the drink's date coloured as on the list; classics on the venue menu set like every line | Decided and built 16.12 |
| [[decisions/product/poznaj-nas-ghost-waves-once]] | Poznaj nas header: welcome one size in the text colour, all five venue types, the ghost waving his left arm once per session; sections 64 px apart, no icon tiles | Decided and built 16.12 |
| [[decisions/product/poznaj-nas-shows-instead-of-tells]] | Poznaj nas: the squares, the brands and the freshness blocks become a sentence and an animation each; at most two things move, steps hold to be read, the ghost stays | Decided and built 16.12 |
| [[decisions/product/the-hero-says-what-the-site-is]] | The hero: H1 "Bez % na 100%", Paweł's line naming the six categories and the venue types, one button; the six categories circle the ghost as linked 0% icons, his eye on the one in front | Decided and built 16.12 |
| [[decisions/product/the-hero-ring-can-be-spun]] | The ring can be dragged and flicked; flicks build up; past 2 turns a second the ghost gets dizzy (spiral eye, sway) and the badges drift out and back | Decided and built 16.12 |
| [[decisions/product/the-homepage-map-names-no-venue]] | The homepage map: "To gdzie są te lokale?", placeholder rows not invented venues, live-map pins, a count of every venue drawn, "Sprawdź mapę" | Decided and built 16.12 |
| [[decisions/product/poznaj-nas-questions-share-one-answer]] | Poznaj nas: the four questions and their answer are one card; no ghost picture shows drinks | Decided and built 16.12 |
| [[decisions/product/the-city-map-is-not-indexed]] | `/lokale/{city}` is noindex-follow; `/{city}` ranks, titled "Bary z napojami bezalkoholowymi w …" (never "Bary bezalkoholowe"); category pages use the searched phrase | Decided 15.12, built |
| [[decisions/product/the-about-page-is-poznaj-nas]] | The page about the site is "Poznaj nas" at /poznaj-nas: a welcome, four questions with ghost scenes, one answer, the real tile as the example, the note on brands; data sources and "what is not here" removed | Decided and built 14.12 |
| [[decisions/product/zero-zero-stands-out-on-the-menu]] | 0.0% is a bold purple pill on the menu and leads each group; the homepage asks "A wszystko jest równo 0.0%?" over one card opening the zero filter | Decided and built 14.12 |
| [[decisions/product/public-copy-speaks-to-the-visitor]] | Public copy is written for a stranger: no "UNI" (titles end "\| Under No Influence" or drop the brand), no builder notes or legends, no volunteered money or policy statements; pages are the basics; a test guards it | Decided and built 14.12 |
| [[decisions/product/contact-is-an-address-and-a-form]] | /kontakt is a heading, the address and a form; messages land in the admin under Prośby as "Wiadomości"; the sender's address anonymised 12 months after handling | Decided and built 14.12 |
| [[decisions/product/the-menu-starts-with-home-and-marks-the-current-page]] | "Strona główna" first in both menus; current page underlined in the bar, faint fill and a short bar at the box's right end in the drawer; a four-column footer; purple text uses the lighter purples | Decided and built 14.12 |
| [[decisions/product/the-date-reads-oferta-potwierdzona]] | A venue's date reads "Oferta potwierdzona 8 dni temu": green to 30 days, yellow to 90, red after and in months; "dziś"/"wczoraj" by calendar day; filter "Oferta potwierdzona w ciągu …" | Decided and built 14.12 |
| [[decisions/product/the-venue-count-shows-only-when-narrowed]] | "N lokali" heads the list only when a filter or search narrows it; no count over the map; "Pokaż N lokali" in the sheet stays, with loading dots while it updates | Decided and built 14.12 |
| [[decisions/product/clearing-filters-stays-a-chip]] | Clearing filters stays the "Wyczyść" chip beside "Filtry N"; an X inside the Filtry button rejected on research; a removable active-filter chip row built, tried and removed | Decided 14.12 |
| [[decisions/product/the-tile-keeps-the-visitor-in-uni]] | The tile's main button is "Menu" to the venue page; Nawiguj leaves the tile and stays on the venue page; "Mapa" and "pozycji" | Decided and built 14.12 |
| [[decisions/product/outbound-website-links-carry-only-our-tags]] | Website clicks carry utm_source=undernoinfluence.pl and utm_medium=referral only; the stored address is cut to its path; other links untagged | Decided and built 14.12 |
| [[decisions/product/venues-link-to-their-website-not-their-menu]] | A "Strona lokalu" button to the venue's homepage, never to a menu file; the website leaves the contact list | Decided and built 14.12 |
| [[decisions/product/the-discovery-filter-names-are-final]] | The discovery page's address parameter names stay as they are | Decided 14.12 |
| [[decisions/product/long-menus-are-not-folded]] | A long menu on the venue page stays fully open on a phone | Decided 14.12 |
| [[decisions/product/sprawdzona-karta-waits-for-v2]] | "Sprawdzona karta" is UNI's word that a card was checked recently, whoever checked it (admin, automated check or owner); hidden from every public page until V2 behind `UNI_OWNER_ACCESS`; the admin's checks keep being recorded; on the V2 switch checklist | Decided 13.12, hidden 13.12; V2 rule not built |
| [[decisions/product/the-discovery-page-has-no-district-filter]] | No district filter on /lokale: only Warsaw had districts (GUGiK's cadastre gives no finer unit for Gdańsk, Wrocław, Poznań); the map and the nearest sort answer "where" in every city; districts stay for landing pages and the venue's locative | Decided and built 11.12 on design/mix, not pushed |
| [[decisions/product/the-map-opens-on-a-city]] | The map opens on a city: the address, else the remembered city, else Warsaw framed with "Pokazujemy lokale w Warszawie · Zmień"; no IP guessing; the server remembers a bubble's city; city_source and discovery_city_changed judge the default | Decided and built 09.12 on design/mix, not pushed |
| [[decisions/product/the-country-view-fits-poland]] | Zoomed out a phone sees all of Poland (min zoom 4.5, wide pan bounds); "Szukaj w tym obszarze" only after the visitor moves the map; city bubbles by √count from 44 px, a tap frames the city | Decided and built 09.12 on design/mix, not pushed |
| [[decisions/product/the-filters-stay-hidden-until-asked]] | The filters stay hidden behind "Filtry" on every screen; on a desktop they open inline under the "Filtry" row | Decided and built 09.12 on design/mix, not pushed |
| [[decisions/product/the-design-mix-keeps-the-old-layout]] | A third branch, design/mix: the look and layout from before the trial with only the trial's fixes (filters, map speed and outline, map links, list width, /lokale) | Chosen 11.12 and merged into main |
| [[decisions/product/the-venue-list-lives-at-lokale]] | The discovery page is /lokale (/lokale/{city}); the map's view lives in the fragment #mapa=zoom/lat/lng so a copied link reopens it; /mapa stays reserved | Decided and built 09.12 on design/trial and design/mix, not pushed; the no-tiles rule superseded 11.12 by the overview layers |
| [[decisions/product/the-country-view-draws-no-basemap]] | Below zoom 9 the map draws no tiles, only Poland's outline (Natural Earth, ~5 KB) with the city bubbles | Decided and built 09.12 on design/trial and design/mix, not pushed |
| [[decisions/product/the-public-look-is-chosen-in-a-trial]] | The public colours and fonts are picked by Paweł on his phone from a local-only bar (17 schemes, 45 fonts); one palette still ships; drink colours pass a colour-blindness check; no glows; no header folding away on scroll | Superseded 11.12: design/mix chosen |
| [[decisions/product/the-venue-tile-reads-in-fixed-slots]] | A venue tile shows all six categories in fixed places (empty = dash), choice as a five-step bar (1/2/4/8/16), a stale menu by a clock, and "Na mapie" / "Nawiguj" at the foot | Decided and built 09.12, not deployed |
| [[decisions/product/the-menu-says-why-it-names-no-brand]] | A short note above a venue's menu: the rules on alcohol advertising mean that in most cases we cannot show brands or producers; lines are described by category, style, notes and strength; the full menu is on the venue's website when it has one | Decided and built 07.12, not deployed |
| [[decisions/product/the-venue-map-is-a-picture-until-touched]] | A venue page shows a still picture of its map (~37 KB, rendered on our server with Node and headless Chrome); the live map (~1 MB) loads only on a touch; the map stays under the venue's name | Decided and built 07.12, not deployed |
| [[decisions/product/market-words-on-a-menu-line]] | At most one market word per menu line: "W wielu lokalach" from launch (≥10 venues and ≥15% of menus, a chain once), "Nowość w karcie" owner-only; "Rzadko w kartach w okolicy" later per district | Decided and partly built 07.12 |
| [[decisions/product/character-words]] | One character word per line (gorzki, pełny, wytrawny, mętny…), only from a producer's, importer's or shop's words with the quote kept; bitterness first; the beer's colour gathered but hidden for now | Decided and partly built 07.12 |
| [[decisions/product/the-whole-menu-is-read-and-kept]] | A menu is read whole and kept whole (alcoholic offer, prices, sizes, tap, soft drinks, food summary, printed date, the model's full answer); only what serves someone tonight is shown | Decided and built 07.12 |
| [[decisions/product/no-nutrition-values-on-the-menu]] | No sugars, kcal, IBU or any measured number on the menu, nor a scale built from them: UNI is not a food-facts app | Decided 07.12 |
| [[decisions/product/tap-is-recorded-not-shown]] | Tap, bottle or can recorded on each menu line, not shown and not part of the taxonomy | Decided and built 07.12 |
| [[decisions/product/observations-not-facts]] | Every figure read off a menu is an observation with its source and date; a menu's age is all its date evidence, most trusted first | Decided 07.12, built for menu files and printed dates |
| [[decisions/product/producers-pay-for-reports-venues-stay-free]] | Producers, alcohol groups included, are the intended paying side through market reports; venues and the owner panel stay free; a report never buys placement; UNI follows the market and the law. Tested after launch with a sample report | Decided 07.12 |
| [[decisions/product/the-home-category-tiles-open-the-map]] | The home page's category tiles open the map with that category on; the map remembers the last chosen city (`uni_city`, slug only, 12 months) when a link names none and more than one city is live | Decided 04.12, executed in code |
| [[decisions/product/the-home-page-is-a-set-of-shortcuts-into-the-map]] | The home page is shortcuts ordered by use: hero, map preview, categories, the three trust filters (0.0% admin-confirmed only, fresh data, Sprawdzona karta), then how it works, owners, contact; cities in the footer | Decided 04.12, executed in code |
| [[decisions/product/the-analytics-proxy-at-goblin]] | The browser's analytics through `/goblin` to PostHog EU: our cookies stripped, the address as nginx saw it, nothing of PostHog's set on our domain (no cookie, HSTS or CORS), PostHog's blocked paths renamed, heatmaps off | Decided 03.12, executed on the home server |
| [[decisions/product/a-paid-site-search-takes-any-number-of-places]] | "Znajdź strony lokali" takes any number or all, in batches of 30, within $5 of searches a day, going on by itself the next day; Zatrzymaj; the heartbeat ping on its own queue | Decided 03.12, executed |
| [[decisions/product/fetched-menu-files-stay-out-of-the-backup]] | Fetched menu files left out of the nightly backup; the database keeps what was read | Decided 03.12, executed |
| [[decisions/product/analytics-are-on-from-launch]] | PostHog on from production's first day, in its own production project, sent through our own domain; `.env.example` stays off, production's values in runbook 7.5 | Decided 03.12, partly executed |
| [[decisions/product/public-copy-is-written-last]] | The public copy is written once, just before production, after the system is proven; it never blocks 5.2 | Decided 03.12, standing rule |
| [[decisions/product/the-privacy-policy-is-written-with-the-copy]] | The privacy policy is written once in the copy pass, from the app's state; still a launch gate; the DPAs signed in Phase 7 with the production accounts | Decided 04.12, standing rule |
| [[decisions/product/zapytaj-ai-stays-on-house-drinks]] | *Zapytaj AI* stays offered on house drinks: ~1 in 15 hides a brand the search can name; the automatic lookup stays branded-only | Decided 04.12; nothing to change |
| [[decisions/product/the-old-home-server-is-kept-as-a-detached-backup]] | The old home server's database and storage archived on the PC, detached; never a seed for production | Decided 03.12, executed |
| [[decisions/product/one-page-says-how-uni-works]] | `/jak-to-dziala` ("Jak działa UNI") is the one page about UNI; `/faq` and `/o-nas` folded in and removed; definitions only on `/slownik`; public freshness = the date and the badge | Decided 02.12, v0.1.44 |
| [[decisions/product/map-pins-show-what-a-venue-pours]] | A pin shows up to three of its venue's categories, a filtered one first, "+" for more; `PIN_CONTENT = 'top-count'` reverts it; a picked pin is let go by a click elsewhere, Esc or the close button | Decided 02.12, v0.1.44 |
| [[decisions/product/a-tile-names-its-city-in-a-mixed-list]] | A tile reads "City · District" only when its list spans several cities; one-city lists show the district alone, or nothing | Decided 02.12, v0.1.44 |
| [[decisions/product/the-map-shows-cities-before-venues]] | Below zoom 9 one bubble per city with its name and count; venues from zoom 9; a bubble zooms into its city | Decided 02.12, v0.1.44 |
| [[decisions/product/a-register-upload-says-what-it-could-not-read]] | A Windows-1250 register is converted; shifted or empty rows skipped; an open quote named by its row; a partial read stays on screen as a warning | Decided 02.12, v0.1.44 |
| [[decisions/product/the-pc-fakes-the-outside-world]] | `UNI_FAKE_OUTSIDE=true` on the PC answers every outside service from invented scenarios, local only; the local seed is a rich invented city | Decided 02.12 |
| [[decisions/product/a-place-already-in-uni-is-not-searched-for-again]] | A list's place with a venue's or awaiting candidate's street, number and a name in common is rejected as its twin before any site search or check; the address alone is never enough | Decided 02.12, v0.1.39 on the home server |
| [[decisions/product/production-waits-for-the-pitstop]] | The first production deploy waits for the seven-phase plan of 01.12; migrations stay editable until then | Decided 01.12, the plan is the task |
| [[decisions/product/a-second-city-opens-when-warsaws-lists-are-exhausted]] | A second city opens when Warsaw's lists are exhausted, not on claims or traffic; Kraków, Trójmiasto, Wrocław, Poznań | Decided 01.12, standing rule |
| [[decisions/product/a-city-page-is-indexed-from-twenty-venues]] | A city page is indexed and in the sitemap only from 20 active venues; districts keep 3 | Decided 01.12, phase 6 |
| [[decisions/product/sourcing-reads-the-city-from-its-profile]] | City facts (postal codes, names, search location, sourcing on/off) live in a config profile; the code names no city; fixes Wesoła | Decided 01.12, phase 1 |
| [[decisions/product/ai-answers-are-ready-when-a-menu-is-read]] | AI prepares every non-certain branded line at Wyodrębnij: a check without search first, then searched lookups; $5 a day; none for house drinks | Decided 01.12, phase 2 |
| [[decisions/product/a-place-is-one-candidate-however-many-lists-name-it]] | Every list is imported as place_listings and merged by itself into one candidate per place; a list's website is only a hint | Decided 01.12, phase 3 |
| [[decisions/product/full-bar-permit-places-are-searched-first]] | Brave searches full-bar permit places first, then other permits, then places without one; nothing excluded | Decided 01.12, phase 3 |
| [[decisions/product/a-social-post-lists-venues-north-to-south]] | A post listing venues orders them north to south, numbered to match the pins on its cover map; never alphabetical, never by a score | Decided 30.11, standing rule for posts |
| [[decisions/product/a-social-post-needs-five-venues]] | A district × category post is made only with at least five active venues; the site's pages still index from three | Decided 30.11, standing rule for posts |
| [[decisions/product/a-social-post-names-no-brand]] | Posts follow the site: no brand, label or logo; a line is its style with a count, only a shared recipe is named | Decided 30.11, standing rule for posts |
| [[decisions/product/a-menu-with-no-drinks-yet-is-checked-again]] | A read menu without a venue where no line could count is checked again every 28 days, after venues' menus in the daily batch; "no alcohol-free drinks" is no longer a rejection reason | Decided 29.11, on the home server (v0.1.29) |
| [[decisions/product/a-menus-verdict-says-what-to-do-next]] | Verdicts read "Ma napój bezalkoholowy", "Czeka na decyzje", "Na razie brak napojów"; a venue is still created from its menu, Biblioteka menu says why, and "Utwórz lokale" skips menus with nothing to add; deciding lines before the venue exists held in reserve | Decided 29.11, on the home server (v0.1.29) |
| [[decisions/product/a-model-does-not-pick-a-places-site-from-search-results]] | Source B keeps its rules for choosing a place's site: Haiku measured on 40 misses and 15 hits found no readable site they miss; no scraping of Brave's web page; a short name with a sign (U&MI) is found written without it | Decided 29.11, name fix on the home server (v0.1.28) |
| [[decisions/product/the-apps-flows-are-drawn-beside-their-code]] | How the app works is drawn in Mermaid: an overview in the app's README and a diagram beside each area's code, changed in the same commit as the flow; no CI check for now | Decided 29.11, in the app repository |
| [[decisions/product/settings-stay-in-code]] | The values in config/uni.php stay in code, not in an admin settings page; the sourcing blocklist too | Decided 29.11, standing rule |
| [[decisions/product/a-chains-branch-page-can-be-a-places-site]] | A page below a site's homepage that gives the register's address makes the place a location of that site, only on a domain carrying the place's name whose homepage reads as a venue; directory, press and blog pages never count | Decided 28.11, built v0.1.25–v0.1.27 |
| [[decisions/product/a-site-that-refuses-unibot-is-noted-not-missed]] | A place's own site that refuses UNIbot (robots.txt, TDM) gets its own note and is never retried; other refusing sites are counted in the miss note | Decided 28.11, built v0.1.25 |
| [[decisions/product/candidates-are-split-by-stage]] | Licence-register places without a website wait on Lista zezwoleń; Kandydaci shows only candidates with a website, from either source; a place moves by itself when its website is found | Decided 27.11, on the home server 28.11 (v0.1.24) |
| [[decisions/product/a-page-drawn-by-javascript-is-read-from-its-published-menu]] | A menu page whose visible text is unusable or has no number is read from its schema.org menu, sections as headings; with neither, the read fails visibly and nothing is sent | Decided and built 27.11 |
| [[decisions/product/a-menu-on-a-qr-menu-vendors-page-is-the-venues-own]] | A menu on a QR-menu vendor's page (ChoiceQR, eatbu, UpMenu) is the venue's own; the vendor page is the website only when the venue has none; never publish a vendor's full card or price list | Decided 27.11, standing rule |
| [[decisions/product/a-rotating-menu-is-checked-more-often]] | A venue whose card rotates gets its own refresh interval (7–90 days, empty = 28; Taproom 7); the refresh runs daily and counts calendar days | Decided and built 26.11 |
| [[decisions/product/a-producer-printed-beside-a-line-is-its-brand]] | When a name carries no brand and the menu prints its producer beside it (tap lists), the producer is the brand and the line is kept; a name with a brand keeps it, never the brewery | Decided and built 26.11 |
| [[decisions/product/a-strength-printed-beside-a-line-vouches-for-it]] | A strength printed beside a line in its own column (a tap list's "0,0%") vouches for that line like a heading, line only, no alias; a printed 0,5% or less satisfies a name saying alcohol-free in words, not one stating 0,0% | Decided and built 24.11 |
| [[decisions/product/otworz-menu-opens-the-venues-own-menu]] | Otwórz menu / O open the menu on the venue's site; the stored copy stays as Kopia w UNI; W opens the homepage, M the menu's page in UNI | Decided and built 24.11 |
| [[decisions/product/a-house-drink-that-names-a-product-is-suggested-the-product]] | A house-drink line printing a catalogue product's name whole (strength words aside, strength vouched by the menu) is suggested that product; Popraw opens on it; a person decides (Martini Vibrante) | Decided and built 24.11 |
| [[decisions/product/an-approval-round-is-timed-from-its-decisions]] | A timed approval round is measured from the gaps between `decided_at` timestamps: pauses over 3 min cut, the first line after a pause at the average, Utwórz lokale estimated until logged. First baseline 21.11: about 4.4 min per venue; creating products is the whole cost | Decided 21.11; standing rule |
| [[decisions/product/a-venue-type-is-suggested-and-a-person-confirms-it]] | Utwórz lokale: each venue's type is suggested from the register, the two menu readings when they agree, and the site's schema.org type, shown with its source and confirmed by a person; one set of rules (`VenueType::guidelines()`) for person and model; clubs are not listed. Supersedes 17.11 decision 6 | Decided and built 20.11 |
| [[decisions/product/a-menu-heading-vouches-for-its-own-lines-strength]] | A heading that says alcohol-free ("Wina bezalkoholowe") vouches for its own line's strength in Utwórz produkt and Popraw; the bare spelling is not kept as an alias, so another menu asks again; a heading without strength vouches for nothing | Decided and built 20.11 |
| [[decisions/product/a-model-identifies-a-drink-on-request-and-a-person-decides]] | Przegląd pozycji: "Zapytaj AI" asks Haiku 5.5 with web search what one drink is (brand, producer, strength, sources), on request; only the drink goes out; the answer fills Utwórz produkt and a person submits; plus "Kopiuj nazwę". **Amended 01.12:** asked by itself in the background for unknown branded lines once their menu is a venue, one per printed name, $1 a day; Brave/Google + Haiku measured and set aside | Decided and built 20.11; amended 01.12 |
| [[decisions/product/a-venue-site-that-is-down-is-tried-twice-more]] | Source B: a place whose own site (its name in the domain) didn't answer is searched again after 3 and 10 days, then only by hand; a dead directory link triggers nothing | Decided and built 18.11 |
| [[decisions/product/new-search-templates-come-from-menu-words-and-run-city-wide]] | New source A templates are hand-written from the words UNI's menu lines print, venue kinds and title/body operators, run for the whole city, kept or pruned on yield; no generator | Decided and built 17.11 |
| [[decisions/product/a-venue-page-is-read-with-its-metadata-not-its-javascript]] | A venue's page is checked against its visible text plus meta descriptions and schema.org data; UNIbot never runs JavaScript | Decided and built 17.11 |
| [[decisions/product/a-search-query-sent-within-30-days-is-skipped]] | A Brave query sent successfully in the last 30 days is left out of a new run; "Szukaj mimo to" sends it anyway; the run counts the skipped | Decided 15.11; built 16.11 |
| [[decisions/product/a-registers-place-is-matched-by-name-and-address]] | Source B: a permit-register place gets a site only when the page gives its name and the register's street and number; domains carrying the name checked first; register ids keep re-uploads from duplicating or reopening rejections | Decided and built 16.11 |
| [[decisions/product/a-product-made-from-a-menu-line-has-unknown-strength]] | "Utwórz produkt" from a line creates the product with strength unknown; a menu's printed strength is not a verified one | Decided and built 16.11 |
| [[decisions/product/a-line-printed-above-half-a-percent-is-dropped]] | A drink printed above 0,5% is dropped when the readings are compared; a pair is judged by its lowest value | Decided and built 16.11 |
| [[decisions/product/a-drink-without-a-price-still-counts]] | A drink named on a venue's menu, board or tap list qualifies it whether or not a price is printed; the price is recorded as information only | Decided and built 15.11 |
| [[decisions/product/a-mocktail-with-a-spirit-is-flagged]] | A drink called alcohol-free that lists a normally alcoholic ingredient not marked 0% is flagged, never approved as clean; approving it alone asks first | Decided and built 13.11 |
| [[decisions/product/a-search-result-must-read-as-a-venue]] | A Brave result becomes a candidate only when its site shows hours, a reservation or a venue type beside a food or drink word; guides blocked by domain | Decided and built 13.11 |
| [[decisions/product/search-queries-are-templates-measured-by-yield]] | Queries are templates edited in the admin, never deleted, measured per template; flagged for a person at 50 domains with no venue | Decided and built 13.11 |
| [[decisions/product/venue-form-starts-from-the-venues-own-site]] | The venue form starts from the name and address read from the venue's own pages; empty fields only; a person confirms, GUGiK places | Decided and built 13.11 |
| [[decisions/product/sourcing-test-data-is-disposable]] | Pipeline data on test machines is disposable until it works ~80%; *Wyczyść dane testowe*, refused in production | Decided and built 13.11 |
| [[decisions/product/a-sourcing-candidate-is-a-location]] | A chain's locations each become their own candidate (one venue, one current menu, one refresh page), added with *Dodaj lokalizacje*; a shared menu file is stored once; a site rejected as a chain leaves its locations open | Decided and built 12.11 |
| [[decisions/product/menus-are-read-as-text-images-on-request]] | Menus are read as text; *Wyodrębnij z obrazami* sends every PDF page as text and image, per menu, when the layout matters | Decided and built 12.11 |
| [[decisions/product/house-drink-descriptions-are-internal]] | A house drink's description is an internal note ("Notatka wewnętrzna"), never on the venue page, JSON-LD, recipe page or tile; menus put alcohol brands in it | Decided and built 11.11 |
| [[decisions/product/links-follow-the-site-address]] | Every link's scheme follows APP_URL, not the environment's name; no proxy trusted; fixed the home server's unstyled page | Decided and built 09.10 (`v0.1.6`) |
| [[decisions/product/a-venue-that-is-not-live-returns-404]] | Drafts, emptied, switched-off and erased venues all answer 404 in V1; an honest noindex page is designed but waits for a Search Console trigger | Decided 09.10 |
| [[decisions/product/every-house-drink-counts-for-drinki]] | A venue serves a category with a catalogue product of it; every house drink counts for Drinki; one rule for the filter, landing pages, counts and ranking | Decided and built 09.10 |
| [[decisions/product/the-discovery-tile-brings-the-filtered-category-forward]] | With a filter on, the matching category row moves first in bold; the others go muted with faded dots; a trial in two revertible commits | Trial, built 09.10 |
| [[decisions/product/the-real-catalogue-reaches-production-only]] | The real venues, menus and products reach production once, through the admin importers (brands by hand → products → venues with slugs → GUGiK, which also fills the Warsaw district → menus); the real files never run on the PC or the home server, which carry test data; the order is rehearsed by `LaunchLoadTest`; after the load the production admin is the only source of truth | Decided 09.10; partly executed (tested; the load is launch day) |
| [[decisions/product/only-the-owner-can-say-new]] | "Nowe w karcie" comes only from an owner's own addition; anything UNI records is never new; re-adding within 180 days does not renew it; nothing shows in V1 | Decided and built 08.10 |
| [[decisions/product/a-venue-is-as-fresh-as-its-oldest-drink]] | A venue's "Zaktualizowano" is its oldest confirmed drink, plus a "Wszystko nadal w ofercie" action; one click moves only its own drink | Decided 08.10; to build before the owner switch; may need a slight rework |
| [[decisions/product/updated-means-vouched-for]] | "Zaktualizowano" is the day someone vouched for the offer in the panel (admin, import or owner), not the day the menu was read; the menus import has no date column and dates rows with the import day; fault 9 closed as intended | Decided and built 08.10; the word replaced 14.12 by "Oferta potwierdzona" |
| [[decisions/product/shared-recipes]] | A well-known drink (Mojito bezalkoholowe) is a shared recipe: a brandless catalogue product only UNI creates; a venue's own version keeps its name and links to it; the name decides the table, the description decides the link; noindex below 3 venues; never "0.0%" | Decided 08.10; built 08.10 |
| [[decisions/product/one-ordering-for-every-venue-list]] | Every list of venues uses one default ordering that rewards a generous offer and confirmed availability, combined; confirmation counts as a state, never as recency, so no daily click buys position | Decided (direction) 07.10; 14.12 the confirmed state ranks first, then breadth; diminishing returns still open |
| [[decisions/product/badges-are-rules-over-recorded-evidence]] | The final system is automatic: every badge and ordering is a rule computed from evidence recorded per fact (kind, date, source); an admin check is just one kind of evidence. First step: the evidence model, with no visible change | Decided (direction) 06.10; evidence shape and badge rules open |
| [[decisions/product/uni-grows-through-a-community-whose-contributions-are-reviewed]] | UNI becomes community-driven: anyone can propose venues and drinks or flag a change without an account, and nothing is published until the founder reviews it; V1 scope, timing and sign-in wait for the community-reciprocity research | Decided (direction) 02.10; scope open |
| [[decisions/product/brand-outreach-waits-for-traction]] | Partnerships, the window sticker, the data report and the newsletter wait until the app and Instagram/TikTok have traction; the ideas are kept ready, each with a trigger | Decided 02.10 |
| [[decisions/product/a-model-is-chosen-by-a-blind-test-not-by-asking-it]] | LLMs are compared on real UNI tasks with planted traps, graded blind against a key that never travels with the tasks; the per-aspect routing table waits for a clean run (the 03.10 run leaked the key) | Decided (method) 03.10; routing open |
| [[decisions/product/a-server-fact-is-declared-once-and-checked-everywhere-else]] | The playbook's variables are the source of truth for server facts; every other copy (deploy recipe, CI) is tested against them, starting with the PHP version | Decided, executed 30.09 |
| [[decisions/product/servers-are-built-and-deployed-from-the-pc-without-a-panel]] | No panel: Ansible from the PC provisions the home server and the VPS alike, Deployer 8 deploys tags to both; supersedes the Ploi half of the 14.09 hosting choice | Decided 28.09, partly executed 29.09 |
| [[decisions/product/no-server-holds-a-github-credential]] | The PC archives the tag and uploads it (`local_archive`); no server holds a key GitHub accepts, and the old home-server deploy key is deleted with its container | Decided, executed 29.09 |
| [[decisions/product/building-a-server-and-deploying-to-it-are-two-users]] | `admin` runs Ansible with full sudo behind a password; `deploy` runs Deployer with one right, reloading PHP-FPM | Decided, executed 29.09 |
| [[decisions/product/a-deploy-without-its-settings-stops]] | A missing `shared/.env`, or an empty key outside `--first-deploy`, stops the deploy — Deployer never copies `.env.example` into place | Decided, executed 29.09 |
| [[decisions/product/every-process-that-writes-the-log-shares-a-umask]] | Every process writing into `storage/` runs with umask 0002, set at each writer; setgid decides the group, the umask decides whether that group may write | Decided, executed 25.09 |
| [[decisions/product/a-queued-job-waits-it-is-not-lost]] | Queued work waits in a table and is delivered when a worker runs; the recovery from a dead worker is to start it, never to re-send by hand | Decided, executed 25.09 |
| [[decisions/product/menu-spellings-are-confirmed-not-guessed]] | Menus import as written; a row attaches only on a confirmed spelling or a unique exact name; strength claims ("0,0", "free") are never stripped | Decided, executed 14.09 |
| [[decisions/product/sessions-hold-no-ip-address]] | Production sessions in files, so no visitor IP address or browser string is stored; the policy describes the configured driver | Decided, executed 14.09 |
| [[decisions/product/actions-own-their-side-effects]] | An action does everything its operation owes — the change, the audit record and the e-mail after commit; the button that calls it only reports the result | Decided, executed 13.09 |
| [[decisions/product/catalogue-links-change-through-one-path]] | Every path that links or unlinks a catalogue product calls the same follow-up (freshness, offer history, score, live state); the hourly check repairs changes made where no code runs | Decided, executed 13.09 |
| [[decisions/product/tests-go-through-the-framework-not-around-it]] | Code a framework drives — imports, jobs, panel buttons — is tested through the framework's own entry point with realistic input, not a hand-written imitation | Decided, executed 13.09 |
| [[decisions/product/the-first-admin-is-made-at-the-console]] | The first production admin is created by a console command over SSH; the password is only ever typed at a prompt; existing accounts are promoted only on an explicit yes, with an audit record | Decided, executed 12.09 |
| [[decisions/product/the-map-tiles-are-our-own]] | The basemap is a monthly Planetiler build of the Poland extract served by our nginx, light below zoom 11, labels in Poppins; no map talks to anyone but us | Decided 11.12, built on design/mix; servers have no tiles yet |
| [[decisions/product/the-phone-map-is-built-behind-the-list]] | On a phone the map builds behind the list once scrolling stops (not with Data Saver or on 2G/3G); a hopping ghost with "Ładowanie mapy…" until it is usable | Decided and built 11.12 on design/mix |
| [[decisions/product/a-map-that-cannot-be-drawn-says-so]] | No WebGL2, code not loaded or graphics lost: the map says so instead of loading for ever, offers a retry where one can help, and counts map_failed | Decided and built 11.12 on design/mix |
| [[decisions/product/the-map-library-stays-patched]] | Security fixes for the map library are taken across a major version and the extra first-visit weight is paid; map-library changes are checked against a built bundle | Decided, executed 12.09 |
| [[decisions/product/panel-scripts-load-with-the-page]] | A panel widget has one root element and loads no assets itself; its script is attached to the page that shows it | Decided, executed 12.09 |
| [[decisions/product/geocoding-comes-from-the-state-register]] | Coordinates from GUGiK's address register; importer no longer requires them; a venue without a point cannot go live | Decided, executed 12.09 |
| [[decisions/product/the-scheduler-reports-that-it-ran]] | A heartbeat every five minutes and a dashboard that says how long ago, because a broken crontab is silent | Decided, executed 12.09 |
| [[decisions/product/mocked-integrations-need-a-live-check]] | Integrations whose failure is invisible get a deliberately-run live check, at phone width where a browser is involved | Decided, executed 12.09 |
| [[decisions/product/venue-type-filtering]] | Absolute scoring + venue type filter | Decided |
| [[decisions/product/kebab-rule]] | Venue eligibility requires a named menu item with a price; **11.11:** an unbranded line ("Piwo bezalkoholowe") names a kind, not a product, and does not count | Decided; amended 11.11 |
| [[decisions/product/silent-flag-weighting]] | New user flags silently zero-weighted, no visible gating | Decided |
| [[decisions/product/show-only-present]] | Render only present categories, never grey out absent ones | Decided |
| [[decisions/product/no-batch-confirm]] | Item-by-item reconfirmation only, no "confirm all" | Decided |
| [[decisions/product/credibility-formula-opacity]] | Inputs disclosed to owners, weights and threshold kept secret | Decided |
| [[decisions/product/popularity-excluded-from-credibility]] | View counts and clicks excluded from credibility score | Decided |
| [[decisions/product/custom-drink-photo-gate]] | Photo required for every custom drink listing | Superseded for V1 |
| [[decisions/product/no-pay-to-rank]] | No promoted placement, paid badges, or bought rankings | Decided |
| [[decisions/product/venue-lists-are-never-sold-as-leads]] | Producer revenue is aggregates only; venue lists are never sold as leads | Decided |
| [[decisions/product/retention-follows-identifiers]] | Retention only where rows identify a person; anonymous tables kept indefinitely | Decided |
| [[decisions/product/search-terms-are-scrubbed-not-rejected]] | Contact details redacted from stored search terms at write time | Decided |
| [[decisions/product/thin-district-pages-are-noindexed]] | District page needs three active venues to be indexable | Decided |
| [[decisions/product/country-names-come-from-icu]] | Country names resolved through ICU in the app locale, not a hardcoded list | Decided |
| [[decisions/product/server-side-get-filtering]] | All filters submit as GET params for shareable, indexable URLs | Decided |
| [[decisions/product/mission-is-the-healthy-choice]] | **Foundational.** The mission is the healthy choice; venues, brands and products are instruments | Decided |
| [[decisions/product/price-is-not-tracked]] | Prices not shown or maintained by hand; since 07.12 recorded internally as dated observations read off menus | Decided, amended 07.12 |
| [[decisions/product/catalogue-excludes-actual-alcohol]] | Only genuinely non-alcoholic drinks — nothing above 0,5% ABV, ever | Decided |
| [[decisions/product/what-belongs-in-the-catalogue]] | Three tests — the place, the offer, the drink — all required; **11.11:** smoothies, shakes, lemonades and juices are out under any heading | Decided; amended 11.11 |
| [[decisions/product/admin-access-is-three-layers]] | nginx allowlist, then TOTP, then a per-account counter — and `/panel` behind none of them | Decided |
| [[decisions/product/venue-types-track-capacity-not-cuisine]] | Six types, chosen for NoLo capacity; no default | Decided |
| [[decisions/product/fixtures-are-not-evidence]] | A state only a factory can produce is a factory bug | Standing rule |
| [[decisions/product/nothing-false-is-published-to-a-visitor]] | No invented data where a visitor can reach it; bait lives at the honeypot | Decided |
| [[decisions/product/personal-data-expires-rows-do-not]] | Retention is anonymisation, not deletion | Decided |
| [[decisions/product/one-ingestion-path-for-menu-data]] | A new source is a new caller of the resolver, never a new resolver | Decided |
| [[decisions/product/what-the-badges-claim]] | Every tile badge, its exact condition, and the claim it makes | Decided |
| [[decisions/product/staging-is-seeded-never-copied]] | Staging is seeded; a production dump never lands on it | Decided |
| [[decisions/product/the-alarm-rings-from-outside-the-building]] | An outside dead man's switch, because silence survives the server | Decided |
| [[decisions/product/catalogue-lists-every-category]] | Every non-alcoholic category is listed; imagery unrestricted; supersedes the 04.09 exclusions | Decided |
| [[decisions/product/legal-analysis-stays-out-of-the-repo]] | Alcohol-law analysis removed from the repo, context and memory; GDPR material kept | Decided |
| [[decisions/product/producers-stay-internal]] | Producers stored and used internally, rendered on no public page | Decided |
| [[decisions/product/ranking-is-never-for-sale]] | Position, inclusion and filters are never purchasable | Decided |
| [[decisions/product/internal-traffic-is-not-counted]] | Admin and owner sessions dropped at the analytics write | Superseded by [[decisions/product/internal-traffic-is-excluded-at-the-write]]; built, `app/Services/Analytics/InternalTraffic.php` |
| [[decisions/product/credibility-score-was-removed]] | The composite score is gone; two 22.04 records superseded | Decided |
| [[decisions/product/faceless-brand]] | No personal branding; platform is the authority | Decided; **platform ban lifted 10.09/18.09** — no face, no personal or lifestyle content, on any platform |
| [[decisions/product/analytics-three-tiers]] | Strict split: internal / free owner / paid premium analytics | Decided |
| [[decisions/product/email-verification-enforcement]] | B2B must verify email before claim submission and /panel access | Superseded for V1 |
| [[decisions/product/email-verification-ux-flow]] | Send verification email on registration; no redirect; prompt contextually | Superseded for V1 |
| [[decisions/product/admin-bar-navigation-sugar]] | Admin bar deep-links into Filament; no inline editing on public pages | Decided |
| [[decisions/product/inline-venue-map-data]] | Keep venue map data inlined in HTML; no async API endpoint | Decided |
| [[decisions/product/osm-dropped]] | OSM dropped as data source (ODbL); manual curation only | Decided |
| [[decisions/product/abv-trust-model]] | ABV trust tiers: verified_zero / under_0.5 / unknown + strict-zero filter | Decided |
| [[decisions/product/venue-url-structure]] | Flat /miejsce/{slug}, no city prefix, no locale prefix | Decided |
| [[decisions/product/no-venue-photos-v1]] | No venue or drink photos in V1; **amended 26.10:** house drinks text only beyond V1 too, `venue_drinks.photo_path` removed | Decided, executed 26.10 |
| [[decisions/product/no-opening-hours-v1]] | No opening hours; link to Google Maps instead | Decided |
| [[decisions/product/venue-activation-gate]] | A venue is live only with a map point and something on its menu — a catalogue product or a house drink; it goes offline when emptied, and a CSV cannot switch it on (amended 13.09) | Decided, executed 13.09 |
| [[decisions/product/category-taxonomy]] | Drinki 0% merge, -bezalkoholowe SEO slugs, (Nie)mocne hidden | Decided |
| [[decisions/product/gap-report-in-basic]] | Gap report in Basic tier, not Pro; no standalone SKU | Decided |
| [[decisions/product/discovery-list-cap]] | 24-card initial render; map keeps all venues | Decided |
| [[decisions/product/polish-only-v1]] | Polish-only, no i18n, inline strings, APP_LOCALE=pl | Decided |
| [[decisions/product/category-aware-sort]] | Category filter sorts by category-specific breadth, not overall | Decided |
| [[decisions/product/age-gate-legal-basis]] | Registration age gate is 18, based on civil law contractual capacity | Decided |
| [[decisions/product/browse-only-v1]] | V1 ships browse-only — no auth, no accounts, no B2B self-service | Decided |
| [[decisions/product/v1-copy-truth]] | Owner-facing copy in v1 describes email workflow only; panel references must be "jest w przygotowaniu" | Decided |
| [[decisions/product/svg-icon-sanitization]] | Category SVG icons sanitized in VenuePresenter before any template renders them | Decided |
| [[decisions/product/accordion-open-priority]] | Top 3 accordion auto-open follows VenuePresenter priority order (piwo→drinki→count), not re-sorted by count in view | Decided |
| [[decisions/product/hide-for-venues-v1]] | /dla-lokali hidden in V1; owners contact via email only | Decided; **superseded in part 18.09** — once `UNI_OWNER_ACCESS` is on |
| [[decisions/product/block-all-ai-crawlers]] | All AI crawlers blocked unconditionally — training and citation bots alike | Decided |
| [[decisions/product/posthog-analytics-role]] | PostHog is additive (session exploration/funnel debug); first-party stack is canonical for all owner-facing data | Decided |
| [[decisions/product/no-ab-testing-v1]] | No A/B tests in V1 — sample size makes them unreadable at launch scale; judgment + qualitative instead | Decided |
| [[decisions/product/frontend-analytics-module]] | `analytics.js` is the single authority for all client-side analytics — consent, capture, identify, stored-consent re-application | Decided |
| [[decisions/product/eventlogger-identifier-stripping]] | EventLogger strips all personal identifiers — events table is genuinely anonymous, no GDPR legal basis required | Decided |
| [[decisions/product/consent-banner-design]] | Category-based bottom panel with switches; Odrzuć/Zaakceptuj equal prominence. **Amended 18.09 (P38): it asks, it does not block** — overlay, scroll lock and `aria-modal` removed | Decided, executed 18.09 |
| [[decisions/product/posthog-cdn-lazy-init]] | PostHog CDN request deferred until after consent — zero network activity to PostHog before user grants consent | Decided |
| [[decisions/product/analytics-endpoint-server-gate]] | `/analytics/events` enforces consent server-side; `abort_unless(cookie === 'granted', 403)` before any processing | Decided |
| [[decisions/product/pii-columns-dropped]] | PII columns dropped from `events` table entirely (not left as nullable) — data model matches compliance intent | Decided |
| [[decisions/product/a-deploy-is-proved-by-a-clean-clone]] | A deploy claim is proved by cloning somewhere empty and running it, not by reading the file that declares it | Decided 22.09 |
| [[decisions/product/a-deploy-needs-more-than-git-carries]] | Gitignored runtime assets are enumerated in the runbook; a 200 is not proof, the content type is checked | Decided 22.09 |
| [[decisions/product/demo-data-is-allowed-everywhere-except-production]] | Invented data may exist anywhere but production; one entry point, DemoDataSeeder, which throws rather than no-ops | Decided 22.09 |
| [[decisions/product/three-environments-and-what-each-is-for]] | Local, home server (Tailscale, real devices), staging, production — each with one stated job; supersedes INFRA-01's "no preprod". Amended 02.12: the home server tests sourcing, never sources; paid runs there are test-sized | Decided 22.09, amended 02.12 |
| [[decisions/product/a-release-is-a-tag-deployed-from-git]] | Every environment deploys the same git tag; nothing is ever copied from one environment to another | Decided 22.09 |
| [[decisions/product/the-workspace-git-store-lives-outside-syncthing]] | The workspace repository is created with `--separate-git-dir`, so its object store is never inside the Syncthing folder | Decided 22.09 |
| [[decisions/product/hero-live-social-proof]] | Hero shows live venue count from DB + floating category cards — trust signal over static claims | **Superseded 15.08** (the city-agnostic homepage change, then homepage-showcase-real-components); recorded 18.09 |
| [[decisions/product/prefers-reduced-motion]] | All animations fully disabled (not slowed) when OS reduced-motion preference is active | Decided |
| [[decisions/product/nis2-out-of-scope]] | NIS2 does not apply; Art. 21 measures tracked voluntarily until 50 employees or €10M revenue | Decided |
| [[decisions/product/dark-map-tile-provider]] | CARTO dark_all tiles for dark mode; CSS inversion rejected as perceptually wrong | Superseded 27.08 |
| [[decisions/product/city-agnostic-homepage]] | No hardcoded city strings in view templates; always read from City model via name_locative | Decided |
| [[decisions/product/transactional-email-provider]] | Scaleway TEM (EU/France) for transactional email on tx. subdomain; US providers rejected over DPF dependency. **EmailLabs compared 09.09 and the decision upheld — one deliverability test could still overturn it** | Decided |
| [[decisions/product/backup-storage-provider]] | Backups to Scaleway Object Storage `fr-par`, own Project, object lock on (compliance, 35 days), AES-256 before upload (gpg until 18.09), 7 daily + 4 weekly. **Supersedes Backblaze B2; overrides the `pl-waw` region agreed 14.09/16.09** — Paris separates the copy from the Warsaw host | Decided |
| [[decisions/product/ssot-document-structure]] | SSOT reordered into dependency order (evidence before decisions) with a summary-first At a Glance panel and themed audit appendix | Decided |
| [[decisions/product/mobile-filter-bottom-sheet]] | Mobile list-view filters collapse into a bottom-sheet behind a "Filtry" toggle; desktop stays inline | Decided |
| [[decisions/product/maps-redirect-type-retained]] | Keep the tested-but-unlinked `maps` outbound-redirect type; deleting throws away finished, zero-cost infrastructure | Decided |
| [[decisions/product/ssot-docs-journals-boundaries]] | Sort content by lifecycle: product-state → SSOT, dated history → journals, reference/audits → docs/ (SSOT links out) | Decided |
| [[decisions/product/internal-traffic-is-excluded-at-the-write]] | Our own visits are dropped at the write like bots — any signed-in account, an opt-out cookie, an optional address list; nothing about the request stored | Decided |
| [[decisions/product/offer-logs-record-knowledge-not-authorship]] | An offer-log row records what kind of knowledge it is (first catalogue / observed change / owner reported), never who typed it; trends ignore first cataloguing | Decided |
| [[decisions/product/analytics-event-naming]] | Event names state surface then action, past tense; never the consequence, never the destination; counter and event names come from one place | Decided |
| [[decisions/product/empty-landing-pages-noindex]] | Empty SEO landing pages return 200 with `noindex, follow` and sitemap exclusion — never 404 | Decided |
| [[decisions/product/seo-cluster-entry-points]] | Venue profile links to its city/district; footer lists cities with venues — the cluster is no longer orphaned | Decided |
| [[decisions/product/national-category-pages-wait-for-a-second-city]] | `/kategoria/{c}` is a national aggregate that never names a city, and stays `noindex` until a second city has the category | Decided |
| [[decisions/product/robots-txt-is-served-by-the-application]] | robots.txt comes from the route, never from `public/`; a static file there silently shadows every rule the route declares | Decided |
| [[decisions/product/one-content-rule-for-the-whole-cluster]] | Sitemap, internal links and a page's own empty state read one shared "has venues" rule — they can never disagree | Decided |
| [[decisions/product/landing-page-copy-comes-from-the-data]] | Landing pages open with a paragraph assembled from their own records — never templated prose with a name substituted in | Decided |
| [[decisions/product/one-share-card-for-the-whole-site]] | One og:image for every page, built from the wordmark already in the repo; per-page cards wait for venue photographs | Decided |
| [[decisions/product/admin-recorded-claims-v1]] | Owner panel stays live in V1; an admin records and approves claims after out-of-band verification — no self-service | Decided; **18.09: complete behind `UNI_OWNER_ACCESS`** — owners set their own password, optional 2FA, several venues per owner; V2 = the switch; **a claim request form on the venue page**, approval still by an admin after a phone call **19.09:** the admin no longer phones the claimant |
| [[decisions/product/email-verification-deferred-to-v2]] | No email verification in V1; identity is established by phone and NIP before the account exists | Decided; **amended 19.09** — nobody is phoned; the owner is still checked by a person before the account exists |
| [[decisions/product/homepage-showcase-real-components]] | Homepage showcase renders shipped components and the real map against invented venues — never a mockup, never a real venue | Decided |
| [[decisions/product/discovery-tile-skin-tokens]] | Tile skins re-point design tokens on one component; a skin may change palette, never the amount of detail | Decided |
| [[decisions/product/homepage-showcase-no-edge-fades]] | No gradient fades on the homepage map strip — nothing is painted over the map | Decided |
| [[decisions/product/single-palette-no-theming]] | One palette, dark only — switch, second palette, theme variant and light basemap all removed | Decided |
| [[decisions/product/abstraction-needs-a-second-user]] | An abstraction survives a cleanup only with a second implementation, a planned one, or a live test user | Decided |
| [[decisions/product/pre-launch-has-no-past-to-protect]] | Continuity-defending machinery is removed until there is continuity to defend; security and privacy never in scope | Decided |
| [[decisions/product/no-component-package-inside-the-app]] | No component package in this repo and no dependency on an ignored directory; components live in the app's views | Decided |
| [[decisions/product/community-reporting-needs-accounts]] | FAQ's phantom report button cut; community reporting ships in V2 with accounts, weighted by reporter credibility | Decided |
| [[decisions/product/carto-named-as-recipient]] | CARTO named in the privacy policy as a recipient of visitor IPs; admin-only services go to the ROPA instead | Decided |
| [[decisions/product/research-files-out-of-the-repo]] | Venue research material never lives in the repository; amended 21.09 — it leaves Syncthing too, to the laptop | Decided |
| [[decisions/product/the-application-and-the-thinking-are-two-repositories]] | `undernoinfluence` deploys and can be handed over; `undernoinfluence-docs` holds the thinking and is never deployed | Decided |
| [[decisions/product/journals-cite-dates-not-commit-ids]] | A change is identified by a date and a description; no commit id enters `docs/` | Decided |
| [[decisions/product/search-results-recorded]] | Discovery searches store the first 20 returned venue IDs in rank order; recording never feeds ranking | Decided |
| [[decisions/product/accessibility-target-aa]] | WCAG 2.2 AA is the target and there is no separate high-contrast mode; contrast failures are palette bugs | Decided |
| [[decisions/product/agent-worktrees-untracked]] | Agent worktrees untracked and ignored; `.claude` configuration and skills stay tracked | Decided |
| [[decisions/product/pull-never-push-when-migrating]] | The new environment pulls from a read-only source; nothing is ever written into a system that is not running | Decided |
| [[decisions/product/no-machine-addresses-in-the-repo]] | No host, IP, or machine path in the repository; dev server defaults to localhost, tailnet is an explicit mode | Decided |
| [[decisions/product/one-vendor-per-system-library]] | One supplier per system component, recorded per environment; distribution and vendor repositories are never mixed | Decided |
| [[decisions/product/vector-basemap-on-openfreemap]] | Vector tiles from OpenFreeMap drawn by MapLibre; CARTO watermarks keyless tiles and is retiring raster | Decided; the supplier superseded 11.12 by our own tiles |
| [[decisions/product/analytics-split-posthog-and-events]] | PostHog fed from the browser only under consent; the events table is server-only, ungated, identifier-free, and is what we sell from | Decided |
| [[decisions/product/analytics-fires-on-intent-not-on-keystroke]] | Search records once per committed query, empty results once per filter state — never per keystroke or per render | Decided |
| [[decisions/product/no-identifier-based-deduplication]] | No rotating hash, fingerprint or session key for dedup; `events` stays anonymous and outside GDPR | Decided |
| [[decisions/product/raw-events-are-kept-not-pruned]] | Raw event retention raised to ten years; the ninety-day deletion was policy, not law | Decided |
| [[decisions/product/map-pins-as-a-data-layer]] | Pins drawn from one venue data list, not page elements; grouping ships off and switches on at ~120 venues in a city | Decided |
| [[decisions/product/map-pins-are-pre-rendered-images]] | Each pin drawn once to a canvas from the CSS measurements and placed as a map image, so the design survives a data layer | Decided |
| [[decisions/product/accent-only-map-clusters]] | Grouped pins stay the accent colour; colouring them by dominant category was built and rejected | Decided |
| [[decisions/product/map-attribution-lives-in-the-style]] | The ODbL credit is declared once on the source in our style file; no map adds its own | Decided |
| [[decisions/product/map-correctness-needs-a-browser]] | Layer definitions validated against the spec, and every map surface loaded in a real browser — nothing else can see a map that renders into a zero-sized box | Decided |
| [[decisions/product/custom-drink-photo-gate-retired]] | House-drink photo requirement retired for V1 — generated images killed the cost barrier and nobody can self-submit | Decided; **extended beyond V1 on 26.10** by no-venue-photos-v1 |
| [[decisions/product/brand-and-product-pages]] | Brand and drink pages become a primary search surface; text-only at launch, images only with provenance | Decided; **superseded in part 26.10:** no brand is named publicly |
| [[decisions/product/discovery-filters-are-not-indexable]] | Filter combinations carry noindex-follow; the existing city cluster is the search surface | Decided |
| [[decisions/product/faq-gets-its-own-page]] | FAQ moves to `/faq` at eight questions or more; `/jak-to-dziala` links instead of repeating. Supersedes the 19.06 in-page decision | Superseded 02.12 |
| [[decisions/product/dry-january-is-a-permanent-page]] | `/suchy-styczen` exists all year at one address, carries a live venue list, and is refreshed rather than rebuilt; amended 02.12: does not move the launch | Decided |
| [[decisions/product/one-result-tile]] | One discovery tile — the lighter card; the dark skin, its prop and `UNI_DISCOVERY_TILE` deleted | Decided |
| [[decisions/product/v2-work-is-not-built-early]] | V2 features are not built early, hidden or otherwise; the exception is data that cannot be backfilled | Decided; **superseded in part 18.09** — the owner panel is built complete behind `UNI_OWNER_ACCESS` |
| [[decisions/product/every-page-shows-the-trail-it-publishes]] | One breadcrumb array per page feeds both the visible trail and the structured data; every trail starts at the home page | Decided |
| [[decisions/product/list-rows-show-the-place-not-a-map]] | A list row leads with the district as a block, and a drink page's rows carry that drink's own confirmation date; map thumbnails rejected | Decided |
| [[decisions/product/a-filter-that-narrows-the-list-is-visible]] | Anything that narrows the list is visible, counted and cleared by "clear all" — the map area included | Decided |
| [[decisions/product/venue-data-acquisition-flow]] | Business register stays outside the application as a prospect list; every fact carries a source address and a date | Decided |
| [[decisions/product/secrets-never-in-tracked-files]] | No credential in any committed file; a pre-commit secret scanner enforces it | Decided |
| [[decisions/product/search-presence-and-impression-are-different-numbers]] | Search visibility is three named numbers — match, presence, impression; the twenty-id cap is dropped | Decided |
| [[decisions/product/entry-buckets-are-a-closed-set]] | Entry source, device and view surface stored as closed-set buckets; tagged links beat referrer headers | Decided |
| [[decisions/product/owner-badge-waits-for-the-owner-panel]] | "Zarządza właściciel" badge suspended behind a flag until the panel opens | **Superseded 16.09** — flag deleted; the badge follows claim approval (recorded 18.09) |
| [[decisions/product/consent-must-be-storable-where-it-is-given]] | `Secure` set only where it can be honoured, so a refusal persists on the device it was given on | Decided |
| [[decisions/product/an-automatic-gate-runs-in-both-directions]] | A gate is triggered wherever any part of its condition changes, the scheduled job has a pass each way, and both go through the model so the move is audited | Decided, executed 17.09 |
| [[decisions/product/a-control-speaks-only-when-it-is-moved]] | A control whose meaning is a decision writes only when moved — compared against what it was rendered with, not against the record | Decided, executed 17.09 |
| [[decisions/product/owner-panel-ships-behind-one-switch]] | The owner panel is built complete now behind `UNI_OWNER_ACCESS`; V2 is the switch. Holds the table of everything the switch governs (19.09) | Decided, executed 19.09 |
| [[decisions/product/claim-requests-come-from-the-venue-page]] | A claim request form on the venue page, behind the switch; a request grants nothing, approval follows a phone call and makes or finds the account | **Superseded 19.09 in part** — the form is the first tab of `/zglos-lokal`, and nobody is phoned |
| [[decisions/product/a-venue-is-its-name-at-an-address]] | A venue is its name at an address in a city; its slug is name + street, set once; no chain table until a chain page is wanted | Decided, executed 18.09 |
| [[decisions/product/venue-page-shows-only-its-venue]] | A venue's page never names, lists or pins another venue; the "W pobliżu" list and neighbouring pins are gone, comparison lives on the map | Decided, executed 19.09 |
| [[decisions/product/new-in-the-menu-is-dated-by-the-offer-log]] | "Nowe w karcie" marks items added in the last 30 days, dated by offer-log rows of type observed change or owner reported — never the first cataloguing | Decided, executed 19.09 |
| [[decisions/product/new-venue-requests-create-no-venue]] | An owner can ask for a venue UNI does not list; the request stores the venue's details, creates no venue, and is approved only after the admin adds the venue and links it | Decided, executed 19.09; now the second tab of `/zglos-lokal` |
| [[decisions/product/one-request-form-for-owners]] | One owner page, `/zglos-lokal`: "Przejmij profil" (a search over listed venues) and "Dodaj nowy lokal" tabs, the person's fields once below both; a new-venue request at a listed venue's name, city and street becomes a claim on it | Decided, executed 19.09 |
| [[decisions/product/owner-requests-are-not-verified-by-phone]] | Nobody is phoned to verify an owner; the phone field is hidden from the form, the column kept | Decided, executed 19.09 |
| [[decisions/product/a-waiting-request-is-flagged-never-rejected-automatically]] | A request pending more than 14 days is flagged in the admin's list and e-mailed to the admins once; rejection stays a person's decision | Decided, executed 19.09 |
| [[decisions/product/owner-requests-are-checked-through-the-venues-own-channels]] | The owner check: proof is a channel the venue publishes and the claimant did not supply (its e-mail, website domain, KRS e-mail, Instagram); NIP looked up in the VAT list and KRS as background; a person approves, and without a confirmed channel writes why. Process: `product/features/Owner Verification.md` | Decided, executed 19.09 |
| [[decisions/product/owner-access-opens-only-once-owners-can-be-checked]] | `UNI_OWNER_ACCESS` is switched on only after the replacement owner check is built — the first step of the V2 opening list | Decided, standing rule |
| [[decisions/product/an-owner-can-have-several-claims-waiting]] | One account may wait on any number of claims, and the admin can give an existing owner another venue; one waiting claim per venue stays; bulk recording waits for a real chain | Decided, executed 19.09 |
| [[decisions/product/owner-line-comes-before-corrections]] | Under a venue's buttons: "To Twój lokal?" first and more visible, "Coś się nie zgadza?" second and the same in both switch states; analytics only on `/zglos-lokal` | Decided, executed 19.09 |
| [[decisions/product/no-paid-legal-opinion-in-v1]] | No paid lawyer while UNI earns nothing; a free e-mail to KCPU instead, cocktail-named recipes included; revisit before the first paid feature or paying venue | Decided 19.10, standing rule; e-mail sent 18.10, answered 27.10; follow-up sent 27.10 |
| [[decisions/product/no-brand-names-on-public-drink-labels]] | No product of any brand is named publicly, alcoholic line or not: no flag, no monitoring; panels keep names; revisit on the stay metric or KCPU's answer | Decided 19.10, confirmed 26.10; executed 27.10 |
| [[decisions/product/menu-lines-describe-style-not-brand]] | A branded product shows as category + a style from a closed list + 0,0/≤0,5; nothing that lets anyone work out the brand; the same field drives style pages | Executed in code 27.10; style data entry open; KCPU follow-up sent 27.10. **Amended 01.12:** up to three tasting notes per beer from a closed list of 18, with icons, from the producer's description; executed v0.1.30. **Amended 02.12:** one line per product, only identical ones merge; note icons coloured (v0.1.43). **Amended 07.12:** grouped by taste family, a line built for scanning; later the same day no category colours (dark header bars), notes as coloured words with no fill, a lilac shaker for house drinks, no "Nowe w karcie" strip, and **identical drinks never merge** ("Jak działa UNI" says why) |
| [[decisions/product/only-a-shared-recipe-is-named-publicly]] | A product's name is public only if it's a shared recipe; everything else shows its style; fails closed when data is missing | Decided 27.10; executed 27.10 |
| [[decisions/product/category-names-carry-no-alcoholic-drink-name]] | Category names use the generic word (musujące), never a specific alcoholic drink, spirit or protected origin; "Szampan 0%" → "Musujące 0%"; **extended 11.11 to shared recipes** (the product form refuses spirit, origin and trademark words; "Espresso martini" the one exception) | Decided 27.10; executed 27.10; extended and executed 11.11 |
| [[decisions/product/badge-copy-does-not-say-who-checked]] | Badge copy names the check and its window, not the checker, so it holds in V1 and V2 | Decided 27.10; executed 27.10 |
| [[decisions/product/the-admin-second-factor]] | Ente Auth on the phone only, recovery on paper, a code valid one minute either side; hardware keys and `/admin` passkeys wait | Decided 16.12; partly executed |

## Pending Decisions

**None.** How an owner request is verified was open for part of 19.09 and was decided and built the same day ([[decisions/product/owner-requests-are-checked-through-the-venues-own-channels]]). What stands between it and switching owner access on is work, not judgement: the checklist in `product/features/Owner Verification.md`.

*Until 19.09 this section read "None" — for the first time since the index existed, nothing was waiting on a decision.*

The backlog that used to live here — and then in `roadmap/decisions-waiting-on-you-v*.md`, and then in the `roadmap/commute-*.md` series — was worked through between 14.09 and 16.09. What remains in the records marked `Executed: no` is **work, not judgement**: brand and drink pages (not built), the venue-type filter (not built), SMTP and DNS (deploy steps), the research files and the secret scanner (the cleanup session and the repository migration). Each is a task with an owner and a place in the plan; none needs an answer first.

**When something does need deciding again**, it becomes a record here directly. The rolling question document was a queue, and a queue with nothing in it should not be maintained — it was right while twenty questions were open and is overhead now. Cataloguing and the first deploy will both produce new questions; that is when the format earns its place again, not before.

*Previously this section pointed at `briefings/decisions-waiting-on-you.md` "rewritten to v3 on 30.08" and described a `venue_offer_logs` prune armed at six months. That prune no longer exists — retention is anonymisation now, at 24 months, and nothing is deleted to satisfy it ([[decisions/product/personal-data-expires-rows-do-not]]). Corrected 2026-09-16.*

