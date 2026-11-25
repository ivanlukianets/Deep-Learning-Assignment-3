---
category: domain-concepts
created: 2026-11-25
updated: 2026-11-26
tags: [external-data, ner-uk]
sources: ["[[src-error-analysis-session-2026-11-24]]"]
---

# NER-UK 2.0 (external dataset)

`Goader/ner-uk-2.0` on Hugging Face, a re-publication of lang-uk NER-UK 2.0. Downloaded locally to `data/external/ner-uk-2.0/` (5 MB, git-ignored). CC-BY-NC-SA 4.0, not gated.

**Content:** train 10 980 / validation 1 206 / test 5 593 sentences (+ a `dev` file without metadata), tokens with 27 BIO tags (LOC, ORG, PERS, DATE, …), sources `bruk` and `ng` (news). ~17 tokens per sentence, 8–10% of sentences contain a LOC; train has 1 549 LOC spans (972 unique). No emoji, line breaks, signatures. Human-annotated.

**Why it is useful:** a human-labelled reference to audit the automatic silver labels ([[silver-train-audit]]). The audit shows NER-UK treats `Місяць`/`Сонце` as non-locations and tags `Києва`/`України` as ORG about half of the time (metonymy, parts of organisation names), unlike silver.

**What it cannot fix:** the country convention. NER-UK labels standalone countries as LOC (`Україні` 92% LOC), the gold does not. NER-UK has its own annotation conventions; it is a more trusted reference than silver, not the competition's truth.

**Possible use (not done):** train a small recurrent LOC/ORG/PER/O tagger on NER-UK, run it over silver, and review the disagreements as candidates for relabeling in [[decision-fix-silver-labels]].

> ⚠️ Conflicts: [[notebook-10-preprocessing-v3]] (2026-11-26) puts NER-UK train into `dataset_v3` train and NER-UK validation into val, and [[notebook-11-transformer-crf]] is written to train on it. The text below said nothing is trained on it.

**Status:** included in `dataset_v3`; no training results recorded. Whether external data is allowed is **not settled**, see [[open-questions]]. The #3 `AGENTS.md` did not explicitly address external datasets.
