---
description: "Superseded 09.12, every tile names its city and district. Was 02.12: a venue tile names its city only when the list holds venues from more than one city (\"Warszawa · Mokotów\", or \"Kraków\" for a city without districts); in a one-city list the district stands alone, or nothing shows."
---

# A tile names its city only in a list of several cities

**Date:** 2026-12-02
**Status:** Superseded 09.12 — every tile names its city
**Executed:** 2026-12-02 in v0.1.44 — the `showCity` prop of `x-venue-tile`, set by the discovery page from the cities in its result
**Area:** UI/UX | Venues

---

## Problem

Tiles showed the district. Paweł (02.12): fine for Warsaw, but with more cities it becomes a problem — and what about someone who opens UNI with no city chosen? District names repeat across cities ("Śródmieście", "Stare Miasto"), and Kraków and Gdańsk have no districts in UNI, so their tiles said nothing about where they are.

## Options considered

Always show the city (repeats "Warszawa" 150 times on the Warsaw page); show the city only when no city is selected (wrong while every venue is in one city anyway); decide from the list actually shown.

## Decision

The list decides. When the venues in it come from more than one city, each tile reads "City · District", or the city alone where it has no districts. When they all come from one city the page already names it: the district alone, or nothing for a city without districts — Paweł agreed to skip the city there rather than repeat it.

## What this prevents

A "Śródmieście" tile in a mixed list that could be in four cities, and a Kraków tile with no place on it at all.

## Amendment 09.12: the city always shows

On his phone Paweł found a Warsaw tile reading only "Pub": in a one-city list a venue with no district said nothing about where it is. Every tile now reads "City · District", or the city alone; the `showCity` prop and the list's check for several cities are gone. Repeating "Warszawa" down the Warsaw list is the accepted cost.

## Revisit when

Districts are added for other cities, or the map popup shows the place apart from the address (today the address carries the city).

---

*See also: [[decisions/product/list-rows-show-the-place-not-a-map]] · [[decisions/product/the-map-shows-cities-before-venues]]*
