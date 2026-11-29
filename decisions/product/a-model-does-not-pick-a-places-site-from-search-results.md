---
description: "Source B keeps its rules for choosing a place's own site; a model picking the link from Brave's results was measured on 40 misses and 15 hits and found no readable site the rules miss. Scraping Brave's web page with a browser is out. The one fixable miss, a short name with a sign (U&MI written UMI), was fixed."
---

# A model does not pick a place's site from search results

**Date:** 2026-11-29
**Status:** Decided
**Executed:** 2026-11-29, v0.1.28 on the home server (the name fix); the model step was not built
**Area:** Sourcing

---

## Problem

Paweł asked whether a browser could run Brave searches and Haiku could judge the links. Since v0.1.25 took 34 directory pages as venue sites, the rules for choosing a site have grown stricter (the name in the domain, a homepage that reads as a venue), and each rule turns some real sites away too. If a model judged "is this the place's own site?" better than the rules, it could find venues the rules lose.

## Options considered

Scrape Brave's search page with Playwright and send the links to Haiku. Send the results the Brave API already returns (address, title, snippet) to Haiku, as a fallback or alongside the rules. Keep the rules and look at why they miss.

## Decision

**Keep the rules; no model step.** Scraping is dropped first: the API costs $0.005 a place (about $14 for the whole licence list), the search page blocks automated browsers, and Brave sells the API so that people don't scrape it. Paweł then chose to measure Haiku on the API's results (judging that Brave's clause against "evaluating AI services" targets companies building AI products, not this) and, alongside, to diagnose the misses. On 15 places the rules had found, Haiku chose the same domain every time. On 40 misses it found 11 real sites, and none could be added: four refuse UNIbot, three are drawn by JavaScript, one gives an address other than the register's, one today's rules find anyway, one Haiku itself doubted, and one, U&MI, was a fault of ours. Haiku cost about $0.0005 a place; it is accurate, it just has nothing left to find.

## Rules

A place's site is chosen by the rules in `FindVenueSiteAction`: up to 8 domains from 20 results, the place's name and the register's street and number on the page. A name with no word of four letters or more is also found written without its signs ("U&MI" as "UMI"), as a whole word. Brave's web page is never fetched; only its API is called. Brave's results are passed to no model and stored nowhere.

## What this prevents

A paid model step that adds no venue, a scraper that breaks with every page change, and loosening the address check, which is what keeps directory pages out.

## Revisit when

Misses grow for a reason a model could fix, such as many sites whose address only a person could match, or a model can read pages drawn by JavaScript cheaply.

---

*See also: [[decisions/product/a-chains-branch-page-can-be-a-places-site]] · [[decisions/product/a-site-that-refuses-unibot-is-noted-not-missed]] · [[decisions/adr/ADR-012-automated-venue-sourcing]]*
