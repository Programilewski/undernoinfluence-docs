---
description: "14.12: the discovery tile's main button is \"Menu\" (an open book), opening the venue's page; Nawiguj left the tile and stays on the venue page; the secondary button reads \"Mapa\"; the count reads \"pozycji\"."
---

# The tile keeps the visitor in UNI

**Date:** 2026-12-14
**Status:** Decided
**Executed:** yes, 14.12 (not yet released)
**Area:** UI/UX | Venues

---

## Problem

Each discovery tile's main button was Nawiguj, which opened Google Maps. Paweł: "we give the traffic away, and it breaks the user out of the flow", before the visitor has even seen the menu.

## Options considered

Keep Nawiguj. A main button to the venue page labelled "Zobacz kartę", "Karta" or "Menu".

## Decision

The main action opens the venue's page, labelled "Menu" with an open-book icon. Paweł on "Karta": "Feels like karta is out of context there"; "Zobacz kartę" did not fit a 360px tile beside the count and the map button.

## Rules

Tile footer: the item count ("144 pozycje", Polish plural of "pozycja"), an outlined "Mapa" button with a pin (its label still names the venue for a screen reader), and the primary "Menu" button whose aria-label names the venue. No directions link on the tile; Nawiguj stays on the venue page, once the visitor has chosen. The venue's name has its own line; the date line sits above it.

## What this prevents

Sending visitors to Google Maps from a list, before they know what the venue serves, and losing them there.

## Revisit when

Analytics show visitors repeatedly opening a venue page only to tap Nawiguj, which would mean the list should offer it again.

---

*See also: [[decisions/product/the-venue-tile-reads-in-fixed-slots]] · [[decisions/product/venues-link-to-their-website-not-their-menu]] · [[decisions/product/one-result-tile]]*
