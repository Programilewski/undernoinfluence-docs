---
description: "14.12: the discovery list's \"N lokali\" line shows only when a filter or a search narrows the list; no count over the map; the filter sheet's \"Pokaż N lokali\" stays and shows loading dots while its count is on the way."
---

# The venue count shows only when something narrows the list

**Date:** 2026-12-14
**Status:** Decided
**Executed:** yes, 14.12 (not yet released)
**Area:** UI/UX

---

## Problem

The count showed in three places: the filter sheet's closing button, a line heading the list and a chip over the map. Paweł asked whether it made sense at all. Unfiltered it only states the catalogue's size, and at launch a small number for a whole city reads as thin; over the map it counted the whole filtered list, not the pins in view.

## Options considered

Keep all three. Keep only the sheet's button. Show the list line only when filtering. Drop the map chip.

## Decision

Keep the sheet's "Pokaż N lokali", show the list's line only when a filter or a search is active, drop the map's count. Paweł: "Yea".

## Rules

"Pokaż N lokali" closes the filter sheet and answers "will I get anything?" before the visitor commits; while a tapped filter is on its way it shows three pulsing dots instead of the old number (Paweł: the delay was "confusing"; no "Liczę lokale…" text). The list's line is centred, bold, and appears only with a filter or a search, never over an empty list. No count over the map.

## What this prevents

A number that helps nobody choose, a thin-looking launch catalogue announced on every visit, a map count that disagrees with the pins on screen, and a stale count read as the answer.

## Revisit when

The catalogue is large enough that its size is itself a reason to trust the page.

---

*See also: [[decisions/product/clearing-filters-stays-a-chip]] · [[decisions/product/the-filters-stay-hidden-until-asked]]*
