---
description: "17.12: a search or filter with no city chosen belongs to the city the map was showing, marked as read from the map; never to the default city as such, and to no city when the map was not on screen, showed the whole country, or several cities were chosen."
---

# A search belongs to the city its map shows

**Date:** 2026-12-17
**Status:** Decided
**Executed:** 2026-12-17 in code, on the branch `performance-audit-fixes` (not merged, not deployed)
**Area:** Analytics

---

## Problem

Most visitors never tick a city, so their searches belonged to none and were missing from every city's report. Yet somebody browsing the map of Warsaw means Warsaw. Counting a search in the wrong city would be worse than leaving it out, because the numbers are shown to owners and will one day be sold.

## Options considered

Leave such searches without a city. Count them under the default city, Warsaw. Read the city from what the map was showing.

## Decision

Paweł (17.12): not the default city, but the one on the map, because a visitor who sees Warsaw and browses the list as if it were Warsaw has implied it. A chosen city always wins. With none chosen, the event takes the city under the map's centre and records that it came from the map.

## Rules

On a desktop the map is always on screen, so its opening view counts. On a phone the map is built behind the list, and it counts only once the visitor has opened it. A map zoomed out past one city names none, and so do several chosen cities. Where the frames of two cities overlap, the nearer centre wins. Beside the total, an event keeps how many results were in that city, because with no city chosen the list holds the whole country: "nothing in Warsaw" must not hide behind a venue in Kraków.

## What this prevents

Reports that miss most of the traffic, and reports that show a guess as a fact.

## Revisit when

Many searches on phones still have no city after launch: the share without one can be read from the events.

---

*See also: [[decisions/product/the-map-opens-on-a-city]] · [[decisions/product/the-home-category-tiles-open-the-map]] · [[decisions/product/the-discovery-page-has-no-district-filter]] · [[decisions/product/demand-is-counted-once-when-it-is-chosen]]*
