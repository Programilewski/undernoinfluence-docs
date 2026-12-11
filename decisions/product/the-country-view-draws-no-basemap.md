---
description: "09.12: below city zoom (9) the map draws no basemap, only Poland's outline (Natural Earth, public domain, ~5 KB) with the city bubbles; the vector tiles start at zoom 9. The country view went from ~570 KB to ~125 KB and from 6.7 s to 4.3 s on slow 4G; the minimum zoom drops to 5 so a phone sees all of Poland. The map also follows the colour scheme."
---

# The country view draws no basemap

**Date:** 2026-12-09
**Status:** Decided
**Executed:** 2026-12-09 in code (not committed when written); its no-tiles rule superseded 2026-12-11
**Area:** UI/UX | Discovery | Performance

---

## Problem

Paweł, 09.12: "I feel like we're loading the entire map for nothing." On a phone, opening the map with venues in several cities showed Poland at zoom 6 and downloaded about 570 KB after the tap: the style (19 KB), four label-font files (198 KB) and two country-level vector tiles (347 KB) full of roads and place names nobody reads at that scale. Measured from the tap to a drawn map on a 390 px phone with a 4x slower processor: 6.7 s on slow 4G, 1.9 s on fast 4G. Separately, the map ignored the colour scheme: pins and popups had the warm-dark colours written in, the basemap its own greys.

## Decision

Below `CITY_ZOOM` (9) the style draws no vector-tile layer; every `openmaptiles` layer starts at 9 and the eight that only ever drew below it are removed. MapLibre fetches no tile for a source none of whose layers is visible, so the country view asks the tile host for nothing but the tile index and the bold label font for the city names. What it draws instead is Poland's outline, `public/map-styles/poland.geojson`: Natural Earth 1:10m admin-0, public domain (no OpenStreetMap data, so no credit is due while only it shows), simplified to about 0.004° (707 points, 12.7 KB, about 5 KB compressed). From zoom 9 the full basemap draws as before, credit included.

The minimum zoom drops from 6 to 5: a 390 px phone needs about 5.2 to see Poland whole, and at 6 the cities' view cut Gdańsk and Kraków off. Below 9 that costs nothing now. On a phone the cities' fit keeps 150 px clear above the Lista button.

The map follows the colour scheme: the basemap's ground, Poland's fill and its line are set from `--color-base`, `--color-surface` and `--ui-border-strong` when a map loads (discovery and venue pages); pins draw their body and border from the tokens; popups use them in CSS. The style file carries the shipped scheme's values (its ground is now `#12110F`, the page's), which the still map pictures are rendered with. On the dev server, switching the trial scheme reloads a page with a live map; the address keeps its filters and view.

## Measured after

The country view downloads about 125 KB after the tap and draws in 4.3 s on slow 4G, 1.4 s on fast 4G (was 6.7 s and 1.9 s). A city view is unchanged.

## Rules

`npm run check:map` validates the basemap and fails if any vector-tile layer reaches below `CITY_ZOOM` or the outline layers are missing. `npm run check:render` accepts a missing OpenStreetMap credit only on the discovery map below zoom 9, and requires it on a shared link at city zoom.

## Revisit when

A second country, or a country view that should show more than where the cities are (then a light raster or a few hand-picked layers, not the full tiles).

## Open

Preloading the map on a phone is measured, not decided: at launch with Warsaw only, the map opens at city zoom, where the tiles are back.

## Amendment 09.12 (night): the zoom, the cost, and the mix

The minimum zoom is 4.5, not 5: at 5 Poland is about 458 px wide, wider than a 390 px phone, so its edges were still cut off; the "about 5.2" above was wrong ([[decisions/product/the-country-view-fits-poland]]). The research ("Mobile map country overview") measured what tiles below zoom 9 would cost: 1.2–1.5 MB per view from OpenFreeMap at the zooms a phone uses, not the ~350 KB measured at zoom 6, which makes this record's choice cheaper than it looked; a Natural Earth layer of water, rivers and neighbours (20–40 KB, public domain) is the next step when the view should show more. On `design/mix` the outline is drawn in the old colours and the map does not follow a colour scheme (no scheme to follow there).

---

*See also: [[decisions/product/the-map-shows-cities-before-venues]] · [[decisions/product/vector-basemap-on-openfreemap]] · [[decisions/product/the-venue-list-lives-at-lokale]]*

## Superseded in part 2026-12-11

With our own light tiles ([[decisions/product/the-map-tiles-are-our-own]]) the country view draws six quiet `overview-*` layers below zoom 9 — water, rivers, regions, motorways, towns and cities — over Poland's outline, because Paweł found the outline alone "still one blob". The whole-Poland view on a phone costs 52 KB. `check:map` now allows only the overview layers below zoom 9, ending at 9. The outline, the minimum zoom and the measurements above stand.
