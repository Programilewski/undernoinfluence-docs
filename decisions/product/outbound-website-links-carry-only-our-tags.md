---
description: "14.12: a click to a venue's website carries utm_source=undernoinfluence.pl and utm_medium=referral and nothing else; the stored address is sent up to its path, its query, fragment and credentials dropped; directions, maps and Instagram stay untagged."
---

# Website links carry only our own tags

**Date:** 2026-12-14
**Status:** Decided
**Executed:** yes, 14.12 (not yet released)
**Area:** Venues | Analytics

---

## Problem

Paweł wants venue owners to see the traffic UNI sends them, which needs a UTM tag on the website link. Stored addresses often carry other parties' parameters (another site's utm_source, click ids, session ids), which would take the credit or break the page.

## Options considered

Append our tags to the stored address as it is. Add campaign and content tags as well. Strip the address to its path and add only our two tags.

## Decision

Paweł: "We never share the others sources utms or other parameters that will break traffic, we add only the link and our strictly controlled parameters."

## Rules

The website redirect sends the stored address up to its path (scheme, host, port, path), dropping its query, fragment and credentials, and adds `utm_source=undernoinfluence.pl` and `utm_medium=referral`, from config `uni.website_utm`. Medium "referral" so Google Analytics files the visit under Referral, not Unassigned. No campaign or content tag: they would only describe UNI's layout. Directions, maps and Instagram links are not tagged.

## What this prevents

Another source taking the credit for a UNI visit, a parameter UNI does not control breaking the venue's page, and tags that leak how UNI's pages are built.

## Revisit when

A venue needs a deep link that only works with its query string, or owners ask for campaign-level detail.

---

*See also: [[decisions/product/venues-link-to-their-website-not-their-menu]] · [[decisions/product/internal-traffic-is-not-counted]]*
