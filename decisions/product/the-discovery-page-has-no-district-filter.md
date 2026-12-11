# The discovery page has no district filter

**Date:** 2026-12-11
**Status:** Decided
**Executed:** 2026-12-11 on `design/mix`, not pushed
**Area:** UI/UX | Venues

---

## Problem

The filters on `/lokale` offered a "Dzielnica" section, and only Warsaw had districts: its 18 dzielnice come from GUGiK's cadastre, whose units happen to be Warsaw's districts. Asked live on 11.12, the same service gives Kraków and Łódź only their old statistical areas (the Rynek and Kazimierz both come back as "Śródmieście"), and Gdańsk, Wrocław and Poznań nothing finer than the city. Every further city would need boundaries from its own open-data portal under its own licence before the filter worked there, so the filter was Warsaw-only and would stay uneven as cities are added.

## Options considered

Keep the filter and source district boundaries for each city as it launches. Replace administrative districts with the neighbourhoods people actually say (Kazimierz, Wrzeszcz, Nadodrze), drawn by UNI. Remove the filter and leave the "where" question to the map ("Szukaj w tym obszarze") and the "najbliżej" sort.

## Decision

The district filter is removed (Paweł, 11.12). A person choosing a venue tonight asks "near me" or "around here", which the map and the nearest-first sort already answer in any city and any country without per-city data, while 18 names to scan answered it only in Warsaw. Districts stay as data for what they are good at: the district landing pages and "na Mokotowie" on a venue page.

## Rules

The discovery page offers no district choice, and `dzielnice` in an old shared link is ignored and stripped from the address. Searches no longer carry the districts ticked; where a search happened is the map's view (about a kilometre), and `search_stats.district_id` stays null until districts have shapes and that view can be placed in one. Adding a city's districts is per-city data work done when that city launches, never a condition for launching it. This follows the standing rule set the same day: build for several Polish cities, do now what is cheap now and expensive later, and anything that helps abroad only when it costs the Polish launch nothing.

## What this prevents

It prevents a filter that works in one city and silently disappears in the others, and it keeps a second city from waiting on boundary data and licence checks before its filters match Warsaw's.

## Revisit when

If search data or visitors show people looking for a named part of town on the map page — then the neighbourhoods people actually use, not administrative units, are the candidate.

---

*See also: [[decisions/product/the-filters-stay-hidden-until-asked]], [[decisions/product/thin-district-pages-are-noindexed]], [[decisions/product/geocoding-comes-from-the-state-register]], [[decisions/product/the-map-opens-on-a-city]]*
