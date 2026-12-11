---
description: "09.12: the public site's colours and fonts are chosen by Paweł on his phone from a local-only bar at the top of every page (17 colour schemes, 45 fonts); still one palette ships; every scheme's drink colours pass a colour-blindness check; no glows or gradients; folding the map list's header away on scroll was tried and rejected."
---

# The public look is chosen in a trial

**Date:** 2026-12-09
**Status:** Decided 2026-12-11 — the trial was not chosen; the look is design/mix
**Executed:** superseded 2026-12-11 — by the choice of design/mix; the trial stays on `design/trial`
**Area:** UI/UX | Brand

## Amendment 09.12 (night): a third branch

Paweł asked for a mix of the two versions: the old layout, with only the trial's fixes. That is the `design/mix` branch ([[decisions/product/the-design-mix-keeps-the-old-layout]]); the trial bar is not on it. Three branches now wait for the choice: `design/before-trial`, `design/trial`, `design/mix`.


## Decided 2026-12-11

The trial's colour schemes and fonts were not chosen: Paweł picked `design/mix`, the look from before the trial with only its fixes ([[decisions/product/the-design-mix-keeps-the-old-layout]]). The trial bar, its 17 schemes and 45 fonts never reached main. `design/trial` is kept for inspiration.

---

## Problem

Paweł wanted the site to look less like an AI-made template and to fit what UNI is: a way to find a 0% drink to order on a night out, read on a phone in the evening, blending in rather than preaching. A day of changes one at a time (forest green, beige, a medieval font, blue, a summer evening) showed that colours and fonts are judged by eye on the real pages, and that describing them in chat was slow: the evening scheme read to him as "a grandma resort outing", the night-out one as better.

## Options considered

Choosing from screenshots in chat; separate preview links per scheme (`?akcent=`); a floating panel; a bar always visible at the top with swipeable chips like the map's filters. For the colours: green, purple, yellow, blue and others as the accent, compared on contrast and colour-blind distance from the six drink colours; schemes built from a mood (night out, sunset photo, bars and drinks).

## Decision

A bar at the top of every page on the dev server only, with three tabs — colours, heading font, text font — and a row of chips to swipe; the choice is kept in the browser and applied before the page draws, so Paweł can walk the whole site on his phone with any combination. Seventeen colour schemes and 45 fonts are in it. When he picks, the winner becomes the only palette, its fonts are hosted by us, and the bar and the other schemes are removed.

## Rules

Production keeps one palette and only self-hosted fonts ([[decisions/product/single-palette-no-theming]] stands); the bar, its script and the font CDN appear in no other environment, and a test checks it. Every scheme gives each drink category a colour of its own drink and keeps every pair of them, and each against the accent, at least ΔE2000 10 apart under simulated protanopia, deuteranopia and tritanopia, each readable on a card (4.5:1); text on the accent at least 4.5:1. One flat accent, no glows, no gradients, no purple-on-black. Fonts must have the Polish letters; the usual AI defaults (Inter, Space Grotesk, Poppins, Manrope, Outfit) and the clichés (Lobster, Pacifico) are left out. Nothing on a list moves the layout under the visitor's finger: folding the map list's header and search away while scrolling was built and removed the same day because it felt choppy.

**Amendment 09.12 (later the same day):** on Paweł's phone the venue tile's trust line ("Sprawdzona karta · Zaktualizowano …") was easy to miss in the quiet colour, and a stale menu, dimmed further, was the faintest thing on the tile. The trust line is now in the text colour, a stale menu marked by its clock alone; the checked-menu shield is in the accent, the one place the accent marks a state rather than an action, because a cream shield vanished into cream text. The words stay in the text colour, so nothing in the line reads as a button. Same on the venue page and the home showcase; the map's pins and popups still use the status colour.

**Amendment 09.12 (evening): where the trust signals sit on a venue tile.** Tried in a row on Paweł's phone: under the place line (missed), both corners above the name, a right-hand column beside the name (squeezed long names to three lines), then the header of the category grid. Kept the last, shaped by a reading of the research: the top and left of a list entry get the most attention (NN/g, "The Anatomy of a List Entry"); words styled apart are what a skimming eye lands on, and a line that starts with the same words on every entry has those words skipped (NN/g, text scanning patterns and the F-pattern); anything that stands out from its surroundings as a box, a pill or at the top or right edge is taken for an ad and ignored (NN/g, "Banner Blindness Revisited"); a badge on most items stops being seen, and more than two or three indicators clutter (Baymard on badges; NN/g). So: plain left-aligned text with an icon, the checked menu first and semibold, the age of the update under it with the age in semibold, accent icons when the menu can be trusted and a clock in the text colour when it may be stale. "Zarządza właściciel" joined the group the same evening, between the check and the age (on the place line it wrapped with a dangling dot, and it is about the menu too): three signals at most. None of these sources tested a mobile venue card; the choice is checked on Paweł's phone.

**Amendment 09.12 (late evening): more to choose from.** Paweł asked for more fonts and schemes "of another kind". Added 16 text fonts and 26 heading fonts (each checked on Fontsource for Polish letters and every weight file), and seven schemes: three light ones, the first in the trial (Papierowa karta, Biały obrus, Piasek i butelka), and four dark ones of a different character (Beton i pomarańcz, Oliwka i morela, Czerń i neon, Tablica kredowa). Their drink colours were found by a search that keeps each drink near its hue and every pair, the accent included, at ΔE2000 ≥ 10 under simulated protanopia, deuteranopia and tritanopia, each at 4.5:1 on its card. On a light background that is the hardest part: a terracotta accent on sand could not reach it and was dropped. A light scheme would also need a light basemap at city zoom; the map stays dark in the trial. Now 24 schemes, 40 text fonts and 58 heading fonts.

## What this prevents

A look chosen from a description rather than from the pages; a theme switch reaching production by accident; drink colours that look alike to a colour-blind visitor; a trial font loaded from a third party on the live site.

## Revisit when

Paweł picks a scheme and fonts; then this record becomes Decided with the choice, and the leftover hard-coded colours (map popups, the map's own background, the basemap sketch, the cookie switch, the browser's theme colour), the unused font folders and the PNG icons and share image follow the palette.

*See also:* [[decisions/product/single-palette-no-theming]], [[decisions/product/the-venue-tile-reads-in-fixed-slots]], [[decisions/product/public-copy-is-written-last]]

## Amendment 09.12 (night): one filter system

The filter sheet had five controls for one job: coloured category pills scrolling sideways, chips opening dropdowns (Rodzaj lokalu, Dzielnice), identical-looking chips that toggled, a starred "Tylko 0.0%" of its own and a segmented freshness bar with coloured dots. Now it is titled sections (Kategorie, Rodzaj lokalu, Dzielnica, Karta, Zaktualizowano), every option a chip in view and wrapping, one selected look (a fill in the text colour with a check; a category fills with its own colour, the only place a filter shows it), and the section says whether one or several can be picked. The sheet ends on a sticky "Wyczyść" and "Pokaż N lokali". Warsaw's 18 districts take five rows on a phone, so no "show all" was needed.
