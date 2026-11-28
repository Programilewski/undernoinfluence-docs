---
description: "When a licence-register place's own site (its name in the domain) refuses UNIbot by robots.txt or a text-and-data-mining reservation, the place's note says so and the site is never retried; a refusing site without the name is counted in the miss note. Refusals are no longer hidden among 'no page gives the address'."
---

# A site that refuses UNIbot is noted, not missed

**Date:** 2026-11-28
**Status:** Decided
**Executed:** 2026-11-28, v0.1.25 on the home server
**Area:** Sourcing

---

## Problem

Source B's note for a place whose site wasn't found said "none of the N checked pages gives the name and address", whether the pages lacked the address or refused to be read. On 28.11 a second search with Claude's web search on 20 missed places found six own sites that UNIbot may not read (three robots.txt, one text-and-data-mining reservation, a 404, one that wouldn't load). So the 45% "site found" figure mixed two different things, places with no site and sites UNI respects a refusal from.

## Options considered

Keep one note. A new column for the refusal. A note of its own when the place's own site refuses, and a count in the miss note for other refusing sites.

## Decision

**A note of its own.** Paweł asked for it on 28.11 ("do both fixes"). A refusal is an answer, not a failure: UNI doesn't read the site, and doesn't try again later as it does with a site that is down.

## Rules

A site carrying a word of the place's name that refuses by robots.txt or a TDM reservation gives the note "Strona z nazwą lokalu nie pozwala UNIbotowi się czytać (robots.txt lub zastrzeżenie TDM) — UNI jej nie czyta." A site that is down still comes first, with its retry. A refusing site without the name adds "(N nie pozwala UNIbotowi się czytać)" to the usual miss note. No refusal is ever retried by itself.

## What this prevents

A measured hit rate that hides refusals, and effort spent searching harder for sites that are found but closed to UNI.

## Revisit when

Refusals become a large share of the misses: then it is worth asking whether those venues want to be listed some other way (V2, owners).

---

*See also: [[decisions/product/a-chains-branch-page-can-be-a-places-site]] · [[decisions/adr/ADR-012-automated-venue-sourcing]]*
