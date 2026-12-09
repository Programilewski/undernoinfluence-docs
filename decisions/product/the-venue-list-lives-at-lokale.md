---
description: "09.12: the discovery page moves from /mapa to /lokale (/lokale/{city}), because a phone lands on the list and the menu already calls it \"Lokale\"; the map view and where it looks are kept in the address as #mapa=zoom/lat/lng, so a copied link reopens them; /mapa stays reserved."
---

# The venue list lives at /lokale

**Date:** 2026-12-09
**Status:** Decided
**Executed:** 2026-12-09 in code (not committed when written)
**Area:** UI/UX | SEO | Discovery

---

## Problem

The discovery page was at `/mapa` (decided 11.05, when the map was meant to be the page). Since then a phone lands on the list and opens the map with a button, the menu link already reads "Lokale", and the unfiltered page is indexed, so its address is what search shows. Separately, a link could not share the map: the filters, the search, the sort and the city were in the address, the open view and the map's position were not, so every shared link opened on the list at the opening view.

## Options considered

Keep `/mapa`; rename to `/lokale`. For the map: query parameters (`?widok=mapa` and a position), or the fragment. Paweł chose the recommended ones (09.12).

## Decision

The page is `/lokale`, `/lokale/{city}` for a city; the route name `discovery` is unchanged, so every link follows. `mapa` stays in `ReservedPaths`, so the old address cannot become a city. Nothing redirects from `/mapa`: nothing was ever published there.

The map's view lives in the fragment, OpenStreetMap's form: `#mapa=zoom/lat/lng` (zoom to two decimals, the place to five). A fragment never reaches the server, so the query string Livewire keeps for the filters, the canonical address and the analytics are untouched. On a phone the fragment also means "the map view is open": a link with it opens on the map at that spot, the fragment follows every move, and it goes when the visitor returns to the list. On a desktop, where both show, it appears only after the visitor moves the map. A fragment with a zoom the map does not allow or a place far outside Poland is ignored.

## Rules

The address is rewritten with `replaceState`, never a new history entry, keeping Livewire's history state. `npm run check:render` opens a shared link, pans, returns to the list, tries a nonsense link, and drags on a desktop.

## Revisit when

The map gets its own indexable content, or a second view (a saved list, say) wants an address of its own.

## Open

Preloading the map on a phone (style, fonts, tiles fetched while the list is read) is measured, not decided: see the 09.12 journal.

---

*See also: [[decisions/adr/ADR-011-reserved-top-level-paths]] · [[decisions/product/the-home-category-tiles-open-the-map]]*
