---
description: "16.12: an owner's label photo (\"Nie widzę mojego produktu\") is a JPEG, PNG or WebP of at most 8 MB, stored on the private disk under proposals/; SVG is refused because it can carry script."
---

# An owner's label photo is a JPEG, PNG or WebP of at most 8 MB

**Date:** 2026-12-16
**Status:** Decided
**Executed:** 2026-12-16 — in the code, behind `UNI_OWNER_ACCESS`
**Area:** Venues

---

## Problem

The owner panel's "Nie widzę mojego produktu" lets an owner upload a photo of a label. Checking the site against twenty attacks found the field accepted any image, SVG included, which can carry script, and had no size limit, so one upload could fill the disk. It also relied on defaults for where the file went and who could read it.

## Options considered

Keeping `image()` alone; allowing SVG and sanitising it; raster formats only with a size limit; a size limit without a type limit.

## Decision

Paweł: "do the number 2". A label photo is a JPEG, PNG or WebP of at most 8 MB. It is stored on the private disk under `proposals/`, named explicitly rather than by default, so only a signed link reaches it.

## Rules

No vector formats on any owner upload. The private disk stays outside the public folder. A test holds each part: a photo lands privately under `proposals/`, an SVG is refused, 8193 KB is refused.

## What this prevents

Script in an uploaded image running in an admin's browser; one upload filling the disk; a later change of default visibility publishing owners' photos.

## Revisit when

Owners need another format (HEIC from iPhones is the likely one), or the panel opens in V2 and uploads get scanned.

---

*See also: [[decisions/product/php-is-limited-per-visitor]]*
