---
description: "A licence-register place whose search returns a page below a site's homepage becomes a location of that site when the page gives the register's address, but only on a domain carrying the place's name whose homepage reads as a venue; a directory's, a magazine's or a blog's page about the place never counts."
---

# A chain's branch page can be a place's site

**Date:** 2026-11-28
**Status:** Decided
**Executed:** 2026-11-28, v0.1.25 (the check), v0.1.26 and v0.1.27 (the two guards) on the home server
**Area:** Sourcing

---

## Problem

Source B's site search read only a domain's homepage and contact page. A chain's homepage names the brand but rarely gives every branch's street, so a branch was missed even when the search returned its own page (105 Bielany on 28.11, Shamto earlier). The first version of the fix, v0.1.25, read that page on any domain, and the same day it took 34 directory and article pages (targeo, sluurpy, a company register, Warsaw Insider, a beer blog) as places' sites, because a directory's page about a place gives its name and address exactly as a branch page does.

## Options considered

Leave chains to *Dodaj lokalizacje* by hand. Read the page the search returned on any domain (v0.1.25, wrong). Read it only on a domain carrying a word of the place's name (v0.1.26; a beer blog still passed on "beer" of "Craft Beer Muranów"). Read it only on a domain carrying the name whose homepage also reads as a venue: opening hours, a reservation, or schema.org restaurant data (v0.1.27).

## Decision

**The last option.** Paweł asked for the fix on 28.11 ("do both fixes"); the two guards came from what v0.1.25 did on real data the same evening. A homepage that gives the address keeps the whole site, so a single venue's "/menu" never turns it into a location.

## Rules

The page below the homepage is read only when the homepage (or contact page) does not give the place's name and the register's street and number. That page must give the street and number; the name may be on it or on the homepage. The domain must carry a word of the place's name and its homepage must read as a venue. A branch that is already a candidate, or a site rejected as not a venue, is not taken; a site rejected as a chain leaves its branches open. The place becomes a location candidate, as *Dodaj lokalizacje* would make it, and its menu is looked for straight away. Nothing of the search result is stored beyond the page UNIbot itself read.

## What this prevents

Chains' branches lost to the search although their own page was found, and, after 28.11, directory and press pages becoming venues' websites and their pages being read as menus.

## Revisit when

A chain's homepage that doesn't read as a venue (a corporate group's site) turns out to hide branches worth having, or a directory passes both guards.

---

*See also: [[decisions/product/candidates-are-split-by-stage]] · [[decisions/product/a-site-that-refuses-unibot-is-noted-not-missed]] · [[decisions/adr/ADR-012-automated-venue-sourcing]]*
