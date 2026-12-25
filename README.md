# Indus Script Font (TTF) — Mohenjo-daro, Harappa and the Indus Valley Civilisation

**Download the Indus script font: [`font/IndusScript.ttf`](font/IndusScript.ttf)** — a TrueType font (TTF) of 182 Harappan sign glyphs, traced from archival seal photographs. Install it and type the undeciphered Indus script (Unicode Private Use Area U+E000–U+E0B5).

**SANYALnet Labs**

> **How these glyphs were made:** Muse (Meta's personal AI agent, powered by Muse Spark 1.3 from the Muse model family) processed existing archival photographs of the original seals and inscriptions — the impression photographs published in the *Corpus of Indus Seals and Inscriptions* (CISI), volume 1 — cropping one exemplar glyph per sign unit, refining each crop's boundaries per glyph, independently auditing the results, and tracing the crops into the clear black-and-white SVG glyphs in `svg/`. No glyph was redrawn from a sign list, and no decipherment values are asserted.

![Indus script glyph contact sheet 1 — black-and-white SVG glyphs P000 to P117, Mohenjo-daro M-1 to M-199](assets/bw-contact-sheet-1.svg)

A faithful glyph atlas of the **Indus script** (the Harappan script of the Indus Valley Civilisation): black-and-white **SVG glyphs for each sign unit**, cropped from archival photographs of the original seals and inscriptions of Mohenjo-daro and Harappa, with full provenance for every glyph.

The Indus script is one of the world's great undeciphered writing systems. This project builds its baseline from the originals themselves — photographs of seals and their impressions in the *Corpus of Indus Seals and Inscriptions* (CISI) — without modifications, deductions, or bias from decipherment attempts. Interpretation lives in separate, labelled layers; the baseline stays faithful to the script as it survives.

## What is here

- `svg/` — 182 clear black-and-white SVG glyphs, one per sign unit occurring in Mohenjo-daro objects M-1 to M-199, traced from exemplar crops of CISI volume 1 impression photographs (reading orientation, never the mirrored seal face).
- `svg-index.csv` — provenance for every glyph: unit, source object and side, CISI book page, inscription position, and tracing method.

Each SVG carries its provenance in its `<title>`. Unit labels (P-numbers) are a catalogue grouping claim, flagged as such; no phonetic or semantic values are asserted anywhere in the atlas.

## Indus Script font (TTF) — download and use

[`font/IndusScript.ttf`](font/IndusScript.ttf) — a TrueType font of all 182 glyphs, built from the SVGs in `svg/`, mapped to Unicode Private Use Area U+E000–U+E0B5 in sign-unit order (see [`font/font-index.csv`](font/font-index.csv) for codepoint, unit and provenance). SANYALnet Labs. Audited before release with successive independent audits showing no defects.

## Contact sheets — all 182 glyphs

![Indus script glyph contact sheet 1](assets/bw-contact-sheet-1.svg)

![Indus script glyph contact sheet 2](assets/bw-contact-sheet-2.svg)

![Indus script glyph contact sheet 3](assets/bw-contact-sheet-3.svg)

![Indus script glyph contact sheet 4](assets/bw-contact-sheet-4.svg)

## Method

1. Exemplar glyphs are cropped per sign unit from CISI photographs, boundaries set per glyph from the inscription band — not by formula.
2. Crops are independently audited; plain failures are re-cropped or the exemplar switched, and source limits (broken seals, animal overlap, faint strokes) are flagged as source limits.
3. SVGs are a derived display layer: adaptive thresholding to pure black on white, contour tracing, polygon simplification. Thresholding decides what counts as stroke, so the photographic crops remain the evidence and the SVGs are for use and display.

## Keywords

Indus script font, Indus font, Harappan font, Indus script TTF, TrueType font, typeface, Unicode font, ancient script font, Indus script, Harappan script, Indus Valley Civilisation, Mohenjo-daro, Harappa, undeciphered script, ancient writing systems, Bronze Age South Asia, Indus seals, glyph atlas, SVG sign list, CISI, Mahadevan, Parpola, epigraphy, archaeology, digital humanities.
