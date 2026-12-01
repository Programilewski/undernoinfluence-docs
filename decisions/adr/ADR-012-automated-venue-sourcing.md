# ADR-012 — Venues are found and read automatically, and published only by hand

**Date:** 2026-11-11
**Status:** Decided
**Executed:** partly — built 11.11–12.11 in the admin panel: source A, menu finding, reading twice (and with page images on request), matching, approval, refresh, chain locations; source B (the permit list) built 16.11.2026: the register's CSV uploaded on Kandydaci, and each place's site found by one search and its name and register address on the page. **Amended 2026-12-01:** Google through Bright Data as a second search, `v0.1.31` on the home server; Bing measured and kept off, below
**Area:** Venues | Data Model | Catalogue

---

## Problem

Every venue so far has been found by searching by hand, its menu opened by hand and its drinks typed in by hand ([[decisions/adr/ADR-002 Venue Seeding]], [[decisions/product/venue-data-acquisition-flow]]). That is the reason launch waits on ~30 venues, and it does not scale to a city, let alone a second one. The rule that kept it manual was never a product rule: it came from not knowing whether reading venues' pages automatically was allowed, and choosing the safe side until it was known.

## Options considered

Stay manual. Automate the whole chain including publishing. Automate finding and reading, and keep a person approving every venue and every change. Buy or license a venue dataset (Google Places, delivery platforms — excluded already by their terms and by [[decisions/product/osm-dropped]]).

## Decision

**Finding candidates and reading their menus is automated; publishing is not.** Candidates come from searches through the Brave Search API (source A, `brave_content`) and from Warsaw's public list of alcohol permits (source B, `licence_list`, only once A runs dry), plus `manual` and `submission`. Each candidate goes through one flow: the venue's own domain is found and verified, its menu link is found, the menu is fetched and the non-alcoholic lines are extracted by a model, the lines are matched against the catalogue, and the result waits in an approval queue in the admin panel. Paweł decided on 11.11.2026, overriding the manual-only rule: "It came from fear of doing something illegal. If the automated flow is legal, we are fine." The flow is built so that each step stays inside the rules below; those rules are the condition the override rests on.

## Rules

- **Nothing publishes itself.** The only automated way into the venue and menu tables is the approval action, and approval writes through the existing resolver and `RecordMenuItemAction` ([[decisions/product/one-ingestion-path-for-menu-data]]). A pipeline that writes a venue or a product link any other way breaks this record.
- **Menus are read only from the venue's own site (first-party).** Never from aggregators, delivery platforms, review sites, Google Maps, OSM or social media. An article listing venues may supply a venue's name as a lead; its text is never kept.
- **UNIbot honours every opt-out to the letter:** robots.txt, the `tdm-reservation` header and meta tag, and `/.well-known/tdmrep.json`. It identifies itself (`UNIbot/1.0 (+https://<domain>/bot)`, with a public `/bot` page) and fetches one page per request, without recursion. UNI asks AI crawlers to keep out of its own pages ([[decisions/adr/ADR-009 AI Scraping Protection]]); it gives others the same courtesy.
- **Brave results are not stored.** Only the final URL of UNI's own fetch is kept, and only after the venue's address or phone has been found on that page. Titles, snippets, rankings and raw responses are discarded after the run.
- **No personal data enters.** From the permit list only the point's address, its trade name, district, permit type and dates are kept; owner names, firm names, NIP and the application documents are never fetched or stored. From venue pages only general contacts are kept, never a named person's e-mail or mobile ([[decisions/product/venue-data-acquisition-flow]] still holds here).
- **Item names are facts; descriptions are not copied.** The model extracts names, category, strength as printed and the menu section; no prices, no written descriptions.
- **Menu files: the current one only** (decided 11.11). One private copy per venue, never served publicly and opened only by the admin; a replaced file, a rejected candidate's files and an opted-out or erased venue's files are deleted. The page URL, the file URL, its SHA-256 and the dates (with where each date came from) are always kept; they are facts, and enough for the refresh to notice a change.
- **Each menu is read twice** (decided 11.11). Two runs of the same model and instructions; a line on which they disagree is highlighted in the approval queue with both readings. Agreement is not proof, so approval still covers every line.
- **A candidate is a location, not a domain** (decided 12.11, [[decisions/product/a-sourcing-candidate-is-a-location]]). A chain's locations are candidates of their own, each with one venue and one current menu; a file several locations share is stored once. A site rejected as a chain leaves its locations open; any other site rejection blocks them.
- **Rejected candidates are kept, with the reason** — they are what stops the pipeline proposing the same venue again (anonymisation, not deletion).
- **Every fact still carries where it was read and when** (`source_url`, `checked_at`).

