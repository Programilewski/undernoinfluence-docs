---
description: "17.12: the offer history keeps a product's name, category and style from that day, every confirmation and every check that found a menu unchanged; a deleted product is logged as removed from each venue, and trends ignore it."
---

# The offer history keeps what a drink was that day

**Date:** 2026-12-17
**Status:** Decided
**Executed:** 2026-12-17 in code, on the branch `performance-audit-fixes` (not merged, not deployed). The home server's existing database needs its list of allowed actions widened first (the SQL is in the 17.12 journal, Session 2)
**Area:** Data Model | Analytics

---

## Problem

What venues pour, and how it changes, is the part of UNI's data that can be sold soonest. The history stored only a product's number. Renaming a product, moving it to another category or deleting it changed or erased its past. Each confirmation overwrote the one before, so "still there after eight months" could not be shown.

## Options considered

Refuse to delete a product that venues carry, and retire it instead. Allow deletion and write the history. For confirmations: keep only the latest date, or a row for each.

## Decision

Paweł asked for the audit's findings to be fixed. The history now describes the drink as it was that day and keeps every confirmation. Deleting stays possible and is logged for each venue. Whether to forbid it is still Paweł's question; the history had to be right either way.

## Rules

A confirmation has its own action and never counts as a trend. So does a whole menu found unchanged, whether by the weekly check or by "Oznacz jako sprawdzone". A deletion is our own clean-up: the rows say so, trends ignore them, the venue's offer is not marked fresh because nobody looked at its menu, and a venue left with nothing goes offline at once. Reports read the category a product had when it was added.

## What this prevents

A market history that changes whenever the catalogue is tidied, and a report that cannot say how long a drink stays on a menu.

## Revisit when

Paweł decides whether a product in use may be deleted at all.

---

*See also: [[decisions/product/offer-logs-record-knowledge-not-authorship]] · [[decisions/product/personal-data-expires-rows-do-not]] · [[decisions/product/producers-pay-for-reports-venues-stay-free]] · [[decisions/product/price-is-not-tracked]]*
