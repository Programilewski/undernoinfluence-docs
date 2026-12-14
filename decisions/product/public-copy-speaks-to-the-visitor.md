---
description: "14.12: every public line is written for a stranger on a phone: no \"UNI\" (the name is Under No Influence; titles end \"| Under No Influence\" or drop the brand), no notes about how the site is built (legends, \"w bazie\", \"katalog\", \"przełącznik\"), no volunteered statements about money or alcohol policy, no promises about the data; a test guards it."
---

# Public copy speaks to the visitor, never to the builder

**Date:** 2026-12-14
**Status:** Decided
**Executed:** 2026-12-14 — on the PC and pushed, not yet released (home server on v0.1.53); guarded by `CopyForVisitorsTest`
**Area:** Brand | Content | Public site

---

## Problem

Paweł, 14.12: "I see a tendency from your side where you put the copy to the site as if I am the target, like the name of the route jak działa UNI, nobody will know what UNI is, we use under no influence mostly, same with the legend info from homepage you recently deleted. It was a sentence directed to me." Lines written by the builder for the builder had spread over the public pages: the internal short name, explanations of the site's own mechanics ("Na mapie są dwa przełączniki", "Lokali w bazie", "Katalog uzupełniamy ręcznie"), a demo legend ("Podgląd interfejsu — przykładowe dane"), and statements nobody asked for (a sentence about how the site earns money, an opinion on alcohol regulation). Each reads as AI-written to a stranger and tells them nothing they need.

## Options considered

Fix the lines Paweł pointed at. Run a copy pass page by page with a list of the patterns and a test that keeps them out.

## Decision

The second. Every public page is read as a stranger on a phone reads it, and any line that only makes sense to someone who built the site is rewritten or cut. The name in public is Under No Influence; "UNI" stays an internal word.

## Rules

No public page says "UNI", in text or in its title. A title ends "| Under No Influence" when the whole stays within 65 characters, and drops the brand otherwise (never a shortened brand). Pages do not explain the site's internals: no "baza", "katalog", "przełącznik", "przypisana dzielnica", no legends saying what a preview is. No sentence volunteers how the site earns money or a view on alcohol policy; a sentence like that is cut, never polished (see the no-paid-placement page section, which says only that nobody pays for a place on the list). No line promises what the data cannot keep (Paweł, 14.12: "you keep making promises"): not "aktualne karty", not "prawdziwa karta", not "każdą pozycję zatwierdza człowiek" (false once owners edit their own menus); a line says what the page shows, e.g. the hero's "Sprawdź, gdzie zamówisz piwo, wino albo drinka bez alkoholu i co dokładnie jest w karcie." Pages are the basics: a plain heading, one line saying what the page offers, the content; no eyebrow labels, slogans or "Czym to nie jest" sections. The legal pages are left to the legal pass for wording, but they too do not say "UNI". A test checks twelve public pages for "UNI" and for a list of builder words, so a regression fails CI.

## What this prevents

Copy that a visitor reads as machine-written or as addressed to someone else, which costs trust on a site whose whole offer is trustworthy information. A visitor meeting a name they have never seen ("Jak działa UNI") and not tapping it.

## Revisit when

If "UNI" becomes a name the public uses for the site. When the final copy pass before production is written (see the copy-is-written-last record): it follows these rules.

*See also:* [[decisions/product/public-copy-is-written-last]], [[decisions/product/one-page-says-how-uni-works]], [[decisions/product/dry-january-is-a-permanent-page]], [[decisions/product/contact-is-an-address-and-a-form]]

## Amended 2026-12-14 (evening)

No public line talks about how much anyone drinks or says that drinking alcohol is fine. Paweł, on "Dwa piwa bezalkoholowe zamiast czwartego zwykłego to dla nas taki sam sukces…": "lets not even mention alcoholic beers here"; on its replacement, "Cieszy nas każdy napój bez alkoholu, który ktoś zamówi — jeden w ciągu wieczoru czy wszystkie": "it sounds like we are fine with someone drinking alcohol, dont mention such things". The whole paragraph, "Nikogo nie namawiamy do rzucenia alkoholu i nie oceniamy, ile ktoś pije" included, left "Poznaj nas". Harm reduction stays the mission; it is not argued in public copy, in either direction. A test on /poznaj-nas keeps those lines out.
