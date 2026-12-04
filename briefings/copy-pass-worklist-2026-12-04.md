---
description: "04.12: the copy pass's worklist — every public page read as rendered and checked against the code, listing what is untrue, unfinished or against a record; the privacy policy's inputs from the app's state and database/schema.md; no rewrites."
---

# The copy pass: worklist

**Date:** 2026-12-04. Read from the local site as rendered (`/`, `/jak-to-dziala`, `/slownik`, `/suchy-styczen`, `/kontakt`, `/regulamin`, `/polityka-prywatnosci`, a city, a venue, a shared-recipe drink and a category page, the cookie panel and the footer), each claim checked against the code. Per [[decisions/product/public-copy-is-written-last]] and [[decisions/product/the-privacy-policy-is-written-with-the-copy]], this is the list the pass works from; it rewrites nothing. **High** = untrue today or a legal page wrong; **Medium** = unfinished, misleading or against a record; **Low** = wording.

## 1. Untrue today — fix first

| # | Where | It says | What is true | Sev |
|---|---|---|---|---|
| 1 | Cookie panel (`partials/cookie-consent`) | „Anonimowe statystyki ruchu przez PostHog" | PostHog gives the browser a random identifier for 12 months; the policy itself calls it a pseudonym and treats it as personal data. The panel contradicts the policy it links to. | High |
| 2 | Regulamin §6 | „adresy IP są hashowane i nie są przechowywane w jawnej formie" | Our own events carry **no IP at all**, hashed or not (`events` has no identifier; the policy says so). Two legal pages contradict each other. | High |
| 3 | Privacy policy §4 | „Skrypt PostHog jest ładowany z serwerów PostHog" | Since 03.12 everything goes through `/goblin` on our own domain: the script and the events pass our server, which strips our cookies and forwards the visitor's IP address to PostHog's EU hosts. The policy must say a proxy exists and what passes through it. The IP stays out of PostHog only through the project's "discard IP" setting, which must be confirmed on the production project at runbook 7.5. | High |
| 4 | Privacy policy §4 | PostHog collects „odwiedzane strony, użyte filtry, popularne lokale, kliknięcia w linki zewnętrzne" | `autocapture: true`: it records every click and form interaction on the page, not only those four. Session recording, heatmaps and dead clicks are off; that can be said. | High |
| 5 | Privacy policy §6 | „Dostawca infrastruktury serwerowej oraz podmiot obsługujący serwer w naszym imieniu" | No one runs the server for us since Ploi was dropped (28.09). The host, **OVH**, is not named. | High |
| 6 | Privacy policy §5 | Retention covers only the anonymous events | Missing (from `database/schema.md`): report e-mails emptied after 12 months; erasure requests (emptied on completion, a rejected one after 12 months); failed jobs after 30 days (they hold recipients' addresses); rate-limit keys (an MD5 of the IP address) after five minutes; menu files (only the current one, deleted when replaced, rejected or erased, and kept out of backups); backups (seven dailies and four weeklies; production's on Scaleway); PostHog's own retention; server logs. | High |
| 7 | Privacy policy §4 | „Po stronie serwera sesja jest zapisywana razem z adresem IP i nazwą przeglądarki" | Production keeps sessions in files: no IP address and no user agent are stored (the sessions-hold-no-ip-address record). It discloses more than happens. | Medium |
| 8 | Suchy styczeń, „Gdzie wyjść" | „Przy każdym widać, ile pozycji mamy potwierdzonych i kiedy ostatnio sprawdzaliśmy ofertę" | The tiles show the count, not the date. | Medium |
| 9 | Home, hero | „Aktualne menu, zweryfikowane informacje." | Only some venues are checked item by item (locally 31 of 134 carry the badge); the rest are read from their site and approved. „Zweryfikowane" promises what the badge is for. | Medium |

## 2. Unfinished

