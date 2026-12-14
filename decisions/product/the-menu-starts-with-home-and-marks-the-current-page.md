---
description: "14.12: both menus start with \"Strona główna\"; the current page is underlined in the bar and, in the phone drawer, has a faint fill and a short purple bar at the box's right end; the footer is four calm columns (brand, Miasta, Informacje, Dla lokali when open) over one legal row; purple text on the dark base uses the lighter purples."
---

# The menu starts with home and marks the current page

**Date:** 2026-12-14
**Status:** Decided
**Executed:** 2026-12-14 — on the PC and pushed, not yet released
**Area:** UI/UX | Public site

---

## Problem

Judged on his phone on 14.12, Paweł found: the current page's mark in the menu "too delicate", then the stronger purple version "looks bad"; no home link ("It works on logo click, but some people might not think about it"); the footer "scattered and chaotic and paddings are too narrow"; and he asked whether Suchy styczeń's purple heading had enough contrast. It did not: `text-primary` is 3.1:1 on the dark base.

## Options considered

For the drawer mark: a purple-tinted fill with an inset bar on the left edge (built, rejected: the bar bent round the rounded corner), a faint fill with a short bar inside the left side (built, then moved), the bar alone, a dot after the label. For home: the logo only, or a "Strona główna" item.

## Decision

"Strona główna" is the first item in the bar and the drawer. The current page is underlined in the accent colour in the bar; in the drawer it has a faint white fill and a short straight purple bar at the box's right end (Paweł: "Just add a vertical line at the end of the box"). Both carry `aria-current`. The footer has wider padding and four columns: the brand, "Miasta", "Informacje" (not "UNI"), "Dla lokali" only when the owner switch is on, then one row with Regulamin, Polityka prywatności, cookies and the copyright.

## Rules

Text in purple on the dark base uses `text-accent` (4.3:1) for headings and `text-primary-muted` (6.6:1) for small labels; `text-primary` is for fills, not text. "Lokale" keeps its gradient ring in both menus and takes the same current-page marks. The footer never repeats an item under a builder's name ("UNI").

## What this prevents

Visitors who do not think of the logo being stranded on a deep page; a menu that does not say where you are; purple text a visitor cannot read outdoors.

## Revisit when

If the bar runs out of room beside the logo (it clears it by about 40 px at 1024 px with Suchy styczeń in season).

*See also:* [[decisions/product/public-copy-speaks-to-the-visitor]]
