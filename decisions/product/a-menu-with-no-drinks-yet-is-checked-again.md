---
description: "A read menu without a venue where no line could count ('Na razie brak napojów') is checked again every 28 days, after venues' own menus in the daily batch; a changed menu is read again and shows its new verdict. 'No alcohol-free drinks on the menu' is no longer a reason to reject a place."
---

# A menu with no drinks yet is checked again

**Date:** 2026-11-29
**Status:** Decided
**Executed:** 2026-11-29, v0.1.29 on the home server
**Area:** Sourcing

---

## Problem

Most menus have no alcohol-free drink: of 100 licence-list places, 19 menus, 4 with alcohol-free lines. Such a menu stayed in the library but was never looked at again, because the daily check only covers menus with a venue; and rejecting the place with "Brak pozycji bezalkoholowych w karcie" was final and deleted the menu file. A place that adds a 0.0 beer next season would never be noticed. Paweł asked whether discarding these was a waste.

## Options considered

Leave them. Check them every 14, 28 or 90 days. Keep the rejection reason.

## Decision

**Every 28 days, and no rejection for it.** Paweł asked for the check and chose 28 days, recommended over 14 and 90. 14 days doubles the requests for menus that change with the seasons, and would push a full licence list (about 500 such menus) past the daily batch of 50 shared with venues; 90 days misses a spring menu. A page that looks changed without being so costs a paid re-reading, which stays at a few dollars a year at 28 days.

## Rules

A menu is checked again when it has a stored file and has been read, has no venue, its place is neither approved nor rejected, its verdict is "Na razie brak napojów", and 28 days have passed since its last check. It runs in the daily 04:30 job after venues' own menus, filling what they leave of the batch. An unchanged menu only renews its date; a changed one is read again (about $0.004) and its new verdict shows in the library. A menu waiting for decisions is not checked. "Brak pozycji bezalkoholowych w karcie" is not offered as a rejection reason any more. On 29.11 no place on the home server had been rejected for it, so nothing had to be restored.

## What this prevents

A venue lost for good because its menu had no alcohol-free drink on the day it was read.

## Revisit when

Re-readings show many pages that look changed without being so, or a full list of such menus no longer fits the daily batch.

---

*See also: [[decisions/product/a-menus-verdict-says-what-to-do-next]] · [[decisions/product/a-rotating-menu-is-checked-more-often]] · [[decisions/adr/ADR-012-automated-venue-sourcing]]*
