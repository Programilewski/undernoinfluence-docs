---
description: "07.12: whether a drink is on tap is recorded on each menu line (tap, bottle or can, not said) and not shown, and the category taxonomy is not split by it; revisit when the data shows how often 0.0 on tap occurs."
---

# Tap is recorded, not shown

**Date:** 2026-12-07
**Status:** Decided
**Executed:** 2026-12-07 — the reader returns tap, bottle or can, or not said for every alcohol-free and alcoholic line; `menu_lines.on_tap` keeps it for alcohol-free lines; nothing public changed
**Area:** Data Model | Categories

---

## Problem

Non-alcoholic beer on tap is rare and worth something to a person who wants a draught, and to a producer deciding whether to put 0.0 in kegs. But making it part of the taxonomy (a "0.0 on tap" category, or a tap/bottle split under each) adds a dimension to every category and filter for an attribute most menus never print.

## Options considered

Ignore it. Split the taxonomy by serving. Record it on each line and decide later whether it earns a place on the page.

## Decision

**Record it, don't show it, don't touch the taxonomy.** The model already reads the line, so the serving costs nothing to keep: tap when the menu says so ("z beczki", "lane", a tap list), bottle or can when it says that, not said otherwise. It is an observation dated like every other ([[decisions/product/observations-not-facts]]).

## Rules

No public label, filter or category uses it until a decision says so. Not said is not bottle: a menu that doesn't mention serving tells nothing. Alcoholic lines' serving is kept in the reading's answer for internal counts only, never as brand-level data in a producer report.

## What this prevents

A taxonomy that doubles for an attribute that may be printed on a few percent of menus, and a public "on tap" claim built on guesses.

## Revisit when

A few hundred read menus show how often 0.0 on tap actually occurs, or people search for it.

---

*See also: [[decisions/product/the-whole-menu-is-read-and-kept]] · [[decisions/product/observations-not-facts]]*
