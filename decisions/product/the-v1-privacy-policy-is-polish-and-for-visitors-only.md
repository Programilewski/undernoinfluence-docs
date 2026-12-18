---
description: "18.12: the V1 privacy policy is written in Polish from what the code does, covers Poland only and visitors only (no owner section), names every processor and keeps PostHog data 30 days; open points stay [CONFIRM] until Paweł answers."
---

# The V1 privacy policy is Polish, for Poland, and for visitors only

**Date:** 2026-12-18
**Status:** Decided
**Executed:** partly — 18.12 the page `/polityka-prywatnosci`, the draft `compliance/privacy-notice.md` and the record `compliance/ropa.md` rewritten, Paweł's answers applied, both DPAs read; merged into `main` and released to the home server as v0.1.56 (the transfer wording of section 8 is on `main`, after the tag). Left: Paweł signs PostHog's DPA in the app; whether to add the sentence on obtaining a copy of the SCCs; the effective date set on launch day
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

**Amended 2026-12-18 (evening) — Paweł's answers.** *No address* on the page: V1 is for building presence; the name and kontakt@ meet Art. 13(1)(a). *No section on children* and no age stated: Art. 8 needs both consent and a service offered directly to a child (EDPB Guidelines 05/2020, paragraphs 127 and 130), and UNI is not aimed at children; Art. 13 asks for no age. *The mailbox* is kept 12 months after the matter is closed — no quarterly clean-up promised, because none runs. *OVH's DPA is signed*, and its mailbox is in the EU. *PostHog discards client IP*, so the page says the address is not stored. *The effective date* is launch day. *The home-server copy and spreadsheet rules* in the ROPA stay guidance, not strict rules, for now. *Scaleway:* only the Object Storage free trial ended; the bucket `uni-backups-prod` stands, now billed by use (cents a month), and the DPA is part of Scaleway's General Terms, so it never lapsed. Tests in `PublishedPagesAreTrueTest` pin the mailbox wording, the IP sentence and the missing age section. *Both DPAs read (18.12, late).* Anthropic: EEA customers contract with Anthropic Ireland, Limited; the DPA is incorporated into the Commercial Terms; the SCCs (Modules Two and Three) are incorporated; no Data Privacy Framework; processing worldwide through Google Cloud, AWS and Azure; API inputs and outputs deleted within 30 days, up to two years if flagged. PostHog: the party is PostHog Inc. (US); its EU Cloud stores data in Frankfurt, but its DPA (§10.2) says it processes in the US too, under the DPF (§10.3) and module 2 SCCs (§10.4); the DPA binds only once generated and signed in the app. So section 4 names Anthropic Ireland Limited and PostHog Inc., and section 8 names both transfers and their safeguards — logging into the EU instance does not take the US sentence away, because Art. 13(1)(f) asks where the data may go, not where it is stored.

## What this prevents

A published page promising things the app does not do, or hiding recipients that a reviewer would notice first; and owner copy appearing before owners can use anything.

## Revisit when

UNI serves visitors outside Poland, the owner panel opens (V2), or a new service receives personal data.

---

*See also: [[decisions/product/personal-data-expires-rows-do-not]] · [[decisions/product/contact-is-an-address-and-a-form]] · [[decisions/product/analytics-are-on-from-launch]] · [[decisions/product/consent-must-be-storable-where-it-is-given]]*
