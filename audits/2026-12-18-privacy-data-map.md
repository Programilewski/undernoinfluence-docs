---
description: "What personal data the app collects, stores and sends on 18.12, read from the code: the data map, recipients, what fires before consent, and how the live policy differs. Input for the privacy notice and the ROPA."
version: 1.0
owner: Paweł Milewski
updated: 2026-12-18
status: snapshot — true on the day it was written; the policy and ROPA built from it are compliance/privacy-notice.md and compliance/ropa.md
---

# Privacy data map, as-is on 2026-12-18

**What this is.** The inventory the privacy-policy-generator skill builds before drafting a policy: what the application collects, where it keeps it, who else receives it, and what runs before a visitor consents. Read from the code on branch `delete-warning-and-strict-csp`, which carries every fix from the 17.12 privacy audit, and from `database/schema.md`. Owner access (`UNI_OWNER_ACCESS`) is off in V1 and its data is listed separately. This is an engineering inventory, not legal advice.

**Answers given on 18.12, after the first version of this map:** V1 is Poland only; the PostHog project keeps data 30 days; the policy leaves the owner sections out; the domain's DNS and mail are at OVH (MX `mx1–3.mail.ovh.net`, SPF `include:mx.ovh.com`, checked with `dig` on 18.12).

## What fires before consent

Close to nothing, and this is the strongest part of the setup.

- **PostHog.** Before a choice, the page carries only PostHog's inline stub (`resources/views/layouts/app.blade.php:37`), which loads no script and writes nothing. `posthog.init()` runs only from `grantConsent()` (`resources/js/analytics.js:89`). Without consent, `forgetPostHog()` removes any `ph_*` storage on every page load (`analytics.js:110`).
- **No outside hosts.** Fonts, map tiles, map glyphs and sprites come from our own server (`PublishedPagesAreTrueTest`); the browser reaches PostHog through `/goblin` on our own domain.
- **Set on the first request:** the session cookie and `XSRF-TOKEN`. Whether these count as strictly necessary is for the reviewer.
- **`uni_city`** is set only after a choice on the map (`app/Livewire/DiscoveryPage.php:261,284`); PRIV-01 is fixed.
- **For the reviewer:** our own statistics (`events`, `venue_stats`, `venue_category_stats`, `search_stats`) are written without consent. They hold no identifier and store nothing on the device, and the policy depends on that being true. They read the `uni_no_count` cookie, which the visitor sets themselves.

## Data

| Data | Comes from | Purpose | Stored where, how long | Shared with | Leaves the server? | Evidence |
|---|---|---|---|---|---|---|
| Interaction events: no IP, session, user or browser name | Every public page | Statistics, future owner reports | `events`, `venue_stats`, `venue_category_stats`, `search_stats`; kept indefinitely | Nobody | Backups only | `app/Services/Analytics/VenueAnalytics.php`; schema.md, `events` |
| Search phrases, cleaned of e-mails and phone numbers | Map search | Statistics | `events`, `search_stats`; kept indefinitely | Nobody | Backups only | `FreeTextScrubber`; schema.md |
| PostHog identifier, page views, clicks; IP address in transit | Browser, after consent | Analytics | PostHog EU; `ph_*` cookie and localStorage in the browser for up to 12 months; PostHog keeps events 30 days | PostHog (the proxy forwards the IP in `X-Forwarded-For`) | Yes | `analytics.js:48`; `ansible/roles/nginx/templates/uni.conf.j2:215` |
| E-mail address and message | Contact form `/kontakt` | Reply | `contact_messages`; both cleared 12 months after handling, or after arrival if never handled; the row stays | Host, backups; the reply goes out from the OVH mailbox | Yes | `ContactMessageController.php`; `AnonymiseExpiredData.php:113` |
| E-mail address and note | Venue report form | Fix the listing, reply | `venue_inaccuracy_reports`; both cleared 12 months after closing, or after arrival if never closed | Host, backups, OVH mailbox | Yes | `AnonymiseExpiredData.php:103` |
| Replies and correspondence | The `kontakt@` mailbox | Answering people | OVH mailbox; **no deletion rule yet** | OVH | Yes | DNS MX records |
| Erasure requester's name, e-mail, notes | E-mail to `kontakt@`, typed into the admin panel | Art. 17 request | `venue_erasure_requests`; emptied when the erasure runs; a rejected one's contact and notes after 12 months | Scaleway TEM (completion or rejection mail) | Yes | `EraseVenueAction.php:140,157` |
| Location | "Najbliżej" sort, after the browser's prompt | Sorting | Not stored, not logged | Nobody | No | `resources/js/discovery.js:986` |
| IP address, browser name, URL, referrer | Every request | Security, faults | nginx access and error logs, 30 days | Host | No | `ansible/roles/nginx/tasks/main.yml:87` |
| Keyed hash of the IP address, browser name, referrer | Bait export `/export/venues.json` | Spotting scrapers | Application log, 30 days | Host | No | `HoneypotController.php` |
| Application errors: route, user id, no request body or IP | Faults | Fixing them | `storage/logs/laravel.log`, 30 days | Host | No | `config/logging.php` |
| MD5 of the IP address (rate limits) | Forms | Abuse protection | Database cache, expired rows pruned every 5 minutes | Host | No | `routes/console.php` |
| Recipient address in a failed mail job | Queue | Debugging | `failed_jobs`, 30 days | Host | No | `routes/console.php` |
| Menu files, which may carry a manager's phone or a sole trader's name | Venues' websites, fetched by UNIbot | Building listings | Private disk, only the current file, not backed up | Anthropic (reading) | Yes, to the US | schema.md, `menu_sources` |
| Venue contact details (phone, e-mail) | Venue's own public pages | The listing | `venues`, published | Public | Yes | schema.md, `venues` |
| Admin account; audit log | Admin panel, reachable over Tailscale only | Running the site | `users`; `audit_logs` (actor nulled at 24 months); `audit.log` 90 days | Host | No | `config/logging.php`; `config/uni.php` retention |
| Everything above in the database | Nightly backup at 01:30 | Recovery | Scaleway Object Storage, fr-par, AES-256; 7 daily + 4 weekly, nothing older than about five weeks | Scaleway | Yes | `config/backup.php:349`; `.env.example` |

