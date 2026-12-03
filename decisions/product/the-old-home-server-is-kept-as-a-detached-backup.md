---
description: "03.12: before runbook 5.2 rebuilt the home server, the old box's database and storage were archived on the PC, detached from everything; they are kept because the data was paid for, and never seed production."
---

# The old home server's data is kept as a detached backup

**Date:** 2026-12-03
**Status:** Decided
**Executed:** 2026-12-03 — `~/backups/uni-home-before-5.2-2026-12-03/` on the PC (database dump with a tested restore, the full storage archive, the code version, checksums); the old container `uni-next` deleted 03.12 (Session 10) after Paweł confirmed
**Area:** Infrastructure

---

## Problem

Runbook 5.2 rebuilds the home server from nothing on a new container. The old box held about two months of sourcing paid for in searches and model calls: places, list checks, menus read, venues approved. Deleting it with the container loses that for good; keeping it running risks it being confused with the new box.

## Options considered

Delete it with the old container; keep the old container running beside the new one; archive the data somewhere detached.

## Decision

Paweł (03.12): keep it as a backup somewhere detached so it does not interfere, "after all we paid for it." The database dump, the storage (menu files, Overture extracts, the app's nightly backups, logs) and the code version are archived on the PC with checksums; the restore of the dump was tested.

## Rules

The archive is not a seed: production still sources its own data ([[decisions/product/three-environments-and-what-each-is-for]], amendment 02.12). The old container is deleted once Paweł confirms, which frees about 4.4 GB on the laptop.

## What this prevents

Losing paid-for work to a rebuild, and two live copies of the home server on one laptop.

## Revisit when

When the archive has not been needed by production's first months; it can then be deleted.
