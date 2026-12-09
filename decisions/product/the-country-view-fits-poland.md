---
description: "09.12: zoomed all the way out a phone sees the whole of Poland (minimum zoom 4.5, pan bounds wide enough for a tall screen); \"Szukaj w tym obszarze\" shows only after the visitor moves the map, never on the country view; city bubbles grow with the square root of the count from a 44 px minimum and a tap frames the city's venues. Amends the-country-view-draws-no-basemap and the-map-shows-cities-before-venues."
---

# The country view fits Poland

**Date:** 2026-12-09
**Status:** Decided
**Executed:** 2026-12-09 on the `design/mix` branch (local, not pushed)
**Area:** UI/UX | Discovery

---

## Problem

Paweł's screenshot of the country view on a phone: Poland's edges cut off, "Szukaj w tym obszarze" showing before anything was touched, and three bubbles of near-equal size. The research ("Mobile map country overview", 09.12) traced each one to code: at the minimum zoom of 5 Poland is about 458 px wide on a 390 px screen; the button was shown after every move, the map's own opening fit included; the bubbles came in three steps that drew 12 and 23 venues alike, Gdańsk's 36 px across, under a finger's 44 px.

## Options considered

From the research's ranked list Paweł chose items 1, 2, 3 and 6 for now: the button, the opening city (its own record), the zoom and bounds, the bubbles. Left for later: city chips, a Natural Earth basemap below zoom 9 (water, rivers, neighbours, 20–40 KB), removing the label-font downloads, map options for phones, a static SVG overview. Vector tiles below zoom 9 were ruled out: 1.2–1.5 MB per view from OpenFreeMap, 0.34–0.55 MB from Protomaps.

## Decision

The minimum zoom is 4.5, and the map may be panned over Poland and a wide margin around it, enough for a tall portrait phone to show the whole country (bounds equal to Poland's own made MapLibre zoom back in). No world copies. Fits leave room for the filter row and the "Lista" button. "Szukaj w tym obszarze" answers the visitor moving the map (drag, pinch, wheel, zoom buttons) and never shows below city zoom. A city bubble's radius is 20 + 1.6·√count px (12, 23 and 134 venues: 51, 55 and 77 px across), its name sits under it whatever its size, and a tap frames that city's venues.

## Rules

`npm run check:render` opens the map on a phone and a desktop and fails if the search button shows before a move, Poland does not fit at the minimum zoom, a bubble tap does not reach city zoom or remember its city, or the default city is not named.

## What this prevents

A country view that looks broken and a button that invites a search nobody asked for.

## Revisit when

The country view should show more than where the cities are: then the Natural Earth layers, not tiles.

---

*See also: [[decisions/product/the-map-opens-on-a-city]] · [[decisions/product/the-country-view-draws-no-basemap]] · [[decisions/product/the-map-shows-cities-before-venues]]*
