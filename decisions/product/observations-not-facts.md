---
description: "07.12: UNI stores observations, not facts — every figure read off a menu carries its source and its date, so old data is never wrong, only old; a menu's age is the evidence for it (printed date, file metadata, page date, upload path, archive, first seen), most trusted first."
---

# Store observations, not facts

**Date:** 2026-12-07
**Status:** Decided
**Executed:** 2026-12-07 for menus — `menu_sources.date_evidence` keeps every date a file and its page give, with its source; the printed date joins it when the menu is read; refreshes date a page that went silent. Archive lookups and the WordPress media API are not built yet
**Area:** Data Model | Sourcing

---

## Problem

The 09.2026 objection to prices was that a stale price is a specific, checkable claim that is wrong. The same holds for anything read off a menu: many venues' menus are old WordPress PDFs, and a reading done today of a menu printed in 2022 describes 2022. A single date per menu, or none, makes every figure read from it look current when it may not be.

## Options considered

Store each figure as a current fact and trust the refresh to correct it. Store one date per menu. Store each figure as an observation linked to its menu, and keep every piece of date evidence the menu offers, each with its source.

## Decision

**Every figure UNI reads is an observation: what a given menu said, and how old that menu is on the evidence.** Old data is then never wrong, only old, and a report can choose how old is too old. A menu's age is kept as all the date evidence it gives, each with where it came from and what it means (made, uploaded, changed), rather than one date.

## Rules

The evidence, most trusted first for when a menu was made: the date printed on the menu itself; a web-page menu's own date; a live ordering platform's menu, current when fetched; the file's export date (PDF or photo metadata); the upload date on the venue's site (the WordPress path, or its media API); the archive's record of the same file ("existed since", Wayback Machine or Common Crawl); UNI's own first-seen and unchanged-since; sitemap `lastmod`; the server's Last-Modified; content clues (a catalogue product's launch year, a footer's year), the weakest. Each date is kept with its source; the best "made" date is chosen when it is read, never stored as the only one. Dates from Google Business photos, Facebook or Instagram are not used (their terms), nor anything from search results that may not be stored. Archive lookups and the WordPress media API are built only after testing on real sites. A menu's age is never shown publicly as "the menu's date" without a decision of its own.

## What this prevents

A years-old menu passing as today's in a report, a price comparison or a gap map. It also prevents the opposite error: throwing data away because it might be old, when its age is something UNI can see.

## Revisit when

The archive lookups are tested (whether the Internet Archive's terms allow them at UNI's volume), or a public page needs to say how current a menu is.

---

*See also: [[decisions/product/the-whole-menu-is-read-and-kept]] · [[decisions/product/price-is-not-tracked]] (amended 07.12)*
