---
description: "07.12: a menu is read whole and kept whole — the alcohol-free lines for approval, and in a short form the alcoholic offer, prices, sizes, tap, other soft drinks, food and the printed date, plus the model's full answer; collected is not shown: the public site still shows only what someone can order without alcohol tonight."
---

# The whole menu is read and kept; only what serves tonight is shown

**Date:** 2026-12-07
**Status:** Decided
**Executed:** 2026-12-07 — the reader asks for the whole menu and each reading keeps the model's full answer; alcohol-free lines keep price, size and tap as printed; the alcoholic offer, other soft drinks, food and the printed date are kept with the reading; nothing new is shown publicly
**Area:** Data Model | Sourcing | Brand

---

## Problem

UNI pays to send a whole menu to the model and, until today, asked only for its alcohol-free drinks and threw the model's answer away once the lines were matched (choice S2-3, 11.2026). Paweł's image: a farmer who sacrifices a cow for its ribs and throws the rest away. The rest of the menu (prices, the alcoholic offer, soft drinks, food, the menu's date) is what the producer reports, the gap map and many internal decisions need. But showing everything risks UNI becoming a jack of all trades: a person comes to find something they can order without alcohol tonight, and a food filter or a beer list would dilute exactly that.

## Options considered

Keep reading only the alcohol-free drinks. Read the whole menu line by line, food included. Read the alcohol-free drinks in full and the rest in a short form, and keep the model's whole answer. Collect it all and also show it publicly.

## Decision

**The menu is read whole and kept whole; the public site shows only what serves the person tonight.** The alcohol-free drinks are read in full for approval, as before, and now carry their price, size and tap as printed. The rest is read in a short form: every alcoholic line (category, name, size, price, strength, on tap), other soft drinks (lemonade, juice, kombucha, tonic, iced tea, smoothie), a food summary (has food, cuisines, vegetarian, vegan, never line by line) and the date printed on the menu. The model's full answer is kept with each reading, so a question nobody asks today can be answered later without paying to read the menu again. Measured on 07.12 on ten real menus (3 PDFs, 7 pages), old prompt against new: about $0.0072 a menu for its two readings, up from $0.0042 (×1.7), all of it in output; no answer was cut off and the longest used 8,554 of 32,000 tokens. Two menus gave one and two fewer alcohol-free lines than before, within the readings' usual variance, but it is worth watching in the comparison.

## Rules

Collected is not shown. No price, alcoholic line, soft drink outside UNI's categories, food fact or menu date appears on a public page; showing any of them needs its own decision, tested against the mission. Tap vs bottle is recorded on each line and not shown until the data says how often it occurs. Alcoholic brand data stays internal and never goes into a report sold to a producer: which beer a venue pours on tap tells an alcohol company about a rival's contracts, which helps sell alcohol rather than choose 0.0; counts and prices by category may. Food is summarised, never read line by line, since a food section is most of a menu's length and most of what a reading would cost. Every figure is an observation dated by its menu ([[decisions/product/observations-not-facts]]). A menu whose items load by script is not sent to the model.

## What this prevents

Paying for a menu twice: once now for the ribs, and again later for anything else. It prevents the producer reports and the "is 0.0 cheaper than beer here?" question from waiting for a second pass over every menu. And by keeping collection apart from display, it prevents UNI from sliding into a general venue guide because the data happened to be there.

## Revisit when

A collected field earns a public use that passes the mission test. Or the measured cost of the short form grows past what a menu is worth, for instance on very long bar lists.

---

*See also: [[decisions/product/price-is-not-tracked]] (amended 07.12) · [[decisions/product/observations-not-facts]] · [[decisions/product/producers-pay-for-reports-venues-stay-free]] · [[decisions/product/mission-is-the-healthy-choice]] · [[decisions/product/a-drink-without-a-price-still-counts]]*
