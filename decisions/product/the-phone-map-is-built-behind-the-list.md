---
description: "11.12: on a phone the map starts building behind the list two seconds after the page settles, never while the visitor scrolls, so tapping Mapa shows it finished; not with Data Saver or on 2G/3G. Until it is drawn, a hopping ghost with 'Ładowanie mapy…' sits in the middle of the map, shown by the HTML before any script, and goes once the map is usable rather than when its last tile arrives."
---

# The phone map is built behind the list

**Date:** 2026-12-11
**Status:** Decided
**Executed:** 2026-12-11 on design/mix, checked by `npm run check:render`; not deployed
**Area:** UI/UX | Discovery | Performance

---

## Problem

Paweł browsed the list on his Android phone for five to ten seconds, tapped Mapa, and still waited about two seconds: the map only began building on the tap. He asked why it could not start the moment the visitor reaches the list. While it loaded, the map area was empty, and on slow 4G in incognito there was nothing at all for many seconds.

## Options considered

Build on the tap (as before). Build in the background on every phone. Build only on phones with 2 GB or more of memory: rejected by Paweł as a privacy-ish relic for about half a percent of phones. A thin progress line at the top: rejected for the ghost in the middle.

## Decision

On a phone the map is built behind the list: two seconds after the page settles, and only once the visitor has stopped scrolling for a second and the page is in front, in the browser's idle time. The pane is then invisible and untappable rather than hidden, so the map has a size to be drawn at. Skipped when the browser reports Data Saver or a 2G/3G connection; there the map builds on the tap. Until the first view is usable, the ghost hops in the middle of the map with "Ładowanie mapy…" under it, shown by the page's HTML so it is there before the scripts; it goes at the first render after the pins are placed and one basemap tile has arrived, not on MapLibre's `load`, which waits for every tile in view.

## Rules

`map_toggled` records whether the map was already drawn and whether it was built in the background, so whether the build saves the wait is read after launch. "Na mapie" on a list card waits for the map to be ready before going to its venue. `check:render` holds it: no build while scrolling, the built map out of sight and the list tappable, Data Saver waits with the ghost, and one slow tile does not keep the ghost up.

## What this prevents

A visitor who chose the map waiting for something that could have been ready, and an empty map area that looks broken on a slow connection.

## Revisit when

`map_toggled` after launch shows most phone visitors never open the map (the build is then wasted data), or phone complaints about scrolling while it builds.

---

*See also: [[decisions/product/the-map-tiles-are-our-own]] · [[decisions/product/a-map-that-cannot-be-drawn-says-so]] · [[decisions/product/the-map-opens-on-a-city]]*
