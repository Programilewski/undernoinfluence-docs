---
description: "03.12: the public copy and the landing pages are written once, just before production, after the system is proven to work; copy never blocks runbook 5.2 or the rehearsal."
---

# Public copy is written last, once

**Date:** 2026-12-03
**Status:** Decided
**Executed:** standing rule — the copy pass is the last step before Phase 7
**Area:** Brand | UI/UX

---

## Problem

Runbook 5.2 and the production-day rehearsal came up with the copy of the public pages still to be finished. Writing it now means rewriting it every time what the site shows changes, and what it shows is still being proven on the home server.

## Options considered

Finish the copy before 5.2, so the rehearsal runs on final pages; write it in parts as each page settles; write it all once, just before production, after the system works.

## Decision

Paweł (03.12): the copy is the part he is least worried about; once he is sure the system works as it is supposed to, he writes it. If the idea of showing something changes, the copy changes with it, and he does not want to go over it several times. So the copy is written once, just before production, and nothing in 5.2 or the rehearsal waits for it.

## Rules

A copy question found during 5.2 or the rehearsal is noted for the copy pass, not fixed then, unless the page says something untrue that misleads a tester. The copy pass happens after the rehearsal and before the production deploy, and it follows [[decisions/product/v1-copy-truth]] and [[decisions/product/landing-page-copy-comes-from-the-data]].

## What this prevents

Writing the same pages two or three times while the system under them still moves, and holding up the rebuild for words.

## Revisit when

If production gets a date that leaves no room for a copy pass after the rehearsal.


## Amended 2026-12-14

On Paweł's request a copy pass was run on 14.12 across the public pages (his humanizing brief: natural Polish, no AI transitions, change only what needs changing), followed by the visitor-not-builder sweep ([[decisions/product/public-copy-speaks-to-the-visitor]]). Whether this replaces the planned pre-production pass or that pass still runs over the finished system is open; the legal pages were not touched and stay in it.

*See also:* [[decisions/product/one-page-says-how-uni-works]], [[decisions/product/production-waits-for-the-pitstop]]
