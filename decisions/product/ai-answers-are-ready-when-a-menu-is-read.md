---
description: "When Wyodrębnij reads a menu, every branded line without a certain catalogue match is prepared by AI before review, whether or not the menu is a venue yet: lines with catalogue candidates first get one check without web search per menu; the rest get a searched lookup. $5 a day; house drinks get none."
---

# AI answers are ready when a menu is read

**Date:** 2026-12-01
**Status:** Decided by Paweł, 01.12: "I want the process to be as automatic as possible"; "what counts as matched, do as recommended, ai limit keep 5$, house drinks with no ai answer"
**Executed:** 2026-12-01, `v0.1.33` on the home server: `CheckMenuLines` / `CheckMenuLinesAction`, `menu_lines.ai_check`, the venue gate removed from `queueFor`, $5 a day counting both, "Przygotuj odpowiedzi AI" on Biblioteka menu for menus read before
**Area:** Sourcing | Catalogue

---

## Problem

Since the morning of 01.12 the AI lookup runs by itself, but only once a menu belongs to a venue. On the home server that evening, 113 waiting lines belonged to menus without a venue and had no answer, 13 lines of venues created before the change had none either, and Paweł could not tell when the AI runs. His review time (about 4.5 minutes a venue) is the bottleneck, and Overture is about to multiply the menus.

## Options considered

Keep the venue gate. One request per menu with web search for all its lines. One request per printed name, all queued together. A check without search first for lines the catalogue nearly knows.

## Decision

**Prepared at Wyodrębnij, in two steps.** Web searches are about 85% of a lookup's cost (~$0.015 of ~$0.018), so a menu's lines that have catalogue candidates are first sent together to one request without search, which answers "the same as product X" or "none of these"; only what remains gets a searched lookup, one per printed name, queued at once. Searched lookups stay one per name rather than one per menu: a long turn of many searches times out more often, loses the whole menu when it fails, and can mix one drink's tasting notes into another's.

## Rules

Only a certain match skips the AI; a suggestion, a brand without the product, an unknown brand and no match all go to it. The check without search answers only from the candidates the code found, and its "same as X" becomes the line's proposed match, which Paweł confirms: a spelling becomes certain only when a person confirms it. Lookups run when a menu is read or read again, whether or not it has a venue yet; a printed name asked before reuses its answer at no cost. The daily limit is $5 (`uni.sourcing.lookup.daily_budget_usd`); past it the lines wait for the next day or key I. House drinks get no AI answer. Nothing reaches the catalogue until a person submits it.

## What this prevents

Lines opened in review with nothing prepared, a menu's worth of answers lost to one timeout, and paying for searches the catalogue could answer.

## Revisit when

The check without search proposes wrong products more than rarely, the daily limit is reached on ordinary days, or a style field for house drinks is decided.

---

*See also: [[decisions/product/a-model-identifies-a-drink-on-request-and-a-person-decides]] · [[decisions/product/menu-spellings-are-confirmed-not-guessed]]*
