---
description: "A place on a list that is already in UNI (same street and number, and a name in common, as a venue or a candidate waiting for approval) is rejected as its twin before any site search or list-site check, so no paid search goes on a place UNI already has; the address alone is never enough."
---

# A place already in UNI is not searched for again

**Date:** 2026-12-02
**Status:** Decided by Paweł, 02.12 ("do as recommended")
**Executed:** yes, v0.1.39 on the home server (02.12) — `FindVenueSiteAction::leaveOutTwins`, run at the start of every site search, list-site check and automatic re-try; "Sprawdź strony z list" lost its 500 cap in the same change.
**Area:** Sourcing | Venues

---

## Problem

The permit register and Overture name places UNI already has. A venue found through its own site, or a candidate waiting for approval, has its twin on a list as a separate candidate, because the merge only joins new mentions and the 66 older same-address pairs were deliberately not merged after the fact. Each twin waits for a paid search that can only find the same place again. On the home server on 02.12 there were ten: The One Warsaw, Seafood House, Munja and Kamanda Lwowska (twins of venues), and Przystanek Bemowo, Piano Bar, Pikanteria, Bierhalle, Letnisko and Południk Zero (twins of candidates waiting for approval).

## Options considered

Reject the twins by hand in Kandydaci: about ten clicks today, but every new list import brings more. Leave them: each costs a search that finds nothing new. Make it a rule over the recorded addresses and names.

## Decision

It is a rule. A waiting place whose street and number are those of a venue or of a candidate waiting for approval, and whose name the merge's own name test finds in common with it, is rejected as its twin before anything is checked or sent. It fits the final-system-is-autonomous principle: a rule over recorded evidence, not a click a person keeps making.

## Rules

The match is the merge's: the same street and number however written ("ul. Mazowiecka 2 / 4" is "Mazowiecka 2/4"), and at least one name word in common once kind words ("Bar", "Restauracja") and place names ("Warsaw", "Wilanów") are set aside. The address alone never makes a twin, since one food hall holds thirty places at one number (Hala Koszyki, Koszykowa 63), and the same name at another address is a chain's other branch, not a twin. The twin is rejected with the reason "Ten sam lokal co …" naming the venue or candidate and its number, so a wrong match is visible in Kandydaci and can be restored. A run counts its twins as skipped. The rule runs wherever a place would be searched for or checked: "Znajdź strony lokali", "Sprawdź strony z list", and the automatic re-tries.

## What this prevents

Paid searches spent finding places UNI already lists, and a person rejecting the same kind of duplicate after every import.

## Revisit when

A rejected twin turns out to be a different place more than rarely. Południk Zero against Południk 2.0 (one word in common) is the case to watch, as it may be a rename or a different place.

See also: a-place-is-one-candidate-however-many-lists-name-it, full-bar-permit-places-are-searched-first.
