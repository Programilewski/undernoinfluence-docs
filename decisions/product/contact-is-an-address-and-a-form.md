---
description: "14.12: /kontakt is a heading, one line with the e-mail address, and a form (e-mail + message); messages land in the admin panel under Prośby as \"Wiadomości\"; the sender's address is anonymised 12 months after handling; no mail is sent yet."
---

# Contact is an address and a form

**Date:** 2026-12-14
**Status:** Decided
**Executed:** 2026-12-14 — on the PC and pushed, not yet released; the release runs the `contact_messages` migration
**Area:** Public site | Data Model | Admin

---

## Problem

Paweł, 14.12: "The Contact page is too expanded, it screams ai. We just need basics, no fancy titles, just email address, some contact form, little description and that's it." The page had a hero, four "/lokal", "/poprawka", "/dane osobowe", "/reszta" cards and a closing note, and no way to write without opening a mail client.

## Options considered

A page with the address only. A form that sends mail. A form whose messages are stored and read in the admin panel.

## Decision

A heading "Kontakt", one sentence with the address ("Napisz na … albo przez formularz poniżej"), and a form taking an e-mail and a message. Messages are stored and handled in the admin panel; production sends no mail yet, so storing is the only path that works on day one.

## Rules

The form takes an e-mail and a message of 10 to 2000 characters, carries the same hidden bot field and rate limit as the venue report (5 a minute), and says the address is used only for the reply, linking the privacy policy. After sending the page says "Dziękujemy, wiadomość dotarła." In the admin panel messages sit under Prośby as "Wiadomości", with a badge for waiting ones, a reply action that opens mail, and "Załatwione". Retention: the sender's address is emptied 12 months after the message was handled, or after it arrived if never handled; the message text stays (anonymisation, not deletion).

## What this prevents

A contact page that reads as generated, and a visitor without a mail client having no way to write. Keeping e-mail addresses forever.

## Revisit when

When production sends mail: a notification to the admin on a new message. If spam passes the bot field and the rate limit.

*See also:* [[decisions/product/public-copy-speaks-to-the-visitor]], [[decisions/product/the-privacy-policy-is-written-with-the-copy]]
