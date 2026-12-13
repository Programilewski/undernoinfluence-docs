---
description: "13.12: \"Sprawdzona karta\" is UNI's word that a card was checked recently, whoever checked it (admin, automated check or owner); hidden from every public page until V2, behind UNI_OWNER_ACCESS, while the admin's checks keep being recorded."
---

# "Sprawdzona karta" means UNI's word, and waits for V2

**Date:** 2026-12-13
**Status:** Decided — the meaning and the postponement. What counts as an owner check and as an automated check is Open, for the V2 build
**Executed:** partly — hidden behind the switch 13.12 (`Venue::verifiedBadgeIsShown()`); the V2 rule over recorded checks and its copy are not built, an item on the V2 switch checklist
**Area:** Venues | UI/UX | Brand

---

## Problem

Reading the table of current badges on 13.12, Paweł found every badge self-explanatory except "Sprawdzona karta". In V1 it means one thing: the admin ticked `is_verified` and the check is under 180 days old, and the public copy says the card was checked "pozycja po pozycji". The meaning he wants is different, and only V2 can deliver it: owners and automated checks do not exist in V1. Showing the V1 version at launch would teach visitors a promise that V2 then replaces.

## Options considered

Keep the admin-only badge in V1 and redefine it in V2. Hide it until V2 behind the owner switch. Hide it behind a switch of its own.

## Decision

Paweł: the badge "is like a UNI guarantee it's checked. Whether it's the admin, automated system or owner." And: postpone it until V2 "so it clarifies then". It opens with `UNI_OWNER_ACCESS`, not a switch of its own, because its V2 meaning depends on owner checks: without owners it would be the V1 meaning again.

## Rules

With the switch off no public page shows the badge, explains it, counts it or filters by it: the venue page, tiles, list rows, map pins, the discovery filter (a `?sprawdzone` link is ignored), the city page's count, the homepage's certainty card and summary sentence, /slownik, /jak-to-dziala and /regulamin. The admin keeps recording checks; they count as evidence when V2 opens. Every public surface reads one gate, so V2 changes the rule in one place. Before the switch: decide what an owner check is (managing the venue, or an explicit action such as "Nadal w ofercie") and what an automated check is (the menu source re-read and matching above some threshold), build the badge as a rule over recorded checks rather than the flag, and rewrite the copy it brings back. The badge then expires the same way whoever checked; a different window per source would be a provenance label by another name.

## What this prevents

A public promise reversed after launch, and V1 resting on a manual re-check every 180 days that the final system is not meant to need.

## Revisit when

The V2 badge step: the two open questions above, then the copy. Or sooner, if visitors in V1 visibly miss a trust signal the dates do not give.

---

*See also: [[decisions/product/badges-are-rules-over-recorded-evidence]] · [[decisions/product/badge-copy-does-not-say-who-checked]] · [[decisions/product/what-the-badges-claim]] · [[decisions/product/owner-panel-ships-behind-one-switch]] · `roadmap/v2-switch-checklist.md`*
