---
description: "14.12: a venue's date reads \"Oferta potwierdzona 8 dni temu\" (was \"Zaktualizowano\"), green to 30 days, yellow to 90, red after and counted in months; \"dziś\" and \"wczoraj\" by calendar day in Polish time; the filter is \"Oferta potwierdzona w ciągu …\"."
---

# The date reads "Oferta potwierdzona", in three colours

**Date:** 2026-12-14
**Status:** Decided
**Executed:** yes, 14.12 (not yet released)
**Area:** Venues | UI/UX

---

## Problem

Every venue showed "Zaktualizowano X dni temu". Paweł: it "tells little". The stored date is the day someone vouched that the offer is current (the updated-means-vouched-for record), and it moves when an offer is confirmed even if nothing on the menu changed, so "zaktualizowano" (changed) claimed more than the date holds. The colour was also binary: green to 90 days, then grey.

## Options considered

"Zaktualizowano" as it was; "Oferta zaktualizowana"; "Oferta potwierdzona"; "Sprawdzono" (too close to the "Sprawdzona karta" badge reserved for V2); "Aktualna na …"; "Karta z …". A research report weighed them (research report "Venue freshness label wording", 14.12).

## Decision

Paweł: "Go with oferta potwierdzona, add the intermediate yellow and other improvements you proposed". The date names what happened, a confirmation, and promises nothing about change.

## Rules

The label is "Oferta potwierdzona" followed by the time in colour: "dziś", "wczoraj", "N dni temu" up to the freshness window (90 days), then whole months ("3 miesiące temu", "5 miesięcy temu"), then "ponad rok temu", so a stale offer reads old in words as well as colour. Days are calendar days in UNI's timezone, so 22:30 yesterday is "wczoraj". Green up to 30 days, yellow to 90, red after; the yellow is a shade on screen only, and fresh versus stale stays the one 90-day state everywhere else (analytics, the owner panel, streaks, the ranking). The drink page's per-drink date uses the same wording function ("Potwierdzone wczoraj"). The discovery filter is titled "Oferta potwierdzona w ciągu" with chips that finish the sentence: "tygodnia", "miesiąca", "3 miesięcy", "pół roku". /jak-to-dziala says that a confirmation need not mean the menu changed.

## What this prevents

A label that reads as "the menu changed" when nobody changed it, and a stale date that only a colour-blind-unsafe grey distinguished from a fresh one.

## Revisit when

Visitors misread "potwierdzona" as a check by a person, or V2's owner confirmations make a different word clearer.

---

*See also: [[decisions/product/updated-means-vouched-for]] · [[decisions/product/a-venue-is-as-fresh-as-its-oldest-drink]] · [[decisions/product/sprawdzona-karta-waits-for-v2]] · [[decisions/product/one-ordering-for-every-venue-list]]*
