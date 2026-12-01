---
description: "Nothing in the code names a city: every city-specific fact sourcing needs (postal codes, the city's names, the search location, whether its sourcing is on) is a city profile in config/uni.php, and a candidate carries its city. Fixes venues always being created in Warsaw and Wesoła (05-07x) failing the address check."
---

# Sourcing reads the city from its profile

**Date:** 2026-12-01
**Status:** Decided by Paweł, 01.12: "I don't see a fit for classes that have a city name in them, it should be general"
**Executed:** partly — 2026-12-01, `v0.1.32` on the home server: city profiles, every Warsaw spot in sourcing, Wesoła, the district's TERYT code, `search`, `uni.sourcing.brightdata` and `uni.sourcing.site_search`, the `Geocoder` role; the rest on 01.12: the website check moved to `PlaceSiteCheck` (v0.1.34), the searches behind `WebSearch`/`WebSearches` (v0.1.35), and the phase 5 names (`$recentViews`, `geocode`, `$krsNumber`, v0.1.36). Executed.
**Area:** Sourcing | Data Model

---

## Problem

Warsaw is written into sourcing in six places of code and two blocks of configuration: the address check `carriesWarsawContact` (postal codes 00–04, the word "warszaw", Warsaw's landline code 22), the address reader's and GUGiK's `WARSAW_DISTRICTS`, the queries, the AI prompt, Utwórz lokale, which creates every venue in Warsaw by its slug, a "google" settings block that actually holds the Bright Data account and a Warsaw location, and a "licence_list" block that holds how any place's website is found. Paweł, 01.12: "I don't see a fit for classes that have a city name in them, it should be general". In another city none of this fails loudly: a Kraków site would read as "no address" and look like a place without a website. The postal-code check is also wrong today: Wesoła is Warsaw with codes 05-075 and 05-077 (1,058 Overture places), and its venues fail it.

## Options considered

Leave it until a second city. Make each spot take a city. Keep city facts in the database with an admin screen. Keep them in config as a profile per city.

## Decision

**A profile per city in config, read everywhere; the code names no city.** It is cheap now because the listings refactor touches the same files, and expensive later because each Warsaw assumption fails silently. Config, not the database, by the settings-stay-in-code rule: these are rules with records behind them, and a profile tuned on the home server would not reach production.

## Rules

A city profile, keyed by the city's slug, holds its postal-code prefixes (taken from the data: Warsaw 00–04 and 05-07, Kraków 30–31, Wrocław 50–54, Poznań 60–61, Gdańsk 80, Gdynia and Sopot 81 with Sopot at 81-7 and 81-8, Łódź 90–94), its landline area code (Warsaw 22, Kraków 12, Gdańsk, Gdynia and Sopot 58, Wrocław 71, Poznań 61, Łódź 42), the forms of its name a page may print, the location string for Google, and whether its sourcing is on. Whether a city is listed publicly stays `cities.is_active`; the two are separate switches. A candidate carries its city: from its listing (postal code first, then locality, then the city's map bounds), or from the city chosen for a search run. The address check, the address reader, the queries, the AI prompt and Utwórz lokale all take the candidate's city. District names come from the `districts` table, and a district's administrative code (TERYT) is stored with it rather than in a constant. Opening a city is then data: its profile switched on, its search areas, and its districts if district pages are wanted. Outside Warsaw a venue starts without a district, because Kraków's dzielnice are not TERYT units and Overture's district boundaries come from OSM (ODbL); that is decided when Kraków opens. Tests run a Kraków place through the pipeline next to the Warsaw ones. **Naming, for the whole code base:** a vendor's name lives only in the adapter that talks to it (`BraveSearch`, `GugikGeocodingService`), and the code that uses it names the role (a web search, the geocoder); a city's facts live only in its profile, and code that needs them takes a `City` (`carriesContact($text, $city)`, never `carriesWarsawContact`); a source's specifics live only in its importer, and what every source shares (finding and checking a place's website, its settings) is named for what it does. A name that fixes one instance where the code means something general is a defect, found by the 01.12 re-scan in 14 places.

## What this prevents

A second city that fails without an error, venues created in the wrong city, and Wesoła's venues being dropped today.

## Revisit when

A city needs something a profile cannot say (a different address format, a second language on its sites).

---

*See also: [[decisions/product/a-second-city-opens-when-warsaws-lists-are-exhausted]] · [[decisions/product/settings-stay-in-code]] · [[decisions/product/city-agnostic-homepage]]*
