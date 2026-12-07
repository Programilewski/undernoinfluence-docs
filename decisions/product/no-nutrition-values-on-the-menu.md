---
description: "07.12: a venue's menu shows no nutrition values (sugars, kcal, IBU or any measured number) and no scale built from them: UNI speaks at the level of what kind of drink something is, not what is in it — it is not a food-facts app."
---

# No nutrition values on the menu

**Date:** 2026-12-07
**Status:** Decided
**Executed:** nothing to build — no nutrition data is shown or collected for display
**Area:** UI/UX | Data Model

---

## Problem

Menu lines without brand names read alike (50 beers at one venue gave 38 distinct lines). A profile scale was considered to tell them apart, and research on 20 beers showed sugars and kcal per 100 ml can be found for most alcohol-free beers (the label's nutrition table), IBU for some. An outside research report recommended a second line with declared sugars and IBU as numbers.

## Options considered

A dot scale built from measured values (sugars, IBU). The numbers themselves on a second line ("Cukry 2,6 g/100 ml · IBU 45"). No nutrition values at all.

## Decision

**No nutrition values and no scale built from them.** Paweł, 07.12: UNI operates at a high level of abstraction; it is not a food-facts app. A person deciding what to order tonight needs to know what kind of drink it is, not its sugar content, and numbers would pull the page toward diet comparison and toward nutrition-claim rules.

## Rules

No sugars, kcal, carbohydrates, IBU, °Plato or EBC on a public page, as numbers or as dots, bars or levels derived from them. Lines are told apart in words at the level of style and character. Strength (ABV) stays: it is what the person is choosing on.

## What this prevents

UNI drifting into a nutrition comparison it doesn't exist for, an evaluative "less sugar is better" reading of drinks, and a data-collection job (label tables for every product) that serves no screen.

## Revisit when

People ask for it in search or feedback, repeatedly.

---

*See also: [[decisions/product/the-whole-menu-is-read-and-kept]] · [[decisions/product/observations-not-facts]] · [[decisions/product/tap-is-recorded-not-shown]]*
