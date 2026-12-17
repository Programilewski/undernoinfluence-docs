---
description: "04.12: a category tile on the home page opens the map with that category on, not the category page (kept for search); the map remembers the city a visitor last chose in a uni_city cookie (slug only, 12 months) and opens there when a link names no city and more than one city is live."
---

# The home page's category tiles open the map, and the map remembers the city

**Date:** 2026-12-04
**Status:** Decided
**Executed:** 2026-12-04 in code (not yet deployed)
**Area:** UI/UX | Venues

## Amendment 17.12: opening a link is not a choice

Opening `/lokale/{city}` no longer remembers the city (the privacy audit). Somebody following a link has chosen nothing yet, and the privacy policy says the cookie appears only after a choice. Ticking one city in the filter and tapping a city bubble still do. This replaces that part of the Rules below.

## Amendment 09.12 (night): the server remembers a bubble's city

A city bubble no longer writes `uni_city` from the map's script: it asks the server, which sets the same cookie, because Safari drops a cookie a script wrote after seven days without a visit. Built on `design/mix`; see [[decisions/product/the-map-opens-on-a-city]].

---

## Problem

The six category tiles led to the category pages. Paweł (04.12) wants the visitor on the map as fast as possible, but a link from the home page names no city: today only Warsaw is live, and with a second city the same tile would open on all of Poland at once.

## Options considered

Tiles to the category pages; tiles to the map with all cities; tiles to the map with the city guessed from the visitor's address (personal data, and wrong often enough); tiles to the map with the city the visitor last chose, remembered. Paweł: "we don't strive for V1 — if it does not cost much, build the city remembering already."

## Decision

The tiles open `/mapa` with the category filter on. The map remembers the city a visitor last **chose** and opens there when the link names none. The category pages stay, for search engines.

## Rules

Chosen means an explicit act: one city ticked in the filter, `/lokale/{city}` (`/mapa/{city}` until 09.12) opened, or a city bubble tapped. Ticking several cities is a comparison and leaves the remembered one alone; clearing the city or every filter forgets it. A city named in the link always wins. The cookie (`uni_city`) holds a city's slug and nothing else, lasts 12 months, is unencrypted so the map's script can write it, and is accepted only as an active city's slug. With one live city it is never applied. The privacy policy names it.

## What this prevents

A home-page shortcut that drops a visitor in Kraków onto a map of Warsaw, or onto all of Poland, every time — and guessing a location from personal data to avoid it.

## Revisit when

Several cities are live and the analytics show visitors switching city right after a tile; or the cookie consent design changes what may be stored without consent.

*See also:* [[decisions/product/the-home-page-is-a-set-of-shortcuts-into-the-map]] · [[decisions/product/a-tile-names-its-city-in-a-mixed-list]] · [[decisions/product/the-privacy-policy-is-written-with-the-copy]]


## Amendment 09.12 (night): the categories move into the hero

Paweł wanted a visitor to know what the app is from the first screen. The six categories are now one quiet line of text under "Bez % na 100%" — small muted icon and name, no chips or boxes, which read as buttons or ads, and no dots between them, since a dot began each wrapped line — each still a link to `/lokale/{city}` with that category on. The category list lower on the page is gone: six names twice on one page read as filler, and its descriptions belong to the list itself.
