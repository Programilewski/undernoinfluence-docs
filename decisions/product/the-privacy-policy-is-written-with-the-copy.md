---
description: "04.12: the privacy policy is written once, in the copy pass just before production, from the system as it then stands; it stays a launch gate. The DPAs are contracts, not copy: signed while the production accounts are set up in Phase 7."
---

# The privacy policy is written with the copy

**Date:** 2026-12-04
**Status:** Decided
**Executed:** standing rule — the policy is written in the copy pass; the DPAs in Phase 7
**Area:** Brand | Analytics

---

## Problem

The backlog put the privacy policy (PostHog through our own domain, the DPAs) before the copy pass. The policy describes what the system does with personal data, and the system still changes; writing it now means writing it again after each change, the same reason the copy is written last.

## Options considered

Write the policy now and amend it as the system changes; write it with the copy, once, just before production; leave it until after launch.

## Decision

Paweł (04.12): if the system changes, the policy changes, so to avoid doing it several times it waits for the copy pass and is written once, from the app's state. It is still a launch gate: analytics are on from the first day and the consent banner links to the policy, so production does not open without it. The data-processing agreements are contracts, not copy, so they do not wait for the copy pass; they are signed while the production accounts (OVH, Scaleway, PostHog's production project) are set up in Phase 7, and the policy names them.

## Rules

Until the copy pass, `database/schema.md` in the application repository is the running list of what the policy must say: every column holding personal data and how long it is kept, kept current with each migration. A change that touches personal data updates that file, not a draft of the policy. The copy pass writes the policy after the public pages and before the production deploy. The compliance hour's DPA and recipient items are done in Phase 7.

## What this prevents

Rewriting a legal page after every change to the system, and a published policy that names processors with no signed agreement behind them.

## Revisit when

If production gets a date that leaves no room for the copy pass, or if anything goes public before production that collects personal data.


## Amended 2026-12-14

The contact form added on 14.12 ([[decisions/product/contact-is-an-address-and-a-form]]) is a new processing of personal data: the policy must cover it (what is kept, for the reply only, the address emptied 12 months after handling) and must name the data controller.

*See also:* [[decisions/product/public-copy-is-written-last]], [[decisions/product/analytics-are-on-from-launch]]
