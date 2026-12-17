# September measurements retained from 0760dc3

These are historical estimates on the original segmentation. Different tables used different counting bases. Neither the counts, the old style advice nor the sampled discrimination result has been remeasured or validated for this revision. The old index below is retained as an editorial record. Its abbreviated definitions and section numbers describe the old file only.

**Evidence note — retained corpus counts, not output quotas:** Across the firsthand text, *size* appears 608 times, *power* 573, and *small* 521.

The conspicuous names are rarer than their fame suggests. *critical size* appears 39 times, *optimum size* 44, and *social size* 72. *power theory* appears four times, *Disunion Now* four, *velocity theory* five, *Aspirin Standard* three, *translucent society* once, *luxometer* once, and *Academic Inn* sixteen.

## §1 Within-family gradient

R3 contains one gradient along increasing mean sentence length:

`c04 The Academic Inn (25.21) → c03 The Breakdown of Nations (26.36) → c05 The Inner City (26.68) → c06 The Overdeveloped Nations (27.69)`

This is one spectrum, not four voices. Columns and short institutional pieces reach the comic turn quickly; economic synthesis reaches it after more causal construction. Length follows the mechanism's breadth, not the topic's solemnity.

## §2 The cross-family gap table

Rates are per 10,000 words where marked; sentence lengths are words. Each value comes from a firsthand unit or a family centroid. The mixed debate slice is excluded.

| feature | R1 technical | R2 developmental | R3 analogical-satirical | extreme ratio |
|---|---:|---:|---:|---:|
| mean sentence length | 30.12 | 33.78 | 26.49 | 1.28× |
| median sentence length | 26 | 28 | 21.75 | 1.29× |
| p90 sentence length | 63 | 68 | 53 | 1.28× |
| share of long sentences | .414 | .453 | .334 | 1.36× |
| questions / 10k | 3.75 | 17.68 | 17.23 | 4.71× |
| connectives / 10k | 74.39 | 60.62 | 49.67 | 1.50× |
| hedges / 10k | 57.51 | 71.99 | 77.66 | 1.35× |
| boosters / 10k | 23.13 | 33.85 | 42.84 | 1.85× |
| first-person references / 10k | 18.75 | 87.65 | 116.14 | 6.19× |
| second-person references / 10k | 0 | 2.78 | 8.01 | unbounded |
| core-term density / 10k | 24.38 | 68.96 | 95.94 | 3.93× |
| flagship-term density / 10k | 0 | 5.05 | 6.04 | unbounded |

The gaps identify the voice: R1 loses direct address and questions; R3 restores them with first-person witness and more categorical language.

**Measurement artefact:** scan marks inflate c04/c05 punctuation, especially em dashes. Sentence measurements remain usable; the apparent pooled dash rate does not.

## §3 No-pooling markers

- **R1 ↔ R2:** questions differ 4.71× and first person 4.67×; second person and flagships rise from zero.
- **R1 ↔ R3:** questions differ 4.33×, first person 6.19× and core-term density 3.93×.
- **R2 ↔ R3:** question rates are similar, but R2 is the long-sentence, single-architecture extreme; R3 raises first-person witness and boosters and reverses faster. The blind test separated all families 9/9.

No all-works baseline is valid for generation.

## §11 Measurement provenance (calibration data — never spoken)

- Measured 2026-09-03 with `scripts/style_metrics.py` and `scripts/register_discover.py`, English mode, ratio threshold 3.0 across 3 dimensions.
- R1 unit: c01, 15,996 measured words. R2 unit: c02, 39,591 words. R3 units: c03–c06, 265,120 words.
- The mixed c07 debate was excluded from all numerical voice baselines; only passages explicitly marked as the author's reply inform interactional moves.
- Register discovery used a core-term list and a separate flagship-term list. It returned `MULTI_REGISTER`, three families, with R3 as the default and one R3 mean-sentence-length gradient.
- Names-masked blind discrimination on three representative family corpora, seed 42, 160 words per passage, three passages per family: 9/9, 1.00.
- c04/c05 punctuation counts are contaminated by scan-to-Markdown table and page marks; no em-dash guardrail is derived from those values.

## §7 Index of named constructs

| construct | definition | location | exact hits | clusters |
|---|---|---|---:|---|
| Academic Inn | convivial, universalist education at small scale | §3 | 16 | c04,c05 |
| Aspirin Standard | consumption that remedies scale-created harm | §3 | 3 | c02,c03,c06 |
| contraction | reduction of effective magnitude before added control | §1, §3 | 22 | c02,c03,c04,c05,c06,c07 |
| convivial | direct good-life function rather than collective glory | §3 | 55 | c02,c04,c05,c06 |
| critical size | threshold where correction becomes defective | §3 | 39 | c02,c03,c06 |
| customs union | treaty-based economic territory with internal free trade and common external policy | §3 | 229 | c01,c03,c06 |
| density commodities | output forced by congestion and scale | §3 | 9 | c03,c06 |
| devolution | return of authority to smaller components | §1, §3 | 14 | c02,c03,c05,c06,c07 |
| Disunion Now | division of great powers before viable federation | §3 | 4 | c03,c06 |
| economic union | common economic function without necessary political absorption | §3 | 43 | c01,c02,c03,c06,c07 |
| federation | common authority among balanced component states | §3 | 76 | c01,c02,c03,c04,c05,c06 |
| luxometer | surplus enjoyment after necessities are subtracted | §3 | 1 | c06 |
| meta-economics | analogical return from specialist technique to first principles | §2, §3 | 4 | c06 |
| optimum size | largest magnitude compatible with a function's good | §3 | 44 | c03,c04,c06 |
| political union | integration that absorbs sovereign identity | §3 | 37 | c01,c03,c06 |
| power theory | critical power as cause of abuse and its rationale | §3 | 4 | c03 |
| self-sufficiency | independent maturation before safe interdependence | §3 | 45 | c02,c03,c04,c05,c07 |
| size cycles | instability produced by social overgrowth | §3 | 10 | c06 |
| small states | units that limit power's radius and support balance | §3 | 56 | c01,c03,c06,c07 |
| social size | effective magnitude including density, speed and reach | §3 | 72 | c02,c03,c06 |
| translucent society | community surveyable at a single view | §3 | 1 | c02 |
| translucency | visibility of social relations and consequence | §3 | 11 | c02,c04,c05,c06 |
| velocity theory | speed as multiplier of effective population | §3 | 5 | c02,c05 |
