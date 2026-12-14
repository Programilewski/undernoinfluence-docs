---
description: "02.12; \"Jak to działa\" 14.12; \"Poznaj nas\" at /poznaj-nas since 14.12 evening: the one page about the site itself — it took in /o-nas and the FAQ's own answers; definitions live only on /slownik. Current shape: the-about-page-is-poznaj-nas. Supersedes faq-gets-its-own-page."
---

# One page says how UNI works; the FAQ and /o-nas are folded into it

**Date:** 2026-12-02
**Status:** Decided — Paweł delegated the six questions of the v1-content-and-pages briefing ("fix it as you deem appropriate"), and each went with its recommendation
**Executed:** 2026-12-02 — on the PC, shipped to the home server in the next tag
**Area:** SEO | Content | Public site
**Supersedes:** [[decisions/product/faq-gets-its-own-page]]

---

## Problem

In V1 the things a visitor needs to trust UNI — where venues come from, that a person approves each one, how fresh the data is, what the badge means — were said on five pages (/, /jak-to-dziala, /faq, /o-nas, /slownik), each in slightly different words. The FAQ had no search demand of its own (its questions are about UNI, and nobody searches for them before they know UNI), 5 of its 14 answers repeated other pages, and /o-nas was 257 words repeating /jak-to-dziala. Six nav links for a first-time visitor on a phone, three of them about the site rather than the drinks.

## Decision

1. **/jak-to-dziala, titled "Jak działa UNI", is the only page about UNI itself.** Top to bottom, each thing once: why UNI exists and that it lectures nobody (from /o-nas), how to read a venue, how fresh the data is, where the data comes from, what is deliberately not here and why (prices, hours, low-alcohol drinks, paid placement, an app, every city — from the FAQ), and what to do when something is wrong.
2. **/faq and /o-nas are removed** — routes, views, nav, footer, sitemap. No redirect: production is not live, so neither address was ever indexed. Both stay in `ReservedPaths`, so neither can become a city.
3. **/slownik is the only home of definitions.** Other pages link to its anchors (`#zero-zero`, `#bezalkoholowe`) instead of explaining 0,0% again.
4. **The public freshness signals are the date and the badge.** The date is green within `uni.freshness_days` (90) and grey after; the badge lasts `uni.verification_valid_days` (180). "Aktualne" / "Nieaktualne" is no longer a public word: the date's colour already says it. The internal fresh/stale state is unchanged.
5. **/suchy-styczen stays as it is**: live all year, in the menu in December and January only, in the footer always (already built). Dry January does not move the launch date — it will barely rank this January wherever we are, so its value this winter is as a link to share.
6. **/kontakt** points to "Jak działa UNI" where it pointed to the FAQ.

## Rules

- A new question about UNI gets a section or a card on /jak-to-dziala, not a new page. A separate FAQ comes back only when real questions arrive by e-mail or the report button in a number one page cannot carry — written from those, not invented.
- Copy about a badge appears only when a venue can show it (the owner-managed badge sentence reads `Venue::anyOwnerManaged()`, as before — the v1-copy-truth record).

## Also fixed with it (findings of the briefing)

- List rows (Dry January, district pages, classic pages) counted catalogue products only, so a venue whose drinks are all its own read "0 pozycji". They now count the venue's own drinks too, as the venue page and the map do.
- /mapa's description and hidden heading said UNI covers low-alcohol drinks ("i niskoprocentowe", "NoLo"). It does not; both now say alcohol-free.
- The homepage description said "sprawdzane ręcznie"; it now says each venue is approved by a person, as /jak-to-dziala does.

## Still open

Every static page is a draft written from the code. The wording of /, /jak-to-dziala, /slownik, /suchy-styczen and /kontakt still needs Paweł's read on the home server, preferably with the static-copy-audit skill.

## Amended 2026-12-14

The page is called "Jak to działa" everywhere (bar, drawer, footer, homepage, Suchy styczeń, glossary), not "Jak działa UNI": a visitor does not know the short name (Paweł: "nobody will know what UNI is"). It was rebuilt as the basics: one heading, one line ("Pokazujemy lokale, w których zamówisz coś bezalkoholowego … Bez recenzji i gwiazdek."), seven plain sections (skąd są dane, data przy lokalu, bezalkoholowe to nie zawsze zero, dlaczego nie ma marek, ceny i godziny, kolejność na liście, coś się nie zgadza). Gone: the eyebrow, the problem/solution cards, the worked examples, the "Czego tu świadomie nie ma" grid, the owner box, and the sentence about how the site earns money. The address /jak-to-dziala and the anchors linked from elsewhere are unchanged. See [[decisions/product/public-copy-speaks-to-the-visitor]].

## Amended 2026-12-14 (evening)

The basics lasted a few hours: Paweł had the old page brought back under the day's copy rules, then removed "Skąd pochodzą dane" and "Czego tu świadomie nie ma" himself, and the page became "Poznaj nas" at /poznaj-nas (301 from /jak-to-dziala). Its shape and rules are now in [[decisions/product/the-about-page-is-poznaj-nas]]; this record keeps the rule that one page speaks about the site and definitions live on /slownik.
