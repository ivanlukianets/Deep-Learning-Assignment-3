---
category: sources
created: 2026-11-25
updated: 2026-11-25
tags: [session]
sources: []
---

# Source: error-analysis session, 2026-11-24

A working session (human + Claude), not a file: no raw copy in `raw/`. Scope: read notebook 08 and its error table, load the train/gold/test data, audit the silver labels, compare with NER-UK.

**What was done**
- Read `assignment_3/08_fasttext_bigru_crf.ipynb` (outputs only; nothing re-run) and its gold error table. → [[notebook-08-fasttext-bigru-crf]]
- Downloaded `train_v2.parquet` (146 MB), `labeling_sample.csv` (15 KB), `test.csv` (346 KB) from Google Drive into `data/raw/`, and NER-UK 2.0 from Hugging Face into `data/external/`.
- Read all 26 gold texts to infer the annotation convention. → [[gold-annotation-convention]]
- Counted country share, ORG/LOC overlap, quoted-city forms and per-word LOC rates in train; compared with NER-UK; read the contexts of `Місяць`. → [[silver-train-audit]], [[ner-uk-external-dataset]]
- Proposed ways to fix the error types. → [[decision-fix-silver-labels]], [[open-questions]]

**Corrections made during the session**
- A first idea to use ORG/PER tags from NER-UK as negatives was wrong in framing: our own `train_v2` already has `org_markers`/`per_markers`; they were not used, so ORG spans are just `O`.
- The claim that ORG negatives were already enough was weakened after checking quoted forms (≈50/50 ORG vs LOC).
- NER-UK is a more trusted reference than silver; that is why it is useful for auditing (not for the country convention).
- Suggestions of a post-filter for countries/signatures conflict with the `AGENTS.md` ban on test-derived rules and were withdrawn.

**Caveat.** All counts come from ad-hoc scripts run in the session (not saved in the repo). Per-word comparisons with NER-UK use small samples. The gold-convention rules come from 26 texts.
