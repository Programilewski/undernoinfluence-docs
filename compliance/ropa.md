---
description: "Record of processing activities (Art. 30), filled for V1 from the code on 18.12: nine activities, their data, recipients, transfers, retention and safeguards. Internal, never published. Open points marked [CONFIRM]."
version: 0.2
owner: Paweł Milewski
updated: 2026-12-18
status: draft — built from audits/2026-12-18-privacy-data-map.md; the public counterpart is privacy-notice.md
---

# Record of Processing Activities

**What this is.** The Article 30 GDPR record for Under No Influence V1: Poland only, browse-only, owner access switched off. Internal: it is never published beside the policy. Every period below is read from the code on 18.12.2026 (`config/uni.php` retention, `routes/console.php`, `config/logging.php`, `config/backup.php`, the nginx role) unless marked `[CONFIRM]`. Rewrite it from the code when a processing activity changes, in the same session as the policy.

**Retention here is anonymisation, not deletion:** the identifying columns are emptied and the row stays, so counts survive (the personal-data-expires-rows-do-not record).

## Controller

- **Controller:** Paweł Milewski, operating undernoinfluence.pl; no postal address published in V1 (decided 18.12), contact by e-mail
- **Contact for data protection:** kontakt@undernoinfluence.pl
- **Representative (Art. 27):** not applicable — the controller is in the EU
- **Data protection officer:** none appointed `[CONFIRM: not required — no large-scale monitoring, no special categories]`
- **Review:** when a processing activity changes, and at the compliance hour

## Processors

| Processor | Service | Activities | Data location | DPA | Transfer safeguard |
|---|---|---|---|---|---|
| OVH | VPS, domain, mailbox | All | Server in Warsaw, PL; mailbox EU (`urn:v1:eu:resource:emailDomain`) | Signed (18.12) | None needed if EU |
| Scaleway | Transactional Email; Object Storage for backups | 3, 9 | France (fr-par) | Part of Scaleway's General Terms, accepted with the account; the Object Storage free trial ended 18.12, billing only | None needed |
| PostHog Inc. (US) | Product analytics, after consent | 4 | EU Cloud, AWS Frankfurt | `[CONFIRM: accepted]` | US company: EU-US Data Privacy Framework per its privacy policy DPA §10: processes in the US; DPF participant (§10.3) and module 2 SCCs (§10.4) |
| Anthropic Ireland, Limited (EEA customers) | Reading menu files | 7 | Worldwide via GCP, AWS, Azure; US included | DPA of 24.02.2025, incorporated into the Commercial Terms (read 18.12) | SCCs Module Two/Three incorporated (DPA §I.1); no DPF. API inputs and outputs deleted within 30 days, up to 2 years if flagged |
| Tailscale | Admin's private network | 8 | `[CONFIRM]` | `[CONFIRM]` | `[CONFIRM]` |

Not processors of personal data: Brave Search, Bright Data, GUGiK, Overture Maps, Healthchecks.io — they receive search queries, venue facts or a health ping, never data about a person (the 17.12 privacy audit).

## 1. Contact messages and correspondence

- **Purpose:** answer people who write through `/kontakt` or to kontakt@.
- **Data subjects:** visitors, venue staff, anyone who writes.
- **Data categories:** e-mail address; message text, which can hold anything the sender typed, including a name or phone number.
- **Legal basis:** Art. 6(1)(f), answering the message `[CONFIRM]`.
- **Recipients:** OVH (server and mailbox); Scaleway (encrypted backups).
- **Transfers outside the EEA:** none.
- **Retention:** `contact_messages.contact_email` and `message` emptied 12 months after `reviewed_at`, or after arrival if never handled (`uni:anonymise-expired-data`, `uni.retention.contact_months`). Mailbox threads: 12 months after the matter is closed, deleted by hand (decided 18.12).
- **Source in code:** `ContactMessageController`, `StoreContactMessageRequest`, `AnonymiseExpiredData`.

## 2. Venue inaccuracy reports

