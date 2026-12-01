---
description: "Every list of places (the permit register, Overture, any later list) is imported in one shape, place_listings, a row per mention; mentions are merged by themselves into one sourcing candidate per real place, which holds only what UNI confirmed. A list never decides: its website, name and address are hints."
---

# A place is one candidate, however many lists name it

**Date:** 2026-12-01
**Status:** Decided by Paweł, 01.12 (talked through and drawn; "Let's build it then")
**Executed:** yes, v0.1.34 (01.12) for the permit register — `place_listings`, `ImportLicenceListAction`, `MergeListingsAction` + job `MergeListings`, `PlaceSiteCheck`, admin "Miejsca z list" with "Połącz z kandydatem". Overture's importer and "gone from two lists flags the candidate" come with phase 4, when there is a second list.
**Area:** Sourcing | Data Model

---

## Problem

The permit register lives inside `sourcing_candidates` with its own columns (`licence_place`, `licence_ids`), read by 13 files. Adding Overture the same way would add a third set of columns and a second table, and a third list a fourth. A place on two lists would be two candidates, and a monthly re-import would write into rows that hold UNI's own decisions.

## Options considered

Overture's columns on the candidate, as the register's are. One table for everything with an `attributes` column. Two layers: what the lists say, and the place UNI works on.

## Decision

**Two layers.** `place_listings` holds what each list says, in one shape for every source, side by side and never edited by hand; `sourcing_candidates` holds one real place and what UNI confirmed or decided about it. A new list is a new importer and nothing downstream changes; a re-import cannot touch a decision.

## Rules

A listing carries its source, its key in that source, city, name, street, number, postal code, coordinates where given, a website hint, a category and the source's own extras (permit types, confidence, licence, release); when it was last seen and when it disappeared. A listing becomes a candidate only in a city whose sourcing is on and only with a name, a street and a number. Merging runs by itself after every import: the same source key is the same place; otherwise the same street and number with the best-scoring name in common (generic words such as "sushi", "grill" or a mall's name don't count); several mentions of the same place in one list (Overture's duplicates, a register's restaurant and its garden) join one candidate; the same address with no name in common stays separate, because one building holds several places (Koszyki). Only a genuine tie waits for a person to pick, about 5–10 in Warsaw on 01.12. A website domain alone never merges, because a chain shares one. Every list's website is a hint: UNIbot's own check (the place's name, street and number on the page) decides, its own domain over a third party's and a whole site over a branch page. The register's address wins over Overture's, GUGiK gives the map point, and a person confirms the venue's name and type in Utwórz lokale. A listing gone from its list keeps its row with the date; gone from two lists flags the candidate to check whether it is still open. Places found by search, added by hand or submitted become candidates with no listing. What is particular to a list (the register's CSV columns, Overture's release) lives only in that list's importer; finding and checking a place's website, which every list shares, does not live in any one list's code or settings.

## Amendment, 01.12 (built)

**What a name in common is, measured.** On the home server's 2,724 candidates, 108 pairs at one address shared a word of four letters or more. 42 of them were not one place: a kind of drink or food ("Craft Beer", "Coffee", "Burger", "Home"), a district ("Kraken Bar Żoliborz" and "PaTaThai Żoliborz"), or the hotel or mall a bar is in ("GARDEN w hotelu Double Tree" and "ALCHEMY w hotelu Double Tree"). Merging therefore ignores what follows " w ", words for a kind of place, food or drink, and the names of the city and its districts. When a name has no long word left, its short words must all be the other's ("HUB" in "Restauracja HUB Praga"); a name made only of such words matches only itself ("Bar Praga", twice in the register). After this, 66 pairs remain, and all of them read as one place (Szum, Leila, Kamanda Lwowska, Seafood House, a chain's kiosks in one airport terminal), with one exception: Sofitel Victoria and its brasserie. The website check keeps its own, wider idea of a name.

**Candidates that existed before were not merged after the fact.** They may carry a person's decision, so the 66 pairs above stay as they were; the rule applies to every mention from now on. Four of them pair a register place with a venue already approved or awaiting approval (Kamanda Lwowska, Seafood House, The One, Piano Bar…). Those register places are still waiting for a paid search. Rejecting them as duplicates is a decision for Paweł.

**The register's key** is the place's lowest permit id. A re-upload matches a place by any id the two share, so a place whose permits were renewed keeps its listing.

## What this prevents

One set of columns per list, two candidates for one place, and a re-import overwriting what a person decided.

## Revisit when

A list arrives whose places cannot be matched by address (no street numbers), or ties grow past what a person can pick in a few minutes per city.

---

*See also: [[decisions/adr/ADR-012-automated-venue-sourcing]] · [[decisions/product/a-sourcing-candidate-is-a-location]] · [[decisions/product/full-bar-permit-places-are-searched-first]]*
