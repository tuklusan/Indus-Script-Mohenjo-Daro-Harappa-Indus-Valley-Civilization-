# Hypothesis layer — a decipherment attempt, with tests

Separate from the baseline. Nothing here changes the font, atlas or
baseline, and no reading is claimed as established. Every claim below
carries a test that could kill it.

## Corpus structure (baseline, Wells codes)

- 5,532 inscriptions with signs, 18,061 sign tokens, 713 distinct
  codes, 218 occurring once. Lengths: 1 sign 1,031; 2 signs 1,506;
  3 signs 915; maximum 17. Mean about 3.3.
- Unigram entropy 6.89 bits; conditional entropy of next sign given
  previous 3.90 bits. Hold-out test (80/20 split): bigram model
  7.05 bits/token vs unigram 7.36 — real sequential structure, but
  weak prediction. Short texts, large sign inventory.

## Positional grammar

Reading order as transcribed (note: Indus writing is generally
right-to-left on seals, so "initial" here may be terminal in reading):

- Jar sign Wells 740 (P324): 1,928 tokens, 10.7% of all signs,
  64% initial, 3% final. A grammatical marker, not a content word —
  consistent with Mahadevan's suffix reading, whatever its sound.
- Wells 400 (P098, comb): 87% initial. Wells 520 (P217, arrow):
  80% initial. Wells 700 (P310, U): 68% initial.
- Final-biased signs: 817 (83% final), 820 wheel (70%), 861 (61%),
  003 three half-strokes (54%), 235 (42%), 033 three strokes (37%),
  032 two strokes (35%). Stroke-count signs cluster at one end:
  numeral/quantifier candidates.
- Strong pairs: 400-740 (247), 002-861 (175), 002-817 (156),
  700-033 (151), 740-176 (143). Fixed phrases or name+title frames.

## Hypotheses and falsifiable tests

1. **Jar = grammatical suffix/title marker.** Test: in newly found
   or re-read inscriptions, jar should keep its positional bias
   (>50% at one end) and follow many different preceding signs
   (high type diversity before it), unlike a content word.
2. **Stroke signs = numerals.** Test: stroke counts should form
   arithmetic-looking distributions (1-2-3 common, higher rare),
   co-occur with commodity-like signs, and never stack two numeral
   groups in one short inscription.
3. **Fish sign (220, P050) = word sign, not syllable.** Test: fish
   should appear in name/title frames with varying neighbours,
   and compounds (fish + modifier) should behave as units.
4. **No general syllabary.** 713 codes with 218 hapax and mean
   length 3.3 fits logo-syllabic names/titles better than an
   alphabet. Test: any claimed alphabetic decipherment must beat
   the bigram hold-out baseline above on unseen inscriptions,
   not just read chosen seals.

## What would change our mind

A bilingual, a long inscription, or a claimed system that predicts
sign sequences in held-out inscriptions better than the structural
baseline. Until then: undeciphered, with a grammar sketch.

## Round 2 — tests run

- **Jar diversity:** 212 distinct signs follow jar, 91 precede it,
  with preceding slot concentrated (comb 400 alone 247 times).
  Consistent with a grammatical frame: [comb]-[jar]-[name/title…].
  Jar rate is uniform across sites (Mohenjo-daro 10.8%, Harappa
  10.9%, Lothal 10.6%, Dholavira 9.9%) — one system, not local codes.
- **U + strokes frame:** sign 700 is followed by stroke signs
  033/034/032 in 367 of 578 cases. A quantifier frame:
  [U]-[number]. Stroke frequencies: 002:851, 032:588, 033:523,
  003:259, 031:258, 001:213, 034:184, 035:37, 036:8. Two-stroke
  signs dominate — if numerals, "2" is the commonest quantity, or
  two strokes is a grammatical dual/plural, not a count.
  385 inscriptions carry more than one stroke sign, so a strict
  one-numeral-per-inscription rule fails.
- **Fish frames:** 91 distinct signs before fish, 56 after;
  commonest frame arrow-fish (67) and fish-415 (91). Behaves like
  a name/title element inside frames, as predicted.
- **Verdict so far:** grammar sketch survives its first tests;
  numeral hypothesis weakened (dual/plural alternative live);
  no sound values earned yet.

## Round 3 — rebus candidates tested

- **Astral fish test (Parpola):** if numeral+fish meant star names
  (6 fish = Pleiades, 7 fish = Ursa Major), stroke signs should
  cluster before fish with counts 6/7 prominent. Observed before
  fish: 002:11, 032:7, 001:6, others 0-1; after fish: 032:69,
  002:22, 003:20. No 6/7 cluster. Either numerals are written
  differently, or astral readings are rare/special, not the
  general explanation of fish compounds.
- **Grammar sketch (current best):** frames [comb]-[jar]-[X…],
  [U]-[strokes], [arrow]-[fish]-[415], final-biased wheel/diamond
  signs as closing markers. Inscriptions read as name/title
  strings with grammatical markers, not sentences.
- **Indo-Aryan vs Dravidian:** neither earns sound values from
  structure alone. The frame grammar is language-neutral; rebus
  readings must predict compound distributions, and the first
  such test (astral fish) does not confirm.
