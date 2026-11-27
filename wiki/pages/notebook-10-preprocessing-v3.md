---
category: components
created: 2026-11-26
updated: 2026-11-26
tags: [data, preprocessing, notebook]
sources: []
---

# Notebook 10: preprocessing v3

`assignment_4/10_preprocessing_v3.ipynb`. Builds `artifacts/dataset_v3/` from raw `uk_geo_dataset.csv`, a ru sample and NER-UK 2.0 ([[ner-uk-external-dataset]]). Does not need `train_v2.parquet`. Gold and test are saved unchanged and used only for plots. All numbers below are outputs of a full run saved in the notebook.

**Cleaning (train only; val gets the same text and label fixes, but no rows are removed)**

| Step | Result |
|---|---|
| Apostrophes unified, combining marks composed | 777 uk, 11 ru, 8 ner-uk texts composed |
| News-site tails cut (`TCH.`, `Korrespondent.` and others), spans inside dropped | 14 362 uk texts |
| Partial hyphenated names grown to the whole word | 5 565 uk (311 PER spans dropped), 4 ru |
| Punctuation trimmed from LOC span edges | 2 152 uk, 232 ru texts |
| Rows with a span cut inside a word dropped | 1 288 uk, 338 ru |
| LOC dropped on strings that are mostly PER (uk only; ≥20 PER and ≥4× LOC) | 300 strings, 1 205 spans |
| Duplicates, conflicting labels, uk∩val, ru boilerplate cap of 1 000 | uk 1 008 657 → 1 006 019; ru 399 659 → 383 372 |
| Split names merged (`Велика Британія`, `вулиці X`) | 151 texts, 152 spans |
| Span cap: at most 1 000 rows per language whose only LOC is the same form | LOC spans 505 258 → 372 585 |

**Output**
- `train` 1 164 975 rows: 954k uk silver and 200k ru silver before removing 56 texts found in val, plus ner-uk train (10 846 in the final file). 20.8% of silver rows have a LOC.
- `val` 11 194: 10 000 uk silver + 1 194 NER-UK validation. `val_f1` is **not comparable** with runs on the old val.
- `gold` 26, `test` 477. All splits have LOC, ORG, PER columns (gold has LOC only).

**EDA findings**
- Median words per text: uk silver 13, ru silver 15, ner-uk 12, val 13, gold 30, test 36.
- Vocabulary (200k words, `min_freq=2`) covers gold LOC word occurrences: 34/41 with uk (with or without ner-uk), **31/41 after adding ru**. All gold words go 914 → 928 of 1 013 and test words 22 325 → 22 688 of 24 708. ru raises overall coverage but pushes rare Ukrainian place names out of the full vocabulary.

**LOC vs ORG/PER conflicts (read-only section):** 66 frequent LOC forms are tagged ORG or PER more often than LOC (5 198 spans, 1.4% of silver LOC): `ЄС`, `АТО`, `НАТО`, `Барселона`. Decision in the notebook: labels depend on context, so no word-level fix. A context-level check is in [[codex-loc-label-audit]].

**What it does not change:** countries stay LOC and celestial bodies are not handled, so those items of [[decision-fix-silver-labels]] are still open.

Consumer: [[notebook-11-transformer-crf]].
