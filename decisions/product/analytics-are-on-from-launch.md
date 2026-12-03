---
description: "03.12: PostHog is on from production's first day, in its own production project (test traffic stays in the existing one), sent through our own domain so blockers do not hide visitors who accepted; .env.example keeps analytics off and production's values are set in runbook 7.5."
---

# Analytics are on from launch, in their own project, through our own domain

**Date:** 2026-12-03
**Status:** Decided
**Executed:** partly — consent banner verified on the home server 03.12 and runbook 7.5 updated; the reverse proxy built and live on the home server 03.12 (v0.1.50–v0.1.51, [[decisions/product/the-analytics-proxy-at-goblin]]); the production project is created at runbook 7.5
**Area:** Analytics

---

## Problem

`.env.example` ships PostHog off, so production would have launched without analytics, and the first weeks, the ones that show whether people find a drink at all, would be lost. Testing it on the home server showed two more things: the PC and the home server share one PostHog key, so production on the same key would mix test visits into the launch numbers; and on Paweł's phone Brave's Shields blocked `posthog.com` after he accepted, so every visitor with a blocker who says yes is never counted.

## Options considered

Analytics off at launch and switched on later; on from launch in the shared project, filtering test traffic by rules; on from launch in a separate production project. For blockers: accept the loss; send events through our own domain (a reverse proxy).

## Decision

Paweł (03.12): "I'd like the analytics from the start." Production gets its own PostHog project (EU), whose key lives only in production's `.env`; the existing project keeps the PC and the home server. Events and the script go through a path on our own domain to PostHog EU, so a blocker matching `posthog.com` does not hide a visitor who accepted. Consent is unchanged: nothing loads before *Zaakceptuj*, and a refusal loads no script at all.

## Rules

`.env.example` keeps `POSTHOG_PUBLIC_ENABLED=false` and `POSTHOG_SERVER_ENABLED=false` (a switch ships in its safe state); production's key and both switches are set in runbook 7.5, and 7.5's check is a first visit appearing in the production project. The proxy forwards the visitor's IP, or country and city are lost. The privacy policy names PostHog before production goes public (its own Launch row).

## What this prevents

Launch weeks with no numbers; launch numbers polluted by testing; a share of consenting visitors silently missing, skewed towards people who use privacy browsers.

## Revisit when

If the proxy is ever seen as getting around a refusal (it must not: a refusal loads nothing), or PostHog's EU hosting or pricing changes.

*See also:* [[decisions/product/consent-banner-design]], [[decisions/product/posthog-cdn-lazy-init]], [[decisions/product/analytics-split-posthog-and-events]], [[decisions/product/three-environments-and-what-each-is-for]]
