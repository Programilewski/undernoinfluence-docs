---
description: "Prompt: which authenticator app (and whether passkeys or a hardware key) a solo founder should use for UNI's admin panel and the accounts behind it — threats, recovery, platforms, EU, cost (16.12)."
---

I run a small web app in Poland alone: a mobile-first site that helps people find a non-alcoholic drink they can order at a venue tonight. I am the only admin, the only developer and the only person holding every account. I need to choose an authenticator app for two-factor sign-in, and to know where passkeys or a hardware key would serve me better. I want a decision I can act on today, with the reasoning shown.

**What I am protecting (facts, so you don't have to guess):**

- **The app's admin panel** (Laravel 13 + Filament 5.11). It reaches every venue and the contact details owners send us. Filament's two-factor is **TOTP only** in our setup: RFC 6238, 6 digits, 30 seconds, SHA-1, set up by scanning a QR code, plus 8 single-use recovery codes shown once. A code is accepted once (reuse is blocked). The panel is also only reachable over Tailscale, and failed passwords are slowed per account. Later, venue owners will sign in to a second panel where TOTP is optional.
- **The accounts behind it**, by how much a takeover would cost: (1) my e-mail, (2) my password manager, (3) OVH (domain registrar, DNS and the production VPS), then (4) GitHub, Google (Search Console), Scaleway (transactional e-mail, backups), PostHog (analytics, EU), Tailscale.
- **My devices:** one phone (cover both Android and iOS, since I may switch), a desktop PC on Fedora Linux, and a home server (a laptop on Ubuntu, no screen in daily use). I travel in Poland and sometimes abroad, and sign in from venues with weak signal.

**Threats I care about, in order:** a phishing page that copies a login and relays my code; losing the phone or having it stolen abroad; the phone breaking; my cloud account (Apple or Google) being taken over; the authenticator vendor shutting down, changing its terms or being breached; malware on the PC.

**Constraints:** free or a few euros a year; no account tied to a phone number; open source preferred; EU-based or EU-hosted preferred, end-to-end encryption required if anything is synced; export in a standard format (otpauth:// URIs or an open encrypted file), so I can leave; works fully offline; app lock with biometrics or a PIN. A rule I already follow: admin codes and the admin password are never stored in the same place, so one leak never gives both factors.

**Questions:**

1. **Authenticator apps.** Compare Ente Auth, Aegis, 2FAS, Proton Authenticator, Bitwarden Authenticator, Google Authenticator, Microsoft Authenticator, Authy, FreeOTP+, and anything better that is current in late 2026. For each: platforms (Android, iOS, Linux desktop), open source or not, who runs it and where (company, country, hosting), backup and sync model (none, local file, own cloud, vendor cloud; E2E or not), export format and how hard it is to leave, app lock, recent security incidents or audits, price, and how actively it is maintained (last release, issue response).
2. **TOTP inside the password manager.** Keeping codes in 1Password, Bitwarden or Proton Pass is convenient. What does it cost in security for a solo founder, given my rule above? When is it acceptable (low-value accounts) and when not (admin, e-mail, OVH)?
3. **Passkeys and hardware keys.** For each account in my list, which support passkeys, FIDO2/WebAuthn security keys, TOTP and SMS today, and can SMS be turned off? Is a pair of hardware keys (e.g. YubiKey 5 NFC or a cheaper FIDO2-only key) worth it for the top three accounts, and which models work with Android, iOS and Fedora? Does Filament 5 support passkeys or WebAuthn natively or through a maintained plugin, and would switching the admin panel to it be better than TOTP?
4. **Recovery.** A concrete plan for: the phone lost abroad with the PC at home; the phone and the PC both lost (fire, burglary); the authenticator vendor gone. Where should the recovery codes and the encrypted backup live? How often should I test a restore, and how?
5. **Phishing resistance.** How much does TOTP actually protect against a relayed phishing login, compared with passkeys and hardware keys? Given that the admin panel is reachable only over Tailscale, does that change the answer for the admin panel specifically?

**Deliverables:** a comparison table (app × platforms, open source, company and country, backup/sync and encryption, export, lock, incidents, price, maintenance); an account-by-account table (account × methods supported × what I should use); one recommendation for **now** with a 30-minute setup checklist in order; the recovery plan from question 4 as steps; and what would make you change the recommendation. Mark every claim as documented (link), observed by you, or your inference, with the date you checked it. If something cannot be verified, say so rather than guess.
