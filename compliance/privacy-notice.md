---
description: "The V1 privacy policy, drafted in Polish from the code on 18.12 — the source of the /polityka-prywatnosci page. A draft for review, not legal advice; open points marked [CONFIRM]."
version: 0.2
owner: Paweł Milewski
updated: 2026-12-18
status: draft for review — built from audits/2026-12-18-privacy-data-map.md; not legal advice
---

# Polityka prywatności — projekt (V1)

> **Projekt do przeglądu, nie porada prawna.** Opisuje wyłącznie to, co robi kod na 18.12.2026 (gałąź `delete-warning-and-strict-csp`) i co potwierdził Paweł. Nie stwierdza zgodności z żadnym przepisem. Punkty oznaczone `[CONFIRM: …]` wymagają decyzji przed publikacją; ich lista jest na końcu, po angielsku. Zakres: V1, tylko Polska, bez sekcji dla właścicieli lokali (`UNI_OWNER_ACCESS` wyłączony). Strona `/polityka-prywatnosci` jest napisana z tego tekstu.

---

## 1. Kto odpowiada za Twoje dane

Administratorem Twoich danych osobowych jest **Paweł Milewski**, który prowadzi serwis Under No Influence pod adresem undernoinfluence.pl.

W każdej sprawie dotyczącej danych napisz na **kontakt@undernoinfluence.pl**. Nie wyznaczyliśmy inspektora ochrony danych.

## 2. Jakie dane zbieramy

Do przeglądania Serwisu nie potrzebujesz konta. Serwis nie prowadzi rejestracji.

### Dane, które nam podajesz

- **Formularz kontaktowy** — Twój adres e-mail i treść wiadomości.
- **Zgłoszenie nieaktualnych danych lokalu** — jeśli zgłosisz nieaktualne dane lokalu, zapisujemy podany adres e-mail i Twoją uwagę, żeby móc odpowiedzieć.
- **Wiadomości e-mail do nas** — adres, z którego piszesz, i treść korespondencji. Dotyczy to też żądania usunięcia profilu lokalu: zapisujemy wtedy imię i nazwisko, adres e-mail i notatki potrzebne do jego obsługi.

### Dane zbierane automatycznie

- **Anonimowe statystyki** — co zostało wyświetlone lub kliknięte (np. profil lokalu, filtr, wyszukiwana fraza), kiedy, w którym mieście i z jakiego rodzaju urządzenia. Nie zapisujemy przy tym adresu IP, identyfikatora sesji, nazwy przeglądarki ani żadnego identyfikatora osoby. Z wyszukiwanych fraz usuwamy adresy e-mail i numery telefonów. Tych danych nie da się powiązać z Tobą.
- **Logi serwera** — przy każdym żądaniu serwer zapisuje adres IP, nazwę przeglądarki, adres strony i stronę, z której przychodzisz.
- **Analityka PostHog** — tylko jeśli się na nią zgodzisz (punkt 5).
- **Lokalizacja** — tylko jeśli wybierzesz sortowanie „Najbliżej”, a przeglądarka zapyta Cię o zgodę. Współrzędne trafiają do serwera wyłącznie po to, żeby posortować wyniki — nie zapisujemy ich w bazie danych ani w logach.

### Dane z innych źródeł

- **Publiczne dane lokali** — nazwa, adres, strona internetowa oraz telefon i e-mail lokalu, jeśli lokal sam je publikuje. Jeśli prowadzisz lokal jako osoba fizyczna, mogą to być Twoje dane.
- **Karty menu** — nasz robot UNIbot czyta publiczne karty menu na stronach lokali, żeby sprawdzić, jakie napoje bezalkoholowe można w nich zamówić. Zapisujemy nazwy tych napojów, nie dane osobowe. Plik karty może jednak przypadkiem je zawierać, np. telefon albo imię i nazwisko osoby prowadzącej lokal w stopce. Dlatego trzymamy wyłącznie aktualny plik karty, dostępny tylko dla administratora.

