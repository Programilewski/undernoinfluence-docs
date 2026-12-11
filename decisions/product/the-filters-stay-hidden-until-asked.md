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

**Amended 2026-12-11 — the filters fold (Paweł).** First, the same day, a table on a desktop (titles in one column beside their chips, two columns on a wide list): shorter than stacking, but still about 200 px. Then, from a list-style sheet he showed: the categories always open as chips, and Rodzaj lokalu, Karta and Zaktualizowano fold — on a phone a row with the title and what is picked that opens in place (a section with a choice opens by itself), on a desktop a dropdown button after the category chips reading "Rodzaj lokalu: Bar" once something is picked. "Wyczyść" moved to the sheet's header. This reverses the 09.12 rule of no dropdown behind a chip; the control inside is still the chip. Kept open: the categories, because seeing "Piwo 0% · Wino 0% · …" tells a first visitor what UNI covers.

## What this prevents

A list that starts below a wall of chips, and a filter left on without the visitor seeing it.

## Revisit when

Analytics show desktop visitors rarely open the filters, or ask for them open by default.


## Amendment 11.12 (evening): the phone sheet opens every section

On a phone the sheet shows every section open, its title over its chips, as the trial's sheet does (Paweł: the structure, not its colours): Kategorie, Rodzaj lokalu, Karta, Zaktualizowano. The rows that opened one by one and said what was picked are gone. On a desktop the three sections after the categories stay dropdowns.


## Amendment 11.12 (night): nothing folds, on a desktop either

Paweł: "the count of filters is small enough to keep it expanded", in two lines, with a label for the categories too. On a desktop every group is open, a small label over its chips; a 1920 screen shows two lines (Kategorie and Rodzaj lokalu, then Karta and Zaktualizowano), a narrower one more. The dropdowns of the afternoon are gone. The sheet itself still opens from "Filtry".

---

*See also: [[decisions/product/the-design-mix-keeps-the-old-layout]] · [[decisions/product/the-public-look-is-chosen-in-a-trial]]*
