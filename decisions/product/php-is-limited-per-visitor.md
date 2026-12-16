---
description: "16.12: nginx limits every request PHP answers to 5 a second per visitor (burst 30, 4 at once, 429 beyond), an IPv6 visitor counted per /64, Tailscale and the box itself never limited, static files never counted; PHP-FPM runs 20 processes instead of Ubuntu's 5. No Cloudflare in V1."
---

# PHP is limited per visitor, and the pool is big enough that one visitor can't fill it

**Date:** 2026-12-16
**Status:** Decided
**Executed:** partly — in the playbook 16.12.2026 (the nginx template and the php role) and checked on nginx stable in a container; runs on the VPS at the first provision (runbook Phase 7)
**Area:** Infrastructure

---

## Problem

Paweł asked to be safe "from bots, attacks, all the malicious traffic". Checking the site against twenty common attacks found that public pages had no limit at all: one script requesting pages, Livewire updates or search in a loop could keep every PHP process busy, and Ubuntu's default pool has five of them, so two busy visitors could take the site down for everyone. Forms already had honeypots and Laravel's own limits; the gap was the pages.

## Options considered

Cloudflare in front of the site (rejected again; earlier records rejected it for V1 and nothing has changed). A limit in Laravel middleware, which still spends a PHP process on every refused request. An nginx limit on PHP requests only, per address or per IPv6 /64. Leaving the PHP pool at Ubuntu's five, or sizing it from measured memory.

## Decision

nginx limits every request that reaches PHP: 5 a second per visitor with a burst of 30, at most 4 in PHP at once, and 429 beyond that (nginx's default 503 tells a search engine the site is down). An IPv6 visitor is counted by the first four groups of the address, one visitor per /64, as the application already does. Static files (build, tiles, map pictures) are never counted; Tailscale addresses and the box itself are never limited. PHP-FPM runs up to 20 processes: a page measured on the PC peaks at 45–65 MB and PHP stops a request at 128 MB, so 20 cost at most 2.5 GB of the VPS's 8 GB.

## Rules

Tailscale's ranges are written once in the playbook and both the exemption and the `/admin` allowlist read them. The pool is dynamic: 20 at most, 4 at start, 2–6 spare, each process replaced after 500 requests; the php role writes those keys into the pool file and a second run changes nothing. A test guards the template and the variables, so a later edit cannot drop the limit silently. If a real visitor is ever cut off, the numbers change here first.

## What this prevents

One script or one crawler taking every PHP process; a limit that itself costs PHP time; a whole mobile network behind one IPv4 address being blocked as one visitor while an IPv6 attacker rotates through its own /64; Paweł locked out of his own admin over Tailscale.

## Revisit when

Real traffic shows legitimate visitors getting 429s, a page's memory grows past the measured peak, the VPS changes size, or an attack exceeds what one box can absorb (then a front like Cloudflare is reconsidered).

---

*See also: [[decisions/product/admin-access-is-three-layers]] · [[decisions/product/the-admin-second-factor]]*
