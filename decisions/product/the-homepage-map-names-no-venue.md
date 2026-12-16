---
description: "16.12: the homepage map section is \"To gdzie są te lokale?\" with Paweł's line about pins showing categories; its pins draw as the live map's (category icons, no count), its list rows are placeholders (\"Tutaj?\", \"Może tutaj?\"…) not invented venues, its header counts every venue on the map, and its link \"Sprawdź mapę\" opens the map."
---

# The homepage map names no venue, and draws its pins as the live map does

**Date:** 2026-12-16
**Status:** Decided
**Executed:** yes — built 2026-12-16 (components/home-showcase, demo-map, demo-basemap-sketch, demo-showcase.js)
**Area:** UI/UX

---

## Problem

The map section showed invented venue names ("Bar na rogu", "Pub pod ratuszem"), and Paweł: names there "should not even be fake". Its pins still showed one icon and a count while the live map had moved to every category's icon without a count; its header said "5 lokali w tym widoku" over a map showing many more; its link "Poznaj nas" led to the about page and squeezed the heading on a phone; the rows changed too fast to read.

## Options considered

Keep invented names, use real venues, or use placeholders (Paweł's examples: "lokal 1", "tutaj?", "może tutaj?"). Count the five rows or every venue on the map.

## Decision

The section is "To gdzie są te lokale?" with Paweł's line: "Na mapie zobaczysz, gdzie znajdują się lokale, a pinezki pokażą, które kategorie napojów bezalkoholowych są tam dostępne." (spelling "pinezki", "napojów" corrected). The rows are "Tutaj?", "Może tutaj?", "A może tu?", "Albo tutaj?", "Lokal 5"; type and district stay. Pins draw as the live map's: each category's icon, most drinks first, up to six, no count. The header counts every venue drawn, a cluster as its number: 15 on a phone, 41 wider. The link is "Sprawdź mapę" to the map, under the text on a phone. Rows change every 4 s.

## Rules

Nothing on the homepage names a venue, real or invented. The demo pin follows the live map's pin setting; when that changes, this changes with it.

## What this prevents

A visitor taking an invented name for a real place, a demo that shows a pin the real map no longer draws, and a count that contradicts the map under it.

## Revisit when

The districts in the rows are real Warsaw ones; Paweł was asked whether they go too (not answered). The invented venues still serve as the example tile on "Poznaj nas".

---

*See also: [[decisions/product/the-hero-says-what-the-site-is]], [[decisions/product/public-copy-speaks-to-the-visitor]]*
