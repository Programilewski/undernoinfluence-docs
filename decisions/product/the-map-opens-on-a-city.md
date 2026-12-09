---
description: "09.12: the map opens on a city, never on Poland — the city in the address, else the remembered one, else Warsaw (uni.default_city_slug) framed to its venues with \"Pokazujemy lokale w Warszawie · Zmień\"; no city guessed from the IP address (Polish mobile carriers resolve to Warsaw); a city bubble's choice is remembered by the server; every map view records how its city was decided, and a city change records how soon. Amends the-map-shows-cities-before-venues."
---

# The map opens on a city

**Date:** 2026-12-09
**Status:** Decided
**Executed:** 2026-12-09 on the `design/mix` branch (local, not pushed)
**Area:** UI/UX | Discovery | Analytics

---

## Problem

With venues in Warsaw (134), Kraków (23) and Gdańsk (12), the map opened on all three: Poland's grey outline with three bubbles, on a phone "really bad" (Paweł). The research ("Mobile map country overview", 09.12) found no documented product that opens on a country overview: they open on a place the visitor chose or is in, and list the cities they cover in words. A second research ("First-visit default city", 09.12) asked what a first-time visitor with no saved city should see.

## Options considered

A whole-Poland overview with a bubble per city; Warsaw, the biggest city; a city guessed from the IP address; a "Wybierz miasto" picker before the map; a ladder of context with Warsaw last.

## Decision

The map's city is decided in order, first match wins: the city in the address (`/lokale/{city}`, or a venue's "Na mapie"), the city in a campaign or bio link (the same address form), the remembered city (`uni_city`), and otherwise `uni.default_city_slug`, Warsaw, framed to its venues. The list keeps every city; only the map's frame is chosen. The default says it is one: "Pokazujemy lokale w Warszawie" with "Zmień", which zooms out to the city bubbles; the line goes once the visitor moves the map. A filter over every city keeps Warsaw framed while it has a match. No city is guessed from the IP address: on Play, Plus and T-Mobile 64–77% of the address space resolves to Warsaw and almost none to Kraków or Gdańsk, so a guess would send those visitors to Warsaw anyway. A city bubble's choice is remembered by the server, not a script (Safari drops a script's cookie after seven days without a visit).

## Rules

Every map view records `city_source` (url, param, cookie or default), and a city chosen on the page records `discovery_city_changed` with how (filter or bubble), the page's city source and the seconds since it opened. The share of `default` opens changed within a minute judges the default: under 15% fine, 15–30% watch, over 30% wrong. Never default to a smaller city when unsure: a Warsaw visitor dropped on Kraków's 23 venues may think the app is thin.

## What this prevents

An empty first view, a location prompt nobody asked for, a wrong guess presented as knowledge, and a default nobody measures.

## Revisit when

The biggest city falls under about half the venues, or there are five or more cities with 20+ venues each: then an overview or city chips first. Or the measured switch rate passes 30%. A "Blisko mnie" button and a "Najbliżej: Kraków (X km)" answer for visitors outside the cities are next in line, not decided.

---

*See also: [[decisions/product/the-map-shows-cities-before-venues]] · [[decisions/product/the-home-category-tiles-open-the-map]] · [[decisions/product/the-country-view-fits-poland]]*
