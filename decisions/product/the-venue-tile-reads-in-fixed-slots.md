---
description: "09.12: a venue tile on the map list shows all six categories in fixed places (an empty one as a dash), how much choice each has as a five-step bar (1, 2, 4, 8, 16 lines), a stale menu by a clock rather than a colour, and two buttons at the foot: Na mapie and Nawiguj."
---

# The venue tile reads in fixed slots

**Date:** 2026-12-09
**Status:** Decided
**Executed:** 2026-12-09 in code (committed on the PC, not pushed or deployed)
**Area:** UI/UX | Venues

---

## Problem

Paweł found the map list's tiles cluttered and "AI-looking": chips, coloured badges and a row per product made every tile a different shape, so a list of venues could not be compared at a glance. He also felt the old coloured dots were a good accent and asked whether research backed that, and then for the whole tile — hierarchy, emphasis, spacing — to follow the research.

## Options considered

Keeping the dots as they were; a number only per category; a bar of five steps per category; a list of products per category; categories in the order of how many lines each has, or always in the same place; freshness shown by a colour or by an icon; footer buttons or a whole-tile link only.

## Decision

Every tile shows the same six categories in the same two-column grid, always in the same place, so the eye learns where wine is once and finds it on every tile. A category with nothing shows a faint dash (and "brak" for screen readers). How much choice a category has is a five-step bar whose steps are at 1, 2, 4, 8 and 16 lines, with the exact count beside it: lengths are read more accurately than colours, five steps can be taken in without counting, and the doubling matches how people feel the difference between one and two choices versus fifteen and sixteen. A stale menu carries a clock icon next to "Zaktualizowano", never a colour alone. The foot of the tile has two buttons, "Na mapie" and "Nawiguj".

## Rules

The categories keep their fixed order even while a category filter is on; the filtered category is not moved, the others are dimmed (amends [[decisions/product/the-discovery-tile-brings-the-filtered-category-forward]]). Status ("Sprawdzona karta", freshness) is in the text colour; the accent colour is for things you can press. Labels are not set in capitals, except the menu's category headers on a venue page. The venue's name is the one large element; the type, the district and the badges sit under it in one muted block.

## What this prevents

Tiles of different shapes that cannot be compared down the list; status signalled by colour alone, which a colour-blind visitor cannot read; a tile whose loudest element is decoration rather than the answer ("how much of what I want is here").

## Revisit when

Real venues are in and a category regularly has more than 16 lines (the bar is full from 16), or people in a test look for a category that is not on the tile.

*See also:* [[decisions/product/the-discovery-tile-brings-the-filtered-category-forward]], [[decisions/product/discovery-tile-skin-tokens]], [[decisions/product/the-public-look-is-chosen-in-a-trial]]
