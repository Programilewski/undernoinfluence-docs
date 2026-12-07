---
description: "07.12: a menu line may carry at most one market word — where the drink stands among the city's menus, never what people order: 'W wielu lokalach' from launch (≥10 venues and ≥15% of read menus, a chain counted once), 'Nowość w karcie' under the owner-only rule; 'Rzadko w kartach w okolicy' later, per well-covered district."
---

# Market words on a menu line

**Date:** 2026-12-07
**Status:** Decided — whether a refresh may say "Nowość w karcie" is open
**Executed:** partly — "W wielu lokalach" and "Nowość w karcie" built 07.12 (not deployed); "Rzadko w kartach w okolicy", "Wraca do karty" and "Od dawna w karcie" not built
**Area:** UI/UX | Venues

---

## Problem

Taste words alone still leave look-alike lines. The third research report proposed descriptors about a drink's place in the market (popularity, rarity, newness). Paweł (07.12) wants them as fixtures of the menu from launch, with 100+ venues on day one.

## Options considered

Popularity from orders or ratings (we have neither, and it would read as a recommendation). "Rzadko w kartach" city-wide. "W wielu lokalach" from confirmed listings. "Nowość w karcie" from refreshes or from owners only.

## Decision

**At most one market word per line, each a claim our reading of menus can keep true.** "W wielu lokalach" works from launch: it rests on listings we saw, and every unread menu can only make it truer. "Rzadko" does not: 100 venues are about 1.4% of Warsaw's 7,002 places (Overture, 03.12), so it would be false the first time someone saw the drink next door; it comes later as "Rzadko w kartach w okolicy", per district read almost completely. "Nowość w karcie" keeps [[decisions/product/only-the-owner-can-say-new]].

## Rules

"W wielu lokalach": the product is available at no fewer than 10 venues (`UNI_WIDELY_LISTED_MIN_VENUES`) and at no fewer than 15% of the city's venues with a menu, counting active, non-canary venues; venues sharing a website domain count once. New wins the one slot. Its explanation (on hover): "Na podstawie aktualnych kart lokali w mieście. Nie oznacza liczby zamówień ani oceny smaku." The badge stands out by shape, not colour: outlined, small capitals, two short lines, its sign on top (sparkles for new, a pin for widely listed), top right of the line.

## What this prevents

A label that a stranger can disprove at the next bar, and a popularity claim that reads as UNI recommending a drink.

## Revisit when

A district's menus are nearly all read (switch on "w okolicy"); or Paweł reopens the owner-only rule so refreshes may say new.

---

*See also: [[decisions/product/character-words]] · [[decisions/product/only-the-owner-can-say-new]] · [[decisions/product/menu-lines-describe-style-not-brand]] · [[decisions/product/observations-not-facts]]*
