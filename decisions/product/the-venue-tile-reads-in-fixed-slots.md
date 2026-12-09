---
description: "09.12: a venue tile on the map list shows all six categories in fixed places (an empty one as a dash), how much choice each has as a five-step bar (1, 2, 4, 8, 16 lines), a stale menu by a clock rather than a colour, and two buttons at the foot: Na mapie and Nawiguj."
---

# The venue tile reads in fixed slots

**Date:** 2026-12-09
**Status:** Decided (amended 09.12 evening)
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

**Amendment 09.12 (evening): colour in three layers.** Paweł felt the tile was overloaded with colour (six hues on icons and up to thirty bar segments, plus the accent). Read in full: Stephen Few, *Practical Rules for Using Color in Charts* (2008: use colour only for differences of meaning; coloured bars whose labels already name them "add no meaning or value, but their presence suggests that they do"; soft colours for most, bright to highlight; quantity in one hue); Maureen Stone, *Choosing Colors for Data Visualization* (2006: hue contrast is easily overused into clutter; a few saturated colours among greys and muted ones); Healey on preattentive pop-out (a target pops out only by a feature its neighbours lack; varied surroundings slow search); NN/g on list indicators (colour with an icon helps tell items apart). Now: the bars are one colour, the text colour (grey bars read to Paweł as "unavailable", bars tinted in each category's colour as still too many colours), and the icons a muted tint of the category's colour (kept for the link to the map's pins, which Paweł liked as an accent), and full colour only for the trust accent and for a category that matches the active filter. The map, the filters and the home category list keep full colour: there colour separates things that have no fixed place. None of the sources tested a venue card; the strongest evidence is Few's, on exactly this kind of small bar display.

**Amendment 09.12 (evening): the bar counts one to one.** On his phone Paweł asked why "Drinki 0% · 14" had a bar with one step missing: the doubling floors (1, 2, 4, 8, 16) could not be seen, so 14 looked broken and 8 looked the same as 15. The bar is now ten segments, one per item, full from ten. Cost, accepted: above ten every bar is full (12 and 54 alike) — the reason the doubling was chosen in the morning — and the count beside the bar carries the difference; for an evening out, more than ten choices is plenty either way.

## What this prevents

Tiles of different shapes that cannot be compared down the list; status signalled by colour alone, which a colour-blind visitor cannot read; a tile whose loudest element is decoration rather than the answer ("how much of what I want is here").

## Revisit when

Real venues are in and a category regularly has more than 16 lines (the bar is full from 16), or people in a test look for a category that is not on the tile.

*See also:* [[decisions/product/the-discovery-tile-brings-the-filtered-category-forward]], [[decisions/product/discovery-tile-skin-tokens]], [[decisions/product/the-public-look-is-chosen-in-a-trial]]
