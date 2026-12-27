# Tranche 6 — Mahadevan cross-check of the 88 description-only units

Item-by-item check, 2026-12-28, against the drawn sign list in
Mahadevan 1977, *The Indus Script: Text, Concordance and Tables*
(sign list pp. 32-35, signs 1-417). Fuls, *A Catalog of Indus Signs*
(2023), was checked too: only a 35-page preview is free online, not
the full book, so this pass is Mahadevan-only.

## Result

- 49 of the 88 have a Mahadevan number: 30 match, 16 clear
  mismatches, 3 uncertain.
- 39 have no Mahadevan mapping.
- **12 redrawn** where Mahadevan showed a clear error and the
  catalogue description did not support our drawing:
  P002, P024, P025, P028, P055, P074, P106, P107, P118, P334,
  P394, P395.
- **4 mismatches kept** where the catalogue description explicitly
  supports our drawing and Mahadevan shows a variant or a disputed
  mapping: P130 (ten strokes), P171 (left parenthesis),
  P248 (fat arrows), P317 (bottom strokes). P388, P321, P131 also
  kept as drawn.
- All 88 remain description-only. A drawn sign list is a shape
  check, not a photograph, so no glyph was upgraded.
  308 photograph-checked + 88 description-only, as before.

Font v6: same 396 glyphs, same codepoints U+E000-U+E18B, four
styles. Only the 12 redrawn outlines changed.

Visual audit of v6 also found one older defect, P320 drawn with four
tall verticals instead of two; fixed in v6.
Second visual round found P381 missing its grid diagonals; fixed in v6.

## Reconciliation checklist (2026-12-28)

Full table: `tranche6-reconciliation.csv`, one row per unit, no blanks.

- Hygiene: all IDs `P` + 3 digits, 88 description-only, 39 without
  Mahadevan, 49 mapped, no duplicates, unmapped subset of the 88.
- Mapped 49: no Mahadevan sign shared by two units. Three units carry
  more than one Mahadevan sign (P118: M362-M364, P088: M165-M166,
  P152: M093-M094) — splits, kept as mapped. All references are to
  Mahadevan's 417 core sign list, not variant appendices.
- Unmapped 39: 34 have no Wells number either, only a Parpola number.
  They are finer Parpola splits than Mahadevan's 417, not dropped
  rows: EXPECTED_UNMAPPED. Clusters (P134-P135, P153-P159,
  P167-P169, P214-P219, P357-P374) are all of this kind.
- Five unmapped units do have Wells numbers and were shape-matched
  against Mahadevan signs 1-417: P319 near M357 and P328 near M345,
  neither exact (CONFLICT_HOLD); P090, P259, P362 have no Mahadevan
  counterpart (EXPECTED_UNMAPPED).
- Final codes: 30 VERIFIED_MATCH, 37 EXPECTED_UNMAPPED,
  21 CONFLICT_HOLD (16 mismatches + 3 uncertain + P319 + P328),
  0 KEY_DRIFT_FIXED. No mapping was forced.
