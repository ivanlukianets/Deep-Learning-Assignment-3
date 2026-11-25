---
category: open-questions
created: 2026-11-25
updated: 2026-11-26
tags: []
sources: ["[[src-error-analysis-session-2026-11-24]]"]
---

# Open questions

- **Is external data allowed?** The Assignment #3 `AGENTS.md` said nothing explicit about extra datasets ([[ner-uk-external-dataset]]). **More urgent now:** `dataset_v3` already includes it ([[notebook-10-preprocessing-v3]]), and the [[src-assignment-4-spec]] text says nothing about external data. Check the competition rules before submitting a model trained on it. Also check the CC-BY-NC-SA terms in the report.
- **Does an explicit ORG class help?** Is the gold-FP on `Києва` and `«Київ» 450` fixed by adding ORG as a training target ([[decision-fix-silver-labels]], option 2)? Needs an experiment.
- **How should `Місяць` be handled?** Context-based relabeling vs removing all celestial-body spans ([[silver-train-audit]]).
- **Is the gold convention for type words consistent?** `районі` kept in text 11, dropped in text 9; `вул.` + house number kept ([[gold-annotation-convention]]). A one-time check of how spans with type words are scored on the LB is missing.
- **Where do the lists of stations stop being locations?** Text 2 (list of cities) is labeled, text 18 (list of stations) is not; the rule is unclear.
- **The re-run LB score is not recorded** for `…clean-uk500k-ru100k`, and the epoch-wise gold F1 variance (0.734 / 0.658 / 0.741) is unexplained beyond sample size.
- **Is the rising train loss in the log real or a logging artefact?** ([[notebook-08-fasttext-bigru-crf]])
- **Assignment #4 metric:** the PDF does not name it ([[src-assignment-4-spec]]). Check the Kaggle page: is it the same micro-F1, with the same data and test?
- **Notebook 11 results:** was it run on Colab? If so, record `val_f1`, gold F1/P/R and LB for `AUX_WEIGHT` 0.0 and 0.3 ([[notebook-11-transformer-crf]]).
- **Codex audit:** apply it or drop it? 30 of 50 blind-check rows are still unlabeled ([[codex-loc-label-audit]]).
