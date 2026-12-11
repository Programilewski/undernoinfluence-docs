---
description: "11.12: when the map cannot be drawn, /lokale says so in place of the loading ghost: no WebGL2 → 'Ta przeglądarka nie wyświetli mapy. Wszystkie lokale są na liście.' with no retry; the code not loaded → retry by reloading; graphics lost → the ghost while MapLibre restores them, 'Spróbuj ponownie' after 10 s. The venue page keeps its still picture. Every failure is counted as map_failed (with consent)."
---

# A map that cannot be drawn says so

**Date:** 2026-12-11
**Status:** Decided
**Executed:** 2026-12-11 on design/mix, checked by `npm run check:render` (it failed on the code before); not deployed
**Area:** UI/UX | Discovery

---

## Problem

The map needs WebGL2. In a browser without it, or when the map's code failed to load, the map on /lokale threw before anything hid the loading ghost, so the ghost hopped over "Ładowanie mapy…" for ever. A phone also takes the graphics away from a page under memory pressure; MapLibre 6.12 restores the style and the pins when they come back, but nothing covered the blank map meanwhile, or the case where they never come back. And nobody would ever know how many visitors could not see a map.

## Decision

The failure is said where the ghost was. Without WebGL2: "Ta przeglądarka nie wyświetli mapy. Wszystkie lokale są na liście." and no button, because trying again cannot help. When the code did not load: "Nie udało się wczytać mapy." with "Spróbuj ponownie", which reloads the page, because a browser refuses a module that once failed. When the graphics are lost: the ghost while MapLibre restores them; after ten seconds without them, "Spróbuj ponownie", which builds the map anew. On a venue page the still picture stays; without WebGL2 its button says "Mapa niedostępna w tej przeglądarce". Every failure is captured as `map_failed` with its reason and page, with the visitor's consent only.

## Rules

The ghost shows only while there is no failure; the failure panel is `x-cloak`, unlike the ghost, because only a script can fail. `check:render`'s eleventh check holds all four cases. The wording is functional copy, rewritten with the rest of the public copy before production.

## What this prevents

A loading animation that never ends, which reads as a slow site rather than an unsupported browser, and a share of visitors who cannot use the map that nobody measures.

## Revisit when

`map_failed` with `no_webgl2` is more than a percent or two of map views: then the list should offer a still picture of the city instead.

---

*See also: [[decisions/product/the-phone-map-is-built-behind-the-list]] · [[decisions/product/the-map-tiles-are-our-own]] · [[decisions/product/the-map-library-stays-patched]]*
