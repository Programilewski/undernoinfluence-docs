---
description: "04.12: the home page is a visiting page of shortcuts, ordered from the main thing to the least used — hero, map preview, the six categories, the three trust filters (0.0%, fresh data, Sprawdzona karta) landing on the map with the filter on, then how UNI works, the owner's way in and contact. Cities stay in the footer; no style or tasting-note shortcuts until those filters exist."
---

# The home page is a set of shortcuts into the map

**Date:** 2026-12-04
**Status:** Decided — the order is meant to be moved if Paweł doesn't like it
**Executed:** 2026-12-04 in code (not yet deployed)
**Area:** UI/UX | Brand

---

## Problem

The home page explained UNI more than it led anywhere: a badge legend, a /01–/03 explainer, a three-category promo, and a hero promising "zweryfikowane informacje". Paweł (04.12): the main page is a visiting one, a list of pretty shortcuts to the deeper parts; take the map's filters and promote each on the main page, owner and contact lower, the least important at the bottom.

## Options considered

Keep the explainer page and add shortcuts; shortcuts for every map filter including styles and tasting notes (the map has no such filters yet); a city section on the home page; shortcuts only for filters that exist, ordered by use, with cities left in the footer.

## Decision

The page runs hero, map preview, the six categories, then "Ale czy na pewno?" with three cards — **Tylko 0.0%**, **Świeże dane**, **Sprawdzona karta** — each landing on the map with that filter on, then *Jak działa UNI*, *Prowadzisz lokal?* (following the owner switch: the request form while it is open, an e-mail in V1) and *Kontakt*. No style or tasting-note shortcuts until the map can filter by them. Cities stay in the footer: visitors reach a city through search engines and social media (Paweł). The badge legend, the explainer and the promo are gone; the hero says only that every item is approved by a person.

## Rules

Each section is its own partial, so the order is changed a line at a time; the venue-card preview is kept, unincluded, ready to go back. A shortcut points only at a filter the map has. **The 0.0% filter is admin-confirmed 0.0% only** (Paweł: "it's about safety — if a pregnant woman chooses it, we need to be 100% sure"): the card never widens to "about zero" or to a producer's unconfirmed claim. *Sprawdzona karta* describes a checked card, never alcohol or the venue's quality. The copy on these cards is still subject to the copy pass.

## What this prevents

A front page that lectures instead of getting a visitor to the map, and a 0.0% shortcut a person relies on for safety that includes a guess.

## Revisit when

Paweł reads it on the home server and wants another order; the map gains style or tasting-note filters (then they get shortcuts); city pages need a way in from the home page once several cities are live.

*See also:* [[decisions/product/the-home-category-tiles-open-the-map]] · [[decisions/product/public-copy-is-written-last]] · [[decisions/product/city-agnostic-homepage]] · [[briefings/copy-pass-worklist-2026-12-04]]
