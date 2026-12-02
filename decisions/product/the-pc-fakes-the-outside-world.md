---
description: "02.12: on the PC, UNI_FAKE_OUTSIDE=true makes Brave, Google, 30 invented venue sites, the model, Overture with DuckDB and GUGiK answer from scenarios, so every sourcing button runs end to end with no key or cost; ignored outside local. The local seed is a rich invented city (~150 venues, ~140 products, Kraków and Gdańsk) showing every state a page can draw."
---

# The PC fakes the outside world and shows every scenario

**Date:** 2026-12-02
**Status:** Decided
**Executed:** 2026-12-02 — `app/Support/FakeOutside` and `FakeVenueSeeder`, shipped in v0.1.44 but inert there; the scenario inventory is `tech/local-test-scenarios.md`
**Area:** Data Model | Venues

---

## Problem

Paweł (02.12): locally we need to see every scenario, not be strict like production — fake the processes (finding in Brave and Google, downloading from Overture), cases where data is broken, missing or badly formatted, more products, a venue with 80 options so an ugly menu shows up. The automated tests already fake every service, so sourcing was proven, but nothing on the PC could be clicked through: no keys, no cost allowed, and the local data was "venue n" fixtures.

## Options considered

Real keys on the PC with small budgets (costs money, and real results cannot be made to fail on demand); recorded responses (go stale, cover only what happened once); invented scenarios answering every outside call.

## Decision

With `UNI_FAKE_OUTSIDE=true`, honoured only when the environment is `local`, every outside call is answered by invented scenarios: Brave and Google (with 429s, HTML instead of JSON, empty results, timeouts), 30 invented venue sites each built around one failure, the model reading the menu it is sent (refusing, failing, disagreeing on cue), Overture cycling through a normal release, a changed one, a new schema and a dead catalogue, and GUGiK placing, missing or failing. Any host it does not invent is refused, so nothing reaches the real internet. An orange bar in the admin says when it is on. The local seed is a rich invented city — about 150 venues in Warsaw, Kraków and Gdańsk, about 140 real products with styles and notes, chains, a 93-line venue and a house-drinks-only one.

## Rules

The switch stays false in `.env.example`, which is production's file. Every scenario is listed in `tech/local-test-scenarios.md` with its likelihood, its test and whether the PC shows it; a scenario found there with no test gets one. Invented data never leaves the PC ([[decisions/product/demo-data-is-allowed-everywhere-except-production]]).

## What this prevents

Bugs that only show on real data reaching production first. Its first run found two in the register upload and two open questions Paweł then decided — see [[decisions/product/a-register-upload-says-what-it-could-not-read]].

## Revisit when

A new outside service is added: it gets its fake in the same change.

---

*See also: [[decisions/product/three-environments-and-what-each-is-for]] · [[decisions/product/fixtures-are-not-evidence]]*
