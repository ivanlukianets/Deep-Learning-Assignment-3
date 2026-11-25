---
category: decisions
created: 2026-11-25
updated: 2026-11-26
tags: [train, labels, proposal]
sources: ["[[src-error-analysis-session-2026-11-24]]"]
---

# Decision: fix the error types through the training data, not post-processing

**Status (2026-11-26): partly implemented, no results yet.** [[notebook-10-preprocessing-v3]] adds general label cleanup (not one of options 1 and 3: countries and celestial bodies are unchanged). Option 2 is coded in [[notebook-11-transformer-crf]] as an auxiliary ORG/PER head, not yet evaluated. Option 5: NER-UK is used as training data rather than as an auditor; a separate LLM check is in [[codex-loc-label-audit]].

**Context.** The gold errors of [[notebook-08-fasttext-bigru-crf]] are mostly FP on things the gold convention does not label ([[gold-annotation-convention]]), and [[silver-train-audit]] shows the silver train teaches those very labels. `AGENTS.md` forbids rule-based post-processing derived from test: **no signature-line filter, no hand-made country/organisation/station blocklists, no "previous word is X" rules**. Fixes must go through the model: training targets, features, embeddings, thresholds tuned on CV, or the BIO decoding and merging logic. Train labels may be fixed if the fix is reproducible in code.

> Note: an early suggestion in the session of a post-filter for countries and signatures conflicts with this and is withdrawn.

**Options, in order of likely value**
1. **Relabel countries in train** (country spans → `O`) in a reproducible step, retrain, compare gold P/R. It is a change of training targets, not a test rule. Expected effect: removes ~3 FP of 18 on gold *(hypothesis)*.
2. **Use ORG from `org_markers` as an explicit class** (multi-task tagger LOC/ORG/PER/O, only LOC used at inference). Targets the metonymy FP (`поліція Києва`, `«Київ» 450`). Effect not demonstrated; ORG negatives already exist implicitly as `O` ([[silver-train-audit]]).
3. **Remove celestial-body LOC labels** (`Місяць`, `Земля`, `Сонце`) from train. Care: `Місяць` also means "month". Prefer a context-based rule or removing the span only in astronomical sentences.
4. **Add Telegram-style negatives** (station schedules, signatures, lists). They are rare in train; making them from test texts is not allowed, so they would have to be produced from train or other allowed data. *(open)*
5. **Audit silver with a model trained on NER-UK** ([[ner-uk-external-dataset]]), pending the external-data answer in [[open-questions]].

**Evaluation caveat.** Gold has 26 texts; one post (text 18) holds 8 of 18 FP. Report P/R with and without it, and do not pick epochs or fixes on gold F1 alone (checkpoint selection uses silver val on purpose).
