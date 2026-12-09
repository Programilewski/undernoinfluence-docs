---
description: "09.12: the public site's colours and fonts are chosen by Paweł on his phone from a local-only bar at the top of every page (17 colour schemes, 45 fonts); still one palette ships; every scheme's drink colours pass a colour-blindness check; no glows or gradients; folding the map list's header away on scroll was tried and rejected."
---

# The public look is chosen in a trial

**Date:** 2026-12-09
**Status:** Open — the scheme and the fonts are not chosen yet
**Executed:** 2026-12-09 in code, the trial bar local only (committed on the PC, not pushed or deployed)
**Area:** UI/UX | Brand

---

## Problem

Paweł wanted the site to look less like an AI-made template and to fit what UNI is: a way to find a 0% drink to order on a night out, read on a phone in the evening, blending in rather than preaching. A day of changes one at a time (forest green, beige, a medieval font, blue, a summer evening) showed that colours and fonts are judged by eye on the real pages, and that describing them in chat was slow: the evening scheme read to him as "a grandma resort outing", the night-out one as better.

## Options considered

Choosing from screenshots in chat; separate preview links per scheme (`?akcent=`); a floating panel; a bar always visible at the top with swipeable chips like the map's filters. For the colours: green, purple, yellow, blue and others as the accent, compared on contrast and colour-blind distance from the six drink colours; schemes built from a mood (night out, sunset photo, bars and drinks).

## Decision

A bar at the top of every page on the dev server only, with three tabs — colours, heading font, text font — and a row of chips to swipe; the choice is kept in the browser and applied before the page draws, so Paweł can walk the whole site on his phone with any combination. Seventeen colour schemes and 45 fonts are in it. When he picks, the winner becomes the only palette, its fonts are hosted by us, and the bar and the other schemes are removed.

## Rules

Production keeps one palette and only self-hosted fonts ([[decisions/product/single-palette-no-theming]] stands); the bar, its script and the font CDN appear in no other environment, and a test checks it. Every scheme gives each drink category a colour of its own drink and keeps every pair of them, and each against the accent, at least ΔE2000 10 apart under simulated protanopia, deuteranopia and tritanopia, each readable on a card (4.5:1); text on the accent at least 4.5:1. One flat accent, no glows, no gradients, no purple-on-black. Fonts must have the Polish letters; the usual AI defaults (Inter, Space Grotesk, Poppins, Manrope, Outfit) and the clichés (Lobster, Pacifico) are left out. Nothing on a list moves the layout under the visitor's finger: folding the map list's header and search away while scrolling was built and removed the same day because it felt choppy.

## What this prevents

A look chosen from a description rather than from the pages; a theme switch reaching production by accident; drink colours that look alike to a colour-blind visitor; a trial font loaded from a third party on the live site.

## Revisit when

Paweł picks a scheme and fonts; then this record becomes Decided with the choice, and the leftover hard-coded colours (map popups, the map's own background, the basemap sketch, the cookie switch, the browser's theme colour), the unused font folders and the PNG icons and share image follow the palette.

*See also:* [[decisions/product/single-palette-no-theming]], [[decisions/product/the-venue-tile-reads-in-fixed-slots]], [[decisions/product/public-copy-is-written-last]]
