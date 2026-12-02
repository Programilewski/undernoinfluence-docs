---
description: "02.12: a map pin shows up to three of its venue's categories (most drinks first, a filtered one leading, \"+\" for more) instead of its biggest category's count; one constant reverts it. A picked pin is let go by a click elsewhere, Esc or the close button."
---

# Map pins show what a venue pours, not how much of one thing

**Date:** 2026-12-02
**Status:** Decided — revertible by one setting
**Executed:** 2026-12-02 in v0.1.44 — `PIN_CONTENT` and `PIN_MAX_ICONS` in `resources/js/map-config.js`; `npm run check:map` checks both modes
**Area:** UI/UX

---

## Problem

A pin showed the icon of the category with the most drinks and that count: Aparthotel Złota read "🍺 5" while it also had 3 wines, 2 drinks and 2 sparkling. Paweł (02.12): people might overlook a venue without knowing what is there. The number itself said little — nobody can tell "5" means five beers.

## Options considered

A: up to three category icons, no number, "+" for more. B: the main icon and count plus a coloured dot per other category (small, but the dots mean nothing until learned). C: the main icon with the total drink count (still one category). D: one icon zoomed out, three from street zoom (most informative, most work).

## Decision

A, chosen by Paweł on the condition that it can be reverted: a pin carries up to three category icons in their own colours, the category with the most drinks first, and a neutral "+" when the venue has more; a category the visitor filters by comes first. The counts stay in the popup. Setting `PIN_CONTENT = 'top-count'` brings back the old pin exactly; both modes stay in the code and are checked.

## Rules

A venue with no category still shows its drink count. A pin's image is shared by every venue with the same icons, label and badge state. **A picked pin is let go however its popup closes** — a click elsewhere on the map, Esc (new), or the close button; until 02.12 none of the three cleared it, because the close handler compared Alpine's proxy of the popup with the popup itself. `npm run check:render` clicks through all three and switching between pins.

## What this prevents

Venues with variety reading as one-category places, and a lit pin that stays lit after its popup is gone.

## Revisit when

Dense streets overlap too much (pins are about 75px wide against 50px): then two icons, or option D. Revert if visitors click pins less after launch.

---

*See also: [[decisions/product/map-pins-are-pre-rendered-images]] · [[decisions/product/map-pins-as-a-data-layer]] · [[decisions/product/the-map-shows-cities-before-venues]]*
