---
description: "14.12: on a venue's menu 0.0% is a bold pill in the 0.0% filter's purple and the 0.0% lines lead each group; the homepage's certainty section is Paweł's question \"A wszystko jest równo 0.0%?\" with one card opening the list on the zero filter."
---

# 0.0% stands out on the menu and leads its group

**Date:** 2026-12-14
**Status:** Decided — Paweł
**Executed:** 2026-12-14 — on the PC and pushed, not yet released (home server on v0.1.53)
**Area:** UI/UX | Venues | Public site

---

## Problem

Paweł on his phone, 14.12: "0.0% needs to be more visible here" — on a venue's menu 0.0% was white semibold text barely apart from ≤0.5% and "ABV ?". Then: "Make the 0.0 options at the top of the menu". On the homepage the certainty section ("Ale czy na pewno?") carried three cards and a line about filters on the map.

## Decision

On a venue's menu 0.0% is a bold rounded pill in the purple of the list's 0.0% filter, under the style's icon; ≤0.5% and "ABV ?" stay muted. In each taste group, and in a category too small for groups, the confirmed 0.0% lines come first; the rest keep their order (style, notes, strength), and the groups keep theirs. The homepage section is Paweł's question and answer: "A wszystko jest równo 0.0%?" / "Nie, ale mamy na to sposób. Na liście znajdziesz filtr, który pozwoli Ci wyszukać takie opcje, które na 100% są 0.0%.", over one card, "Pokaż lokale z 0.0%", which opens the list with the zero filter on. The freshness and "Sprawdzona karta" cards left the homepage; both stay filters on the list.

**Amended 2026-12-16 (Paweł):** the homepage question is now "Skąd wiem, które to <0.5%, a które 0.0%?", the answer starts "Mamy na to sposób." (the "Nie, ale" answered the old yes/no question), and the card sits to the right of a still ghost in the new "present" pose, holding it out with both hands; on a phone the card drops the small 0.0% chip so its text fits one line.

## Rules

The 0.0% purple means the same thing everywhere it appears: the menu pill, the list's filter, the homepage card. The "Poznaj nas" example lines draw the pill the same way.

## What this prevents

A guest who needs zero scanning a long menu for a figure printed like every other.

*See also:* [[decisions/product/a-strength-printed-beside-a-line-vouches-for-it]], [[decisions/product/the-about-page-is-poznaj-nas]]
