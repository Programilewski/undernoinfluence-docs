---
description: "16.12: a classic's drink page is one header (icon beside the name, other menu name, ingredients, category and strength in one quiet line) and then \"Gdzie zamówić w {miasto}\": a short list of venues by name with this drink's date coloured as on the list, not venue tiles; on a venue's menu a classic's name is set like every other line."
---

# The drink page answers "where can I order it" on the first screen

**Date:** 2026-12-16
**Status:** Decided
**Executed:** yes — built 2026-12-16 (drinks/show, components drink-venue-list, venues/show)
**Area:** UI/UX | SEO

---

## Problem

On a classic's page (Mojito, Piña colada…) the venue rows overlapped on a phone, the "Potwierdzone … temu" pill was blue instead of the list's green, yellow, red, and the page stacked six blocks of equal weight before the answer (Paweł: "you look at it and can't wrap your head around it", "does not seem good for SEO"). On a venue's menu the classics were set smaller and lighter than the other lines, so they read as lesser rows.

## Options considered

Fixing the old row; the /lokale venue tile (tried, Paweł: "why entire venue tiles? We just need names and link to the venue profile", the section was huge); a short list.

## Decision

The header is the category's icon beside the drink's name, the other menu name under it, one sentence of ingredients, and "Drinki 0% · Bez alkoholu, do 0,5%" as one quiet line with the category linked. Then "Gdzie zamówić w {miasto}" with "Podawane w N miejscach" under it, so the answer is on a phone's first screen and the heading carries the search phrase. Venues are a list: the name linking to the venue's page, type and place, and when this drink was last confirmed there, "Potwierdzone" with the time in its freshness colour. A venue's own version adds "w karcie jako „…”".

## Rules

A date is coloured the same way everywhere it appears: green within 30 days, yellow to 90, red after. A drink's page shows the drink's own confirmation, never the venue's. On a venue's menu a classic's name has the size and weight of every other line and stays underlined, since it is a link.

## What this prevents

A page whose answer sits under the fold, and two colour codes for the same date on one site.

## Revisit when

"Inne drinki 0%" links are added at the bottom, or tasting notes are allowed on classics (both open, see the backlog).

---

*See also: [[decisions/product/shared-recipes]], [[decisions/product/only-a-shared-recipe-is-named-publicly]], [[decisions/product/a-venue-is-as-fresh-as-its-oldest-drink]]*