## 3. Po co używamy danych i na jakiej podstawie

| Cel | Dane | Podstawa prawna |
|---|---|---|
| Odpowiedź na wiadomość z formularza lub e-mail | Adres e-mail, treść | Prawnie uzasadniony interes: odpowiedź na Twoją wiadomość (art. 6 ust. 1 lit. f RODO) `[CONFIRM]` |
| Poprawienie danych lokalu po zgłoszeniu i odpowiedź | Adres e-mail, uwaga | Prawnie uzasadniony interes: rzetelne dane w Serwisie (art. 6 ust. 1 lit. f RODO) |
| Obsługa żądania usunięcia danych i zachowanie dowodu, że zostało wykonane | Imię i nazwisko, e-mail, notatki | Obowiązek prawny (art. 6 ust. 1 lit. c w związku z art. 17 RODO) `[CONFIRM]` |
| Bezpieczeństwo, wykrywanie automatycznego pobierania danych, usuwanie błędów | Logi serwera | Prawnie uzasadniony interes: ochrona Serwisu (art. 6 ust. 1 lit. f RODO) |
| Analityka PostHog | Losowy identyfikator przeglądarki, odwiedzane strony, kliknięcia, adres IP w trakcie przesyłania (PostHog go nie zapisuje) | Zgoda (art. 6 ust. 1 lit. a RODO) |
| Prowadzenie listy lokali i aktualnej oferty napojów bezalkoholowych | Publiczne dane lokalu, plik karty menu | Prawnie uzasadniony interes: pokazanie, gdzie można zamówić napój bezalkoholowy (art. 6 ust. 1 lit. f RODO) |
| Anonimowe statystyki | Zdarzenia bez identyfikatora | Nie są danymi osobowymi |

Gdy podstawą jest prawnie uzasadniony interes, możesz wnieść sprzeciw (punkt 7).

## 4. Komu przekazujemy dane

Nie sprzedajemy danych i nie przekazujemy ich nikomu w celach reklamowych. Poniżej są wszystkie podmioty, które przetwarzają dane w naszym imieniu:

| Podmiot | Co robi | Jakie dane | Gdzie |
|---|---|---|---|
| **OVH** | Serwer, na którym działa Serwis, domena i skrzynka pocztowa kontakt@ | Wszystkie dane opisane w tej polityce, korespondencja e-mail | Serwer w Polsce (Warszawa); skrzynka w UE |
| **Scaleway** | Wysyłka automatycznych e-maili (np. potwierdzenie usunięcia danych) i przechowywanie zaszyfrowanych kopii zapasowych | Adres e-mail i treść wiadomości; zaszyfrowana kopia bazy danych | Francja |
| **PostHog** (PostHog Inc., USA; dane w UE, Frankfurt) | Analityka, wyłącznie po Twojej zgodzie | Losowy identyfikator przeglądarki, odwiedzane strony, kliknięcia, adres IP w trakcie przesyłania (PostHog go nie zapisuje) | Serwery w UE `[CONFIRM: podmiot i umowa]` |
| **Anthropic** (Anthropic Ireland Limited, Irlandia) | Odczytuje pliki publicznych kart menu i zwraca listę napojów bezalkoholowych | Treść karty menu, z danymi osobowymi, jeśli przypadkiem na niej są. Żadnych danych osób odwiedzających Serwis | Także poza EOG, m.in. USA (punkt 8) |

Każdy z tych podmiotów działa na podstawie umowy powierzenia przetwarzania danych `[CONFIRM: PostHog]`. Czcionki i mapy są serwowane z naszego serwera, więc żaden zewnętrzny dostawca czcionek ani map nie widzi Twojego adresu IP.

## 5. Pliki cookie i localStorage

