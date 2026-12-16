---
description: "16.12 research result: which authenticator app for UNI's admin and the accounts behind it (Ente Auth recommended), where passkeys and hardware keys fit; basis of the-admin-second-factor."
---

# Authenticator App and Passkey Decision for a Solo Admin

Prepared 2026-12-16 for a one-person Laravel 13 / Filament 5.11 operation in Poland. Every fact below was checked on 2026-12-16 unless another date is stated.

Evidence labels used throughout:

- **[D]** documented: a vendor or standards page says it, link given.
- **[O]** observed: seen directly in a fetched page, a store listing, or the GitHub API on 2026-12-16.
- **[I]** inference: reasoning from the facts, not stated by any source.
- **[U]** unverified: could not be confirmed. Listed again at the end.

---

## 1. Decision for today

**Authenticator app: Ente Auth on the phone, signed in to the phone only.** It is the only candidate that meets nearly every constraint at once: open source, free, Android and iOS and Linux, end-to-end encrypted sync (so a broken phone does not lose the codes), an offline-capable app lock, an encrypted export in a documented format, and two published third-party audits of the vendor's cryptography and infrastructure. Its weak points are that the company is a US (Delaware) corporation with EU data centres, and that the audits did not specifically cover the Auth app. Aegis is the runner-up, and the better pick if a pure no-account, no-cloud, Android-only setup is acceptable.

