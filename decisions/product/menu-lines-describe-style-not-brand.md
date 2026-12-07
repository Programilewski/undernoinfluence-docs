# Menu lines describe the style, not the brand

**Date:** 2026-10-26
**Status:** Decided in principle — the style list, draught vs bottle and one KCPU question are open
**Executed:** 2026-10-27 in code — `products.style` from a closed list (`App\Enums\ProductStyle`), refused by the database outside it and refused by the import and the admin form outside the product's category; menu lines group by style and ABV line ("Lager ×2 · 0.0%"); a product with no style shows its category name. **Not done: a style entered for each catalogue product** (data entry, in the Launch backlog)
**Area:** Venues | Data Model | Categories

---

## Problem

With brand names off every public label ([[decisions/product/no-brand-names-on-public-drink-labels]]), a venue's menu shrinks to category counts: "Piwo 0% ×3 · Wino 0% ×1". That falls below the value threshold, the point where a visitor finds enough to stay and use the site. The brand name was telling the visitor what kind of drink it is and how much choice there is; something without a trademark has to say that instead.

## Options considered

Category counts only. A single score in place of the menu (rejected in the 18.10 briefing: a number tells nobody what they can order). Free-text descriptions per product. A style chosen from a closed list, with the ABV certainty the catalogue already records.

## Decision

**A branded product shows as its category plus a style from a closed list, with 0,0% or ≤0,5%.** For example, "Piwo 0% · lager ×2 · pszeniczne · IPA, all 0,0%". A style such as "lager" belongs to no company and promotes no brand, and the same field drives the style landing pages ("lager bezalkoholowy Warszawa") that replace the brand-name searches UNI gives up.

## Rules

A descriptor must not let anyone work out the brand. Only styles from the closed list are allowed, with flavour only as part of a style ("radler cytrynowy"). Not allowed on a brand-stripped row: a brand's own product words ("Free", "Italian Spritz"), country or origin, packaging or colours, and praise or taste claims. The style is set by hand when a product is added, and arrives through the products import. A value outside the list is refused, the way `abv_status` is guarded.

## What this prevents

A menu that names nothing a visitor can picture, which was the original worry about bouncing. It also prevents a brand coming back in disguise: a free-text description slides into the brand's own words, and a precise enough combination ("Irish stout 0,0%") points to exactly one product.

## Revisit when

The stay metric after launch shows the style lines aren't enough, or KCPU reads generic style words as "a symbol referring to alcohol". In that case the same reading would hit the category names too, and the whole naming question reopens.

**Open, 26.10:** (1) the closed list. Proposed: lager, pils, pszeniczne, IPA, stout, radler, sour; wine: musujące, białe, czerwone, różowe; cydr. Spirit alternatives to be named. (2) Whether draught vs bottle is recorded: a strong signal, but a new fact per venue to keep current. (3) ~~Whether a follow-up to KCPU asks about generic style words and cocktail-named recipes~~ **asked 27.10** in the follow-up; no answer yet. **Closed 11.11:** KCPU's 10.11 answer (DP.44.237.2026) restated the test (a brand's trademark or mark, versus an ordinary, customary name), and style words and classic cocktail names are ordinary names; the list stands. **27.10:** the list is accepted, with spirit alternatives named by use ("alternatywa aperitifu", "bitter") until KCPU answers, and it may still change before V1. Draught vs bottle is not recorded for launch.


## Amended 2026-12-01 — tasting notes

**Problem.** A style is expert knowledge: most people don't know an ale from a lager, so "IPA" or "pszeniczne" doesn't tell them what they would be drinking. Paweł (01.12): the visitor should see the variety at a glance, in plain language, without a description of every drink — which is more than a brand name ever told them, since a brand only helps someone who already knows it.

