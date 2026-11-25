---
category: overview
created: 2026-11-25
updated: 2026-11-26
tags: [ner, kaggle]
sources: ["[[src-error-analysis-session-2026-11-24]]"]
---

# Overview

The project now covers Assignment #4 (transformers, code deadline 2026-11-29, [[src-assignment-4-spec]]): data from [[notebook-10-preprocessing-v3]], model in [[notebook-11-transformer-crf]] with no recorded results yet. The rest of this page describes the previous stage.

AI301 Assignment #3 (recurrent networks): a Kaggle in-class competition on **location NER in Ukrainian Telegram posts**. For each post the model outputs the location strings exactly as they appear in the text. The metric is micro-F1 over sets of normalized strings (see [[gold-annotation-convention]]). Team: Ivan Lukianets, Taras Baraniuk. Current rules are in `AGENTS.md` (rewritten for #4 on 2026-11-26), the running report in `README.md`.

**Assignment #3 hard constraints** ("recurrent only" does not apply to #4) that shaped these decisions (from the #3 version of `AGENTS.md`): recurrent models only; PyTorch only; ensembling by averaging; never train on `labeling_sample`; train labels may be fixed but only reproducibly in code; **predictions must come from the model, never from hand-written rules or blocklists built on test**. See [[decision-fix-silver-labels]].

**Data** (local, git-ignored): `train_v2.parquet` (cleaned silver train + 10k val), `labeling_sample.csv` (26 gold posts, the CV), `test.csv` (477 posts). The train is silver (automatic) news sentences; gold and test are Telegram posts, hence a strong domain shift. Details in [[silver-train-audit]].

**Current best** ([[notebook-08-fasttext-bigru-crf]]): fastText + 2-layer BiGRU + CRF + case feature, gold F1 0.765 / public LB 0.598 (first run); the re-run on cleaned data gave gold F1 0.734.

**Where the errors are**: precision, not recall. Most false positives come from places the gold convention does not label (countries, metonymy, station lists, signatures). See [[gold-annotation-convention]] and [[silver-train-audit]].

The #3 deadlines (code 2026-11-12, defense 2026-11-19) have passed; its final status is not recorded here. *(open: [[open-questions]])*
