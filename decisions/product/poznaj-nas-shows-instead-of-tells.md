---
description: "16.12: on Poznaj nas three long explanations (the coloured squares, why menus name no brand, how fresh the data is) become one or two sentences and a short animation each, with the ghost as the actor; at most two things move at once, steps hold long enough to read; the method is the immersive-section skill."
---

# Poznaj nas shows instead of tells

**Date:** 2026-12-16
**Status:** Decided
**Executed:** yes — built 2026-12-16 (how-it-works, components menu-fills-squares, menu-without-brands, freshness-over-time; skill immersive-section)
**Area:** UI/UX

---

## Problem

Three blocks on "Poznaj nas" explained the site in long paragraphs: what the coloured squares on a tile mean, why a menu line names no brand, and how fresh the data is. Paweł: the text was too long, and a stranger on a phone does not read it. He named the alternative himself: "replacing long text with immersive show".

## Options considered

Shorter text alone; a static diagram; an animation per block. For the brands block: a ghost reading a menu, a skeleton label being filled in, an invented brand name struck through. For the freshness block: a static colour legend, or a date ageing along a bar.

## Decision

Each block is one or two sentences and an animation that shows the same thing. The squares: a 0% menu grows line by line while the tile's category squares fill one per line. The brands: a menu line "Wymyślona marka / piwo" is struck through and becomes "Lager / zbożowy", a second lager slides in as a separate line, and the ghost, confused ("?") from the start, stops being confused after the last caption. The freshness: a venue's date ages green, yellow, red along a bar, the ghost's eye following the marker, then the offer is confirmed and the date returns to "dziś".

## Rules

Never more than two things moving at once. Changes are quick, but each step holds long enough to read its caption, and when in doubt it holds longer. The ghost stays on screen the whole time and his bubble tells his state. No grey skeleton bars: they read as a page still loading. Captions are always visible and light up as reached; without JavaScript or with reduced motion the finished state shows. Nothing shifts the layout. Copy never says "ktoś" and never "zaktualizowana": a confirmation is not a change. The method is written down in the immersive-section skill.

## What this prevents

Explanations nobody reads, and animations that confuse more than the text did (three moving things at once, steps too quick to read, a ghost who disappears mid-story).

## Revisit when

Analytics show how far visitors scroll on Poznaj nas, or the copy pass rewrites the captions.

---

*See also: [[decisions/product/the-about-page-is-poznaj-nas]], [[decisions/product/the-menu-says-why-it-names-no-brand]], [[decisions/product/a-venue-is-as-fresh-as-its-oldest-drink]], [[decisions/product/poznaj-nas-questions-share-one-answer]]*
