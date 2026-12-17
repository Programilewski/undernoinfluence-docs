---
description: "Data breach notification runbook: what counts, the 72-hour steps to UODO."
version: 1.0
owner: Paweł Milewski
updated: 2026-06-28
status: active
---

# Data Breach Notification Runbook

GDPR Art. 33 requires notification to UODO within **72 hours** of becoming aware of a personal data breach. This document defines what counts as a breach, the decision process, and the exact steps to file.

---

## 1. What Counts as a Breach

A personal data breach is any security incident that leads to accidental or unlawful:
- **Destruction** of personal data (e.g. database wiped, backup lost)
- **Loss** of personal data (e.g. laptop stolen with a DB dump)
- **Alteration** of personal data (e.g. attacker modifies user records)
- **Unauthorised disclosure** — data sent to the wrong person, scraped by a bot, exposed in a public URL
- **Unauthorised access** — admin panel accessed by an unauthorised party, credentials leaked

### UNI-specific data that triggers a breach assessment

| Table / system | Personal data present |
|---|---|
| `users` | email, name, hashed password, role |
| `venue_claims` | user_id, venue link, admin notes; the claimant's name, e-mail and NIP; what the VAT list and KRS say about that NIP (`registry_lookup`) |
| `venue_erasure_requests` | user_id, reason |
| `venue_inaccuracy_reports` | user_id, free text |
| `user_venue_saves` | user_id, venue_id |
| `audit_logs` | user_id, action, payload |
| Laravel session store | session data for authenticated users |
| PostHog (EU servers) | hashed session distinctId, numeric user_id (consented users only) |

**Not a breach** (genuinely anonymous data):
- `events` table — no user identifiers (confirmed by migration 2026-06-22)
- Aggregate analytics numbers

---

## 2. Severity Assessment

| Severity | Criteria | UODO notification | Affected-user notification |
|---|---|---|---|
| **Critical** | Passwords exposed, bulk user data leaked, admin panel breached | Required within 72h | Required unless data was encrypted/hashed and risk is low |
| **High** | Small number of user records exposed, claim data leaked | Required within 72h | Assess per-case |
| **Medium** | Internal metadata accessed, no direct PII | Likely required | Unlikely |
| **Low** | Attempted breach, no confirmed access | Document only | No |

When in doubt, **notify UODO** — late notification is worse than over-notification.

---

## 3. The 72-Hour Clock

The clock starts when **you** (the controller) become **aware** that a breach has *likely* occurred. "Likely" means you have reasonable grounds to believe — not certainty.

- **Hour 0** — Incident detected (alert, user report, server log, security scan)
- **Hour 0–4** — Contain the incident (revoke credentials, take affected system offline if needed)
- **Hour 4–24** — Assess scope (which data, how many users, how exposed)
- **Hour 24–48** — Draft UODO notification
- **Hour 48–72** — File notification, begin user notification if required
- **Hour 72** — Hard deadline. File even if investigation is incomplete — UODO accepts "ongoing investigation" notifications

---

## 4. Containment Checklist

- [ ] Revoke any compromised credentials (admin panel, DB, server SSH keys)
- [ ] If `APP_KEY` may have leaked: the sequence in **4a** below. `key:generate` alone changes nothing on a server, because the configuration is cached
- [ ] If DB credentials leaked: change PostgreSQL password + update `.env` on server
- [ ] If admin panel was accessed: review `audit_logs` table for actions taken
- [ ] Take a snapshot of relevant logs before they rotate
- [ ] If attacker had write access: compare DB against latest backup to identify modifications
- [ ] Block the attack vector (patch, close port, revoke token)

### 4a. Replacing a leaked secret

**`APP_KEY`** (written 17.12, not rehearsed). The admin's second factor is encrypted with it, so it is cleared in the same step; otherwise nobody gets into `/admin`. `/admin` answers only on Tailscale, which is what protects it until the factor is set up again.

```bash
# ==== VPS, as deploy ====
cd /var/www/undernoinfluence/current
php artisan key:generate --force
psql -h 127.0.0.1 -U prod_uni_app prod_uni -c "update users set app_authentication_secret = null, app_authentication_recovery_codes = null;"
php artisan config:cache
sudo systemctl reload php8.5-fpm && php artisan reload
```

Then sign in to `/admin`, set the second factor up again, save the new recovery codes, and copy `shared/.env` into the password manager. Everybody is signed out, and links already sent by e-mail stop working.

