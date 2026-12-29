# Indus Script Font (TTF + WOFF2) — Mohenjo-daro, Harappa and the Indus Valley Civilisation

**Download the Indus script font: [Regular](font/IndusScript-Regular.ttf) · [Bold](font/IndusScript-Bold.ttf) · [Italic](font/IndusScript-Italic.ttf) · [Bold Italic](font/IndusScript-BoldItalic.ttf)** — TTF for desktop, [WOFF2](font/) for websites.

This TrueType font (TTF) holds 396 glyphs, including a placeholder for damaged or lost signs, from the undeciphered Indus script, in Regular, Bold, Italic, and Bold Italic, so anyone can type Harappan inscriptions on a normal computer. Each glyph is drawn as a human would write it with a modern fine black pen. The glyphs run from U+E000 to U+E18B in the Unicode Private Use Area, with the first 182 in sign-unit order and the added signs after them.

[A quiet demonstration of why the script is still called undeciphered](https://tuklusan.github.io/Indus-Script-Mohenjo-Daro-Harappa-Indus-Valley-Civilization-/) — one paragraph under each claimed decipherment.

**SANYALnet Labs**

> **How these glyphs were made:** Muse (Meta's personal AI agent, powered by Muse Spark 1.3 from the Muse model family) processed existing archival photographs to create these glyphs. The photographs are mostly the seal impressions in volumes 1 and 2 of the *Corpus of Indus Seals and Inscriptions* (CISI), the standard published record of these objects, plus 15 found in a later photo hunt.
>
> Each character was then drawn with a fine pen, most from its photograph and every one from its catalogue description. 88 signs have no clear photograph in the available volumes, so those 88 were drawn from the catalogue description alone and are marked as such in the index. No sound or meaning is claimed for any sign.

![Indus script pen font specimen, all 396 glyphs](font/specimen.png)

## What is the Indus script font?

The Indus script was the writing system of the Indus Valley Civilisation, used at Mohenjo-daro, Harappa, and numerous other Bronze Age settlements across the north-western regions of South Asia. After more than a century of excavation, publication, comparison, and argument, it remains undeciphered, and scholars still dispute both the meaning of individual signs and the true size of the sign inventory.

This repo publishes the undeciphered Harappan script as a working typeface, with a separate pen-drawn SVG file for every sign unit. Most glyphs come from a photographed seal or inscription, and every glyph was checked item by item against its catalogue description, and the photograph-checked ones remain tied to their source object and position in the original inscription.

## Download the Indus script font and Harappan glyphs

- **[`font/`](font/)** — the Indus script font: four styles (Regular, Bold, Italic, Bold Italic), 396 glyphs each: TTF for Windows, macOS, and Linux, WOFF2 for websites. [`font/IndusScript.ttf`](font/IndusScript.ttf) is the Regular style.
- **[`font/font-index.csv`](font/font-index.csv)** — the map from each codepoint to its sign unit and source, with the 88 description-only glyphs marked.
- **[`glyphs/`](glyphs/)** — 396 pen-drawn SVG glyphs, one file per sign unit, for print, web, and research use. Index: [`glyphs-index.csv`](glyphs-index.csv).
- **[`svg/`](svg/)** — 182 black-and-white silhouette SVGs from the first pilot range, M-1 to M-199. Index: [`svg-index.csv`](svg-index.csv).
- **[`atlas/`](atlas/)** — the item-by-item checks: M-200 to M-620 (42 verified, 14 source-limited), the rest of volume 1 (39 verified, 9 source-limited), volume 2 (30 verified, 18 source-limited), the photo hunt for the description-only signs (15 upgraded, 88 remain), and a Mahadevan 1977 sign-list cross-check of those 88 (12 redrawn), reports and indexes.
- **Contact sheets** — the pilot glyphs on four labelled sheets, shown in full below.

<details>
<summary><strong>How to install and use the Indus font</strong></summary>

Download the four TTF style files in [`font/`](font/) and install them as you would any other font; for a website, use the matching `.woff2` files with CSS `@font-face`. the family name is "Indus Script", with Regular, Bold, Italic, and Bold Italic styles. Each sign has its own codepoint, from P000 at U+E000 to P393 at U+E0B5 for the first range, then the added signs to U+E18B. The full map is in [`font/font-index.csv`](font/font-index.csv).

These codepoints sit in the Unicode Private Use Area, which is reserved for characters that have not yet received official encoding. The Indus script has no official Unicode block, so these codepoints are labels rather than sounds, chosen for stability rather than for any supposed pronunciation. They let you type, search, cite, compare, and share inscriptions in digital form, without pretending that the language behind them has been read.

The font also includes an ordinary space, for separating inscriptions when you transcribe them. Glyph names match the sign-unit labels, such as P121, so each sign is easy to find inside professional design and typesetting software.

</details>

<details>
<summary><strong>Where the glyphs come from</strong></summary>

Most glyphs were checked against a photograph of a real object: the seal-impression photographs in CISI volumes 1 and 2, covering Mohenjo-daro, Harappa, Lothal, Kalibangan, Chanhu-daro, Banawali and the Pakistan collections, plus 15 from a later photo hunt (a Marshall 1931 plate, a web tablet photograph, three mirrored faces, and alternative CISI occurrences). An impression shows the inscription in the orientation in which it was meant to be read, while the carved seal face necessarily presents a mirror image, so impressions are used wherever they exist.

For each sign unit in the checked ranges, one occurrence was chosen as the exemplar and checked item by item. In the M-200 to M-620 range, first cuts passed only 8 of 56 checks, so every failed item got a hand-set edge, a clearer exemplar, or a check of another side of the object. That left 42 verified exemplars and 14 signs with no clear photograph, which are named in the atlas report. Each character was then drawn as a person would write it with a fine black pen, and that drawing became the SVG glyph and the font glyph.

The unit labels, such as P121, come from a published sign catalogue, so each label is a grouping claim. It says that certain carved, stamped, or incised marks count as instances of the same sign, while saying nothing at all about sound, vocabulary, grammar, or meaning.

</details>

<details>
<summary><strong>How the work was checked</strong></summary>

The crops were checked in an independent visual audit, where plain failures were counted, sorted by kind, and named one by one. Flagged glyphs were re-cropped with better edges, or swapped for a clearer exemplar, and the new sheets were audited again. That separation matters, because it distinguishes mistakes in our own cropping from damage that was already present in the ancient objects.

Some flaws belong to the seals themselves: a sign cut by a broken edge, hidden behind the carved animal, or surviving once as a faint stroke. Those cases are marked as source limits, since no amount of digital refinement, however careful, can recover information that the original artefact has already lost through breakage, wear, or decay.

The font was checked the same way before release, in repeated independent audits of its codepoint map, glyph order, and source objects. Auditors compared every outline with its SVG and checked the font name, spacing, character set, and file structure. Release waited until successive independent audits, run separately from its builders, found no defects at all.

</details>

<details>
<summary><strong>What this atlas does not claim</strong></summary>

This is a glyph atlas and a typeface, not a decipherment of the Indus script. No sounds, meanings, translations, or grammar are claimed in the font, the SVG set, or the index files. The baseline stays faithful to the script as it materially survives, and any interpretation belongs in separate, clearly labelled layers built above it.

The pen glyphs are also one step removed from the evidence, because drawing a character means deciding what counts as a stroke. The photographs therefore remain the primary evidence against which every glyph should be judged, while the glyphs themselves serve for display, comparison, teaching, and typing. The 88 description-only glyphs are marked in the index and should be treated with the most care.

This release covers the full 396-unit sign catalogue. 308 glyphs were checked against photographs: 293 in CISI volumes 1 and 2, plus 15 found in a later photo hunt (including one Marshall 1931 plate, one web tablet photograph, and three mirrored faces); 88 had no clear photograph in the available volumes and were drawn from the catalogue description alone, marked in the index. CISI volume 3 is print-only, so replacing those 88 with photograph-checked drawings is the obvious next stage.

</details>

## Contact sheets — pilot range, 182 Indus glyphs

![Indus script pilot silhouette glyphs contact sheet 1, black-and-white SVG signs P000 to P117, Mohenjo-daro](assets/bw-contact-sheet-1.svg)

![Indus script pilot silhouette glyphs contact sheet 2, black-and-white SVG signs P120 to P253, Mohenjo-daro](assets/bw-contact-sheet-2.svg)

![Indus script pilot silhouette glyphs contact sheet 3, black-and-white SVG signs P254 to P386, Mohenjo-daro](assets/bw-contact-sheet-3.svg)

![Indus script pilot silhouette glyphs contact sheet 4, black-and-white SVG signs P390 and P393, Mohenjo-daro](assets/bw-contact-sheet-4.svg)

## Keywords

Indus script font, Indus font, Harappan font, Indus script TTF, TrueType font, typeface, Unicode font, ancient script font, download Indus font, Indus script, Harappan script, Indus Valley Civilisation, Indus Valley Civilization, Mohenjo-daro, Harappa, undeciphered script, ancient writing systems, Bronze Age South Asia, Indus seals, glyph atlas, SVG sign list, CISI, Mahadevan, Parpola, epigraphy, archaeology, digital humanities.

Font files (TTF and WOFF2 only) are under the [SIL Open Font License 1.1](font/OFL.txt), Reserved Font Name "Indus Script". The ancient signs themselves are not claimed.

**SANYALnet Labs** — Indus script font TTF and WOFF2 download, glyph atlas, and SVG sign list for the undeciphered Harappan script of Mohenjo-daro and Harappa.
