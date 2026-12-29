# Hypothesis layer — Muse AI decipherment attempt

By Muse (Meta's personal AI agent, powered by Muse Spark 1.3),
SANYALnet Labs, 2026-12-29.

Separate from the baseline. Nothing here changes the font, atlas or
baseline, and no reading is claimed as established. Every claim
carries a test that could kill it. Numbers were recomputed from the
baseline corpus and audited before publication.

## Corpus structure (baseline, Wells codes)

- 5,532 inscriptions with signs, 18,061 sign tokens, 713 distinct
  codes, 218 occurring once. Lengths: 1 sign 1,031; 2 signs 1,506;
  3 signs 915; maximum 17; mean about 3.3 signs.
- Unigram entropy 6.89 bits; conditional entropy of the next sign
  given the previous 3.90 bits. Hold-out test (80/20 split): bigram
  model 7.05 bits/token against unigram 7.36 — real sequential
  structure, weak prediction. Short texts, large sign inventory.

## Positional grammar

Order as transcribed. Indus writing is generally right-to-left on
seals, so "initial" here may be terminal in reading order.

- Jar sign Wells 740 (P324): 1,928 tokens, 10.7% of all signs,
  64% initial, 3% final. A grammatical marker, not a content word —
  consistent with Mahadevan's suffix reading, whatever its sound.
  212 distinct signs follow it, 91 precede it, and the preceding
  slot is concentrated (comb 400 alone 247 times): a frame
  [comb]-[jar]-[name/title…]. Jar rate is uniform across sites
  (Mohenjo-daro 10.8%, Harappa 10.9%, Lothal 10.6%, Dholavira
  9.9%) — one system, not local codes.
- Wells 400 (P098, comb) 87% initial; Wells 520 (P217, arrow) 80%
  initial; Wells 700 (P310, U) 68% initial.
- Final-biased signs: 817 (83% final), 820 wheel (70%), 861 (61%),
  003 three half-strokes (54%), 235 (42%), 033 three strokes (37%),
  032 two strokes (35%).
- Strong pairs: 400-740 (247), 002-861 (175), 002-817 (156),
  700-033 (151), 740-176 (143). Fixed phrases or name+title frames.

## Hypotheses, tests, verdicts

1. **Jar = grammatical suffix/title marker.** Predicted positional
   bias and high neighbour diversity. Observed both. **Survives.**
2. **Stroke signs = numerals.** Sign 700 is followed by stroke
   signs 033/034/032 in 367 of 578 cases: a quantifier frame
   [U]-[strokes]. But two-stroke signs dominate (002: 851 tokens)
   and 385 inscriptions carry more than one stroke sign, so a
   strict one-numeral rule fails. Dual/plural is a live
   alternative. **Weakened.**
3. **Fish sign (220, P050) = word sign in name/title frames.**
   91 distinct signs before fish, 56 after; commonest frames
   arrow-fish (67) and fish-415 (91). **Survives.**
4. **No general syllabary.** 713 codes, 218 hapax, mean length 3.3
   fits logo-syllabic names/titles better than an alphabet. Any
   claimed alphabetic decipherment must beat the bigram hold-out
   baseline (7.05 bits/token) on unseen inscriptions, not just
   read chosen seals. **Standing challenge.**
5. **Astral fish rebus (Parpola):** numeral+fish star names predict
   stroke clusters before fish, counts 6/7 prominent. Observed
   before fish: 002:11, 032:7, 001:6, others 0–1; after fish
   032:69. No 6/7 cluster. **Not confirmed** as the general
   explanation of fish compounds.

## Grammar sketch (current best)

Frames [comb]-[jar]-[X…], [U]-[strokes], [arrow]-[fish]-[415],
with final-biased wheel/diamond signs as closing markers.
Inscriptions look like name/title strings with grammatical
markers, not sentences. The frame grammar is language-neutral:
neither Dravidian nor Indo-Aryan earns sound values from structure
alone, and rebus readings must predict compound distributions.

## What would change our mind

A bilingual text, a long inscription, or a claimed system that
predicts sign sequences in held-out inscriptions better than the
structural baseline above. Until then: undeciphered, with a
grammar sketch — and no sound values claimed.
