---
description: "A second city's sourcing is switched on when Warsaw's lists are exhausted (the permit register done, Overture's places with a website checked), not on claimed venues or traffic; Kraków first, then Trójmiasto, Wrocław, Poznań. Replaces the '100 venues + 30 claimed' trigger."
---

# A second city opens when Warsaw's lists are exhausted

**Date:** 2026-12-01
**Status:** Decided by Paweł, 01.12: "Replace it with Warsaw's lists are exhausted"
**Executed:** standing rule; the sourcing becomes city-aware in phase 1 of the 01.12 plan
**Area:** Venues | Sourcing

---

## Problem

The record said a second city follows when Warsaw reaches 100+ venues, 30+ claimed, and organic traffic proves the model (launch plan; V3 entry gate row 2; BRD V2 unlock). Claims are V2, behind `UNI_OWNER_ACCESS`, so "30 claimed" cannot happen in V1, and organic traffic takes months to show. The trigger could never fire. Meanwhile Overture made a city's places available in seconds, so the real limits became Paweł's review time and density, not data.

## Options considered

Top 3, 5, 7 or 10 cities at launch. Warsaw only up to 100 venues. Warsaw only, as many venues as the lists give. Keep the claims-and-traffic trigger.

## Decision

**Warsaw first, as complete as its lists allow; the next city opens when Warsaw's lists are exhausted.** Many thin cities would publish hundreds of near-empty pages, which Google's spam policy names as doorway abuse ("pages targeted at specific regions or cities that funnel users to one page"), and it judges new pages by the domain's other pages. The product promise is density (several options near you tonight), and the review time is about 4.5 minutes a venue: Warsaw complete is about 25–40 hours, the top five cities about 80–100. A fixed 100 is arbitrary: every Warsaw venue improves every Warsaw page until the lists run dry.

## Rules

"Exhausted" means the permit register has been searched to its end, Overture's Warsaw places with a website have had the free check, and what remains (places without a website or a permit) gives almost nothing per search. The order after Warsaw is Kraków, Trójmiasto as one cluster (Gdańsk, Gdynia, Sopot), Wrocław, Poznań, by Overture's food and drink places with a website (2,268, ~2,700, 1,412, 1,317 on 01.12). Opening a city means switching on its sourcing profile; its pages are indexed only from 20 venues ([[decisions/product/a-city-page-is-indexed-from-twenty-venues]]). The launch itself is unchanged: production goes public in Warsaw and keeps growing there.

## What this prevents

A trigger that cannot fire, and the opposite failure of opening cities faster than they can be made dense, which would spend the new domain's reputation on thin pages.

## Revisit when

Keyword Planner volumes show a city outside the order with clearly more demand, or review per venue falls far enough (AI answers at Wyodrębnij) that two cities can be worked at once.

---

*See also: [[decisions/product/a-city-page-is-indexed-from-twenty-venues]] · [[decisions/product/sourcing-reads-the-city-from-its-profile]] · [[decisions/adr/ADR-012-automated-venue-sourcing]]*