| Nazwa | Po co | Kiedy powstaje | Jak długo | Zgoda |
|---|---|---|---|---|
| Cookie sesji (nazwa z konfiguracji) i `XSRF-TOKEN` | Chronią formularze przed podszyciem się pod Twoją przeglądarkę. Sesja po stronie serwera nie zawiera adresu IP ani nazwy przeglądarki | Przy pierwszej wizycie | 120 minut bezczynności | Niepotrzebna — niezbędne do działania `[CONFIRM]` |
| `uni_consent` | Zapamiętuje Twoją decyzję w sprawie analityki | Po wyborze w panelu cookies | 12 miesięcy | Niepotrzebna |
| `uni_city` | Otwiera mapę na mieście wybranym przez Ciebie ostatnio | Dopiero po wyborze miasta na mapie | 12 miesięcy, znika po wyczyszczeniu wyboru | Niepotrzebna `[CONFIRM]` |
| `uni_no_count` | Twoje wizyty nie zwiększają statystyk lokali | Gdy klikniesz „Nie licz moich wizyt” | 12 miesięcy | Niepotrzebna |
| `ph_…_posthog` (cookie i localStorage) | Losowy identyfikator przeglądarki dla analityki PostHog | Tylko po Twojej zgodzie | Do 12 miesięcy | **Wymagana** |

Przed Twoją zgodą skrypt PostHog nie jest ładowany i nic nie jest do niego wysyłane. Zgodę możesz wycofać w każdej chwili przez „Ustawienia cookies” w stopce strony. Usuwamy wtedy z Twojej przeglądarki wszystko, co zapisał PostHog.

## 6. Jak długo przechowujemy dane

Po upływie tych terminów usuwamy dane osobowe, a zostaje wyłącznie zapis bez nich (np. że wiadomość wpłynęła).

| Dane | Okres |
|---|---|
| Adres e-mail i treść wiadomości z formularza kontaktowego | 12 miesięcy od jej obsłużenia, a jeśli nie została obsłużona — od jej otrzymania |
| Adres e-mail i uwaga ze zgłoszenia nieaktualnych danych | 12 miesięcy od zamknięcia zgłoszenia, a jeśli nie zostało zamknięte — od jego otrzymania |
| Korespondencja w skrzynce kontakt@ | 12 miesięcy od zamknięcia sprawy |
| Żądanie usunięcia profilu lokalu | Dane osoby zgłaszającej usuwamy po wykonaniu żądania; po odmowie — 12 miesięcy od niej |
| Logi serwera | 30 dni |
| Dane w PostHog | 30 dni; identyfikator w Twojej przeglądarce — do 12 miesięcy albo do wycofania zgody |
| Kopie zapasowe | Najwyżej około 5 tygodni (7 dziennych i 4 tygodniowe). Dane usunięte z Serwisu znikają z kopii, gdy te są zastępowane nowszymi |
| Plik karty menu | Tylko dopóki jest aktualny; usuwamy go, gdy zastąpi go nowszy, gdy lokal zostanie odrzucony albo poprosi o usunięcie |
| Publiczne dane lokalu | Dopóki lokal jest w Serwisie |
| Anonimowe statystyki | Bezterminowo — nie identyfikują nikogo |

## 7. Twoje prawa

Masz prawo do dostępu do swoich danych, ich sprostowania, usunięcia, ograniczenia przetwarzania i przeniesienia. Możesz też wnieść sprzeciw wobec przetwarzania opartego na prawnie uzasadnionym interesie. Zgodę na analitykę możesz wycofać w każdej chwili; nie zmienia to zgodności z prawem tego, co działo się przed wycofaniem.

Napisz na **kontakt@undernoinfluence.pl**. Odpowiadamy bez zbędnej zwłoki, najpóźniej w ciągu miesiąca.

Właściciel lokalu może zgłosić żądanie usunięcia profilu lokalu i powiązanych danych e-mailem na ten sam adres. Usuwamy wtedy profil lokalu, jego dane kontaktowe, powiązane zgłoszenia, zdarzenia statystyczne dotyczące lokalu i pliki karty menu. Zostaje wyłącznie zapis, że żądanie wykonano, bez danych lokalu i danych kontaktowych.