**Decision.** A branded beer may carry up to **three tasting notes** ("nuty smakowe") from a closed list, each shown with an icon beside its style line: on the venue page as icon + word, on the venue tile as icons with the words on hover and for screen readers. The list (18, beer only for now): chmielowa, cytrusowa, tropikalna, żywiczna, kwiatowa, ziołowa, zbożowa, karmelowa, orzechowa, palona, kawowa, czekoladowa, bananowa, korzenna, czerwone owoce, owoce pestkowe, jabłkowa, kwaśna. It follows how beer flavour is usually described: what comes from hops, from malt, from yeast, and from added fruit (the Meilgaard flavour wheel; Cicerone's malt / hops / yeast framing), plus the fruit Polish 0,0% radlers are sold with (cherry, forest fruits, apple-pear, peach). Wine and the other categories get their own notes later, in the same list.

**Rules.** This replaces "flavour only as part of a style" and keeps the rest. (1) A note comes from the **producer's own description** of the drink, never from reviews or from what the style usually tastes like. "Zapytaj AI" is told the same, and a person confirms the notes in *Utwórz produkt* or the product form. (2) **No praise**: "orzeźwiająca", "rześka", "wyjątkowa" are not notes; the list holds plain words for tastes, the ordinary, customary words KCPU's 10.11 answer (DP.44.237.2026) set against a brand's mark. (3) **At most three per product**, so style + notes + 0,0% can't add up to one recognisable product. (4) A shared recipe has none, like a style. House drinks have none: they vary too much along taste and combinations to fit a list (Paweł, 01.12).

**Kept where.** An enum in code (`App\Enums\FlavourNote`), with its icons as SVG files in the repository (Lucide, ISC; one drawn for UNI), and `products.flavour_notes` (jsonb), which the database holds to 1–3 values from the list. Rejected: a table edited in Filament, which would let the list grow back into a style list and puts SVG into the database (see the SVG icon sanitization record).

**Executed** 01.12 in code (v0.1.30, home server). **Not done:** notes entered for the products already in the catalogue — the same data entry as styles, in the Launch backlog; the AI suggests them only for lines asked about after 01.12.

**Revisit when** the list proves too coarse or too fine once the catalogue has notes (two notes that always appear together, or a common description no note fits), or when wine gets its notes.

## Amended 2026-12-02 — one line per product, coloured notes

**Problem.** With notes on the home server's test data, Taproom read "IPA ×6", "Radler ×7": one line per style, its notes merged. Paweł (02.12): "if we present stout ×6, it does not look like variety" — the notes exist to show the variety, and merging hid it.

**Decision.** On the venue page **each product is its own line**: style, its own notes, its strength. Only products that read exactly the same (style, notes and strength) merge into one line with a count. Lines of one style stay together. Each note's icon carries the colour of its taste (green hops, amber malt, brown roast, red fruit), each at least 4.5:1 on the dark chip. The tile keeps summing a category's notes, capped at six with "+N". The structured data keeps one item per style, since a bare name would repeat. This does not loosen the brand rule: a line shows nothing a product didn't already show, and rule (3) of the amendment above still holds.

**Executed** 02.12 in code (v0.1.43).

**Later the same day — notes for wine, sparkling, cider and (nie)mocne; a style-less line leads with its notes.** Paweł (02.12): a beer has one defined style and taste, a mixed drink doesn't, since it is up to the venue — so notes apply to wine, sparkling, cider and (nie)mocne, never to drinki. Six notes join the list (24 in all): wytrawna, słodka, gorzka, dębowa, dymna, jałowcowa; each note names the categories it fits, so the wine form never offers "palona". A product with no style used to repeat its category ("Cydr" under "Cydr 0%"); when it has notes, the notes lead its line instead. Executed 02.12 in v0.1.44 on the home server; its `products_flavour_notes_check` constraint was widened by hand the same day, before the deploy (the PC builds it from the edited create migration). **The menu reads one step larger** on Paweł's note that styles and notes were too small even on a 2K screen: category 17px, lines 15px, notes 13px with 15px icons, strength and labels 12px.

---

*See also: [[decisions/product/no-brand-names-on-public-drink-labels]] · [[decisions/product/abv-trust-model]] · [[decisions/product/shared-recipes]] · [[decisions/product/one-ordering-for-every-venue-list]] · [[briefings/commute-2026-10-18]]*

## Amended 2026-12-04 — notes off the tile, no counts, a line that reads as a phrase

**Problem.** Paweł's screenshots (04.12): the map's tiles with tasting-note icons beside the dots were too cluttered; "Lager ×4" on a venue page read as a quantity; and the notes as a row of chips under each style looked scattered.

**Decision.** (1) The map's venue tiles show **no tasting notes**; the venue page still does. (2) Products that read exactly alike are **one line with no count**: four lagers nobody can tell apart without their brands are one thing to order (the category's number still counts each product, and the count stays in the data). (3) A line reads as **one phrase**: the style, then its notes as adjectives agreeing with it — "Lager zbożowy, karmelowy", "IPA cytrusowa", "Białe kwiatowe, jabłkowe, wytrawne" — each note in its own colour with its icon in front, the two kept together when the line wraps; the two fruit groups follow as "z nutą czerwonych owoców". A line without a style leads with its notes. Paweł proposed a "kompozycja:" label before the notes; I advised against it (it reads like perfume, and the colours and icons already mark the taste), with "w smaku:" as the one-word option if he still wants one — not answered.

