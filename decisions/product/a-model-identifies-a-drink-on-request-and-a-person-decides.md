# A model identifies a menu's drink on request, and a person decides

**Date:** 2026-11-20
**Status:** Decided by Paweł, 20.11: "zbuduj to, wersja na żądanie"
**Executed:** 2026-11-20, `v0.1.19`. "Zapytaj AI" (key I) and "Kopiuj nazwę" in Przegląd pozycji; `menu_lines.ai_lookup` and `ai_looked_up_at`. **Amended 2026-12-01: asked by itself** (option 2), see the amendment below
**Amended:** 2026-12-01 (later) by [[decisions/product/ai-answers-are-ready-when-a-menu-is-read]] — asked when a menu is read, not once it is a venue; a check without web search first for lines with catalogue candidates; $5 a day; no answer for house drinks
**Area:** Sourcing | Catalogue

---

## Problem

The first timed round in Przegląd pozycji (20.11) showed where the time goes. A line whose brand or product the catalogue lacks is looked up in Google, and Google mostly brings shops that sell the drink and say little about who makes it or how strong it is. Paweł then asks ChatGPT or Claude in another window and types the answer into *Utwórz produkt*. That is three tools and retyping for one line.

## Options considered

1. Keep Google, add a button that copies the name.
2. Ask a model with web search for every waiting line in advance.
3. Ask a model with web search for one line, when the person reviewing asks.

## Decision

**Option 3, plus the copy button from option 1.** "Zapytaj AI" sends the drink as the menu prints it (name, printed strength, section, the reader's brand and category guesses) to Haiku 5.5 with web search. The model answers with the brand, producer, product name, the strength a source states, whether it is alcohol-free, category, style, a short note in Polish and up to three source URLs. The answer shows under "Według AI" with its sources and fills *Utwórz produkt*. Nothing reaches the catalogue until the person submits the form.

On demand rather than in advance because a person recognises most drinks without help, and advance lookups would be paid for lines that never needed one.

## Rules

- **What goes out:** only the drink. Never the venue's name or address, never anything about a person.
- **The answer is a suggestion.** It is kept on the line so the person can see what they acted on; the catalogue changes only through the form. A product created this way still starts with its strength unknown: a strength found on the web is shown, not written (the ABV trust model is unchanged).
- **Sources are shown, not trusted.** Only `http(s)` URLs the model returned are kept, at most three.
- **One answer per printed name.** A line whose printed name was asked about before gets that answer without a new request.
- **Cost:** measured on two drinks, 7–13 s and one search each, about 0.012 USD a line. The configured ceiling is three searches, about 0.035 USD.
- **Not ADR-012's Brave rule.** Brave's results are still never stored. What is kept here is the model's own answer about a product, for the catalogue, not a search engine's results and not a venue's offer.

## What this prevents

- **Retyping between three tools** for a line the catalogue lacks.
- **An unseen guess in the catalogue:** the answer fills a form a person submits, with the sources beside it.

## Revisit when

- **The next timed round** shows how many lines needed the button and how much time it saved per line. If most lines need it, asking in advance (option 2) becomes worth its cost.
- **The model's answers are often corrected:** try Sonnet 5.5 for the lookup and compare.

## Amended 2026-12-01 — asked by itself

**Problem.** The revisit condition above was met. Paweł (01.12): he asks the AI on nearly every drink he doesn't know, and on some he does know to confirm them; the model knows far more beers than he does. Waiting 7–15 s (up to 55 s) for each answer is the time left in a line.

**Measured first (home server, 01.12).** 26 paid lookups: **$0.0164 on average** (median $0.012, highest $0.024; ~84% of it the $0.01 search fee, 1.4 searches a lookup), an answer in 25 of 26. Of the 24 lines since decided, 22 became products with exactly the AI's name and brand, one was rightly rejected (the AI found Lindemans Faro is 4.5%), one had no answer. A line took 4–10 s to decide once its answer was there. Had it been automatic from the start: about $0.61 for the 37 distinct unknown names in 179 lines, against the $0.43 spent by hand. Projected: ~$1.50 per 100 venues; for 3,000 venues roughly 1,500–3,000 lookups, $25–50 in all, because lookups grow with distinct products, not with venues.

**Cheaper searches tested and set aside (the same 26 drinks).** One search's results passed to Haiku instead of Haiku searching itself:

| | Per lookup | Right | Not found | Wrong product |
|---|---|---|---|---|
| Haiku's own web search | $0.0164 | 25 | 1 | 0 |
| Brave + Haiku | $0.0060 | 22 | 3 | 1 |
| Google (Bright Data) + Haiku | $0.0006 within free credits | 14 + 5 partial | 5 | 2 |
| Google + Brave + Haiku | $0.0061 within free credits | 23 | 3 | 0 |

Set aside because the saving is at most ~$20 over 3,000 venues, quality drops (short names without a brand, "Mała Czarna", "Motocyklowe", need the second search Haiku makes itself), and an answer kept until review would store Brave's results in part, which Brave's terms §3(b)(i) forbid. **Revisit when** lookups cost more than ~$20 a month: then Google + Brave first with Haiku's own search as fallback (~$0.0095 a lookup), and UNIbot fetching each kept source URL itself.

**Decision.** Option 2, within limits. Once a menu belongs to a venue (*Utwórz lokale*, *Powiąż z lokalem*, or a venue's menu read again), every waiting branded line the catalogue doesn't match with certainty is looked up in the background, one request per printed name, and the answer is shared with the other waiting lines of that name. Not house drinks (the venue's own), not certain matches, not menus still only in the library (many never become a venue). **$1 a day** at most (`uni.sourcing.lookup.daily_budget_usd`, about 60 lookups); past it, key I still asks by hand. Everything else above stands: only the drink goes out, the answer is a suggestion, the person submits the form, a found strength is shown and not written.

**Risk it adds.** With an answer already filled in, accepting it unread gets easier: Light Live Cabernet Sauvignon went into the catalogue as "niemocne" because the answer said so, and every method tested on 01.12 says "wino". The sources stay beside the answer; the next timed round counts how often an answer is corrected.

**Executed** 01.12, `v0.1.31` (home server): job `LookUpMenuLine`, `LookUpMenuLineAction::queueFor`.

*See also: [[decisions/adr/ADR-012-automated-venue-sourcing]] · [[decisions/product/a-venue-type-is-suggested-and-a-person-confirms-it]] · [[decisions/product/what-belongs-in-the-catalogue]]*
