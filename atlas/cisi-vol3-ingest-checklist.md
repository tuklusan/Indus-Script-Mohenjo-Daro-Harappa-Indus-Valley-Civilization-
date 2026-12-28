# CISI vol.3 / Wells ingestion checklist — clear 21 held units

Held: 12 HOLD_PENDING_PHOTO_REDRAWN + 9 HOLD_PENDING_PHOTO_TEXT_CONFLICT
in `tranche6-reconciliation.csv`.

## Sources to obtain first
- [ ] CISI 3.1 (Mohenjo-daro/Harappa, ISBN 978-951-41-1040-5) — most held units
- [ ] CISI 3.2 (ISBN 978-951-41-1134-1), 3.3 (978-951-41-1153-2) as needed
- [ ] Wells sign drawings / Fuls catalog concordance for P317/P388/P130
- [ ] No full PDF/pages stored or uploaded; small crops only (in copyright)

## Per unit
- [ ] List every baseline occurrence (CISI no., site, object type, side)
- [ ] Match photographed side to target text (multi-sided objects differ)
- [ ] Reading orientation confirmed (impression positive, seal mirrored flagged)
- [ ] Crop exemplar, hand-set bounds, item-by-item QC pass/fail
- [ ] Compare glyph vs photo: element count, orientation, container, hatching
- [ ] Redraw only where photo contradicts current glyph; note stroke change
- [ ] Update reconciliation status: VERIFIED_MATCH only on photo pass
- [ ] Keep description-only flag until photo pass; never upgrade on drawings

## Priority order
1. P131, P395, P321 — uncertain shape-polarity calls
2. P317, P388, P130, P171, P248 — text-vs-Mahadevan conflicts
3. P319, P328 — near-match merges (21 Harappa tablets; pottery)
4. 12 redrawn — confirm v6 redraw against photo, no over-correction

## Release gate
- [ ] Rebuild font, codepoints unchanged
- [ ] Successive independent visual + technical audits, 0 defects
- [ ] PR publish, Drive package MD5 verified, counts updated
