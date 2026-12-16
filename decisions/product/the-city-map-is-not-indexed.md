---
description: "15.12: /lokale/{city} and any single-city map view are noindex-follow and out of the sitemap; the city page /{city} is the one written for search (\"Bary z napojami bezalkoholowymi w …\", never \"Bary bezalkoholowe\"); category pages titled with the searched phrase."
---

# The city map is not indexed; the city page is the one written for search

**Date:** 2026-12-15
**Status:** Decided
**Executed:** yes — built 2026-12-15 (DiscoveryPage, city/show, city/category, CategorySlug::searchPhrase)
**Area:** UI/UX | Venues

---

## Problem

Two addresses answered the same search. `/lokale/warszawa` ("Mapa lokali bezalkoholowych w Warszawie", the full list and map, indexable) and `/warszawa` (the city page, titled "Warszawa — bezalkoholowe lokale") both stood for "bezalkoholowe lokale Warszawa", so they would compete and Google would pick one, probably the map, whose heading is screen-reader only and whose page is a full-screen app. The URL structure decision had already made `/{city}` the search page and `/lokale` the discovery tool; the indexing did not follow it. On top of that, neither page used the words people type. Google's suggestions for "warszawa bezalk…" (15.12) were drinki, bar / bary, wino, sklep, piwo, whisky, sylwester, grzaniec and koktajle bezalkoholowe; the category pages were titled "Bezalkoholowe Piwo 0% w Warszawie", built from the display name.

## Options considered

Leave both indexable and let Google choose. Point the map's canonical at the city page (wrong: the two pages are not the same content, and Google ignores a canonical it disagrees with). Noindex the city map and make the city page the one that ranks. Noindex the city page and make the map rank (against the URL structure decision, and the map is a poor landing page).

## Decision

`/lokale/{city}`, and any single-city view of the map (`?miasta[]=`), is `noindex, follow` and stays out of the sitemap; it keeps its own canonical, and `follow` keeps the crawler reaching every venue through it. The national map `/lokale`, with no city, stays indexable. The city page is the one written for the search: H1 "Bary i lokale z napojami bezalkoholowymi w {miejscownik}", title "Bary z napojami bezalkoholowymi w {miejscownik} | Under No Influence", a one-line intro, the six venues with the most on the menu as tiles, then the link to the full list and map. The city and district category pages are titled and headed with the phrase people search for (CategorySlug::searchPhrase()): "Piwo bezalkoholowe w Warszawie", "Drinki i koktajle bezalkoholowe", "Whisky, gin i inne destylaty bezalkoholowe", and so on.

## Rules

Never title a page "Bary bezalkoholowe": it means bars that serve no alcohol, and ours are ordinary bars and restaurants with an alcohol-free offer, so the title would promise something the page does not list (the nothing-false-is-published rule). "Z napojami bezalkoholowymi" keeps the searched words, and Google matches the word forms. A category's search phrase names only drinks its catalogue holds (the distillates category has whisky and gin alternatives; the sparkling one has sparkling wines and other bubbles). The display name ("Piwo 0%") stays everywhere else: breadcrumbs, cards, filters. Sklep, sylwester and grzaniec are not our pages.

## What this prevents

Two of our pages splitting one search, with the weaker landing page likely winning, and titles that rank for nothing because nobody types "Piwo 0%".

## Revisit when

Search Console shows real queries after launch: the phrases here come from autocomplete, not from our own impressions. If `/lokale/{city}` turns out to be what people link to and share, reconsider which of the two ranks.

---

*Amends [[decisions/product/discovery-filters-are-not-indexable]], whose code comment said a single city "is the map's normal resting state" and stayed indexable. See also: [[decisions/product/a-city-page-is-indexed-from-twenty-venues]], [[decisions/product/seo-cluster-entry-points]]*
