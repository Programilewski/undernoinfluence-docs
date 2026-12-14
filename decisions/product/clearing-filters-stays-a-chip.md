---
description: "14.12: clearing filters stays the separate \"Wyczyść\" chip (crossed-out funnel and word) beside \"Filtry N\"; an X inside the Filtry button was rejected on research, a row of removable active-filter chips was built, tried and removed."
---

# Clearing filters stays a chip of its own

**Date:** 2026-12-14
**Status:** Decided
**Executed:** yes, 14.12: the toolbar as it was, plus a spoken count on "Filtry"
**Area:** UI/UX

---

## Problem

Paweł asked whether a separate "Wyczyść" chip was needed, or whether an X inside the "Filtry" button, clearing all when tapped, was intuitive enough. The phone toolbar is tight at 360px.

## Options considered

An X inside "Filtry N". The separate "Wyczyść" chip (current). A row of removable chips for the active filters under the toolbar, with "Wyczyść wszystko". Clearing only inside the sheet. Any of these with an undo snackbar.

## Decision

A research report (research report "Filter button clear X", 14.12) found no product or design system that puts a clear-all X on the button that opens the filters; an X reads as "close"; a mis-tap would wipe every filter, the city and the map area, with no way back (Back does not restore them). The removable chip row, ranked best by the report, was built the same day; Paweł: "looks bad", then after a redesign "I don't like it, keep the filters as it was before without that line and keep the clear filters button, seems better especially on the map view".

## Rules

The toolbar keeps "Filtry N" and, with a filter on, the "Wyczyść" chip with the crossed-out funnel and the word (09.12: neither alone was understood). "Obszar mapy" keeps its own chip in the toolbar and in the sheet. A screen reader hears the count on "Filtry": "Filtry, 3 aktywne filtry", in the right Polish plural.

## What this prevents

A clear-all one mis-tap away from the button visitors tap most, and a second row of controls over the phone's map.

## Revisit when

A test with visitors shows they cannot see which filters are on (the weakness of a bare count the report names), or the toolbar gains room.

---

*See also: [[decisions/product/the-filters-stay-hidden-until-asked]] · [[decisions/product/the-venue-count-shows-only-when-narrowed]]*
