---
description: "02.12: a permit-register CSV saved in Windows-1250 is converted rather than losing its Polish names; a row with shifted columns or nothing in it is skipped instead of crashing or becoming a blank place; a quote left open is named by its row; a file read only in part says so in a result that stays on screen."
---

# A register upload converts what it can and says what it could not read

**Date:** 2026-12-02
**Status:** Decided
**Executed:** 2026-12-02 in v0.1.44 — `LicenceList::read`, the "Wczytaj listę" result in Miejsca z list
**Area:** Data Model | Venues

---

## Problem

The local fake outside world's broken register files found four things. A row with more fields than the header crashed the whole upload. An empty trailing row (",,,,,", common in spreadsheet exports) became a blank place. A file saved in Windows-1250 — Excel's default on a Polish Windows — imported, but 9 of 31 places lost their names to the Polish letters. A quote left open swallowed the next line, and the upload reported fewer places with no word of why.

## Options considered

For the encoding: convert, or refuse the file and say why. For the open quote: say nothing (it is how CSV works), or warn. Paweł (02.12): convert, and warn.

## Decision

A file that is not UTF-8 is converted from Windows-1250 and the result says so. A row with shifted columns is skipped, as Overture's rows already were, and listed by number; a row with neither a place nor an address is skipped silently. A quote left open is named by its row and the lines it swallowed, so the file can be fixed and uploaded again. Any of these turns the result into a warning titled "— sprawdź plik" that stays on screen until closed.

## What this prevents

A whole register refused for one bad row, blank listings, places that cannot be searched because their names were mangled, and a short count nobody can explain.

## Revisit when

A city's register arrives in another encoding (ISO-8859-2) or another shape.

---

*See also: [[decisions/product/a-registers-place-is-matched-by-name-and-address]] · [[decisions/product/the-pc-fakes-the-outside-world]]*
