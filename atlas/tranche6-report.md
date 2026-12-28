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

## Five Wells-anchored candidates: merge vs omission

Baseline occurrences pulled per unit (site, object class, material):

- **P319** (W711): 21 occurrences, all Harappa tablets (clay,
  faience, steatite). Common sign, not a stray. Near M357 =
  Mahadevan **merged** it into the M357 family. Join table unchanged;
  CONFLICT_HOLD stands.
- **P328** (W748): 3 occurrences, pottery graffiti, Banawali and
  Harappa, clay. Near M345 = **merge / allograph drift** on pottery.
  Join unchanged; CONFLICT_HOLD.
- **P090** (W956): 3 pottery occurrences, Karanpura and Mohenjo-daro
  M-2000/M-2065 (CISI vol.3 range). No Mahadevan counterpart =
  **omission / outside 1977 scope**. EXPECTED_UNMAPPED.
- **P259** (W528): 2 steatite seals, Harappa H-513 and Ur. No
  counterpart = **omission / taxonomy delta**. EXPECTED_UNMAPPED.
- **P362** (W859): 1 steatite seal, Mohenjo-daro M-1771 (vol.3
  range). **Omission / outside scope**. EXPECTED_UNMAPPED.

No KEY_DRIFT_FIXED: none of the five is an exact shape match with a
missing concordance link, so the baseline join table is not altered.

## Split records locked

Parent = Mahadevan sign(s), child = P unit. Count occurrences once
in the P view; in a Mahadevan view assign to the parent set, never
count the same occurrence under each parent sign.

- P088 -> M165, M166 (1 baseline occurrence, Desalpur tag)
- P118 -> M362, M363, M364 (11 occurrences; also Wells W777/W778/W782)
- P152 -> M093, M094 (0 baseline occurrences, catalogue-only)

## Guardrails checked (2026-12-28)

- Ledger correction: mapped 49 is not all VERIFIED_MATCH.
  30 VERIFIED_MATCH + 19 CONFLICT_HOLD (16 mismatches, 3 uncertain);
  with P319/P328 that is 21 CONFLICT_HOLD in total.
- Count-once enforcement tested: frequency counts deduplicate by
  inscription + P unit. P118 = 11 distinct inscriptions (a naive
  expanded join over M362-M364 would report 33, a 3x inflation);
  P088 = 1 (naive join 2); P152 = 0.
- P090 anchor check: baseline rows are real and in range —
  M-2065 pottery graffito, text `+956+`; M-2000 pottery,
  `+790-005-956+`; Karanpura pottery, `]411-956[`, no CISI number.
  No out-of-range legacy ID; the 1977-scope note stands.

## Hold sub-status (2026-12-28)

CONFLICT_HOLD split in the reconciliation table so redrawn glyphs
are not re-queued: HOLD_PENDING_PHOTO_REDRAWN (12, v6 redrawn,
awaiting photograph) and HOLD_PENDING_PHOTO_TEXT_CONFLICT (9:
5 kept mismatches, 2 kept uncertain, P319, P328 — catalogue
description backs our drawing over Mahadevan's, or near-match).
Wells numbers exist for P317/P388/P130 but no Wells drawings are
available here to settle shape; P171/P248 have no Wells number.
P118 and P394 redraws were verified enlarged in the v6 visual
audits (successive rounds, 0 defects).
