---
description: "14.12: the discovery page's seven address parameters (kategorie, typ, sprawdzone, wlasciciel, zero, aktualnosc, sortuj, plus szukaj) are kept as they are and become a contract once links are shared."
---

# The discovery filter names are final

**Date:** 2026-12-14
**Status:** Decided
**Executed:** nothing to build
**Area:** UI/UX | SEO

---

## Problem

The pre-production list asked whether the discovery page's address parameters should be renamed before launch: once links are shared, a rename breaks them.

## Options considered

Rename some for clarity before launch. Keep them all.

## Decision

Paweł: "Keep them all."

## Rules

`kategorie`, `typ`, `sprawdzone`, `wlasciciel`, `zero`, `aktualnosc`, `sortuj` and `szukaj` stay. After launch a rename keeps the old name working. `sprawdzone` is ignored while the badge waits for V2 but keeps its name.

## What this prevents

Shared and indexed links breaking after launch.

## Revisit when

A new filter needs a name; it follows the same plain-Polish style.

---

*See also: [[decisions/product/sprawdzona-karta-waits-for-v2]]*
