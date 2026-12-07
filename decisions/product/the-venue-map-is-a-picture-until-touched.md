---
description: "07.12: a venue page shows a still picture of its map (about 37 KB, rendered on our server with Node and headless Chrome) and loads the live map (about 1 MB) only when the visitor touches it; the map stays right under the venue's name."
---

# The venue map is a picture until touched

**Date:** 2026-12-07
**Status:** Decided
**Executed:** 2026-12-07 in code (committed, not deployed); the servers need the `maprender` Ansible role before the pictures appear there
**Area:** UI/UX | Venues

---

## Problem

Paweł asked whether the venue map could load faster, and wanted it to stay directly under the venue's name, where he had just moved it. Measured on a phone the live map cost about 1.0–2.2 MB (the map library, its worker, a tile of about 400 KB, label fonts), roughly five seconds on mobile, and it is the first thing on the page below the name.

## Options considered

(1) A still picture of the map, with the live map loaded on a touch. (2) Loading the live map only when it scrolls into view — moot once the map sits at the top. (3) Smaller or fewer tiles. For option 1, where to make the picture: in the browser of whoever visits first, on the PC at deploy time, or on the server. Paweł chose option 1, rendered **on the server**.

## Decision

A venue page shows a **still picture** of the venue's surroundings with the pin and the name, and a "Pokaż mapę" button; the live map loads only when the visitor touches it, and replaces the picture once it has drawn. The picture is rendered on our own server by a queued job (Node and headless Chrome, using the same map style and library the site ships), when a venue is created or moved and whenever a page finds its picture missing. Picture about 37 KB instead of about 1 MB; no request to the tile host until a touch.

## Rules

The picture carries the OpenStreetMap credit, as the live map does. Its file is named after the venue's place, the map style and the picture's size, so a move or a restyle makes a new picture and the old one is deleted; erasing a venue deletes its pictures. Without a picture the box still shows the pin, the name and the button. A failed render is not tried again for an hour, so a broken browser on the server cannot fill the queue; a picture merely missing is asked for on the next visit. Nothing is installed from npm on the servers: Node from Ubuntu and Chrome from Google's signed repository, kept patched by unattended-upgrades.

## What this prevents

A megabyte and several seconds spent on every venue view for a map most visitors only glance at; and asking a third-party tile host for anything before the visitor wants the map.

## Revisit when

Chrome on the server becomes a maintenance burden or a security worry (then render on the PC at deploy time and ship the pictures with the build); or the map style changes often enough that re-rendering every venue matters.

---

*See also: [[decisions/product/homepage-showcase-no-edge-fades]] · [[decisions/product/menu-lines-describe-style-not-brand]]*