| # | Where | What is missing | Sev |
|---|---|---|---|
| 10 | Home (category tiles), Słownik („Przejrzyj po kategorii"), Suchy styczeń („Co zamawiać"), Jak działa (the tiles: „piwo, wino, drink, cydr albo napój musujący") | **The sixth category, (Nie)mocne**, is active and holds 225 items locally, but no page lists it. The glossary explains alcohol-free spirits and then links to five shelves. | Medium |
| 11 | Regulamin header, policy header | „Ostatnia aktualizacja: czerwiec 2026" / „listopad 2026" — set to the publication date. | Low |
| 12 | Regulamin §4 | Lists four venue types (restauracje, bary, kawiarnie, puby); the system has six, including hotels (one is visible on Suchy styczeń) and „inne". | Medium |
| 13 | Regulamin §2–§3 | Owners „weryfikują profil", and „zgłosić chęć weryfikacji profilu" leads to the Sprawdzona karta badge. In V1 an owner writes an e-mail; the badge is a check of the menu, not of the profile. With the owner panel coming in V2, write §2 for V1 and add the panel when it goes live ([[decisions/product/badge-copy-does-not-say-who-checked]]). | Medium |
| 14 | Privacy policy, logged-in users | §2 says „Serwis nie prowadzi rejestracji", while §3 describes logged-in users whose events carry their account id and first name. Both are true depending on `UNI_OWNER_ACCESS`; in V1 it is off, so the account sentences either follow the switch or wait for V2. | Medium |
| 15 | Privacy policy, recipients | Scaleway is named for e-mail only; production's backups go there too. Anthropic is in the USA with no transfer basis stated (SCCs or the Data Privacy Framework). Decide whether to name the search services that receive venue names and addresses (Brave, Bright Data) and Healthchecks.io; none of them receives a visitor's data. | Medium |
| 16 | Privacy policy, the DPAs | Each named processor needs its DPA signed in Phase 7 (OVH, Scaleway, PostHog); the policy names them only after that. The compliance hour lists the rest of its items. | Medium |
| 17 | Privacy policy, the commitment | „Lists of venues are never sold as leads": one sentence here if it fits (backlog, After launch). | Low |
| 18 | Privacy policy, „Nie licz moich wizyt" | „licznika, o którym lokal jest informowany" — no venue sees its counts in V1 (the owner panel is off). | Low |

## 3. Against a record

| # | Where | It says | Record | Sev |
|---|---|---|---|---|
| 19 | Suchy styczeń, „Czym to nie jest" | „…nie mamy zdania o tym, jak państwo powinno regulować alkohol." | UNI takes no public position on alcohol policy, and the only subject it speaks about publicly is what a person can order. Saying it has no opinion still brings the subject up. The sentence after it („Zajmujemy się jednym pytaniem…") works alone. | Medium |
| 20 | Kontakt | „czyta ją ta sama osoba, która prowadzi serwis"; „Administratorem danych jest Paweł Milewski" | The brand is faceless. The controller's name is required in the privacy policy, so keep it there; on the contact page it can point to the policy instead of naming him twice. Your call. | Low |

## 4. Wording

| # | Where | Note |
|---|---|---|
| 21 | Jak działa, tiles | „Najedź na kwadrat" — on a phone there is no hover; say what a tap does. |
| 22 | Jak działa, „Prowadzisz lokal?" | „Dowiedz się, jak dodać swój lokal" leads to a button „Napisz do nas": the promise is a page, the action is an e-mail. |
| 23 | Category page | Heading „Bezalkoholowe Piwo 0%" — says it twice, with a capital P mid-phrase. |
| 24 | Shared-recipe page | „Podawane w 26 miejscach w Warszawie", with „Wersje lokali" below it listing a Kraków bar. Check whether the count and the city label match what is listed. |
| 25 | Słownik, „Bezalkoholowe" | „Tyle samo co dojrzały banan albo kefir": a claim with no source on the page. Keep it only if it can be sourced. |

## Checked and true

The fresh-date colour turns grey after 90 days (`uni.freshness_days`). The Sprawdzona karta badge lasts 180 days (`uni.verification_valid_days`). Menus are read again every four weeks unless a venue has its own cycle („zwykle co kilka tygodni" holds). Every menu line is approved by a person. The venue erasure deletes the profile, its contact data, its reports, raw events and uploaded files, as the policy says. „Najbliżej mnie" exists and stores nothing. The X-Robots-Tag `noai, noimageai` goes out on every response. The menu-file paragraph in the policy matches the code. The venue page links to Google Maps and Instagram in place of opening hours, as „Jak działa" says.

## Not read

The 404 and error pages; `/zglos-lokal` and the owner panel (behind `UNI_OWNER_ACCESS`, V2); the venue page's „Coś się nie zgadza?" form text; the discovery page's filter labels.

## Open questions

| # | Question | Recommendation |
|---|---|---|
| 1 | Does (Nie)mocne go on the home page and the glossary with the other five? | Yes. It is a live category with items, and the glossary already explains it. |
| 2 | Is the contact page's „ta sama osoba, która prowadzi serwis" kept? | Keep the promise of a human reply and drop the person: „czyta ją człowiek". |
| 3 | Are search services named in the policy? | No, unless a visitor's data reaches them. Venue names and addresses are not personal data, but write the reason down. |