**Owner flow, off in V1 and not in the V1 policy:** claim contacts, NIP, registry lookup, owner accounts and two-factor secrets (`venue_claims`, `users`), sent to Scaleway TEM, the VAT and KRS registers (NIP only) and Instagram. All of it is behind `OwnerAccess::isOpen()`, and the live page shows those sentences only while it is on (`PrivacyPolicyFollowsTheOwnerPanelTest`).

## Recipients

| Third party | Receives | Role | Region | Contract | Evidence |
|---|---|---|---|---|---|
| OVH | Everything on the server; the domain's mail | Processor | Server in Warsaw; mailbox region [CONFIRM] | OVH's DPA is part of its terms [CONFIRM: accepted with the order] | VPS bought 15.12; DNS MX |
| Scaleway (Transactional Email) | Recipient address, mail content | Processor | France | [CONFIRM] | `.env.example` |
| Scaleway (Object Storage) | Encrypted backups | Processor | France, fr-par | [CONFIRM] | `config/backup.php` |
| PostHog | Browser identifier, events, IP address in transit | Processor | EU cloud; US company [CONFIRM: entity, DPA, "discard client IP data"] | [CONFIRM] | `config/services.php` |
| Anthropic | Menu text and images, with any incidental personal data | Processor | **US** | DPA with SCCs, accepted with the Commercial Terms; text not yet read | `config/services.php` |
| Tailscale | Metadata of the admin's own devices | Processor for the admin's access only | [CONFIRM] | — | `UNI_ADMIN_DOMAIN` |
| Brave, Bright Data, GUGiK, Overture, Healthchecks.io | Search queries, venue facts, a health ping | Not a recipient of personal data | — | — | 17.12 privacy audit |

## How the live page differs from the code

1. The contact form is missing.
2. It gives no retention periods for reports, messages, logs (30 days), the audit log (90 days) or backups. `.env.example` says the policy states 30 days for logs; it does not.
3. The host is not named, and the page mentions "a company that manages the server on our behalf", which is untrue: there is no Ploi, and Ansible runs from the PC.
4. Scaleway as the backup store is not named; neither is OVH as the mailbox.
5. It does not say that PostHog receives the IP address in transit.
6. Anthropic's transfer to the US has no safeguard stated, and there is no transfers section.
7. "Ostatnia aktualizacja: listopad 2026" is out of date.
8. The people a venue profile or a menu can name (sole traders) get only the menu-file paragraph.
9. No children section and no security section.
