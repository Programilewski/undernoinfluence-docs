---
description: "07.12: a menu line may carry one character word — how the drink is in the mouth (gorzki, pełny, wytrawny, mętny…) — only when a producer, importer or shop wrote it, with the quote stored; bitterness first; a beer's colour is gathered but not shown for now."
---

# Character words on a menu line

**Date:** 2026-12-07
**Status:** Decided — where the word sits on the line is a preview, still open
**Executed:** `products.character_words`, `App\Enums\CharacterWord` and its display built 07.12; 09.12 "Zapytaj AI" brings the words with their quotes and "Utwórz produkt" stores them (committed on the PC, not pushed or deployed)
**Area:** UI/UX | Data Model

---

## Problem

Without brand names a venue's beers read alike: 50 beers at one venue gave 38 distinct lines, nine IPAs said the same three words. Paweł (07.12): "each item needs to be distinguished". A bitterness or body scale was proposed, and he asked how we would know a beer is 2/5 or 4/5 bitter without inventing it.

## Options considered

A dot scale per trait (rejected: no source gives a level, and a number would be ours, not an observation). A nutrition line (rejected, [[decisions/product/no-nutrition-values-on-the-menu]]). Four equal axes with one note each, from the second research report. One word from the producer's own description, with the quote kept.

## Decision

**One character word per line, and only from words someone selling the drink wrote.** Measured on 50 beers ($1.70): producers name bitterness for 24, clarity for 9, body for 8, texture for 7, sweetness 5, acidity 3; 17 have no usable word. So bitterness leads and the rest show only when written. One word plus our notes separates 46 of 50 lines (38 today); the rest show "Kilka do wyboru".

## Rules

The words: delikatnie gorzki, gorzki, wyraźnie gorzki; lekki, pełny; wytrawny, słodki; lekko kwaśny, kwaśny; gładki, kremowy; klarowny, mętny — agreeing with the style's gender. Each stored with its exact quote, the kind of source and the page; trusted sources are the producer, an importer or distributor, a shop — never a review. Order when several apply: bitterness, body, sweetness, acidity, texture, clarity; acidity is skipped on a sour, bitterness on a bitter. A word that repeats a note drops that note (gorzki and the note "gorzki"). Nothing is inferred from the style, IBU or numbers. Lines whose description, word and notes all match are one line with "Kilka do wyboru".

**The colour of a beer** (jasne, złote, bursztynowe, miedziane, półciemne, ciemne) is a separate list, `App\Enums\ColourWord`, gathered the same way (producer or importer, or two shops/databases agreeing). Measured: producers state a colour for 13 of 50 beers, mostly just "jasne"; any source gave 14 of 20, with 4 conflicting; photos 0 of 10 (packshots). Built, then **hidden on 07.12 by Paweł ("get rid of the color for now")**: shown next to a taste word it mixed looks with taste and confused. The data and the list stay.

## What this prevents

Invented intensity levels, a "bitter" that is really an IPA's hop aroma, and a review's opinion passed off as the producer's.

## Revisit when

The lookup fills real products and fewer than half the lines get a word; or colour comes back as its own idea (only with its own place on the line, never beside a taste word).

---

*See also: [[decisions/product/menu-lines-describe-style-not-brand]] (amended 07.12) · [[decisions/product/observations-not-facts]] · [[decisions/product/market-words-on-a-menu-line]] · [[decisions/product/no-nutrition-values-on-the-menu]]*
