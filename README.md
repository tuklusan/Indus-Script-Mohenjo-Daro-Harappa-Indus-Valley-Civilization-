# Indus Script Font (TTF) — Mohenjo-daro, Harappa and the Indus Valley Civilisation

**Download the Indus script font: [`font/IndusScript.ttf`](font/IndusScript.ttf)**

This TrueType font (TTF) holds 182 sign glyphs from the undeciphered Indus script, so anyone can type Harappan inscriptions on a normal computer. The glyphs run from U+E000 to U+E0B5 in the Unicode Private Use Area, in sign-unit order.

**SANYALnet Labs**

> **How these glyphs were made:** Muse (Meta's personal AI agent, powered by Muse Spark 1.3 from the Muse model family) processed existing archival photographs to create these glyphs. The photographs are the seal impressions in volume 1 of the *Corpus of Indus Seals and Inscriptions* (CISI), the standard published record of these objects. No glyph was redrawn from a standard sign list, and no sound or meaning is claimed for any sign.

![Indus script font glyphs and black-and-white SVG contact sheet 1, signs P000 to P117, Mohenjo-daro M-1 to M-199](assets/bw-contact-sheet-1.svg)

## What is the Indus script font?

The Indus script was the writing system of the Indus Valley Civilisation, used at Mohenjo-daro, Harappa, and numerous other Bronze Age settlements across the north-western regions of South Asia. After more than a century of excavation, publication, comparison, and argument, it remains undeciphered, and scholars still dispute both the meaning of individual signs and the true size of the sign inventory.

This repo publishes the undeciphered Harappan script as a working typeface, with a separate black-and-white SVG file for every sign unit. Each glyph comes from a photographed seal or inscription rather than from a draughtsman's idealised reconstruction, and each one remains tied to its source object, its position in the original inscription, and its printed page.

## Download the Indus script font and Harappan glyphs

- **[`font/IndusScript.ttf`](font/IndusScript.ttf)** — the Indus script font itself: one TrueType file with all 182 glyphs, for Windows, macOS, and Linux.
- **[`font/font-index.csv`](font/font-index.csv)** — the map from each codepoint to its sign unit, source object and side, CISI page, and source SVG.
- **[`svg/`](svg/)** — 182 black-and-white SVG glyphs, one file per sign unit, for print, web, and research use.
- **[`svg-index.csv`](svg-index.csv)** — the source of every SVG glyph: unit, SVG file, source crop, object, side, CISI page, ink share, path count, and tracing method.
- **Contact sheets** — all 182 glyphs on four labelled sheets, shown in full below.

<details>
<summary><strong>How to install and use the Indus font</strong></summary>

Download [`font/IndusScript.ttf`](font/IndusScript.ttf) and install it as you would any other font; its family name is "Indus Script", in one Regular style. Each sign has its own codepoint, from P000 at U+E000 to P393 at U+E0B5, and the full map is in [`font/font-index.csv`](font/font-index.csv).

These codepoints sit in the Unicode Private Use Area, which is reserved for characters that have not yet received official encoding. The Indus script has no official Unicode block, so these codepoints are labels rather than sounds, chosen for stability rather than for any supposed pronunciation. They let you type, search, cite, compare, and share inscriptions in digital form, without pretending that the language behind them has been read.

The font also includes an ordinary space, for separating inscriptions when you transcribe them. Glyph names match the sign-unit labels, such as P121, so each sign is easy to find inside professional design and typesetting software.

</details>

<details>
<summary><strong>Where the glyphs come from</strong></summary>

Each glyph was cropped from a photograph of a real object: the seal-impression photographs in CISI volume 1, covering Mohenjo-daro objects M-1 to M-199. An impression shows the inscription in the orientation in which it was meant to be read, while the carved seal face necessarily presents a mirror image, so this atlas uses impressions only.

For each sign unit, one occurrence was chosen as the exemplar, and its crop was cut from the inscription band and then checked glyph by glyph. Where the first cut clipped a sign or caught its neighbour, the edges were reset by hand or a clearer exemplar was chosen instead. The crop was turned into pure black on white and traced as a vector outline, simplified only slightly so the files stay small, and that outline became the SVG glyph and then the font glyph.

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

The SVG and font glyphs are also one step removed from the evidence, because turning a photograph black-and-white means deciding what counts as a stroke. The photographic crops therefore remain the primary evidence against which every glyph should be judged, while the glyphs themselves serve for display, comparison, teaching, and typing.

Coverage in this release is partial, and it is presented that way on purpose. It covers the 182 sign units found among Mohenjo-daro objects M-1 to M-199, which is a deliberately bounded pilot range rather than anything approaching the whole surviving corpus. Extending the atlas and the font to the remaining objects, collections, and sites is the obvious next stage of the work.

</details>

## Contact sheets — all 182 Indus glyphs

![Indus script font glyphs contact sheet 1, black-and-white SVG signs P000 to P117, Mohenjo-daro](assets/bw-contact-sheet-1.svg)

![Indus script font glyphs contact sheet 2, black-and-white SVG signs P120 to P253, Mohenjo-daro](assets/bw-contact-sheet-2.svg)

![Indus script font glyphs contact sheet 3, black-and-white SVG signs P254 to P386, Mohenjo-daro](assets/bw-contact-sheet-3.svg)

![Indus script font glyphs contact sheet 4, black-and-white SVG signs P390 and P393, Mohenjo-daro](assets/bw-contact-sheet-4.svg)

## Keywords

Indus script font, Indus font, Harappan font, Indus script TTF, TrueType font, typeface, Unicode font, ancient script font, download Indus font, Indus script, Harappan script, Indus Valley Civilisation, Indus Valley Civilization, Mohenjo-daro, Harappa, undeciphered script, ancient writing systems, Bronze Age South Asia, Indus seals, glyph atlas, SVG sign list, CISI, Mahadevan, Parpola, epigraphy, archaeology, digital humanities.

**SANYALnet Labs** — Indus script font TTF download, glyph atlas, and SVG sign list for the undeciphered Harappan script of Mohenjo-daro and Harappa.
