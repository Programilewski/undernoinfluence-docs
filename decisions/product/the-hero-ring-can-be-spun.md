---
description: "16.12: the hero's ring of categories can be dragged and flicked; flicks build up speed, and past 2 turns a second the ghost gets dizzy (his eye winds into a spinning spiral where it stands, he sways) and the badges drift out of the ring, floating back when he recovers."
---

# The hero's ring can be spun, and spun too fast the ghost gets dizzy

**Date:** 2026-12-16
**Status:** Decided
**Executed:** yes — built 2026-12-16 (components/ghost-orbit, components/ghost, app.css)
**Area:** UI/UX | Brand

---

## Problem

Paweł asked whether the orbit could be dragged, then whether it could be spun faster, "build it up", with the ghost getting dizzy when it goes too fast. A toy in the hero must not break what the hero is for: the badges are links, and the page has to scroll on a phone.

## Options considered

Drag with a snap to the nearest badge on release (offered), or without (Paweł: "without snapping first"). A single flick setting the speed, or flicks adding up. The dizzy eye replacing the dot or turning into it; at the middle of the head or where the eye is. Dizzy at 1.2 turns a second (too easy, Paweł: "should be higher") or at 2.

## Decision

A sideways drag turns the ring with the finger, the front badge under it; let go, it keeps the finger's speed and slows back to its steady turn over a few seconds. A flick in the same direction while it still spins adds to it: one flick gives at most 0.8 turns a second, the ring never passes 3. Above 2 turns a second the ghost is dizzy until it drops under 0.5: his eye stops where it is and winds out into a spinning spiral (about a third of a second), he sways from his tail, and the badges drift out of the ring, each its own way, floating back once he recovers.

## Rules

A drag past six pixels never opens the badge under it; a tap still does. Only sideways movement is taken (touch-action pan-y), so vertical scrolling over the ring stays the browser's. Under reduced motion there is no momentum, so no dizziness. The thresholds are single numbers in the orbit's script, tuned on Paweł's phone.

## What this prevents

A hero that only plays to people who find the trick while hiding its links or trapping the scroll; a dizzy state reached by accident on a normal swipe.

## Revisit when

Analytics show the ring is played with more than its links are used, or if the scattered badges over the H1 read as broken on a real phone. The snap on release is still on offer.

---

*See also: [[decisions/product/the-hero-says-what-the-site-is]]*