Masz też prawo złożyć skargę do Prezesa Urzędu Ochrony Danych Osobowych (ul. Stawki 2, 00-193 Warszawa).

## 8. Przekazywanie danych poza Europejski Obszar Gospodarczy

**Anthropic**, który odczytuje pliki kart menu, przetwarza je także poza Europejskim Obszarem Gospodarczym, m.in. w USA. Podstawą przekazania są standardowe klauzule umowne zatwierdzone przez Komisję Europejską, włączone do umowy powierzenia przetwarzania danych z Anthropic. Nie przekazujemy mu danych osób odwiedzających Serwis — wyłącznie treść kart, które lokale same publikują.

**PostHog** przechowuje dane analityczne w UE, ale jako spółka amerykańska może je przetwarzać także w USA. Podstawą jest udział PostHog Inc. w programie EU-US Data Privacy Framework, dla którego Komisja Europejska stwierdziła odpowiedni stopień ochrony, oraz standardowe klauzule umowne w umowie powierzenia przetwarzania danych z PostHog `[CONFIRM: DPA podpisana w aplikacji PostHog]`.

Pozostałe dane przechowujemy w Unii Europejskiej.

## 9. Bezpieczeństwo

- Połączenie z Serwisem jest szyfrowane (HTTPS).
- Sesje po stronie serwera są szyfrowane i nie zawierają adresu IP.
- Kopie zapasowe są szyfrowane (AES-256) przed wysłaniem.
- Panel administracyjny nie jest dostępny z publicznego internetu.
- Dane osobowe usuwamy automatycznie po upływie terminów z punktu 6.

Żaden system nie jest całkowicie bezpieczny. Jeśli dojdzie do naruszenia, które może Ci zagrozić, poinformujemy Cię o tym.

## 10. Zmiany polityki

Gdy zmienimy sposób przetwarzania danych, zaktualizujemy tę politykę i datę poniżej. Zmiana obowiązuje od opublikowania nowej wersji.

Obowiązuje od: `[CONFIRM: data wdrożenia]`

---

## Review notes (English)

**1. The controller's name — required; no address (decided 18.12).** Paweł: V1 is for building presence, so no address goes on the page; the name and kontakt@ meet Art. 13(1)(a). The rest of this note stays as the reasoning, for the day the service earns money: GDPR Art. 13(1)(a) requires "the identity and the contact details of the controller"; for a person acting on their own account, the identity is their name, so leaving it out is not an option while you are the controller. A home address is a separate question. Art. 13 is satisfied by a working contact channel, and the e-mail already is one. The Polish e-services act (UŚUDE, Art. 5 ust. 2) asks a *usługodawca* for name, place of residence and address, but its definition (Art. 2 pkt 6) covers only someone providing the service "prowadząc, chociażby ubocznie, działalność zarobkową lub zawodową". Whether V1, with no revenue, already counts is the reviewer's call. The way to avoid a home address on a public page is a correspondence address (a P.O. box or a virtual office), or a registered business later, when its address replaces yours. Your name is already on the live page and in the terms.

**2. Scope.** Poland only, as decided 18.12. An expansion to other EU countries reopens punkt 8 (transfers) and the complaint authority.

**3. Children — section removed (decided 18.12).** Art. 8 applies only where both conditions hold — consent is the basis, and the service is offered directly to a child (EDPB Guidelines 05/2020, paragraphs 127 and 130) — and Art. 13 asks for no age statement. UNI is not aimed at children, so the policy states no age. The 18.12 proposal, kept for the record: Poland never used the Art. 8 option to lower the age of digital consent, so it is 16, and the planned 15-year limit for social-media accounts does not touch this. Art. 8 applies only where consent is the basis for an information society service offered directly to a child. Here that is one thing, PostHog, so the section targets exactly that. No age check is proposed: a site with no accounts would have to collect data to verify age, which defeats minimisation, and Art. 8(2) asks for reasonable efforts "taking into consideration available technology". The risk here is low: a pseudonymous identifier, 30 days, analytics off by default. The section says the site is not aimed at under-16s, tells under-16s not to switch analytics on, and gives parents a deletion route. It mentions no drinks of any kind.

