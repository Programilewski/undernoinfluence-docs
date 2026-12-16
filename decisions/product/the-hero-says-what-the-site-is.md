---
description: "16.12: the homepage hero says at once what the site is: H1 the slogan \"Bez % na 100%\" (the name is in the logo), then Paweł's line naming the six categories and the venue types, then one button \"Znajdź lokal\"; the ghost is circled by the six categories as linked icons with a 0% tag, his eye on the one in front."
---

# The hero says what the site is: the slogan, one line naming drinks and venues, one button, the categories around the ghost

**Date:** 2026-12-16
**Status:** Decided
**Executed:** yes — built 2026-12-16 (partials/home/hero, components/ghost-orbit, components/ghost `follows`)
**Area:** UI/UX | Brand

---

## Problem

Paweł: the hero "needs to instantaneously tell what UNI is about", alcohol-free drinks split into categories, served in different types of venues, so a visitor knows without reading the whole site. The hero led with the brand name, which the nav logo already shows, and nothing above the fold named a category or a kind of venue.

## Options considered

Keep the name as the H1 with a longer subtitle. Make the slogan the H1 and let a line of copy name the categories and the venues. Show the categories as a row of labelled chips, or as icons circling the ghost (Paweł's idea), with or without captions. Keep or drop the second link "Poznaj nas" under the button.

## Decision

The H1 is the slogan "Bez % na 100%". Under it, Paweł's line: "Znajdź napoje bezalkoholowe w lokalach w Twojej okolicy. Piwo, wino, drinki, destylaty, cydr i napoje musujące 0% w lokalach takich jak bary, restauracje, puby, kawiarnie i hotele." Then one button, "Znajdź lokal"; "Poznaj nas" left the hero. The ghost is circled by the six categories on a tilted ring: icons only, each wearing a small "0%" tag, each a link to the list with that category on. The ring turns one place every five seconds, the badge in front is lit, and the ghost's eye follows it, so he only ever looks at a badge in front of him.

## Rules

The button stays visible without scrolling at 360×625 (the 14.12 rule): the orbit, the H1 and the line are sized down below 380 px to keep it there. The badges carry no captions; the category name is the link's label for screen readers and the tooltip. A mouse over the ring pauses it; a touch never does (a phone's tap fired mouseenter with no mouseleave and froze it for good). Under reduced motion the ring stands still and only the light moves. The copy is a placeholder until the copy pass, like all public copy.

## What this prevents

A first screen that says the brand twice and the product not at all; a visitor who has to scroll or click to learn that the site is about alcohol-free drinks in ordinary venues.

## Revisit when

The copy pass, or when analytics show how many first visits reach the button. Open copy notes for Paweł: "destylaty" stands for the "(Nie)mocne" category; "w lokalach" appears twice; "w Twojej okolicy" suggests a location the site does not ask for.

---

*See also: [[decisions/product/the-hero-ring-can-be-spun]], [[decisions/product/public-copy-speaks-to-the-visitor]], [[decisions/product/copy-is-written-last]]*
