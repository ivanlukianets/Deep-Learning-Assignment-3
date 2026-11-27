---
category: components
created: 2026-11-25
updated: 2026-11-25
tags: [model, notebook]
sources: ["[[src-error-analysis-session-2026-11-24]]"]
---

# Notebook 08: fastText + BiGRU + CRF + case

`assignment_3/08_fasttext_bigru_crf.ipynb`. Word-level tagger (BIO over LOC only), trained on `train_v2.parquet`.

**Setup:** pretrained fastText `cc.uk.300` (cased, fine-tuned at 0.1× lr) + 5-class case embedding → 2-layer BiGRU → emissions → self-written CRF (Viterbi). AdamW lr 2e-3, batch 256, early stopping on **val** F1 (silver), patience 2. Train 600k sentences (uk 500k, ru 100k). Only `loc_markers` are used; ORG and PER spans become `O`.

**Results**

| Run | gold F1 | P | R | LB |
|---|---|---|---|---|
| `…data2-uk500k-ru100k` (first) | 0.765 | 0.633 | 0.969 | 0.598 |
| `…clean-uk500k-ru100k` (re-run) | 0.734 | 0.617 | 0.906 | not recorded |

In the re-run the best epoch by val was 0; gold F1 per epoch was 0.734 / 0.658 / 0.741 while val F1 stayed at ~0.91. Gold has 26 texts and 32 spans, so one error is about ±0.02–0.03 F1; the 0.765 vs 0.734 gap is within noise. Gold loss rises (0.070 → 0.108) while val loss is flat: the model fits the news domain, not Telegram. The train loss in the log also rises across epochs, which looks like a logging artefact *(hypothesis, not checked)*.

**Error profile of the re-run** (TP 29, FP 18, FN 3): the problem is precision. Causes by count of FP:

| Cause | FP |
|---|---|
| Station schedule post (gold text 18) | 8 |
| Countries (`Україні`, `України` ×2) | 3 |
| Signature `Київ — пряма трансляція` | 2 |
| Metonymy `поліція Києва` | 1 |
| Organisation `«Київ» 450` | 1 |
| Other (`Індустріальний міст`, `Місяць`, boundary `Бучанском районах`) | 3 |

FN: `Проспект Бандери` (sentence-initial), `Біла Церква` (in a list), boundary `Бучанском`. Estimated gold F1 without a category of FP (arithmetic from the counts, not re-run): text 18 alone removed ≈ 0.82; all the categories above ≈ 0.89.

Saved `gold_probs.pkl` are one-hot Viterbi tags, so thresholds cannot be tuned on them without re-running the model.

Why these FP appear: [[gold-annotation-convention]], [[silver-train-audit]]. What to do about it: [[decision-fix-silver-labels]].