**4. The mailbox's retention — 12 months after the matter is closed (decided 18.12).** No quarterly clean-up is promised, because none runs today. The 18.12 proposal, kept for the record: No law sets a period for support e-mail, and published schedules range from 4 months to 2 years. The common figure for contact-form mail is 12 months. The proposal is to match the app: delete a thread 12 months after its last message, by hand, on the first of each quarter (the mailbox has no rule the app can run). Say no and the row comes out of the table.

**5. PostHog.** 30 days confirmed by Paweł 18.12. "Discard client IP data" is on (Paweł, 18.12), so punkt 4 says the IP is not stored. The party is PostHog Inc., a US company (Paweł, 18.12); the data sits in its EU Cloud in Frankfurt. Still open: whether its DPA is accepted, and whether punkt 8 names PostHog Inc. with the EU-US Data Privacy Framework as the safeguard for access from the US.

**6. Outside the repository.**
- **OVH** hosts the domain's DNS and mail (MX `mx1–3.mail.ovh.net`), so OVH is the mailbox provider for both the replies and the correspondence. It is named in punkt 4.
- **The home server** matters only if it ever holds a copy of production data. If it does, it is another place the personal data lives, outside the backups' encryption and rotation, and every period in punkt 6 has to hold there too. It is not a recipient (it is yours), so it does not go in the policy, but it goes in the ROPA's security measures and the breach runbook. The simple rule is to give the home server a production copy only with `contact_messages`, `venue_inaccuracy_reports` and `venue_erasure_requests` emptied.
- **Spreadsheets** — the admin panel has no exporters, so only something you copy by hand reaches one. Venue data is not personal; e-mail addresses are. A sheet with addresses is a copy the anonymisation never reaches, and a Google Sheet would add Google as a recipient. The rule: no personal data in spreadsheets, or delete the sheet within the same 12 months.

**7. Anthropic's DPA — read 18.12 (by Claude, for Paweł).** Menu files can carry a manager's phone or a sole trader's name, so Anthropic processes personal data on our behalf. What the documents say: EEA customers contract with **Anthropic Ireland, Limited** (Commercial Terms, preamble). The DPA (effective 24.02.2025) "is incorporated into and forms part of" the Commercial Terms — no signature. Transfers: the SCCs, Module Two (controller to processor) and/or Module Three, "hereby incorporated by reference and will be deemed to have been executed" (§I.1), Irish law (Sched. 3). **No mention of the Data Privacy Framework.** Subprocessors include GCP, AWS and Azure, "Worldwide" (trust.anthropic.com/subprocessors), so processing outside the EEA, the US included, is real. Retention: API inputs and outputs deleted within 30 days, except where flagged for the Usage Policy (up to 2 years) or required by law (Privacy Center article 7996866, 01.07.2026); everything within 30 days of the contract ending (DPA §H.1). Punkt 4 and 8 rewritten to match.

**8. Device storage.** The live page cites Art. 5(3) of Directive 2002/58/EC. In Poland that is now implemented by the Prawo komunikacji elektronicznej (in force since 10.11.2024). Which cookie counts as strictly necessary is the reviewer's decision, `uni_city` especially.

## Open items

| # | Item | Where |
|---|---|---|
| 2 | Legal basis for answering messages (f) and for erasure requests (c) | §3 |
| 4 | PostHog Inc.: DPA accepted; punkt 8 names the DPF for access from the US | §4, §8 |
| 5 | DPAs: PostHog; Anthropic's read. OVH signed 18.12; Scaleway's is part of its General Terms, accepted with the account (only the Object Storage free trial ended, 18.12) | §4 |
| 6 | Session and `uni_city` cookies as strictly necessary | §5 |
| 9 | Effective date: the launch day | §10 |