## Amended 2026-12-01 — Google through Bright Data as a second search

**Problem.** Brave is the best single search, but on 30.11 Google found a largely different set of venues: source A's templates gave Brave 43 venues, Google 31 and with its own dorks 38, only 8–10 shared (about 45 domains Brave didn't have); for source B, Google over three query forms found 19 sites of 40 places against Brave's 17, and the two together 21. Brave's index alone leaves venues unfound. Microsoft closed the Bing Search API in August 2025, and Google has never sold one for this, so the only way to either is a provider that queries them as a browser would.

**Decision (Paweł, 01.12: "add Google through Bright Data").** Bright Data's SERP API is the second search, for both sources:

- **Source A:** a template carries its engine (`sourcing_query_templates.engine`: brave, google, bing). Google templates use Google's syntax (`inurl:` where Brave has `inbody:`), two result pages each.
- **Source B:** Brave first, as before. When Brave's domains don't give the place's site (no site, nobody else's, nothing to retry, no refusing named site), one Google query, `{name} {street} {number} Warszawa` with a Warsaw location, and the same check on its domains.

**Rules, added to the ones above.**
- **Google's results are not stored either.** The same rule as for Brave, though Bright Data's terms don't require it: a domain is kept only after UNIbot's own fetch verified it; titles, snippets, rankings and responses are discarded after the run. One rule for every search keeps the design simple and the question of whose results are whose out of the database.
- **A hard monthly ceiling.** Bright Data does not stop at its free 5,000 requests a month: an account past them goes negative and is suspended. UNI counts its own successful requests and stops at `uni.sourcing.google.monthly_credit_limit` (4,500); past it, source A's Google templates stop the run with an error and source B's second search is skipped.
- **Brave stays first.** Brave is faster (1.2 s median against 3.3 s, no retries against ~16–27%), and its index is licensed for this use. Google only adds.
- **Bing is built in and off** until a measurement shows it finds sites neither Brave nor Google does. **Measured 01.12 and kept off:** on 40 permit-list places with source B's query, Brave found 20 sites, Google 18, Bing 21; Brave + Google 24, all three 27. Of Bing's 3 sites no other search found, one is a ticket shop (kupbilecik.pl) and one, Kufloteka, is a directory page (ontap.pl) where Brave had the venue's own domain, so it adds about 2 real sites in 40 (5%). It is slow: median 54 s a query against Google's 5 s, up to 205 s. Not worth a credit and a minute per place now; revisit if source B's misses become the bottleneck.

**The principle, said plainly.** This is scraping Google through an intermediary, not a licensed index; Google's terms forbid automated queries, and Google has sued a scraping provider (SerpApi, 2025). UNI's exposure is small (the provider sends the queries; UNI keeps no result), and each search sits behind one class, so dropping Google means switching its templates off and one config line. **Revisit when** Google or a court acts against a provider's customers, Bright Data changes its free tier, or Google's yield per template (measured from candidates like Brave's) stops justifying it.

## What this prevents

Prevents launch waiting indefinitely on hand-typing, without giving up the two things the manual rule actually protected: that a person stands behind every venue UNI shows, and that UNI takes from venues' sites nothing their owners have asked crawlers not to take.

## Revisit when

An opt-out, a terms change at Brave, or a venue's complaint shows a rule above is not enough; when the approval rate per source (measured after ~100 candidates each) says one source is not worth running; or when expanding beyond Warsaw, where source B needs that city's permit list.

---

*See also: [[decisions/adr/ADR-002 Venue Seeding]] · [[decisions/product/venue-data-acquisition-flow]] · [[decisions/product/one-ingestion-path-for-menu-data]] · [[decisions/adr/ADR-009 AI Scraping Protection]] · [[decisions/product/kebab-rule]]*