**Rules.** Every style and category carries a grammatical gender; each note's forms follow from its feminine label. Nothing here adds a word a product did not already show, so the brand rule and the three-note cap are unchanged.

**Executed** 2026-12-04 in code (not yet deployed).

**Open.** Products with no style (13 of the (Nie)mocne products, and e.g. a sweet wine, a rosé, a red, a cider, a tonic and a kombucha) have no title of their own on the line. Proposed to Paweł, not yet answered: styles *botaniczny*, *słodowy*, *trzcinowy*, *agawowy* for (Nie)mocne, a style required in the product form, a fallback noun ("Piwo", "Wino", "Destylat"), and styles entered for the ~22 products; and whether the tonic and the kombucha, filed under Musujące, belong in the catalogue there.

## Amended 2026-12-07 — grouped by taste, and a line built for scanning

**Problem.** Paweł (07.12): on a venue with 50 beers "it all blends together", and "nobody will read" the tasting notes.

**Decision.** (1) Within a category, lines are **grouped by taste family** (`App\Enums\FlavourFamily`: Zbożowe i karmelowe, Chmielowe i cytrusowe — Cytrusowe i kwiatowe outside beer —, Owocowe i kwaśne, Korzenne i bananowe, Palone i kawowe, Wytrawne i gorzkie, Słodkie, then Pozostałe), each line under the family most of its notes fall in; the style stays the line's first word. (2) Each line, built step by step from Paweł's screenshots: the **style's own icon** (Lucide, ISC) in its colour, in a square with **one neutral background**; the **strength under the icon**; the **style name large** (17 px); the **tasting notes on the next row**, wrapping, each note a coloured word (13 px), **no note icons**; the market word top right ([[decisions/product/market-words-on-a-menu-line]]). (3) A **house drink** takes a wand-with-sparkles icon in its category's colour. (4) **Category headers** sit above everything: a band tinted with the category's colour, a solid square with the icon, 20 px name, a dark gap between categories. (5) Lines halved in side padding (8 px), 10 px between lines.

**Tried and dropped on 07.12:** the style name above its icon (Paweł: "looks bad"); each note on its own row (too tall); the beer's colour beside the style ([[decisions/product/character-words]]).

**Executed** 2026-12-07 in code, not deployed. **Open:** notes as coloured words or tinted chips (a preview switch, `?nuty=kolor`, shows words; chips are the default; I recommend words); the character word above the style (built as a preview — I recommended putting it before the notes, "wyraźnie gorzka · cytrusowa"); country of origin, asked by Paweł and conflicting with this record's rule against it — not answered.

## Amended 2026-12-07 (later) — no category colours, and every drink its own line

**Problem.** Paweł (07.12, phone screenshots): the menu's categories were still told apart by colour; a white, then a grey category bar "hurts one's eyes"; family headings were cramped and their counts hard to see; the notes' tinted fills were too much; the house drinks "look like some default stuff"; the "Nowe w karcie" strip repeated what the lines' own badges say; and lines merged into "Kilka do wyboru" hid how much choice a venue has ("we value variety").

**Decision.** (1) **Category headers** carry no colour: a dark bar with the category's outline icon and its name in spaced capitals; each category its own card. (2) **Family headings** have no fill, more room above, and their count on the right, aligned with the category's count. (3) **Every tasting note** is a word in its own colour with **no fill** — including a note the family heading already names. Hiding or greying those was tried and dropped: a beer under "Zbożowe i karmelowe" then read as only "żywiczna". (4) **House drinks** carry a lilac shaker drawn for UNI, in a neutral square (replaces the wand). (5) The **"Nowe w karcie" strip** above the menu is removed; each new line keeps its own badge. (6) **Drinks that read exactly alike are separate lines**, never merged — this replaces rule (2) of the 04.12 amendment and the 07.12 "Kilka do wyboru". "Jak działa UNI" gains a section, "Dlaczego w karcie powtarzają się pozycje", saying why. (7) The venue's **map sits right under its name** ([[decisions/product/the-venue-map-is-a-picture-until-touched]]).

**Executed** 2026-12-07 in code, committed, not deployed. **Still open:** the preview switch `?nuty=kolor` remains — both variants are now coloured words without fill, differing only in commas and wrapping — so one is to be kept; where the character word sits; country of origin (researched 07.12, not decided); more ways to tell alike lines apart (the fruit of a radler, the grape of a wine, tap or bottle, what a spirit alternative stands in for) — Paweł: "we'll get back to it".
