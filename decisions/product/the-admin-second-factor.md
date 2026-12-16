# The admin's second factor is Ente Auth on the phone, and hardware keys wait

**Date:** 2026-12-16
**Status:** Decided
**Executed:** partly — `codeWindow(2)` on both panels in the code 16.12.2026; Ente Auth set up by Paweł at his next `/admin` sign-in; hardware keys not bought, by decision
**Area:** Compliance

---

## Problem

`/admin` now requires a code from an authenticator app (admin-access-is-three-layers), which leaves the question of which app holds it, and where passkeys or hardware keys would serve better. The app has to survive a lost or broken phone and a vendor shutting down, and must never sit in the same place as the admin password. Filament accepted a code for four minutes either side of its own 30 seconds, long enough to use a code read off a screen or relayed by a fake login page. The research of 16.12 ("Authenticator App and Passkey Decision for a Solo Admin") also found that, because `/admin` is reachable only over Tailscale, the account that signs in to Tailscale (Paweł's Google account) is now the outer door to the panel.

## Options considered

Ente Auth, Aegis, 2FAS, Proton Authenticator, Bitwarden Authenticator, Google Authenticator, Microsoft Authenticator and Authy for the app. TOTP inside the password manager. Two FIDO2 hardware keys (two Yubico Security Key C NFC, about €70) on the accounts that matter most, now or later. A passkey plugin for Filament instead of TOTP on `/admin`. Filament's default code window of eight periods, or two.

## Decision

Ente Auth, on the phone only: open source, free, Android, iOS and Linux, end-to-end encrypted sync so a broken phone loses nothing, an encrypted export in a documented format so leaving is possible, and two published audits of the vendor. Hardware keys wait: they are the strongest protection against a fake login page, and the research's recommendation for Google, the password manager, OVH and GitHub, but they are not bought for V1. A code is accepted one minute either side of its own 30 seconds, on both panels. `/admin` keeps TOTP until passkeys are ready.

## Rules

The Ente desktop app is never installed on the PC, so malware there cannot read the codes; the emergency-contact feature stays off, since it carried a high-severity flaw in July 2026. The Ente password and its 24-word recovery key live on paper, never in the password manager, and the eight Filament recovery codes likewise; an encrypted Ente export is kept on the home server with its passphrase written apart from the file, refreshed when accounts are added. Codes for the admin panel, e-mail, OVH, the password manager, GitHub and the Google account behind Tailscale never go in the password manager; low-value accounts may. When hardware keys are bought, they are a pair with firmware 5.7 or later, registered on the Google account first. Passkeys on `/admin` replace TOTP only once laravel/passkeys reaches 1.0 and a passkey is proven to work on the panel's Tailscale address, and TOTP is then switched off, since keeping it beside passkeys keeps the phishable path open.

## What this prevents

Losing every code with a broken or stolen phone; one leak exposing both the admin password and its code; a vendor shutdown with no way to export; a relayed or shoulder-surfed code staying usable for minutes. Deferring the keys is an accepted risk: a convincing fake Google login page can still take a password and a code together, and that account decides who joins the tailnet.

## Revisit when

The Google account, the password manager or OVH sees a suspicious sign-in, or UNI holds data from real owners — then buy the keys. laravel/passkeys reaches 1.0 or Filament ships WebAuthn. Ente has a serious incident (fall back to Aegis or Proton Authenticator). The Tailscale device-approval and Tailnet Lock research changes what protects the tailnet.

---

*See also: [[decisions/product/admin-access-is-three-layers]] · [[decisions/product/the-first-admin-is-made-at-the-console]]*