- **Purpose:** correct a listing someone says is wrong, and reply.
- **Data subjects:** visitors.
- **Data categories:** e-mail address; free-text note.
- **Legal basis:** Art. 6(1)(f), accurate listings.
- **Recipients:** OVH; Scaleway (backups).
- **Transfers outside the EEA:** none.
- **Retention:** `contact_email` and `note` emptied 12 months after closing, or after arrival if never closed.
- **Source in code:** `VenueReportController`, `StoreVenueInaccuracyReportRequest`, `AnonymiseExpiredData`.

## 3. Data subject requests, including venue erasure

- **Purpose:** act on access, erasure and other requests, and keep proof that an erasure was done or why it was refused.
- **Data subjects:** venue owners and staff; anyone exercising a right.
- **Data categories:** name, e-mail address, request and verification notes.
- **Legal basis:** Art. 6(1)(c) with Arts. 12–22 `[CONFIRM]`.
- **Recipients:** OVH; Scaleway Transactional Email (completion or rejection mail); Scaleway (backups).
- **Transfers outside the EEA:** none.
- **Retention:** a completed request is emptied when the erasure runs, and only status and dates stay. A rejected one loses the requester's name, e-mail, id and notes 12 months after `rejected_at`. An open request is never touched.
- **Source in code:** `EraseVenueAction`; the procedure for one person's request is `one-persons-request.md`.

## 4. Product analytics with consent (PostHog)

- **Purpose:** understand how the site is used.
- **Data subjects:** visitors who accept analytics; never signed-in accounts, never internal traffic.
- **Data categories:** random browser identifier (`ph_*` cookie and localStorage), pages viewed, clicks (autocapture), page leave; the IP address in transit through the `/goblin` proxy, not stored: "Discard client IP data" is on in the project (Paweł, 18.12). Search text is stripped from URLs before sending. Session recording, heatmaps, surveys, dead clicks and performance capture are off (`PostHogOptionsArePinnedTest`).
- **Legal basis:** Art. 6(1)(a) consent; device storage needs consent under the Prawo komunikacji elektronicznej.
- **Recipients:** PostHog.
- **Transfers outside the EEA:** `[CONFIRM: none if EU cloud only; the US parent's access is covered by its DPA]`.
- **Retention:** 30 days in PostHog (confirmed 18.12); the identifier lives in the browser up to 12 months and is removed when consent is withdrawn.
- **Source in code:** `resources/js/analytics.js`, `consent.js`, `PostHogService` (server side, signed-in users with consent only, which V1 does not have publicly).

## 5. Anonymous statistics

- **Purpose:** count views, clicks and searches per venue, category and city.
- **Data subjects:** none identified.
- **Data categories:** event type, time, venue, city, coarse device and entry-source buckets, cleaned search phrases. No IP address, session, user or browser name.
- **Legal basis:** not personal data. Recorded here so the claim can be checked: `events` must stay free of identifiers.
- **Recipients:** OVH; Scaleway (backups).
- **Retention:** indefinite, by decision (the raw-events-are-kept-not-pruned record).
- **Source in code:** `EventLogger`, `VenueAnalytics`, `DiscoveryAnalytics`, `BotDetector`, `InternalTraffic`.

## 6. Technical logs and security

