---
description: "09.12: the filters stay hidden behind \"Filtry\" on every screen, a desktop too; on a desktop they open inline under the \"Filtry\" row, so the button that opened them does not move. Built on design/mix."
---

# The filters stay hidden until asked for

**Date:** 2026-12-09
**Status:** Decided
**Executed:** 2026-12-09 on the `design/mix` branch (local, not pushed)
**Area:** UI/UX | Discovery

---

## Problem

The one filter system (titled sections, every option a chip in view) is tall. On a phone it is a bottom sheet behind "Filtry", but on a desktop it was always open above the list, so the list started half a screen down. Paweł: "make the filters still hidden".

## Options considered

Always open on a desktop (as before); hidden behind "Filtry" everywhere; a desktop side column.

## Decision

The filters are hidden on every screen until "Filtry" is tapped. On a desktop they open inline under the row that holds "Filtry", its count and "Wyczyść", so opening them never moves the button that opened them. The sheet's own "Wyczyść" / "Pokaż N" footer stays a phone's.

## Rules

The "Filtry" button shows how many filters are on, and "Wyczyść" sits beside it whenever any is, so a hidden filter is never a forgotten one.

**Amended 2026-12-11 — the open filters read as a table on a desktop (Paweł).** Stacked, title over chips, four sections took about 300 px above the list. Each section is now one row with its title in a fixed column beside its chips; where the list is wide enough for two sections side by side (about 1360 px) they form two aligned columns. Wrapping the sections freely was tried first and rejected: as short, but the titles scattered, and people look for a table. The phone's sheet is unchanged.

## What this prevents

A list that starts below a wall of chips, and a filter left on without the visitor seeing it.

## Revisit when

Analytics show desktop visitors rarely open the filters, or ask for them open by default.

---

*See also: [[decisions/product/the-design-mix-keeps-the-old-layout]] · [[decisions/product/the-public-look-is-chosen-in-a-trial]]*
