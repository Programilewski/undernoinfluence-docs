---
description: "How the application works is drawn in Mermaid: an overview in the app repository's README and one diagram in a README beside each area's code (sourcing, catalogue, discovery, owners, analytics, scheduled jobs). A change to a flow updates its diagram in the same commit; diagrams are checked by hand before committing, not in CI."
---

# The app's flows are drawn beside their code

**Date:** 2026-11-29
**Status:** Decided
**Executed:** 2026-11-29, pushed to the app repository; the rule is in `.ai/rules/app.md`
**Area:** Documentation

---

## Problem

A diagram of the sourcing flow made as a published page was clear but could not be edited like the code, and nothing would keep it true when the flow changed. Paweł asked for living, editable diagrams, an overview with a detailed diagram for each step.

## Options considered

Published pages. Mermaid, D2, draw.io or Excalidraw files. In the docs repository, or in the app repository beside the code. A check of the diagrams in CI.

## Decision

**Mermaid, in the app repository, beside the code each diagram draws.** Paweł chose Mermaid and asked where they belong. Mermaid is text, so a change is a readable diff and Claude can edit it reliably; GitHub, PhpStorm and Obsidian draw it. The app repository is chosen for the same reason `database/schema.md` lives there: only one repository lets a flow and its diagram change in the same commit. A folder's README is what GitHub shows when the folder is opened, so the diagram sits above the code it describes. A CI check was set aside (Paweł: not now): about 140 npm packages to keep up to date, for files that change a few times a month.

## Rules

`README.md` carries the overview and a table linking each area. Each area has a `README.md` in its own folder with the diagram and a table naming the class behind each step: `app/Services/Sourcing`, `Catalogue`, `Discovery`, `Analytics`, `app/Filament/Owner`, `app/Console`. A change that adds, removes, reorders, automates or makes manual a step updates its diagram in the same commit. No Mermaid keyword is used as a name (`click`, `end`, `class`, `style`, `default`), and the diagram is parsed locally before committing.

## What this prevents

Diagrams that go out of date the first time a flow changes, and a broken diagram reaching GitHub (on 29.11 a class named `click` did).

## Revisit when

A broken diagram reaches GitHub despite the check by hand: then the check goes into CI.

---

*See also: [[decisions/adr/ADR-012-automated-venue-sourcing]]*
