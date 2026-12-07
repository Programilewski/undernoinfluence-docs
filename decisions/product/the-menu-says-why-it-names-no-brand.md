---
description: "07.12: a short note above a venue's menu tells visitors that the rules on alcohol advertising mean that in most cases we cannot show brands or producers, what each line is described by instead, and where the full menu is (the venue's own website, when it has one)."
---

# The menu says why it names no brand

**Date:** 2026-12-07
**Status:** Decided
**Executed:** 2026-12-07 in code (committed, not deployed)
**Area:** UI/UX | Brand | Venues

---

## Problem

Since 27.10 no brand or producer appears on a public page ([[decisions/product/no-brand-names-on-public-drink-labels]]), and a menu line reads as a style, notes and strength. Nothing on the venue page said why, so a visitor who knows the drinks by their labels could read the menu as incomplete or careless. The one explanation sat on "Jak działa UNI", and even there it gave no reason.

## Options considered

(1) One grey line above the menu: "Przepisy nie pozwalają nam podawać nazw marek…" with a "Więcej" link — built first, Paweł wanted it warmer and more complete. (2) A note addressed to the visitor naming the exact act and pointing to "a link to the whole menu just above" — the profile has no such link (only the venue's website), and "the law does not allow brands" is broader than the rule we follow. (3) Paweł's correction: "w większości przypadków nie możemy pokazywać marek" — true of the drinks the rule reaches, without claiming more.

## Decision

A small card with an info icon sits above the first category: "**Drodzy użytkownicy,** przepisy o reklamie alkoholu sprawiają, że w większości przypadków nie możemy pokazywać marek ani producentów napojów. Dlatego każdą pozycję opisujemy kategorią, stylem, nutami smaku i mocą. Pełną kartę znajdziesz na stronie lokalu. Więcej". It states a fact and takes no position on the rules, in line with [[decisions/product/mission-is-the-healthy-choice]].

## Rules

The note appears only when a venue has a menu. "Pełną kartę znajdziesz na stronie lokalu" appears only when the venue has a website, and uses the same tracked website link as the header; we never promise a link that is not there. "Więcej" opens "Dlaczego w karcie powtarzają się pozycje" on "Jak działa UNI". No act or article is named on the page. "W większości przypadków" stays: the rule reaches the 0% drinks that share a name with alcohol, and hiding every brand is our own simplification. The wording is reviewed once more in the copy pass before production ([[decisions/product/one-page-says-how-uni-works]]).

## What this prevents

A brandless menu read as missing data, and a public sentence claiming the law forbids more than it does.

## Revisit when

A direct link to the venue's own menu page is added to the profile (then the sentence points to it); or the brand rule changes ([[decisions/product/no-brand-names-on-public-drink-labels]] "Revisit when").

---

*See also: [[decisions/product/menu-lines-describe-style-not-brand]] · [[decisions/product/no-brand-names-on-public-drink-labels]]*
