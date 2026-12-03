---
description: "03.12: the menu files the sourcing pipeline fetches (PDFs, images, pages) are left out of the nightly backup; the database keeps what was read from each, and a menu is fetched again on its own cycle."
---

# Fetched menu files stay out of the nightly backup

**Date:** 2026-12-03
**Status:** Decided
**Executed:** 2026-12-03 — v0.1.46, deployed to the home server; `config/backup.php` excludes `storage/app/private/sourcing/menus`, a test pins it, `database/schema.md` notes it
**Area:** Infrastructure

---

## Problem

The old home server's nightly backup grew from 126 MB to 389 MB in one day. Opened on the PC, 545 MB of the 590 MB inside were fetched menu files (126 PDFs alone made 394 MB, the largest 20 MB), from the 364 menu searches of 02.12. The app keeps one file per candidate, about 0.9 MB each, so with 1,500 Warsaw menus each zip would be about 1.3 GB. Backups are capped at 5 GB in all, so only about three would be kept, which quietly replaces the intended seven daily and four weekly copies.

## Options considered

Keep menu files in the backup and raise the 5 GB cap (more disk and off-site storage, growing with every city); leave them out.

## Decision

Paweł (03.12): "leave the menu files out of nightly backup." The database already holds what was read from each menu, its address, hash and dates, and the pipeline fetches menus again on their check cycle. The backup is for restoring the site, not for archiving other people's menus.

## Rules

Only `storage/app/private/sourcing/menus` is excluded; every other private file (saved site pages, Overture extracts, uploads) stays in. A menu that disappears from the web after it was read cannot be re-read "z obrazami" from a restored backup; its lines in the database are unaffected.

## What this prevents

A backup policy of seven days and four weeks silently shrinking to three days as the catalogue grows, and off-site storage paid for menu PDFs that can be fetched again.

## Revisit when

If re-reading old menus from their original files ever becomes a feature, or menus start vanishing from the web before they are read.

*See also:* [[decisions/product/the-old-home-server-is-kept-as-a-detached-backup]]
