---
description: "Places whose website no list gives are searched with Brave in this order: full-bar permit holders (A|B|C), other permit holders, places without a permit. Nothing is excluded; the register's permit types are kept on the listing."
---

# Full-bar permit places are searched first

**Date:** 2026-12-01
**Status:** Decided by Paweł, 01.12: "Full-bar permits first"
**Executed:** yes, v0.1.34 (01.12): `place_listings.search_rank` (1 permits A+B+C, 2 any other, 3 none, written by each list's importer), the candidate's rank = its current listings' lowest, `FindVenueSiteAction::next` orders by it. Rehearsed on a copy of the home server's database with items.csv: 1,697 places rank 1, 915 rank 2.
**Area:** Sourcing

---

## Problem

Brave queries run in import order, and the register's permit types were never saved. On the 100 places searched by 01.12, full-bar places (A|B|C) gave 7 venues from 67; beer- or wine-only places gave 0 from 33. Paying for those first spends money and Google's free monthly requests on the least likely places.

## Options considered

Keep the import order. Exclude beer- or wine-only places. Order by permit type.

## Decision

**Order, don't exclude.** The sample is too small to drop a third of the register (about 870 places), and a 0.0 beer needs no permit, so every place stays in the queue. Overture's places without a permit (Paweł, 01.12: "permit holders first, others later") come after all permit holders.

## Rules

A place whose website a list gives gets the free check first, whatever its permit. Brave then takes, in order: places with permits A, B and C; other permit holders; places with no permit. Within each group the order is unchanged. The register's permit types are saved on its listing and shown in Miejsca z list. A chain searched once for all its branches is a separate idea, not decided.

## What this prevents

Paying first for the places least likely to have an alcohol-free drink on their menu.

## Revisit when

Two or three hundred more places have been searched: if beer- or wine-only places still give almost nothing, consider stopping there; if they give as much as the others, drop the order.

---

*See also: [[decisions/product/a-place-is-one-candidate-however-many-lists-name-it]] · [[decisions/adr/ADR-012-automated-venue-sourcing]]*
