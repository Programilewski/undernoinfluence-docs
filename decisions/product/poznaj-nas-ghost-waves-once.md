---
description: "16.12: the Poznaj nas header is the heading with the ghost waving his left arm beside it, once per session and otherwise still (no float, no blink); the welcome is one size in the text colour and names bary, puby, restauracje, kawiarnie i hotele; sections sit 64 px apart without icon tiles above the headings."
---

# The Poznaj nas header: one size of welcome text, a ghost who waves once

**Date:** 2026-12-16
**Status:** Decided
**Executed:** yes — built 2026-12-16 (how-it-works, PageController, ghost "wave" pose)
**Area:** UI/UX | Brand

---

## Problem

The welcome on "Poznaj nas" was two paragraphs of grey text in two sizes (Paweł: "the two font sizes of grayed text breaks the hierarchy and the gray color screams AI"). The sections sat far apart, each under a small icon tile that added nothing. The page had no greeting of its own.

## Options considered

For the ghost: none, a still ghost, a waving one beside the heading. For the wave: both arms, one arm, floating and blinking as on the homepage, waving on every visit or once.

## Decision

Both welcome paragraphs are one size in the text colour, and the first names all five venue types the site lists (bary, puby, restauracje, kawiarnie i hotele). The ghost stands beside "Poznaj nas" and waves his left arm (screen left), the right one still. He does not float or blink here, since three movements at once confused. He waves once per session, because waving distracts from reading. The sections sit 64 px apart as on the homepage, and the icon tiles above their headings are gone.

## Rules

A greeting moves once and then keeps still. Body text that is meant to be read is in the text colour, not grey. The question tile reads "Lubisz odkrywać nowości?".

## What this prevents

A header that reads as generated, and motion that keeps pulling the eye away from the text it introduces.

## Revisit when

The copy pass rewrites the welcome.

---

*See also: [[decisions/product/poznaj-nas-shows-instead-of-tells]], [[decisions/product/the-about-page-is-poznaj-nas]]*
