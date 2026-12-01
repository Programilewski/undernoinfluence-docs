---
description: "The first production deploy waits for the seven-phase plan of 01.12 (city-aware sourcing, AI at Wyodrębnij, listings, Overture, one source per rule, public site at scale, true copy): before production, migrations are edited in place and only the home server's data moves."
---

# Production waits for the pitstop

**Date:** 2026-12-01
**Status:** Decided by Paweł, 01.12: "prod after phase 7"
**Executed:** the seven phases are built and on the home server, 01.12: v0.1.32 (1), v0.1.33 (2), v0.1.34 (3), v0.1.35 (4), v0.1.36 (5), v0.1.37 (6), v0.1.38 (7). Left before production: Paweł's look at the phase 7 copy and the district phrases on the home server, the DuckDB role run on the home server, and the Overture import measured there.
**Area:** Release

---

## Problem

A month of decisions (two sources, AI lookups, tasting notes, Overture) left the code with Warsaw written into it, rules repeated in several places, lists capped at 100, an ungrammatical description on every venue page and statements on the site that are no longer true. Each is cheap to fix before the first production deploy, when migrations can still be edited in place, and costs a data migration after it.

## Options considered

Launch now and fix live. Launch after only the copy and the grammar fix. Launch after the whole plan.

## Decision

**After the whole plan, about two weeks.** Doing it before production is what keeps it cheap, and nothing in it waits on anyone but Paweł's review time, which runs in parallel from phase 2.

## Rules

The phases, in order, each a release on the home server that can stand alone: (0) these records; (1) sourcing for any city, with every name that fixes a city, a vendor or a source renamed for what it does; (2) AI answers at Wyodrębnij; (3) listings and merging, the register moved without losing the home server's state; (4) Overture as the second list, DuckDB through Ansible; (5) one source for each rule (category slugs, venue types, prices, freshness, retention, contact address, time zone, event names, untested admin screens); (6) the public site at scale (pagination, the city gate of 20, the district locative, chain titles, indexes, icons); (7) true copy and PostHog options pinned. Each phase is planned in detail and approved before it is built, and ends with the full suite green (1,643 tests on 01.12). Policies for every admin screen wait for a second admin. The detail of the 01.12 scan is in that day's journal.

## What this prevents

Paying for each of these later as a migration on live data, and launching a site that says things that are not true.

## Revisit when

A phase grows past two sessions, or a reason appears to be public sooner (Dry January's season starts in December).

---

*See also: [[decisions/product/a-second-city-opens-when-warsaws-lists-are-exhausted]] · [[decisions/product/nothing-false-is-published-to-a-visitor]]*
