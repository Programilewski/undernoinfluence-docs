---
description: "Amended 09.12: with no city chosen the map opens on the default city, not all of them. 02.12: below zoom 9 the map shows one bubble per city with its name and venue count; venues appear only once zoomed into a city; a bubble zooms into its city, and a list spanning several cities opens on all of them. Amends map-pins-as-a-data-layer."
---

# The map shows cities before venues

**Date:** 2026-12-02
**Status:** Decided
**Executed:** 2026-12-02 in v0.1.44 — the `cities` source and the city-bubble layers, `CITY_ZOOM = 9` in `map-config.js`; seen locally with Kraków (22 venues) and Gdańsk (12) beside Warsaw
**Area:** UI/UX

---

## Problem

With more than Warsaw on the map, a view of Poland would draw every venue's pin at once: hundreds of overlapping pills that say nothing about where UNI is. Paweł (02.12): once there is more than Warsaw, show only the number of venues per city, and the venues once someone zooms in.

## Options considered

Pins at every zoom with clustering doing the work (clusters merge across cities, so a bubble between Warsaw and Łódź counts both); one bubble per city below a city-level zoom; a city picker instead of the country view.

## Decision

Below zoom 9 the map shows one bubble per city, at the centre of its venues, with the city's name and its venue count; pins and clusters appear from zoom 9. A click on a bubble zooms into that city past the zoom where its pins appear. When the venues in view span more than one city, the map opens on all of them rather than on one.

## Rules

A bubble counts the venues the current filters leave, so it never promises venues a filter hides. Clustering inside a city keeps its own rule (on past 120 venues). A city with no active venue has no bubble.

## What this prevents

A country view that looks broken, and clusters that mix two cities into one number nobody can read.

## Revisit when

A city grows large enough that its single bubble hides districts worth seeing, or a region (Trójmiasto) is better shown as one place.

## Amendment 09.12: the map opens on a city

A list spanning several cities no longer opens the map on all of them when no city was chosen: it opens on the default city, Warsaw, framed to its venues, and says so ([[decisions/product/the-map-opens-on-a-city]]). Several cities chosen together still open on all of them. A bubble now frames its city's venues instead of a fixed zoom, grows with the square root of its count from a 44 px minimum, and its choice is remembered by the server ([[decisions/product/the-country-view-fits-poland]]). Built on `design/mix`.

---

*See also: [[decisions/product/map-pins-as-a-data-layer]] · [[decisions/product/accent-only-map-clusters]] · [[decisions/product/map-pins-show-what-a-venue-pours]]*
