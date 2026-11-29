---
description: "A menu's verdict labels say what a person does next: 'Ma napój bezalkoholowy', 'Czeka na decyzje', 'Na razie brak napojów'. A venue is still created from a menu, because its lines can only be decided once it exists; Biblioteka menu says so under its title, and 'Utwórz lokale' skips a menu where no line could count. Deciding lines before the venue exists is held in reserve."
---

# A menu's verdict says what to do next

**Date:** 2026-11-29
**Status:** Decided
**Executed:** 2026-11-29, v0.1.29 on the home server
**Area:** Sourcing

---

## Problem

Paweł found it counterintuitive to create a venue out of a menu, and above all out of one labelled "Tylko sugestie". But every decision on a line (approve, correct, create a product) records the drink on a venue and refuses without one, and while the catalogue is small almost every new menu starts as suggestions. So "Tylko" read as a rejection while meaning "waiting for your decisions", and nothing stopped a venue for a menu where no line could ever count; such a venue could never go live.

## Options considered

Move "Utwórz lokal" to Kandydaci, or offer it there too. Leave it on the menu and say why in one sentence. Rename the labels. Skip menus with nothing to add in "Utwórz lokale". Reverse the order: decide the lines first and create the venue only when a drink is approved.

## Decision

**Keep the action on the menu, explain it, rename the labels, skip menus with nothing to add; hold the reversed order in reserve.** Paweł chose the one-sentence explanation and then the labels and the skip as recommended. The menu is what decides (a venue with no alcohol-free drink never goes live) and what fills the form, and a menu fetched by hand has no candidate at all. Reversing the order would change the round Paweł has timed at about 3.8 minutes a venue.

## Rules

Biblioteka menu says under its title that a read menu with alcohol-free drinks becomes a venue there. The verdicts read "Ma napój bezalkoholowy" (a certain match or a house drink), "Czeka na decyzje" (a suggestion or a missing product would qualify) and "Na razie brak napojów" (no line could). "Utwórz lokale" skips a "Na razie brak napojów" menu, names it in the window and counts it in the summary; the menu stays in the library. "Utwórz lokal" on a single menu still works, as a deliberate choice.

## What this prevents

A label read as a verdict against the venue, and venues that can never go live.

## Revisit when

Inactive venues made from menus whose lines were all rejected start piling up: then the lines are decided before the venue exists.

---

*See also: [[decisions/product/a-menu-with-no-drinks-yet-is-checked-again]] · [[decisions/product/a-venue-type-is-suggested-and-a-person-confirms-it]] · [[decisions/product/an-approval-round-is-timed-from-its-decisions]]*
