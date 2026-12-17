---
description: "17.12: from the first production deploy until launch day the whole site asks for one username and password in nginx; /bot, /up and static files stay open. The admin panel moves to admin.undernoinfluence.pl, reachable over Tailscale alone, and the public site has no /admin."
---

# The site is closed behind one password until launch

**Date:** 2026-12-17
**Status:** Decided
**Executed:** partly — in the playbook and the application 17.12.2026, checked on nginx stable in a container from a public and a Tailscale address; runs on the VPS at the first provision (runbook Phase 7). The admin host also waits for its DNS record and certificate
**Area:** Infrastructure

---

## Problem

Production starts empty and the venues are entered on it, so for some weeks the domain would show an unfinished catalogue to visitors and to Google. An HTTP password was planned in September as a Ploi setting; Ploi was dropped on 29.09 and the password never reached the playbook. As written, the runbook would have made the site public at the first deploy.

## Options considered

`robots.txt` alone (a blocked address can still be listed when somebody links to it, and visitors are not stopped). Laravel's maintenance mode (stops the scheduler, and the queue unless forced). Opening nearly empty and relying on noindex. A password in nginx. For the panel: renaming `/admin` (hides it from bots that guess, and breaks the nginx rule the day the two names differ), or its own host on Tailscale.

## Decision

nginx asks for one username and password in front of everything PHP answers, from the first deploy until launch day. `/bot` stays open because UNIbot's User-Agent sends venues there, and `/up` because the deploy and the outside monitor ask it; static files stay open because one locked picture on `/bot` makes a browser show the password box. Everything closed also carries `noindex`.

The panel keeps the path `/admin` and gets its own host, `admin.undernoinfluence.pl`, whose DNS record is the server's Tailscale address. On the public host `/admin` is a 404 from nginx, and Laravel has no such route there.

## Rules

The closed weeks are weeks, not months: a password does not hurt ranking, but a new domain only starts building it once the site is open. City pages under 20 venues and thin districts are noindex on their own, so the site can open with one good Warsaw batch. The password is generated on the box and lives only there. `site_closed` in the production inventory is the one switch. `admin_host` in the inventory and `UNI_ADMIN_DOMAIN` in the box's `.env` are the same name. The session cookie stays host-only (`SESSION_DOMAIN=null`): Paweł signs in on the admin host, and looks over the public pages there too, with the admin bar.

The admin host's certificate is renewed from the PC through OVH's DNS, because Let's Encrypt cannot reach a Tailscale address and the OVH token can change every record of the domain, so it never sits on the server. The server installs only a valid certificate for that name, and e-mails when either certificate has 14 days or fewer left.

## What this prevents

An empty catalogue as the first impression, for a person or for Google; a launch that happens by itself at the first deploy; a panel login form reachable from the internet because one of two settings was changed.

## Revisit when

Launch day, when the switch goes to false. After that only the admin host part stands.

---

*See also: [[decisions/product/admin-access-is-three-layers]] · [[decisions/product/a-city-page-is-indexed-from-twenty-venues]] · [[decisions/product/php-is-limited-per-visitor]]*