- **Purpose:** keep the site running, investigate faults, spot scrapers and abuse.
- **Data subjects:** every visitor; the administrator.
- **Data categories:** nginx access and error logs (IP address, browser name, URL, referrer, time); application log (route, user id, error; a keyed hash of the IP with the browser name for the bait export); audit log (admin actions); rate-limiter keys (MD5 of the IP); failed queue jobs (a mail job holds the recipient's address).
- **Legal basis:** Art. 6(1)(f), the security of the service.
- **Recipients:** OVH.
- **Transfers outside the EEA:** none.
- **Retention:** nginx logs 30 days (logrotate `rotate 30`); `laravel.log` 30 days; `audit.log` 90 days; `audit_logs.actor_id` nulled at 24 months; rate-limiter rows pruned every 5 minutes after expiry; `failed_jobs` 30 days.
- **Source in code:** `ansible/roles/nginx`, `config/logging.php`, `HoneypotController`, `routes/console.php`.

## 7. Venue listings and menu sourcing

- **Purpose:** show where a non-alcoholic drink can be ordered and keep the offer current.
- **Data subjects:** people running a venue as sole traders; anyone named incidentally on a menu.
- **Data categories:** a venue's public name, address, website, phone and e-mail as the venue publishes them; menu files, which may carry a phone number or name in their footer. Nothing personal is extracted: `sourcing_candidates` and `place_listings` never hold a person's name, firm name or NIP.
- **Legal basis:** Art. 6(1)(f). Source: the venue's own public pages (Art. 14 information through the policy and the `/bot` page) `[CONFIRM: Art. 14(5)(b) reliance for incidental menu data]`.
- **Recipients:** Anthropic (menu text and images, read twice); the public (the listing itself).
- **Transfers outside the EEA:** US and elsewhere, through Anthropic's subprocessors — SCCs Module Two/Three incorporated in its DPA (read 18.12).
- **Retention:** venue data while the venue is listed; only the current menu file, deleted when replaced, rejected or erased, and never in the backups (`config/backup.php` excludes `sourcing/menus`).
- **Source in code:** `SafeFetcher`, `AnthropicMessages`, `MenuSourceRecorder`, `EraseVenueAction`.

## 8. Administration

- **Purpose:** run the admin panel.
- **Data subjects:** the administrator.
- **Data categories:** name, e-mail, password hash, two-factor secret and recovery codes (encrypted with `APP_KEY`); audit trail of actions.
- **Legal basis:** Art. 6(1)(f).
- **Recipients:** OVH; Tailscale (device metadata for access).
- **Retention:** while the account exists; the actor id on audit rows nulled at 24 months.

## 9. Backups

- **Purpose:** restore the service after a failure.
- **Data subjects:** everyone in activities 1–8.
- **Data categories:** the whole database, except fetched menu files.
- **Legal basis:** that of each activity it copies; Art. 32 security.
- **Recipients:** Scaleway Object Storage.
- **Transfers outside the EEA:** none (fr-par).
- **Retention:** 7 daily + 4 weekly archives, nothing older than about five weeks. The run follows the nightly anonymisation, so an archive never holds a field the live database already let go. Erased data leaves the backups as they rotate.

## Not processed in V1

- **Owner accounts and venue claims** (`venue_claims`, owner `users`, VAT and KRS lookups, Instagram confirmation): built, switched off by `UNI_OWNER_ACCESS`. They get their own activity here on the day the switch is flipped.
- **Payments, newsletter and marketing:** none exist.

## Security measures (Art. 32, general description)

- HTTPS everywhere, with HSTS.
- Sessions in encrypted files, holding no IP address; host-only, secure cookies.
- The admin panel is not on the public site, only on a host reachable over Tailscale.
- Backups encrypted with AES-256 before they leave the server; the password is kept off the server.
- Personal data anonymised on schedule (`uni:anonymise-expired-data`, daily).
- A strict content security policy; no third-party scripts before consent; fonts and maps self-hosted.
- Server configuration from Ansible, run from the PC.
- **The home server:** if it ever holds a copy of production data, it carries the same retention, and the copy has `contact_messages`, `venue_inaccuracy_reports` and `venue_erasure_requests` emptied first. Guidance, not a strict rule for now (decided 18.12).
- **Spreadsheets:** no personal data is copied into one; the admin panel has no exporters. Guidance, not a strict rule for now (decided 18.12).

## Open items

| # | Item |
|---|---|
| 2 | DPAs: PostHog (generate and sign in the app, Legal), Tailscale. OVH signed 18.12; Scaleway's in its General Terms; Anthropic's incorporated, read 18.12 |
| 3 | Tailscale region. PostHog Inc. is the party (18.12) and discards client IP; OVH mailbox in the EU |
| 4 | Legal bases for activities 1 and 3; Art. 14(5)(b) for activity 7 |
