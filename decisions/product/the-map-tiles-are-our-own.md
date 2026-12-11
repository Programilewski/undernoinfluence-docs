---
description: "11.12: the basemap's tiles are a monthly Planetiler build of the OpenStreetMap Poland extract, served as plain files by our own nginx; labels drawn with Poppins in the browser; no visitor's map talks to anyone but us. Light tiles below zoom 11, full from 11. Supersedes the supplier half of vector-basemap-on-openfreemap and the no-tiles rule of the-country-view-draws-no-basemap."
---

# The map's tiles are our own

**Date:** 2026-12-11
**Status:** Decided
**Executed:** partly — built and tested on the PC on design/mix; the home server and production have no tiles yet (`ansible-playbook maptiles.yml`), so design/mix is not deployed
**Area:** UI/UX | Infrastructure | Performance

---

## Problem

Paweł asked what the map actually costs and how much of it nobody uses. Measured on a phone, opening the map on /lokale downloaded about 1.1 MB, and 142 KB of it was OpenFreeMap's label fonts and most of the rest its tiles, full of layers our dark style never draws (shops, house numbers, peaks). Every visitor's IP address went to OpenFreeMap, a free service with no contract, and the whole-Poland view was "still one blob with no details" because the country view drew no tiles at all. The research on the map stack (Mobile map country overview, map stack review) named a self-hosted extract of Poland as the way out, the fallback the OpenFreeMap record had already chosen.

## Options considered

Stay on OpenFreeMap and only drop the fonts. Serve one PMTiles archive with the pmtiles library in the browser (a new dependency and range requests before the first tile). Build the tiles ourselves and unpack them into plain files that nginx serves (option B). Render only the cities we have: rejected, because tiles are fetched per view, so a village nobody looks at costs nothing already.

## Decision

Option B, with the build on the home server and run from the PC (option a). Planetiler (pinned by version and checksum) builds the OpenMapTiles schema from the Geofabrik Poland extract once a month, as two archives: light below zoom 11 (borders, water, rivers, roads, place names) and full from 11 (only the eleven layers the style draws). Each server unpacks them into `/var/lib/uni-tiles/<date>`, every tile plain and gzipped, and nginx sends the gzipped copy. The labels are drawn in the browser with Poppins, the site's own font, so no glyph server is needed. The whole-Poland view draws six quiet overview layers (water, rivers, regions, motorways, towns, cities) under the city bubbles.

## Rules

The style names no host but ours, and the privacy policy names no map supplier; PublishedPagesAreTrueTest holds both. The tiles are not in git: on the PC `public/tiles` links to the build, on a server every release links `/var/lib/uni-tiles/current`, and a deploy refuses a box without tiles. Below zoom 9 only `overview-*` layers draw, ending at 9 (`npm run check:map`); a layer drawn below the light/full split must find its source layer in the light tiles (MapTilesAreDeployableTest). Each month: `ansible-playbook -i inventories/home maptiles.yml -K`, then the production inventory, which installs the PC's newest build; the previous build stays for a rollback. If our tiles fail, `uni-dark-openfreemap.json` is the same style on OpenFreeMap's tiles, switched to by hand.

## Measured

The whole-Poland view on a phone 52 KB; the opening Warsaw view 229 KB against 274 KB on OpenFreeMap; a street-level tile about 95 KB against about 200 KB; zooming out from Warsaw to Poland about 1 MB against 1.9 MB before the light split (a before/after at zooms 9.5 and 10.3 looked the same). With the 6.12 library pin and local labels, a first map on a phone went from about 1.13 MB to about 860 KB before the tile savings. The build takes about 16 minutes and 4.2 GB of memory.

## What this prevents

A third party seeing every visitor who opens a map, and a map that depends on a free service's goodwill. Paying for tile data nobody sees.

## Revisit when

A second country (a second extract and a wider `bounds`), the extract grows past what the home server builds in memory, or a month's build is skipped twice.

---

*See also: [[decisions/product/vector-basemap-on-openfreemap]] · [[decisions/product/the-country-view-draws-no-basemap]] · [[decisions/product/the-map-library-stays-patched]] · [[decisions/product/the-phone-map-is-built-behind-the-list]] · [[decisions/product/a-map-that-cannot-be-drawn-says-so]]*
