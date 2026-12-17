---
description: "Everything that must be done before, on and after the day UNI_OWNER_ACCESS is switched on: V2's day-one checklist."
updated: 2026-12-13
---

# V2 switch checklist

V2 begins by switching `UNI_OWNER_ACCESS` on (see the owner-panel-ships-behind-one-switch record). That switch opens more than the owner panel: everything in that record's "What the switch governs" table turns on with it. This is the one list to walk through before flipping it, so nothing hidden behind the switch goes live half-finished. The detail stays in the linked records; this page only collects them.

Each item is `[ ]` open or `[x]` done, with the date. Anything newly put behind the switch adds a line here in the same change, as it adds a row to the record's table.

## 1. Before the switch — each one blocks it

- [ ] **The owner check exists and its record says Executed: done.** [[decisions/product/owner-access-opens-only-once-owners-can-be-checked]]
- [ ] **The owner-access checklist is done:** UNI's Instagram account and `UNI_INSTAGRAM_HANDLE` on the server, one request tried on each path. `product/features/Owner Verification.md`
- [ ] **"Sprawdzona karta" has its V2 rule and its V2 copy** (hidden in V1 since 13.12). The badge means UNI's word that the card was checked recently, whoever checked it: the admin, an automated check or the owner. Before it turns on: decide what counts as an owner check (managing the venue, or an explicit action such as "Nadal w ofercie") and what counts as an automated check (the menu source re-read and matching, above what threshold); build the rule over recorded evidence (checks as rows, not the `is_verified` flag); rewrite the copy it brings back, which still says "sprawdzona pozycja po pozycji": the homepage's certainty card, /slownik, /jak-to-dziala, /regulamin. Backlog: "Fault 1, reframed 07.10" in [undone-inventory.md](undone-inventory.md), V2. Code: `Venue::verifiedBadgeIsShown()`.
- [ ] **Owner-side faults fixed** (demoting an owner leaves the venue claimed, self-erasure deletes the venue, and the rest in `tech/change-flows.md`). Backlog: "Owner-side faults", V2.
- [ ] **A venue's date is the oldest confirmation among its drinks**, so one owner click cannot refresh a whole venue. [[decisions/product/a-venue-is-as-fresh-as-its-oldest-drink]]
- [ ] **The owner reports' search lists read right.** Searches carry a city only since 17.12, so check that a city's report shows them. With no city chosen it is the one the map shows (decided 17.12). `tech/analytics.md`
- [ ] **A soft-delete window on owner self-erasure.** undone-inventory.md, section E.

## 2. On the day

- [ ] Mail and a queue worker running on the server.
- [ ] `/panel` outside the admin allowlist. [[decisions/product/admin-access-is-three-layers]]
- [ ] `UNI_OWNER_ACCESS=true` in the server's `.env` (never in `.env.example`, which stays false until the code default changes).
- [ ] The privacy policy's date line updated: the switch brings back its owner sentences.

## 3. Right after — check on the live site

- [ ] The owner panel, `/zglos-lokal` and the footer's "Dla lokali" links open.
- [ ] "Sprawdzona karta" shows on a checked venue's page, its filter chip is back on the map, the homepage says "Trzy przełączniki", and /slownik, /jak-to-dziala and /regulamin explain it.
- [ ] Every other row of "What the switch governs" shows its "Switch on" state.