| Secret | Where a new one comes from | Where it goes |
|---|---|---|
| Database password | `alter role prod_uni_app password '…'` as `postgres` | `/etc/uni/db-password` and `DB_PASSWORD` |
| Scaleway mail key | Scaleway console → IAM | `MAIL_PASSWORD` |
| Scaleway backup key | Scaleway console → IAM, application `uni-backup-writer` | `BACKUP_S3_KEY`, `BACKUP_S3_SECRET` |
| Backup archive password | The password manager | `BACKUP_ARCHIVE_PASSWORD`; keep the old one until the last archive made with it has rotated out |
| Anthropic, Brave, Bright Data | Each provider's console | Its line in `shared/.env` |
| OVH DNS token | OVH's API page: revoke, then create | The PC's certificate file (runbook 7.3) |
| SSH key | `ssh-keygen` on the PC | The playbook's key list, then one playbook run |

After any change in `shared/.env`: `php artisan config:cache`, reload PHP-FPM, `php artisan reload`.

---

## 5. UODO Notification

**Portal:** https://uodo.gov.pl/p/formularz-naruszen  
**Alternative (email):** kancelaria@uodo.gov.pl — include "Zawiadomienie o naruszeniu ochrony danych osobowych" in the subject  
**Phone (for guidance only):** +48 22 531 03 00

### Required information (Art. 33(3))

1. **Nature of the breach** — what happened, categories and approximate number of records affected
2. **Contact details** — your name, email, phone as the controller
3. **Likely consequences** — what harm could result for affected individuals
4. **Measures taken** — what you did to address the breach and mitigate its effects

### Filing template (Polish)

```
Administratorem danych jest: Under No Influence, Paweł Milewski
Kontakt: pawel.milewski00@gmail.com

1. Opis naruszenia:
[Opisz co się stało, kiedy, jakie dane zostały naruszone]

2. Kategorie i przybliżona liczba osób, których dane dotyczą:
[np. użytkownicy zarejestrowani — X osób; dane obejmują: imię, email]

3. Możliwe konsekwencje:
[np. ryzyko nieautoryzowanego dostępu do konta, spam, phishing]

4. Środki zaradcze:
[np. zmieniono hasła dostępowe, powiadomiono użytkowników, załatano lukę]

Dochodzenie jest w toku / zakończone [wybierz].
```

---

## 6. User Notification

Required when breach is **likely to result in high risk** to individuals (Art. 34). This typically means: passwords, financial data, health data, or data enabling identity theft were exposed.

For UNI, the threshold is: **email addresses + any combination of name/password/claim data exposed to an unauthorised party**.

Notification must be:
- **Direct** — email to each affected user
- **Plain language** — describe what happened, what data, what they should do
- **Timely** — as soon as reasonably feasible (no hard deadline after UODO is notified)

Draft email template:

```
Temat: Ważna informacja dotycząca bezpieczeństwa Twojego konta w Under No Influence

Drogi/Droga [imię],

Informujemy Cię o incydencie bezpieczeństwa, który mógł dotyczyć Twoich danych osobowych.

Co się stało:
[Krótki opis incydentu — kiedy, co zostało naruszone]

Jakie dane mogły zostać dotknięte:
[np. adres email, imię]

Co zrobiliśmy:
[np. zabezpieczyliśmy systemy, zmieniliśmy klucze dostępowe]

Co możesz zrobić:
[np. zmień hasło, zachowaj ostrożność wobec podejrzanych wiadomości]

Przepraszamy za zaistniałą sytuację. W razie pytań odpiszemy na ten email.

Paweł Milewski
Under No Influence
pawel.milewski00@gmail.com
```

---

## 7. Post-Incident

- Log the incident in `docs/compliance/incidents/README.md`
- If the breach was caused by a code vulnerability, file a technical post-mortem in `docs/compliance/incidents/`
- Review and update this runbook if the process had gaps
- If UODO requests follow-up information within their investigation window (typically 30 days), respond promptly

---

## 8. Quick Reference

| Action | Where |
|---|---|
| UODO notification portal | https://uodo.gov.pl/p/formularz-naruszen |
| Incident register | `docs/compliance/incidents/README.md` |
| Audit log (admin actions) | `/admin` → Audit Log, or `audit_logs` table |
| Rotate APP_KEY, and every other secret | Section 4a |
| Check for DB modifications | Compare against latest `pg_dump` backup |
