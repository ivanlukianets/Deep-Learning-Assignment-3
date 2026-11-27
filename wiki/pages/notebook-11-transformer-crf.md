---
category: components
created: 2026-11-26
updated: 2026-11-26
tags: [model, notebook, transformer, assignment-4]
sources: ["[[src-assignment-4-spec]]"]
---

# Notebook 11: transformer + CRF with an auxiliary ORG/PER head

`assignment_4/11_bert_crf_multitask.ipynb` (Assignment #4). **The copy in the repo has no cell outputs, and `artifacts/` has no run folder for it, so no results are recorded here.** Whether it was run on Colab is unknown ([[open-questions]]).

**Data:** `dataset_v3/` from [[notebook-10-preprocessing-v3]]; gold and test raw.

**Model:** `xlm-roberta-base` (mBERT and mDeBERTa-v3 are noted as alternatives). First subword of each word feeds two heads:
- LOC head → self-written CRF; per-word marginals make the predictions (usable for thresholds and averaging, unlike the one-hot probabilities of [[notebook-08-fasttext-bigru-crf]]);
- ORG/PER softmax head, loss only. `loss = loc + aux_weight * aux`; on ORG/PER overlap PER wins.

This is the experiment for option 2 of [[decision-fix-silver-labels]]. The plan is two runs: `AUX_WEIGHT = 0.0` (baseline) and the current 0.3.

**Training:** Hugging Face `Trainer`, AdamW with learning rates encoder 2e-5 / head 5e-4 / CRF 1e-2, weight decay 0.01, dropout 0.1, linear schedule with 10% warmup, batch 64, `max_len` 256, up to 3 epochs, 4 evaluations per epoch, patience 4. Checkpoint by silver+NER-UK `val_f1`; gold only reported. Long val/gold/test texts are split into non-overlapping windows; train texts keep the first window.

**Outputs per run:** metrics and gradient-norm logs, loss/F1/gradient-flow plot, gold error table (`missed` / `extra` / `boundary`), `gold_probs.pkl`, `test_probs.pkl`, `submission.csv`, a row in `experiments.csv`. Optional W&B (project `dl-a4-ner`, key left empty in the notebook).

**Still missing for the assignment** ([[src-assignment-4-spec]]): runs and LB scores, other encoders, optimizer/scheduler experiments, threshold optimisation, entity-merging variants, adversarial validation if needed, ensembling.
