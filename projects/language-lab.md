# Language Lab: Passage Diagnostics and Metrics in LLM Critique

*Two falsifiable evaluations testing whether local NLP metrics separate prose defects from human craft, and whether feeding those metrics into an LLM prompt beats a bare model. The findings shape automated evaluation, critique with external tools, and human review.*

2026 · In progress · Research · AI Evaluation · Python, spaCy, distilgpt2, Claude *(private repository)*

## The question

LLM writing assistants flatten cadence and smooth out diction, while generic grammar checkers misflag deliberate style. Before building a collaborative writing tool, two empirical questions needed testing:

1. Can fast, deterministic local NLP signals (`spaCy`, `proselint`, `textstat`, and `distilgpt2` perplexity) separate prose defects from human craft without false positives across varied literary styles?
2. Does feeding those deterministic metrics into an LLM critique prompt produce more accurate, specific, and actionable diagnosis than a bare model?

## Experimental design

**Corpus with provenance labels (Experiment 8).** Fourteen passages of ~180–280 words were indexed in a provenance manifest (`manifest.json`) across four groups: six classic public domain human excerpts (Austen, Chesterton, Dickens, Hemingway, Wells, Woolf), two contemporary open licence human excerpts (Cory Doctorow and Gwern Branwen, included to rule out confounds from archaic diction), three AI stylistic baselines, and three targeted synthetic defects (`cliche_slop`, `monotonous_rhythm`, `awkward_dense`). All four tools ran locally on CPU in ~2 seconds total.

**Blind human evaluation across three arms (Experiment 9).** Five passages (Doctorow, Gwern, Hemingway, `awkward_dense`, `cliche_slop`) were evaluated across three anonymised arms:

- **Arm A:** Raw `spaCy` + `distilgpt2` diagnostic output.
- **Arm B:** Bare Claude critique prompt.
- **Arm C:** Claude given `spaCy` + `distilgpt2` metrics and instructed to verify or dismiss flags.

Each arm produced up to five findings anchored to exact text spans, checked automatically for exact substring presence in the source text (`25/25` spans passed). A blind HTML review sheet scored each arm on four dimensions out of 5: real issues, low false positives, specificity, and actionability (`/20` total).

## Key findings

### Experiment 8: deterministic signal separation

| Provenance group | n | Sent len CV | Dep depth mean | MATTR-50 | Echoes / 100w | `distilgpt2` PPL |
|---|---:|---:|---:|---:|---:|---:|
| Human (classic) | 6 | 0.725 | 5.61 | 0.761 | 1.85 | 66.1 |
| Human (contemporary) | 2 | 0.617 | 6.12 | 0.783 | 1.47 | 76.3 |
| AI stylistic baselines | 3 | 0.386 | 4.83 | 0.845 | 0.00 | 88.1 |
| AI targeted defects | 3 | 0.156 | 6.75 | 0.803 | 2.35 | 51.4 |

- **`spaCy` (`en_core_web_sm`) passed in 0.44s CPU.** Syntax and rhythm features separated both structural defects from all eight human passages, including minimalist and modernist stress tests (`sent_len_cv`: Hemingway `0.414` vs `monotonous_rhythm` `0.061`; `dep_depth_mean`: Woolf `4.64` vs `awkward_dense` `11.33`).
- **Provenance tracking showed how AI baselines flatten repetition and rhythm.** All three AI baselines had `0.00` close lexical echoes per 100 words, higher `MATTR-50` (`0.845`), and flatter `sent_len_cv` (`0.386`). Seven of eight human passages used deliberate echoes (`1.14–3.35` per 100 words) and wider rhythm variance (`0.62–0.73` CV), so raw repetition counts cannot be penalised automatically.
- **`distilgpt2` (1.00s CPU) was confounded.** It separated contemporary human prose (Doctorow `97.1`, Gwern `55.4`; mean `76.3` PPL) from `cliche_slop` (`24.6` PPL), but passage perplexity varied with length, memorised famous openings (Austen's *Pride and Prejudice* scored `28.0` PPL), placed plain diction beside monotonous defects (Hemingway `41.0` vs `monotonous_rhythm` `41.0`), and flagged broken BPE fragments (`caul`) under per token surprisal.
- **`proselint` and `textstat` failed.** `proselint` raised five false positives across Dickens, Woolf, Hemingway, and Chesterton while missing ~15 fiction and LLM clichés; `textstat` conflated craft with reading grade, scoring Hemingway (`91.6`) and Austen (`83.1`) beside `monotonous_rhythm` (`79.2`).

### Experiment 9: bare LLM critique vs critique with metrics

| Arm | n | Real issues (/5) | Low FP (/5) | Specificity (/5) | Actionability (/5) | Mean total (/20) |
|---|---:|---:|---:|---:|---:|---:|
| Bare Claude (Arm B) | 3 | **3.00** | **3.00** | **2.67** | **2.33** | **11.00** |
| Claude + metrics (Arm C) | 2 *(+1 partial)* | 2.00 | 2.00 | 2.50 | 2.00 | **8.50** |
| Raw `spaCy` + `distilgpt2` (Arm A) | 3 | 1.33 | 1.00 | 2.00 | 1.00 | **5.33** |

- **Adding metrics hurt performance.** Bare Claude (`11.00/20`) outperformed Claude given metrics (`8.50/20`) and raw metrics (`5.33/20`).
- **Adversarial 'debunking' failure mode.** Arm C spent its feedback budget arguing with and dismissing noisy `distilgpt2` and `spaCy` flags instead of filtering them out. Under the cap of five findings, it also bundled unrelated critiques into single cards (`'Separately...'`) and broke blinding by citing `'The NLP tool'`.
- **Narrow LLM competence.** Bare Claude scored only moderately (`11.00/20`). It handled mechanical copy-editing well (pronoun ambiguity, subject shifts, punctuation consistency), but was weak on intentional style and sycophantic towards canonical authors such as Hemingway.

## Evaluation lessons & architecture decision

The results point to a direct architecture: **keep deterministic signals separate from LLM critique.** `spaCy` rhythm, syntax, and echo metrics stay as a standalone visual inspection layer separating descriptive 'mirrors' (neutral profiles of voice and habit, never shown as errors) from diagnostic 'guardrails' (verified defect flags). `distilgpt2` and `textstat` are dropped; `proselint` stays only as a composable signal gated silently behind stricter checks. Bare LLM critique is restricted to atomic copy-editing on demand.

Four evaluation rules followed from these failures:

- **Mandatory provenance manifests** (`manifest.json`) from day one so passages written by AI never contaminate human baselines.
- **Automated checks before human scoring:** Spearman `ρ` against `word_count` (`|ρ| > 0.5` flags length confounds), overlap counts between defects and human passages instead of group means, and exact whole word highlight checks.
- **Pilot gate on two passages:** five passages × three arms caused rater fatigue after three passages; a two passage pilot catches prompt, tokenisation, and rubric flaws in minutes before scaling.
- **Strict atomic schemas:** ban bundling multiple issues into one card (`'Separately...'`) so schema caps never hide compound errors.

## Limits & next step

Scoring in Experiment 9 stopped after three complete human passages due to review length (leaving Arm C with two full scores and one partial score), and Experiment 8 relied on synthetic extremes instead of subtle rough drafts. Next, Milestone 1 freezes a repeatable evaluation yardstick: 16 mid-text human baselines split `8 dev / 8 heldout_fpr`, five matched perturbations per `dev` passage, and real editorial before/after pairs from `LAMP` and `IteraTeR`, gated by a two passage human pilot before running a broader local signal sweep with no API calls.
