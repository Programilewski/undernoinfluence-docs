---
description: "03.12: the browser's analytics go through /goblin on our own domain to PostHog EU; nginx strips our cookies and credentials, forwards only the visitor's address as nginx saw it, sets nothing of PostHog's on our domain (no cookie, HSTS or CORS), renames PostHog's request paths that filter lists block anywhere, and heatmaps and dead-click capture stay off."
---

# The analytics proxy at /goblin

**Date:** 2026-12-03
**Status:** Decided
**Executed:** 2026-12-03 — v0.1.50 and v0.1.51 on the home server, with two Ansible runs for the web server config; events seen in PostHog from regular Brave, Brave Origin, Firefox and Android
**Area:** Analytics

---

## Problem

[[decisions/product/analytics-are-on-from-launch]] decided that events go through our own domain, because Brave's Shields blocked PostHog's hosts on Paweł's phone. A reverse proxy carries every visitor's traffic and address, so getting it wrong means leaking our cookies to a third party, letting anyone forge an address, or letting PostHog set things on our domain. Filter lists also block some of PostHog's paths on any domain, so a naive proxy would still be blocked.

## Options considered

For the path: PostHog's suggested `/ingest` (on filter lists' radar) or a neutral name. For the requests: pass PostHog's paths as they are, or rename them. For PostHog's response headers: pass them through, or hide them.

## Decision

Paweł chose the path `/goblin` (03.12) and asked for a full review of the proxy for safety and completeness before building it. The web server passes `/goblin` to PostHog EU's two hosts, fixed in the config, never taken from the request. The browser's request paths are renamed (`/e/` → `/p/`, `/i/v0/e/` → `/q/`, `/i/` → `/r/`, `/flags/` → `/f/`, `/array/` → `/c/`), because EasyPrivacy and uBlock's lists block `/i/v0/e/` and `/e/?ip=…` on any domain; the first rename (`/i/` → `/q/`) still matched a rule and was corrected before deploy.

## Rules

Our cookies and Authorization never leave the box; the visitor's address goes as nginx saw it, and any address a client claims is dropped. Nothing of PostHog's is set on our domain: no cookie, no Alt-Svc, no HSTS (PostHog's is a year with includeSubDomains, which would override the runbook's cautious start and bind every subdomain; found 03.12 in Brave's network panel), no CORS. Only GET and POST, 2 MB bodies, a rate limit per address, no access log for the path, TLS to PostHog verified, its rotating hosts looked up again every five minutes. `/goblin` is reserved from city slugs. Heatmaps, dead-click capture and web vitals stay off: they are not used, the project's own heatmap setting loaded the dead-click script regardless, and filter lists block that script by name. Consent is unchanged: nothing loads before *Zaakceptuj*. A test pins the paths, hosts, cleared headers and options.

## What this prevents

Visitors who accepted but use a blocker going uncounted; our session and XSRF cookies reaching PostHog; forged addresses in the analytics; a third party's HSTS binding the domain and its subdomains for a year.

## Revisit when

If a filter list starts blocking `/goblin` or the renamed paths, or posthog-js changes its request paths (the test of the rename map is the place to look first).

*See also:* [[decisions/product/analytics-are-on-from-launch]], [[decisions/product/consent-banner-design]], [[decisions/product/posthog-cdn-lazy-init]]