**Hardware keys: buy two FIDO2 keys now and put them on the top three accounts** (e-mail, password manager, OVH). Two Yubico Security Key C NFC cost 2 x EUR 34.51 on the [Yubico DE store](https://www.yubico.com/de/product/security-key-series/security-key-c-nfc-by-yubico-black/) (VAT-inclusive German price, Polish price [U]). The YubiKey 5C NFC is [EUR 69.02](https://www.yubico.com/de/product/yubikey-5-series/yubikey-5c-nfc/) each and only worth it if the OATH, PIV or OpenPGP functions are wanted.

**Admin panel: keep TOTP today, tighten it, and plan a passkey second factor.** Filament has no passkey support in core; maintained community plugins exist (section 7). Because the panel is Tailscale-only, the urgent phishing risk sits on the Tailscale identity account, the e-mail, the password manager and OVH rather than on the panel login itself.

**Password-manager TOTP: fine for low-value accounts, not for the admin panel, e-mail, OVH or the password manager itself.** That follows directly from the stated rule, and the reasoning is in section 4.

The rest of this document is the evidence behind these four lines.

---

## 2. Authenticator apps compared

Release dates marked [O] come from the GitHub API or the Google Play listing as fetched on 2026-12-16. A Play listing can lag the real release, so treat those dates as a floor.

### 2a. Who, where, what platforms

| App | Platforms | Open source | Company and country | Price | Maintenance (last release, issues) |
|---|---|---|---|---|---|
| Ente Auth | Android, iOS, Linux, Windows, macOS, web ([FAQ](https://ente.com/help/auth/faq/)) | Yes, AGPL-3.0 [O] | Ente Technologies, Inc., a Delaware corporation, with an Indian subsidiary; data in EU data centres ([Ente blog](https://ente.com/blog/reflections-on-trusting-trust/), [OpenCorporates](https://opencorporates.com/companies/us_de/6668754)) | Free ([Ente](https://ente.com/help/auth/faq/)) | auth-v4.4.27 on 2026-11-19, ~203 open issues [O] |
| Aegis | Android only | Yes, GPL-3.0 [O] | Beem Development, two developers; one is in the Netherlands ([GitHub profile](https://github.com/alexbakker)) | Free, donations | v3.4.3 on 2026-09-06, 132 open issues, last push 2026-11-27 [O] |
| 2FAS | Android, iOS; no Linux desktop app, browser extension only | Yes, GPL-3.0 [O] | Two Factor Authentication Service, Inc.; Delaware governing law ([privacy policy](https://2fas.com/auth/privacy-policy/), [EULA](https://2fas.com/auth/eula/)). Polish roots not verified [U] | Free ([2FAS](https://2fas.com/auth/)) | Android 6.1.0 on 2026-10-19; iOS v6.0.5 on 2026-12-13 [O] |
| Proton Authenticator | Android, iOS, macOS, Windows, Linux ([Proton](https://proton.me/authenticator)) | Mobile repos GPL-3.0 [O]; hosted backend proprietary ([Ente comparison](https://ente.com/compare/ente-auth-vs-others/), vendor of a competitor) | Proton AG, Geneva, Switzerland ([Proton support](https://proton.me/support/authenticator)) | Free | Repos pushed 2026-12-14, no tagged GitHub releases [O]; Play listing shows 2026-07-24 [O] |
| Bitwarden Authenticator | Android, iOS; no Linux desktop | Yes, GPL-3.0 [O] | Bitwarden Inc., US | Free | v2026.12.0-bwa on 2026-12-11 [O] |
| Google Authenticator | Android, iOS | No | Google LLC, US | Free | Play listing 2026-11-11 [O] |
| Microsoft Authenticator | Android, iOS | No | Microsoft, US | Free | Play listing 2026-11-04 [O] |
| Authy | Android, iOS; desktop apps ended 2024-03-19 ([Twilio](https://help.twilio.com/articles/22771146070299-User-guide-End-of-)) | No | Twilio, US | Free | Play listing 2026-10-01 [O] |
| FreeOTP+ | Android only | Yes, Apache-2.0 [O] | Community project (helloworld1) | Free | Release 3.8 on 2026-11-30, 17 open issues [O] |
| Stratum | Android only | Yes, GPL-3.0 [O] | Community project | Free | v1.7.0 on 2026-11-01 [O] |

Issue response time was not measured systematically. The open-issue counts and release cadence above are what was observed.

### 2b. Data handling and security

| App | Backup and sync | Encryption | Export and exit | App lock | Incidents and audits |
|---|---|---|---|---|---|
| Ente Auth | Optional account (e-mail only) with synced vault; "Use without backups" for fully local use ([FAQ](https://ente.com/help/auth/faq/)) | End-to-end; 24-word recovery key that cannot be rotated [D] | Encrypted JSON (password chosen at export, format documented) or plaintext ([export guide](https://ente.com/help/auth/migration/export)) | Biometric or PIN lock; the lock screen itself is not cryptographic [D] | Cure53 plus Symbolic Software, March 2023, crypto architecture ([Ente](https://ente.com/blog/cryptography-audit/)); Cure53 October 2025, 15 issues, 12 fixed including all Critical and High ([summary PDF](https://ente.com/reports/Cure53-Audit-Summary-Oct-2025.pdf)). Scope caveat: Ente's own [comparison page](https://ente.com/compare/ente-auth-vs-others/) says these reports do not cover every current Auth feature. July 2026 advisory: an accepted emergency contact could bypass the recovery notice period (high) [O] |
| Aegis | None built in. Automatic encrypted backups to a folder you choose ([README](https://github.com/beemdevelopment/Aegis)) | AES-256-GCM, scrypt, optional biometric key slot ([vault.md](https://raw.githubusercontent.com/beemdevelopment/Aegis/master/docs/vault.md)) | Plaintext or encrypted JSON; imports from many apps ([getaegis.app](https://getaegis.app/)) | Password and biometric [D] | No published third-party audit ([Privacy Pick](https://privacypick.com/authenticators/aegis/), secondary). September 2026 high-severity advisory: a crafted icon pack could overwrite files, fixed in 3.4.3 [O] |
| 2FAS | Your own iCloud or Google Drive, or manual files | E2E AES-GCM with an optional extra password ([2FAS FAQ](https://2fas.com/support/2fas-auth-security-privacy/is-2fas-end-to-end-encrypted/)). A secondary review says the Android Drive backup is not 2FAS-encrypted unless you set a password ([Safety Scorer](https://safetyscorer.com/apps/2fas)) | Manual .2fas file; imports other apps | Biometric support documented by a [2FAS help article](https://2fas.com/support/2fas-auth-security-privacy/is-my-biometric-data-safe-with-2fas/) | No published audit found; no advisories found [O] |
| Proton Authenticator | Optional E2E sync through a Proton account; works without one ([Proton](https://proton.me/authenticator)) | AES-256-GCM; encrypted local backup uses Argon2 ([security model](https://proton.me/blog/authenticator-security-model)) | Export supported; exact file format not verified [U]. Imports Google, 2FAS, Aegis, Bitwarden, Ente, LastPass | Biometric or PIN | Audit promised, none published yet ([Ente comparison](https://ente.com/compare/ente-auth-vs-others/), [PrivacyRatings](https://privacyratings.com/two-factor-authentication/proton-authenticator/), both secondary). A secondary review mentions an early iOS bug that wrote secrets to a log [U] |
| Bitwarden Authenticator | Standalone, or sync via the Bitwarden vault | Standalone database is stored unencrypted in the app and covered only by app lock and OS backup ([Bitwarden help](https://bitwarden.com/help/bitwarden-authenticator/)) | JSON or CSV with otpauth strings, plaintext only ([import/export](https://bitwarden.com/help/authenticator-import-export/)) | Biometric | Bitwarden's own help says to keep a Bitwarden account's own 2FA code local so it does not sync into the vault it protects [D] |
| Google Authenticator | Google-account sync | "Encrypted in transit and at rest", which is not end-to-end ([Google](https://support.google.com/accounts/answer/1066447)) | QR transfer only | "Privacy Screen" lock added July 2026 ([whatsnew.fyi](https://whatsnew.fyi/product/google-authenticator), secondary) | None found. Sync ties the codes to a Google account, which is the cloud-takeover target in the stated threat list [I] |
| Microsoft Authenticator | Microsoft-account backup, same-OS restore only; Android backup moves to Google One from January 2027 ([Microsoft](https://support.microsoft.com/en-us/authenticator/back-up-your-accounts-in-microsoft-authenticator)) | Not stated as E2E [U] | No official export ([Ente comparison](https://ente.com/compare/ente-auth-vs-others/), vendor of a competitor) | Not verified [U] | None found |
| Authy | Twilio cloud, requires a phone number | Not open source | No export ([Twilio](https://help.twilio.com/articles/22771146070299-User-guide-End-of-), [PCMag](https://www.pcmag.com/reviews/twilio-authy)) | Not verified [U] | 2024: about 33 million phone numbers exposed through an unsecured API ([The Verge](https://www.theverge.com/2024/7/3/24191791/twilio-authy-2fa-app-phone-numbers-hack-data-breach)) |
| FreeOTP+ | None; local encrypted backup | Local | Backup file | Not verified [U] | None found. Details only partly verified |
| Stratum | None; local encrypted backup | Local | Backup file | Not verified [U] | None found. Not researched in depth |

### 2c. Other options current in late 2026

- **Yubico Authenticator with a YubiKey 5.** Stores OATH-TOTP secrets on the key itself, up to 64 credentials on firmware 5.7 and later ([Yubico tech manual](https://docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-apps-oath.html)). Secrets live in hardware and are not exported, which is the strongest form of "codes stored somewhere other than the password manager". The cost is that losing the key loses the secrets, so a second key must be enrolled at the same time.
- **Tofu** (iOS, ISC licence, free, no account) is an open-source iOS-only option ([tofuauth.com](https://tofuauth.com/)). Not researched deeply.
- **KeePassXC on Fedora** can hold TOTP, but that is the password-manager pattern and breaks the stated rule unless it is a separate database.
- **Raivo** (iOS) was sold and carries trust concerns in community threads; not recommended [I].

### 2d. Reading the comparison

- **Removed by the constraints:** Authy (phone number, no export, 2024 incident), Microsoft Authenticator (account-bound backup, no export), Google Authenticator (not end-to-end, ties codes to the Google account) [I based on the table].
- **Bitwarden Authenticator** is removed because its standalone store is unencrypted and the sync option puts codes in the vault, which fails the separate-places rule [I].
- **2FAS** is a close fourth: good and free, but no Linux app, and Android backup encryption depends on setting a password.
- **Proton Authenticator** is the best EU-adjacent (Swiss) choice and has a Linux app, but it is young and has no published audit, so it comes after Ente [I].
- **Ente vs Aegis** is a real trade-off:

| | Ente Auth | Aegis |
|---|---|---|
| Phone breaks | Restore from synced E2E vault, password plus 24-word key | Restore from encrypted backup file; only as good as backup discipline |
| Switch to iOS | Same app | Not possible; must export and import elsewhere |
| Vendor dependency | Sync server (self-hostable, exportable) | None |
| Jurisdiction | US company, EU hosting | No company |
| Audits | Two, partial scope | None |

For a user who already runs Syncthing and a home server (from the stored profile), Aegis plus an encrypted backup folder synced by Syncthing is a legitimate no-cloud design. It stays the fallback; Ente is chosen because the possible switch to iOS and the broken-phone threat both favour a synced, cross-platform vault [I].

---

## 3. Applying the separate-places rule to Ente

The rule is: admin codes and the admin password never sit in the same place.

- Admin password: in the password manager.
- Admin TOTP secret: in Ente Auth.
- The Ente account password and 24-word recovery key: not in the password manager (paper, see section 8).

Two cautions follow from the threat list:

1. **PC malware.** Ente has a Linux desktop app ([Ente FAQ](https://ente.com/help/auth/faq/)). If it is signed in on the Fedora PC, malware there can read every code. Leaving the desktop app uninstalled or signed out keeps the codes on the phone only [I].
2. **Do not enable Ente's emergency-contact feature.** The July 2026 advisory concerned that feature ([GitHub advisory data, observed](https://github.com/ente-io/ente/security/advisories)). Whether 4.4.27 contains the fix was not verified [U]; update to the current build either way.

---

## 4. TOTP inside the password manager

**What it costs:** the second factor stops being a separate thing. If the vault is opened (master password phished, device malware, or the vault's own 2FA bypassed), the attacker gets password and code together. That is the exact leak the stated rule is meant to prevent [I].

**The vendor's counter-argument is real but narrow.** 1Password states that storing codes in 1Password is safe and more convenient, and that on one device the protection is the same as a separate app, because both secrets sit on the same device ([1Password](https://1password.com/blog/1password-2fa-passwords-codes-together)). It concedes that separation could help in one case: an attacker who has the vault credentials but not the device. For a solo admin with one phone and one PC, that case is exactly the plausible one (stolen master password, no device), so separation has value [I].

**Phishing is not helped by separation.** A relay page captures a password and a code whether they come from one app or two. Only FIDO2 changes that (section 6).

**Vendor positions on the vault's own 2FA:**

| Manager | Own-account 2FA | TOTP storage | Notes |
|---|---|---|---|
| Bitwarden | FIDO2 hardware keys, authenticator app, e-mail free; Duo and YubiKey OTP need Premium ([Bitwarden](https://bitwarden.com/help/setup-two-step-login/)). Passkey login with vault unlock via PRF works with YubiKey 5 ([Bitwarden](https://bitwarden.com/help/login-with-passkeys/)) | Storing keys is available to all; generating codes needs Premium ([Bitwarden](https://bitwarden.com/help/authenticator-keys/)) | Bitwarden says to keep its own account's 2FA code outside the vault |
| 1Password | Security key as second factor ([1Password](https://support.1password.com/security-key/)) | Built in ([1Password](https://support.1password.com/one-time-passwords/)) | Paid |
| Proton Pass | Proton account takes an authenticator app or U2F/FIDO2 key ([Proton](https://proton.me/support/two-factor-authentication-2fa)) | Premium feature; Proton says never to secure the Proton account itself with Proton Pass TOTP ([Proton](https://proton.me/support/pass-2fa)) | |

**Where it is acceptable and where it is not:**

| Account class | Verdict |
|---|---|
| Admin panel, e-mail, OVH, the password manager, Tailscale's identity provider, GitHub | Not acceptable. Use hardware keys, or a separate authenticator [I] |
| Scaleway, PostHog, Google Search Console | Acceptable only if the manager itself is protected by a hardware key and its own account is not the same place as admin codes [I] |
| Forums, newsletters, shops, low-impact SaaS | Acceptable and convenient [I] |

---

## 5. Account by account

All rows [D] with the linked source unless marked.

| Account | Passkeys | FIDO2 / security keys | TOTP | SMS and can it be off | Use this |
|---|---|---|---|---|---|
| E-mail | Depends on provider. Google: yes ([Google](https://support.google.com/accounts/answer/185839)); Proton: U2F/FIDO2 key and authenticator app ([Proton](https://proton.me/support/two-factor-authentication-2fa)) | Yes at both | Yes at both | Google lists a phone number as one 2SV option; whether every SMS path can be fully removed was not confirmed [U]. Advanced Protection requires a passkey or key ([Google](https://landing.google.com/intl/en-US/advancedprotection/faq/)) | Two hardware keys. Passkey plus keys; remove SMS where allowed. The provider in use is not known [U] |
| Password manager | Bitwarden: yes, with PRF unlock ([Bitwarden](https://bitwarden.com/help/login-with-passkeys/)) | Bitwarden free, 1Password yes, Proton yes | Yes | Bitwarden: no SMS (Duo premium only) | Two hardware keys; paper recovery |
| OVH | No passkey support documented | Security key, documented as "U2F", USB plug-in ([OVHcloud](https://docs.ovhcloud.com/en/guides/account-and-service-management/account-information/secure-ovhcloud-account-with-2fa)). NFC and phone use not documented [U] | Yes | SMS can be removed while another method remains [D] | Two keys plus TOTP as a second registered method, plus 10 backup codes. Also set an IP restriction ([OVHcloud](https://docs.ovhcloud.com/en/guides/account-and-service-management/account-information/ovhcloud-control-panel-ip-restriction)) if the home IP is stable |
| GitHub | Yes, but needs TOTP or SMS already configured ([GitHub](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication)) | Yes | Yes | SMS optional; GitHub recommends TOTP and keys over SMS ([GitHub](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/about-two-factor-authentication)). Not registering a number means it is off | Two keys plus TOTP in Ente plus recovery codes |
| Google (Search Console) | Yes | Yes | Yes | Option, see e-mail row | Same as e-mail if it is the same account; otherwise passkey on phone plus a key |
| Scaleway | Yes, account Owners only, added July 2026 ([Scaleway](https://www.scaleway.com/en/docs/account/login-credentials/use-2fa/)) | WebAuthn | Yes | No SMS option found | Passkey or key plus TOTP; check whether login is via Google or GitHub SSO, since those then become the weak link ([Scaleway](https://www.scaleway.com/en/docs/account/login-credentials/log-in-to-the-console/)). Login method unknown [U] |
| PostHog | Yes, for 2FA and sign-up ([PostHog changelog](https://posthog.com/changelog)) | Via passkey | Yes, with backup codes ([PostHog](https://posthog.com/docs/settings/account-settings)) | None documented | TOTP in Ente or a passkey |
| Tailscale | Beta passkey login creating a separate `@passkey` tailnet that cannot be recreated if deleted ([Tailscale](https://tailscale.com/docs/integrations/identity/passkeys)) | Inherited from identity provider | Inherited | Inherited | Tailscale has no passwords of its own; secure the identity provider (Google or GitHub, likely) with hardware keys, as Tailscale's own [best practices](https://tailscale.com/docs/reference/best-practices/security) recommend |

---

## 6. Hardware keys

**Is a pair worth it for the top three? Yes [I].** E-mail, the password manager and OVH are where a single takeover cascades, and they are the accounts where an attacker is most likely to attempt a relay phish. Two keys cost less than one lost week of recovery.

**Models** (prices from Yubico's German store, incl. 19% VAT, 2026-12-16 [O]; Polish prices [U]):

| Model | Price | Protocols | Notes |
|---|---|---|---|
| Yubico Security Key C NFC | EUR 34.51 | FIDO2, U2F only, firmware 5.8 ([Yubico](https://www.yubico.com/de/product/security-key-series/security-key-c-nfc-by-yubico-black/)) | Cheapest solid choice. Fits OVH's U2F requirement. No OATH |
| YubiKey 5C NFC | EUR 69.02 | FIDO2, U2F, OATH-TOTP, PIV, OpenPGP ([Yubico](https://www.yubico.com/de/product/yubikey-5-series/yubikey-5c-nfc/)) | Adds on-key TOTP and PRF for Bitwarden vault unlock |
| Token2 T2F2 PIN+ Dual Octo | about USD 28 ([Token2](https://www.token2.com/products/token2-t2f2-dual-pin-octo-fido2-1-security-key-nonbranded)) | FIDO2.1, NFC, USB-A and C, up to 300 passkeys | Cheapest; smaller vendor, less field history [I] |
| Nitrokey 3C NFC | EUR 65 ([Nitrokey](https://shop.nitrokey.com/shop/nk3cn-nitrokey-3c-nfc-148)) | FIDO2, OTP, OpenPGP | German, open-source firmware |

**Firmware warning.** The EUCLEAK flaw (CVE-2024-45678) affects YubiKey 5 and Security Key firmware before 5.7 and needs extended physical access and specialist equipment ([BleepingComputer](https://www.bleepingcomputer.com/news/security/new-eucleak-attack-lets-threat-actors-clone-yubikey-fido-keys/), [NVD](https://nvd.nist.gov/vuln/detail/cve-2024-45678)). Firmware cannot be updated, so check that a purchased key shows 5.7 or later. The current store models show 5.8 [O].

**Compatibility** (from [Yubico's browser matrix](https://developers.yubico.com/WebAuthn/WebAuthn_Browser_Support/index.html)):

| Platform | What works |
|---|---|
| iOS | Safari with USB and NFC; the built-in API serves all browsers |
| Android | Second-factor over USB and NFC through Google Play Services; passwordless over NFC is listed as not supported |
| Fedora | Chrome and Firefox over USB; NFC is not listed for Linux browsers. Fedora 45 needed no custom udev rules for two Yubico Security Key NFC units ([Fedora Magazine](https://fedoramagazine.org/fedora-linux-45-fido2-lab-guide/)) |

For the Fedora PC, the same keys can also unlock sudo and the login screen through pam-u2f, as shown in that Fedora lab guide. That is optional extra hardening, not needed for the decision.

**Buying advice:** get a USB-C pair if the phone and PC both have USB-C; otherwise match the PC's port. Buy a third key later if the budget allows, kept off-site (section 8).

---

## 7. Filament 5 and passkeys

- **Built in:** Filament 5 multi-factor authentication ships app authentication (TOTP) and e-mail codes, plus an interface for custom providers ([Filament docs](https://filamentphp.com/docs/5.x/users/multi-factor-authentication)). It has no passkey or WebAuthn provider in core [D].
- **Tighten TOTP today.** The default code window is 8, a 4-minute validity on each side (8 minutes in total); setting `codeWindow(4)` gives about 2 minutes either side ([Filament docs](https://filamentphp.com/docs/5.x/users/multi-factor-authentication)). A smaller window is better; going lower (for example 1) is [I]. Do not use a session-backed cache for replay protection [D]. Set `isRequired: true` for the admin panel [D].
- **Maintained plugins** (all built on Laravel's first-party [laravel/passkeys](https://packagist.org/packages/laravel/passkeys), v0.3.0 on 2026-11-10, still pre-1.0 [O]):
  - [happenv-com/filament-passkeys](https://filamentphp.com/plugins/happenv-com-passkeys): v1.6.3, updated 2026-12-10, native Filament MFA provider, works with Filament 4 and 5; published by a Polish company.
  - [adriaanzon/filament-passkeys](https://filamentphp.com/plugins/adriaanzon-passkeys): v0.3.3, needs Filament 5.10 or later, supports second-factor and passwordless modes.
  - [marcelweidum/filament-passkeys](https://filamentphp.com/plugins/marcelweidum-passkeys): Filament 4 and 5.
  - Plugin health scores quoted on the Filament marketplace are the marketplace's own metrics, not an audit.
- **Would it be better than TOTP? Yes in principle, only if TOTP is switched off afterwards [I].** If TOTP stays enabled next to passkeys, a phished password can fall back to a relayed code, and the phishing resistance is lost. The safe order is: register two keys as passkeys, test sign-in from both, then disable the TOTP and e-mail providers for the admin panel and keep recovery codes only for break-glass use (see section 8 on how Filament recovery codes interact with providers, which was not tested [U]).
- **Tailscale hostname.** A passkey is bound to a hostname (the relying-party ID). The panel needs an HTTPS origin, for example through Tailscale serve, and whether a `ts.net` hostname behaves cleanly as an RP ID with these plugins was not verified [U].
- **Venue-owner panel.** Keep TOTP optional there as planned; offer the passkey plugin as an optional second factor too.

---

## 8. Recovery plan

### Where things live

| Item | Location |
|---|---|
| Ente account password | Memorised plus on paper in the home safe; not in the password manager |
| Ente 24-word recovery key ([Ente FAQ](https://ente.com/help/auth/faq/)) | Paper, two copies: home safe and a trusted off-site place |
| Encrypted Ente export | Home server (Ubuntu laptop) and an encrypted USB stick off-site; passphrase on paper, never beside the file |
| Recovery codes for top-three accounts (OVH 10 codes, GitHub, Google, e-mail) | Printed, in the home safe. Not in the password manager that the same account protects |
| Hardware key 1 | On the keyring, carried |
| Hardware key 2 | Home safe |
| Hardware key 3 (when bought) | Off-site |
| Password manager emergency kit | Paper, home safe |

### Scenario A: phone lost or stolen abroad, PC at home

1. From any trusted device, sign in to the e-mail account using the carried hardware key (key is on the keyring, not in the phone's case, so it usually survives a lost phone [I]).
2. Use a hardware key to sign in to the password manager; admin password available.
3. For the admin panel, use a printed Filament recovery code if one is carried; otherwise wait until home. The panel is Tailscale-only, so remote access also needs a Tailscale-enrolled device [I].
4. Remove the lost phone from Tailscale, GitHub, Google and OVH sessions and devices.
5. Buy or borrow a phone, install Ente, and restore with the Ente password. The 24-word recovery key is only needed if that password is also unavailable, and it stays in the home safe, so a trip does not put it at risk.
6. Carry only a small paper card with the OVH backup codes and the e-mail recovery code, kept apart from the hardware key [I]. This covers the case where the phone and the key are lost together.

### Scenario B: phone and PC both lost (fire, burglary)

1. Retrieve the off-site key, the off-site recovery key paper and the off-site export.
2. Sign in to e-mail, then the password manager, using the key.
3. Restore Ente on a new phone with the recovery key, or import the encrypted export into Ente or Aegis.
4. Rotate every credential on the top three, re-register all keys and recovery codes, and revoke all sessions.
5. If every key and code is gone: OVH accepts identity documents and disables 2FA within 72 hours ([OVHcloud](https://docs.ovhcloud.com/en/guides/account-and-service-management/account-information/secure-ovhcloud-account-with-2fa)). GitHub, Google and e-mail have their own recovery flows; their timelines were not verified [U].

### Scenario C: the authenticator vendor disappears

1. Export from Ente to the encrypted JSON ([Ente](https://ente.com/help/auth/migration/export)) while the app still works, and keep a fresh one at all times.
2. Import it into Aegis, 2FAS, Proton Authenticator or any app that reads otpauth data. These apps list imports from each other ([Aegis](https://getaegis.app/), [Proton](https://proton.me/authenticator)).
3. If the service is already gone, the last encrypted export is the exit path. This is why the export must exist before the day it is needed [I].

### Restore tests

| Test | How | How often |
|---|---|---|
| Encrypted export opens | Import into a throwaway Aegis or Ente instance; compare the account count | Every 3 months, and after adding accounts |
| Phone restore | Sign in to a spare device with the Ente password and recovery key | Every 6 months |
| Hardware key 2 works | Sign in to e-mail and OVH with it | Every 6 months |
| Recovery codes | Use one OVH or GitHub code, then generate a replacement | Once a year |
| Paper legibility | Re-read the 24 words against the app | Once a year |

---

## 9. Phishing resistance and the Tailscale effect

- **TOTP does not stop a relay.** NIST's SP 800-63B-4 says authenticators involving manual entry of an output, such as OTP, are not phishing-resistant because manual entry does not bind the output to the session ([NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b/authenticators/)). CISA calls FIDO/WebAuthn "the only widely available phishing-resistant authentication" and lists OTP-based app authentication in a weaker tier ([CISA fact sheet](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf)).
- **A passkey or hardware key checks the real hostname,** so a look-alike domain cannot obtain a valid response. That is why the top three should move to keys.
- **A caveat on passkeys.** Synced passkeys depend on the cloud account that syncs them; NIST accepts synced authenticators at AAL2 with extra conditions, while AAL3 needs non-exportable keys ([NIST SP 800-63B-4](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63B-4.pdf)). For the top three, hardware-bound keys avoid the Apple or Google cloud-takeover threat [I].
- **Does Tailscale change the answer for the admin panel? Mostly yes [I].** A relay phishing page cannot proxy to a host that is only reachable on the tailnet from the open internet, and a victim would need to be on the tailnet already. So the panel's own TOTP faces little relay risk. The risk moves to:
  1. the Tailscale identity provider account (often GitHub or Google), which decides who can join the tailnet;
  2. the e-mail and the password manager that can reset it;
  3. OVH, which controls the domain and the VPS.
  
  That is why the hardware keys go there first and the panel passkey is a later improvement.
- **Also worth turning on:** Tailscale device approval and Tailnet Lock were not researched in detail [U].

---

## 10. Thirty-minute setup checklist

Order matters: protect the recovery paths first.

1. **(2 min)** Check that the phone has a screen lock and biometrics; update the OS.
2. **(3 min)** Install Ente Auth on the phone from the official store. Create the account with the e-mail. Write the 24-word recovery key on paper.
3. **(2 min)** Turn on the Ente app lock (biometric or PIN).
4. **(5 min)** Add the admin panel TOTP to Ente (or, if you hold the old seed, import it). Save the 8 Filament recovery codes on paper.
5. **(3 min)** In the Filament panel config, set `codeWindow(4)` or lower and make MFA required. Confirm the cache driver is shared, not session-backed.
6. **(5 min)** Move the other TOTP entries (GitHub, Scaleway, PostHog, Google, OVH) into Ente. Print GitHub, Google and OVH recovery codes.
7. **(3 min)** Export Ente as an encrypted file with a strong passphrase; copy to the home server and a USB stick.
8. **(2 min)** Put the passphrase on paper, away from the file.
9. **(3 min)** Order two Yubico Security Key C NFC (or a matching pair) today. When they arrive, register both on e-mail, the password manager, OVH, GitHub and the Tailscale identity provider, then remove SMS where allowed.
10. **(2 min)** Put a calendar reminder for the first restore test in three months.

Keys arrive in a few days, so steps 9 onward are completed when they do; the other steps fit into 30 minutes.

---

## 11. What would change this recommendation

- **Switching permanently to iOS never happens, and a no-cloud design is preferred:** use Aegis with automatic encrypted backups synced by Syncthing to the home server.
- **A published audit of Proton Authenticator and an equally good export:** it could replace Ente, especially for a Swiss-hosting preference and Linux app.
- **A serious Ente incident or a fix gap in the emergency-contact advisory:** move to Aegis or Proton Authenticator.
- **OVH adds passkeys or NFC security-key support:** register the keys through the phone.
- **laravel/passkeys reaches 1.0 and a Filament plugin matures:** move the admin panel to passkeys and disable TOTP.
- **A key firmware flaw that cannot be patched:** replace the affected keys.
- **Filament adds native WebAuthn:** prefer the native provider over a plugin.
- **The password manager is found to be Bitwarden Premium or 1Password already with a hardware key:** the vault itself is safe enough; the separate-places rule for admin codes still stands.

---

## 12. What could not be verified

- The e-mail provider and the password manager in use (assumed Gmail/Google or Proton, and Bitwarden, 1Password or Proton Pass).
- Polish retail prices for the hardware keys; German store prices were used.
- Ente's EU hosting providers beyond "EU data centres".
- Whether Ente 4.4.27 includes the fix for the emergency-contact advisory.
- 2FAS operator country and hosting; no Polish origin is claimed.
- Proton Authenticator's export format and audit status; the iOS logging bug is from a secondary review.
- Microsoft Authenticator's encryption model and app lock; Authy, FreeOTP+ and Stratum app-lock details.
- OVH NFC or phone use of a security key, and passkey support.
- Whether Google SMS can be fully removed, and the exact account-recovery timelines for GitHub, Google and e-mail.
- Whether a Tailscale `ts.net` hostname works as a WebAuthn RP ID with the Filament plugins.
- Filament recovery-code behaviour after TOTP is disabled.
- Tailscale device approval and Tailnet Lock details.
- Scaleway sign-in method (direct or SSO).
- Issue response times, which were not measured.
