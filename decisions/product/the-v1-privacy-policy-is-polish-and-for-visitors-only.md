---
description: "18.12: the V1 privacy policy is written in Polish from what the code does, covers Poland only and visitors only (no owner section), names every processor and keeps PostHog data 30 days; open points stay [CONFIRM] until Paweł answers."
---

# The V1 privacy policy is Polish, for Poland, and for visitors only

**Date:** 2026-12-18
**Status:** Decided
**Executed:** partly — 18.12 the page `/polityka-prywatnosci`, the draft `compliance/privacy-notice.md` and the record `compliance/ropa.md` rewritten, merged into `main`; the evening's answers applied (see the amendment). Left: PostHog's entity and DPA, Anthropic's DPA read, the effective date set on launch day
**Area:** Analytics | Brand

---


## Problem

The published policy was written in the autumn and no longer matched the app: it named a company "that runs the server on our behalf" that does not exist, left out the contact form, the server logs, the hosting and mail providers and Anthropic, and did not say how long backups last. Before launch the page makes legal statements to every visitor, so it has to say what the code and the servers actually do, and only that.

## Options considered

Keep patching the old page sentence by sentence. Write one policy for the EU from the start. Write the V1 policy for Poland and the visitor only, from an inventory of the code and the servers, and show the owner sentences only when the owner panel opens.

## Decision

Paweł chose the last: V1 is Poland only, in Polish, and the owner section is not part of it (the owner sentences stay in the template behind the owner switch, as the project rule requires). PostHog keeps data 30 days. When UNI goes to other EU countries the files are updated then.

## Rules

The code is the source and the policy follows it, never the reverse. Every processor appears by name (OVH, Scaleway, PostHog, Anthropic) and nobody who is not one. Retention periods on the page are read from the app's settings where they exist, so a changed setting changes the sentence, and tests fail if the page and the servers disagree on log retention or backup length. Anything not confirmed by Paweł stays marked `[CONFIRM]` in the draft and is listed as open; the ROPA is internal and never published.

**Amended 2026-12-18 (evening) — Paweł's answers.** *No address* on the page: V1 is for building presence; the name and kontakt@ meet Art. 13(1)(a). *No section on children* and no age stated: Art. 8 needs both consent and a service offered directly to a child (EDPB Guidelines 05/2020, paragraphs 127 and 130), and UNI is not aimed at children; Art. 13 asks for no age. *The mailbox* is kept 12 months after the matter is closed — no quarterly clean-up promised, because none runs. *OVH's DPA is signed*, and its mailbox is in the EU. *PostHog discards client IP*, so the page says the address is not stored. *The effective date* is launch day. *The home-server copy and spreadsheet rules* in the ROPA stay guidance, not strict rules, for now. *Scaleway:* only the Object Storage free trial ended; the bucket `uni-backups-prod` stands, now billed by use (cents a month), and the DPA is part of Scaleway's General Terms, so it never lapsed. Tests in `PublishedPagesAreTrueTest` pin the mailbox wording, the IP sentence and the missing age section.

## What this prevents

A published page promising things the app does not do, or hiding recipients that a reviewer would notice first; and owner copy appearing before owners can use anything.

## Revisit when

UNI serves visitors outside Poland, the owner panel opens (V2), or a new service receives personal data.

---

*See also: [[decisions/product/personal-data-expires-rows-do-not]] · [[decisions/product/contact-is-an-address-and-a-form]] · [[decisions/product/analytics-are-on-from-launch]] · [[decisions/product/consent-must-be-storable-where-it-is-given]]*
