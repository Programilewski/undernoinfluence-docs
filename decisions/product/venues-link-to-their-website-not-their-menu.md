---
description: "14.12: a venue page links to the venue's own website with a \"Strona lokalu\" button after Nawiguj, never straight to a menu file; the website leaves the contact list; the note above the menu keeps \"Pełną kartę znajdziesz na stronie lokalu\"."
---

# Venues link to their website, not their menu

**Date:** 2026-12-14
**Status:** Decided
**Executed:** yes, 14.12 (not yet released)
**Area:** Venues | UI/UX

---

## Problem

The full menu lives on the venue's site, and the venue page had no clear way there: the website was one line in the contact list. A direct "Pełna karta" link to the menu file was proposed on the pre-production list and built the same day.

## Options considered

A "Pełna karta" link to the menu file or page. A button to the venue's homepage. Both.

## Decision

Paweł first said "add it", then reversed it once built: "We link to the website", because "sometimes the menu might expire, be deleted etc." A homepage stays; a menu's address does not.

## Rules

The venue page has a "Strona lokalu" button: a full-width outlined row under Nawiguj on a phone, beside it on a desktop. It opens the homepage through the counted website redirect, never a menu file. The website is linked once, as that button, and leaves the contact list. No public page links to a menu file.

## What this prevents

Dead links a month after launch, as menus are replaced, and a visitor landing on a stale PDF UNI pointed them to.

## Revisit when

Venues publish menus at stable addresses (V2 owners could supply one), or visitors visibly fail to find the menu from the homepage.

---

*See also: [[decisions/product/outbound-website-links-carry-only-our-tags]] · [[decisions/product/the-tile-keeps-the-visitor-in-uni]]*
