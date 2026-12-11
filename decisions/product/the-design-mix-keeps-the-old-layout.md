---
description: "09.12: a third design branch, design/mix — the look and layout from before the trial, with only the trial's fixes: the filter system, the map's speed and country outline, shareable map links, the list's width on Android, and the address /lokale. The new tile, colours, fonts, home, venue page, nav and the docked venue card stay on design/trial."
---

# The design mix keeps the old layout

**Date:** 2026-12-09
**Status:** Decided — chosen 2026-12-11 as the public look
**Executed:** 2026-12-11 — merged into main (main holds exactly design/mix), pushed; not deployed
**Area:** UI/UX

---

## Problem

By the evening of 09.12 there were two versions of the public site: the look from before the trial (branch `design/before-trial`) and the trial itself (`design/trial`), which reworked the tile, the colours, the fonts, the home page and the filters in one go. Paweł wanted a third that mixes them: "keep mostly the old layout. Only apply from new one where we fixed some stuff like filters, etc."

## Options considered

The new layout with the old colours and fonts; the old layout restyled with the new colours; a per-page mix; branching from the trial with the old pieces as switchable options. Paweł chose the old layout with the fixes only.

## Decision

`design/mix` starts from `design/before-trial` and takes from the trial only what fixed something. Taken: the filter sheet as titled sections of chips that answer the tap at once, with a sticky "Wyczyść" / "Pokaż N lokali" and, on a phone, the filter row floating over a full-height map; pins drawn when the style is ready (about 1.8 s sooner); the country view as Poland's outline only, in the old colours; six icons on a pin; the map's view in the address (`#mapa=…`); the venue map picture renderer fix; the list's tiles as wide as the search on Android; the address `/lokale`. Not taken: the venue tile in fixed slots, the colours and fonts, the home page, the venue page, the nav, the pin restyle, the docked venue card on a phone, and the design bar.

## Rules

A change on the mix is either a fix (behaviour, speed, a bug) or it stays on the trial. The docked venue card was left out because it is built from the new tile; the old popup can be docked the same way if wanted.

## What this prevents

Losing the fixes along with a look Paweł was not sure of, or shipping a look by accident because the fixes came with it.

## Revisit when

A colour scheme and fonts are chosen in the trial bar: then one branch is merged and the others are deleted.


## Chosen 2026-12-11

Paweł picked `design/mix` over `design/trial` and `design/before-trial`. Main now holds exactly its content, through a merge rather than a blend, so none of the trial's colours or fonts came along. The other two branches stay, not deleted, kept for inspiration.

---

*See also: [[decisions/product/the-public-look-is-chosen-in-a-trial]] · [[decisions/product/the-filters-stay-hidden-until-asked]] · [[decisions/product/the-venue-list-lives-at-lokale]] · [[decisions/product/the-country-view-draws-no-basemap]]*
