---
description: "17.12: a category or filter is counted once, when it is chosen, also when it came in a link; unticking and the filters already on are not demand; every list event keeps all filters, the results and the venues shown; demand is sold by city, not by district."
---

# Demand is counted once, when it is chosen

**Date:** 2026-12-17
**Status:** Decided
**Executed:** 2026-12-17 in code, on the branch `performance-audit-fixes` (not merged, not deployed)
**Area:** Analytics

---

## Problem

The data-readiness audit found that what people look for could not be sold as it was recorded. A drink tapped on the home page opened a filtered list and was recorded nowhere. Ticking beer, then wine, then unticking wine counted beer three times. A quick Enter saved the results of the list before the search. Strict 0.0% was known only when nothing was found, and the kind of venue never. None of this can be repaired later, because the events identify nobody.

## Options considered

For unticking: record it as a removal, or not at all. For a category in a link: count it on the server when the page opens, or when the browser asks. For place: record the visitor's position, or stay with the city.

## Decision

Paweł asked for all of it to be fixed before launch. A choice is one event, at the moment it is made, and says what was just chosen. A category, filter or search that came in a link is a choice too.

## Rules

Unticking is not recorded: it is not demand, and an event nobody may count will one day be counted. The browser reports what a link carried, because only it knows which city the map shows and that a reload or the Back button is not a new choice. An empty result is a fact about a choice, never a second one. Every list event carries all the filters, what was found, and which venues were on the list in order. A search waits for its own results. The visitor's position is never recorded, so demand is reported by city; views of venues and district pages are what can be said about a district.

## What this prevents

A producer report whose numbers are inflated by how people tick boxes, or missing the most used way into the list.

## Revisit when

A buyer needs districts and the events hold enough map views moved by hand to say something about one.

---

*See also: [[decisions/product/analytics-fires-on-intent-not-on-keystroke]] · [[decisions/product/search-results-recorded]] · [[decisions/product/no-identifier-based-deduplication]] · [[decisions/product/producers-pay-for-reports-venues-stay-free]] · [[decisions/product/a-search-belongs-to-the-city-its-map-shows]]*
