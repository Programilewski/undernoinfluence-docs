---
description: "The values in config/uni.php stay in code; nothing moves to an admin settings page. They are product rules with records behind them or technical limits, and settings in a database would not travel from the home server to production. The sourcing blocklist stays in code too, since Paweł expects to add only a domain or two."
---

# Settings stay in code

**Date:** 2026-11-29
**Status:** Decided
**Executed:** standing rule
**Area:** Admin

---

## Problem

Paweł asked which of the app's options should live in the admin panel instead of code. The admin panel already holds what he works with: search templates, each venue's check interval, the catalogue, categories, per-venue switches. What remains in `config/uni.php` could be made editable there.

## Options considered

A settings page for the values in config. Only the sourcing blocklist editable in the admin (a base list in code plus additions, a "Zablokuj domenę" button). Nothing.

## Decision

**Nothing moves.** The values are of two kinds: product rules with a decision record behind them (offer freshness, the 3-venue indexing threshold, verification validity), which should change with a record and a commit, not silently; and technical limits that go with the code and its tests. Each environment has its own database, so a value tuned on the home server would not reach production, while config travels with every deploy. The blocklist, the one list that grows with use, was weighed and left: Paweł expects to add one or two domains, rejecting a candidate already blocks its domain for good, and the rest are found in diagnostics and added in code.

## Rules

A new tunable value goes in `config/uni.php` (with `.env` only for what differs between environments). Data a person works with goes in the database with its own admin screen.

## What this prevents

Product rules changed without a record, and tuning on the home server silently lost at production.

## Revisit when

Paweł starts adding blocked domains regularly, or a value has to change between deploys.

---

*See also: [[decisions/product/a-chains-branch-page-can-be-a-places-site]]*
