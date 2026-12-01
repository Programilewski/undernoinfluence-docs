---
description: "A city's landing page is indexed and in the sitemap only from 20 active venues; below that it is noindex, follow. District and district × category pages keep their gate of 3. Amends empty-landing-pages-noindex, which indexed a city page from its first venue."
---

# A city page is indexed from twenty venues

**Date:** 2026-12-01
**Status:** Decided by Paweł, 01.12: "City indexing gate, make it 20"
**Executed:** yes, v0.1.37 (01.12): `uni.min_venues_for_indexable_city` = 20, `SeoCluster::cityIsIndexable`; the city page and its city × category pages are noindex, follow below it and left out of the sitemap (CityGateAndPagesTest).
**Area:** UI/UX | Venues

---

## Problem

A city page is indexable from its first venue ([[decisions/product/empty-landing-pages-noindex]]). That was harmless with one city. With sourcing city-aware and 25 cities in the table, a city opened with five venues would put a thin landing page, and the category pages under it, into the index of a new domain. Google's spam policy describes "substantially similar pages that are closer to search results than a clearly defined, browseable hierarchy" and presumes new pages match the domain's quality.

## Options considered

Keep 1. A gate of 10, 20 or 50 venues. Gate by districts covered instead of venues.

## Decision

**20 venues.** It is the point where a city page lists real choice across several districts rather than a handful, and Warsaw passes it within the first sourcing rounds. District and district × category pages keep their existing gate of 3 (`uni.min_venues_for_indexable_district`), which already protects the smaller pages.

## Rules

A city page with fewer than 20 active venues (the shared "active venue" definition, canaries excluded) renders normally with `noindex, follow` and is left out of the sitemap; at 20 it becomes `index, follow` and enters the sitemap, with nothing to do by hand. The number lives in `config/uni.php` beside the district gates. City × category pages follow the city page's gate. The national category pages keep their own rule ([[decisions/product/national-category-pages-wait-for-a-second-city]]).

## What this prevents

A new city's thin pages lowering how Google judges the whole domain, Warsaw included.

## Revisit when

Search Console shows a city page under 20 venues receiving impressions it cannot earn while noindexed, or Warsaw's own pages lose ranking after a second city opens.

---

*See also: [[decisions/product/empty-landing-pages-noindex]] · [[decisions/product/a-second-city-opens-when-warsaws-lists-are-exhausted]]*
