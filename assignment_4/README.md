# Assignment #4: Transformer encoders for location NER

Same competition, data and metric as [assignment 3](../assignment_3/README.md); the model is now a pretrained
multilingual transformer encoder. Specification: [docs/AI301 Deep Learning - Assignment #4 - 2026.pdf](../docs/AI301%20Deep%20Learning%20-%20Assignment%20%234%20-%202026.pdf).

**Result: 2nd place on the private leaderboard (0.74000; public 0.71333).** The final submission averages the per-word
probabilities of seven fine-tuned encoders (mDeBERTa-v3, XLM-RoBERTa-large, XLM-R-large-NER, a Ukrainian
RoBERTa-large) trained mostly on Telegram posts we scraped and labeled with an LLM in the host's convention.

| Notebook | Author | What |
|---|---|---|
| [`10_preprocessing_v3.ipynb`](10_preprocessing_v3.ipynb) | Taras | `dataset_v3`: cleaned uk + ru silver data and ner-uk 2.0 |
| [`11_bert_crf_multitask.ipynb`](11_bert_crf_multitask.ipynb) | Taras | Encoder + CRF (LOC) with an auxiliary ORG/PER head, Hugging Face `Trainer` |
| [`13_optimization.ipynb`](13_optimization.ipynb) | Mykola | Optimizers, schedulers, learning rates, LLRD, label smoothing; curves and gradient flow |
| [`19_telegram_finetune.ipynb`](19_telegram_finetune.ipynb) | Ivan | Fine-tuning of every encoder on the labeled Telegram posts (`Trainer` + W&B) |
| [`20_ensemble.ipynb`](20_ensemble.ipynb) | Ivan | Probability averaging, threshold and entity filter, context filters, **the final submission** (section 7) |
| [`21_adversarial_validation.ipynb`](21_adversarial_validation.ipynb) | Ivan | How test-like each validation set is (TF-IDF and the encoder of the main model) |
| [`labeling_guideline.md`](labeling_guideline.md), [`_v2`](labeling_guideline_v2.md) | Ivan | The labeling convention given to the LLM labelers |

Contents: [1. Taras](#1-taras-dataset_v3-and-the-encoder--crf-model) ·
[2. Mykola](#2-mykola-optimizers-schedulers-and-health-checks) ·
[3. Our path through the competition](#3-our-path-through-the-competition) ·
[4. All submissions](#4-all-submissions) · [5. All fine-tuning runs](#5-all-fine-tuning-runs) ·
[6. Use of AI tools](#6-use-of-ai-tools)

## 1. Taras: dataset_v3 and the encoder + CRF model

**`dataset_v3` (notebook 10).** Rebuilt from the raw files: the host's silver data (`uk_geo_dataset.csv`, 1.01M
sentences; a 5% sample of `ru_geo_dataset.csv`, 400k) and the human-annotated **ner-uk 2.0** corpus. Cleaning fixes the
errors of the automatic silver labels: unified apostrophes and composed letters, news-site menu tails cut off
(`… - Гламур - TCH`), spans grown to whole hyphenated names (`[Івано]-[Франківську]`), punctuation trimmed from span
edges, rows with spans that start inside a word dropped, `LOC` removed from strings that are mostly people
(`Зеленського`), duplicates and conflicting copies dropped, the `Об этом сообщает …` boilerplate capped, split names
merged (`Велика Британія`), and at most `CAP` rows per language whose only location is the same frequent form
(`України`, `США`). Result: 1,164,975 train rows (silver + 10,846 ner-uk), 11,194 val rows, gold and test unchanged.
His [wiki](../wiki/) documents the gold convention ([gold-annotation-convention](../wiki/pages/gold-annotation-convention.md))
and the silver audit that this cleaning is based on.

**Encoder + CRF with an auxiliary head (notebook 11).** `xlm-roberta-base`; the first subword of each word feeds a
**CRF over LOC tags** (the only head that predicts; per-word marginals from forward-backward, so it can be thresholded
and averaged) and an **auxiliary ORG/PER softmax head** (loss only, weight 0.3) that teaches the encoder that
`поліція Києва` is an organisation. AdamW with three learning rates (encoder < heads < CRF), the HF `Trainer`, per-layer
gradient norms before clipping. Trained on 200k uk + 50k ru silver rows, ner-uk and the first 1,662 labeled Telegram
posts repeated 10 times: **gold F1 0.831** (P 0.711, R 1.000), Telegram holdout 0.917, **public LB 0.64634** (A3's best:
0.602). It was the first transformer submission and set up the shared code (tokenizer with character offsets,
`hard_processing` copied verbatim, run folders with `report.json`, W&B) that notebooks 13, 19 and 20 reuse.

## 2. Mykola: optimizers, schedulers and health checks

Notebook 13 changes **one factor at a time** around a fixed baseline: mDeBERTa-v3-base, the 6,743 Telegram posts with
guideline-v2 labels, no silver data, 2 epochs, AdamW, linear decay after warm-up, lr 3e-5. Each run is evaluated twice
per epoch on the 300-post Telegram holdout (picks the checkpoint) and on gold, logs the gradient norm of every layer
before clipping, and saves per-word probabilities so it can join an ensemble.

| Experiment | Holdout F1 | P | R | Gold F1 | Best epoch |
|---|---|---|---|---|---|
| Adafactor | **0.926** | 0.905 | 0.949 | 0.873 | 2.0 |
| lr 1e-5 | 0.923 | 0.883 | 0.968 | 0.877 | 1.5 |
| layer-wise lr decay 0.85 | 0.922 | 0.884 | 0.964 | 0.877 | 1.5 |
| Adam (no decoupled weight decay) | 0.921 | 0.880 | 0.966 | 0.853 | 1.5 |
| label smoothing 0.1 | 0.921 | 0.888 | 0.957 | 0.877 | 1.5 |
| **baseline** (AdamW, linear, 3e-5) | 0.918 | 0.875 | 0.966 | 0.865 | 1.5 |
| cosine schedule | 0.918 | 0.894 | 0.943 | 0.861 | 1.5 |
| + 20k silver sentences | 0.918 | 0.890 | 0.947 | 0.861 | 1.5 |
| polynomial schedule | 0.912 | 0.883 | 0.943 | 0.873 | — |
| lr 6e-5 | 0.912 | 0.890 | 0.936 | 0.870 | — |
| XLM-R-large (final candidate) | 0.907 | 0.863 | 0.955 | 0.901 | — |
| constant schedule (warm-up only) | 0.903 | 0.836 | 0.981 | 0.842 | — |
| SGD with momentum | 0.865 | 0.790 | 0.955 | 0.810 | — |

**Findings.** Everything AdamW-like (AdamW, Adam, Adafactor, LLRD, label smoothing, lr 1e-5–3e-5) lands within ~0.01 of
the baseline, which is about the run-to-run noise on 300 posts; so the later notebooks keep AdamW with linear decay and
warm-up. Two choices are clearly worse: **SGD** (−0.05; its best holdout F1 comes after half an epoch and then falls)
and a **constant learning rate** (recall 0.98 but precision 0.84). Silver data doubles the training time for no gain
on Telegram posts. Most runs peak at epoch 1.5 of 2, as in assignment 3.

**Health checks** (plots at the end of the notebook). Training loss falls from ~1 to ~0.01 within the first quarter of
an epoch for every AdamW-like run; SGD plateaus at ~0.03 (it underfits), label smoothing at ~0.3 (smoothed targets put
a floor under the loss, which is expected). Per-layer gradient norms before clipping: the freshly initialised head gets
the largest gradient at the start (~10), every encoder layer keeps receiving 10^-1.5–10^-0.5 during training, the upper
layers more than the lower ones and the embeddings least; no layer vanishes or explodes.

## 3. Our path through the competition

### 3.1 The metric and what it rewards
Micro F1 over **sets** of normalized strings per post (`hard_processing`: lowercase, no punctuation, digits or
single letters). Consequences we used: the exact inflected form counts (`Києві` ≠ `Київ`), a wrong boundary costs a
false positive **and** a false negative, a string repeated in a post counts once, and a post without locations scores
1 only if nothing is predicted. One derived rule guided every post-processing decision: adding a string with
probability `p` of being right raises F1 exactly when **`p > F1 / 2`** (from `F1 = 2TP / (P + G)`), so at F1 ≈ 0.71 an
extra string must be right more than ~35% of the time to help. Complementary metrics (precision, recall, partial-match
F1, F1 on posts with locations, false-positive rate on posts without) are reported for every run; the analysis of
edge cases and an alternative metric is in assignment 3 (notebook 01).

New for transformers: words are cut into windows of 150 words, which stay under 512 subwords for Ukrainian
(XLM-R: about 1.7 subwords per Ukrainian word; EuroBERT's vocabulary gives 2.7, one reason it was skipped); long posts
are split into several windows, never truncated. A word's tag is predicted on its first subword.

### 3.2 Why the silver data was not enough
The training data from the host is news sentences with **automatic** labels; the test is 477 Kyiv **Telegram posts**
labeled by the host in a stricter convention (only 26 labeled examples, `labeling_sample.csv`, which we call gold). The
best assignment-3 model scored 0.60 on the LB, Taras's encoder + CRF on silver data probably 0.612 (that submission
was not logged), and 0.646 once the first Telegram posts were added. The gap is the domain and
the convention, not the model: so most of our effort went into **training data that looks like test**.

### 3.3 Telegram data: scraping and LLM labeling
- **Scraping.** Public preview pages (`t.me/s/<channel>`) of Kyiv and Kyiv-region news channels; posts without text are
  skipped. Every post that duplicates or nearly duplicates a **test or gold** post (half or more of the shorter text's
  word 3-grams shared) is removed before anything is saved or labeled. Test posts are never labeled or put into a prompt
  (manual labeling of test is forbidden). About 222k posts were scraped in total.
- **Labeling.** An LLM labels the posts following [`labeling_guideline.md`](labeling_guideline.md), later
  [`labeling_guideline_v2.md`](labeling_guideline_v2.md) (team decisions on countries, stations, landmarks, drone logs,
  communities, shops). Each labeler first labeled the 26 gold posts **blind** (guideline v2: F1 1.000 — optimistic,
  since the guideline was written from gold). Answers are checked by a script: every string must be an exact substring
  of its post; each string becomes spans at every whole-word occurrence; a leading settlement word (`селі Мила` →
  `Мила`) is removed, as in gold.
- **Choosing test-like posts.** Adversarial validation (below) showed our first posts were easy to tell from test
  (2025–26 posts about drones and outages vs test from August–September 2023). From round 5 on, posts were scraped from
  the test period and the test-source channels, and kept only if a TF-IDF + logistic-regression classifier cannot tell
  them from test: posts are ranked by out-of-fold P(test), and the cut is the lowest at which **every random batch of
  477 posts** (the test size) scores ROC AUC ≤ 0.70 against test with a fresh classifier.

| Labels | Posts (train / holdout) | What changed | Labeler |
|---|---|---|---|
| v1 | 6,743 / 300 | first rounds; 2,000 posts balanced over channels, 300 kept as a holdout | Claude (first 1,962), Claude Haiku |
| v2 | 6,743 / 300 | the same posts relabeled with guideline v2 | Claude Haiku (train), Claude (holdout) |
| v3 | 10,657 / 300 | + 3,914 posts of rounds 3–4, 7% Russian as in test | Claude |
| v5 | 16,365 / 300 + 489 | + round 5: Aug–Sep 2023 posts; the 500 most test-like became **holdout_2023** | a friend's AI agents |
| v6 | 16,717 / 300 + 498 | round 5 relabeled (the v5 labeler marked `Україна` in 35% of mentions, venues twice as often) | Claude Haiku subagents |
| v7 | 32,939 / 300 + 498 | + 16,222 of the 49,984 posts of rounds 7–12 that passed the adversarial cut (mean batch AUC 0.587) | Claude Haiku subagents |

The v5 lesson is in the table of runs: its labeler's convention drifted (more countries and venues), holdout_2023 had
the same labeler, so holdout F1 **rose** while the LB **fell** to 0.640. Relabeling the same posts with the v2 prompt
(v6) fixed it.

### 3.4 Validation: gold, two holdouts, adversarial validation
- **Gold (26 posts)** is the competition's own labels, so it is our "CV" in every table; but it is tiny (one string ≈
  0.01–0.02 F1) and partly contaminated: the labeling guideline was written from it.
- **Telegram holdout (300 posts, 2025–26)**, then **holdout_2023 (498 Aug–Sep 2023 posts)**, labeled in the same
  convention as training and never trained on. The holdout picks the checkpoint (best epoch at the submission
  decoding); gold is reported. All approaches use the same splits.

Adversarial validation (notebook 21): a classifier tells test posts from one of our sets; out-of-fold ROC AUC, 5 folds.

| Set | TF-IDF char 2–5-grams | Encoder of the main model (XLM-R-large, frozen) |
|---|---|---|
| gold (26, host) | 0.589 | 0.538 |
| old holdout (300, 2025–26) | 0.951 | 0.921 |
| holdout_2023 (489, most test-like) | **0.666** | **0.728** |
| train, rounds 1–4 (500 random) | 0.957 | 0.913 |
| train, round 5 (500 random, Aug–Sep 2023) | 0.946 | 0.895 |

Gold is like test; the old holdout and early training posts are not, and the period alone is not enough (random
Aug–Sep 2023 posts: 0.95). holdout_2023 is much closer, and the encoder, which played no part in choosing it, confirms
that independently. So holdout_2023 picks checkpoints from v5 on.

**How far the holdout follows the LB.** Over 15 submissions on the 300-post holdout, Spearman correlation with the
public LB was only +0.45 for F1, **+0.60 for precision, −0.70 for recall** and −0.58 for the number of predicted test
strings: the host labels fewer strings than our LLM labelers, so precision matters more. The main caveat of the whole
pipeline: our holdouts measure agreement with **our** labels (holdout F1 ≈ 0.93 vs public 0.71), so every
convention question (countries, venues, stations) could only be settled on the LB, with as few probes as possible. The
public→private change of the final submission (0.713 → 0.740) shows the choice was not overfitted to the public part.

### 3.5 Encoders and training
All runs use the HF `Trainer` and log to W&B. Encoders that support Ukrainian and Russian:

| Encoder | Notes |
|---|---|
| `microsoft/mdeberta-v3-base` | best single model on the LB (0.67286 with v1 labels, 0.68350 with v7) |
| `xlm-roberta-large` | best on the holdout with v2 labels; also run with a second seed |
| `Davlan/xlm-roberta-large-ner-hrl` | XLM-R-large already fine-tuned for NER in 10 languages |
| `benjamin/roberta-large-wechsel-ukrainian` | Ukrainian RoBERTa-large (WECHSEL transfer): another tokenizer |
| `EvanD/xlm-roberta-base-ukrainian-ner-ukrner`, `youscan/ukr-roberta-base`, `bert-base-multilingual-cased`, `xlm-roberta-base` | smaller encoders: weaker on gold and holdout |

Skipped after checking: RemBERT (too heavy for a T4), EuroBERT (no Ukrainian in its vocabulary), LiBERTa-large (no
fast tokenizer, so subwords cannot be mapped to words), multilingual-e5 (retrained for sentence embeddings).

Setup (notebook 19): a linear token-classification head (O, B-LOC, I-LOC), AdamW, linear decay after a 10% warm-up,
gradient clipping at 1.0, fp16, batch 8 (so XLM-R-large fits a T4), lr 1e-5 for large and 3e-5 for base models,
seed 42 (43 for a second seed). Every run saves per-word probabilities `[n_words, 3]` for gold, the holdout and test,
so thresholds and ensembles never need retraining. With more data, the best epoch moved later (notebook 13: epoch 1.5
of 2; mDeBERTa on v7: epoch 3 of 3). Section 5 lists every run.

### 3.6 Decoding: threshold and entity filter
Argmax over (O, B, I) predicts too many strings. Two parameters: a word is a location if **`P(B) + P(I) ≥ t`**, and a
decoded entity is kept only if the **mean `P(location)` of its words ≥ `e`**. On the v1 pair the LB chose `t = 0.6,
e = 0.8` (argmax 0.67069, t0.2 0.66565, **t0.6 e0.8 0.68789**, t0.7 e0.85 0.68057), and it stayed fixed afterwards;
the holdout preferred lower thresholds (t0.45 e0.7), which lost on the LB (0.67642). On the final ensemble both a looser
(t0.55 e0.75: 0.69983) and a stricter cut (t0.65 e0.85: 0.70288) lost: the strings just below the cut were nearly all
wrong, those just above it mostly right. Context filters (drop locations that only occur in a list of stops, a channel
signature or a messenger name) helped gold but not the LB (0.68269 vs 0.68789), so they were not used.

### 3.7 Ensembling
Ensembling, not stacking: the per-word probabilities of several runs are **averaged** (fixed weights), then decoded.
Set union and intersection of two models' strings lost to averaging with the tuned decoding (0.66184 and 0.67520 vs
0.68789). Equal-weight
subsets were compared on the holdout; adding the v2 runs to the v1 pair did not help the LB (0.68483).

The final submission ([notebook 20, section 7](20_ensemble.ipynb)):
1. **average seven runs:** the v1 pair (XLM-R-large + mDeBERTa, v1 labels + 20k silver sentences), the Kaggle mDeBERTa
   on v6 labels with the test-like posts three times (weight 0.5) and the four v7 runs (mDeBERTa, XLM-R-large,
   XLM-R-large-NER, WECHSEL RoBERTa-large);
2. decode with **t0.6 e0.8** → public 0.70508;
3. **add the country names predicted by the silver-trained ensembles** (v1 pair + Kaggle v6, then the v1 pair) →
   0.71140 → **0.71333**.

Why step 3: the v7 labels mark `Україна` in only 13% of its mentions (gold never labels it either), so the v7 runs drop
country names, while the host's labels contain them: removing 46 country strings from a submission cost 0.021, and the
host's silver data labels `Україна` 74% of the time and `Росія`, `Польща` 93%. Country names from **models** were right
often enough (about 60%, above the 35% break-even); adding **every** country mention by a rule was not (all countries
0.70458, foreign countries only 0.70529).

**Final picks:** the final submission (public 0.71333) and the same ensemble without the second country step (public
0.71140); the better of the two scored **0.74000 on the private LB, 2nd place**.

### 3.8 What did not work
- **Training on the cleaned silver data** (notebook 11, A3 models): 0.61–0.65; the domain gap dominates.
- **Round 5 labels from another labeler** (v5): a drifted convention, LB 0.640 while the holdout rose.
- **Training only on the adversarially selected posts** (2,444 posts of v6): 0.66101; too little data. Keeping all
  posts and repeating the selected ones worked better (part of the 0.69508 ensemble).
- **Holdout-tuned thresholds** (t0.45 e0.7) and **holdout-chosen subsets**: better holdout, worse LB.
- **Rules on top of the models:** context filters, all country mentions, foreign countries.
- **More, weaker models in the average:** the five v2 runs at weight 0.5 (0.70389).
- **Smaller encoders** (mBERT, XLM-R-base, Ukrainian RoBERTa-base): 0.02–0.05 lower on gold and holdout.

### 3.9 Conclusions
1. **Data beats architecture here.** The CRF and auxiliary head of notebook 11 could not close the domain gap with
   silver data (0.612–0.646); a plain linear head on test-like Telegram posts did (mDeBERTa on v7 alone: 0.684).
2. **Validation must look like test.** Adversarial validation found that our first holdout did not (AUC 0.95) and built
   one that does (0.67), and it chose the training posts of the last rounds.
3. **The labeling convention is part of the model.** The biggest single LB moves came from convention questions
   (countries, a drifted labeler), which offline metrics cannot see because they share our labels.
4. **Diverse encoders average well:** four v7 runs with different tokenizers plus the silver-trained pair beat the best
   single model by about 0.03 (0.71333 vs 0.68350).

## 4. All submissions

Holdout: `H300` = the 300 Telegram posts of 2025–26 with v2 labels (v1 labels for notebook 11); `H2023` = holdout_2023,
498 Aug–Sep 2023 posts with v7 labels (v5 labels for the v5 run). Ensembles that include the v1 pair have no H2023
score (its probabilities were never computed on those posts). "Rule" rows change only the test predictions, so their
gold score is that of the file they extend. Bold: the two final picks.

| # | Date | Submission | Decoding | Holdout F1 (P / R) | Gold F1 (P / R) | Test strings | Public LB |
|---|---|---|---|---|---|---|---|
| 1 | 26 Nov | Notebook 11, XLM-R-base + CRF, 400k uk + 100k ru silver (probably; not logged) | CRF | — | 0.750 (0.625 / 0.938) | — | 0.61212 |
| 2 | 27 Nov | Notebook 11, XLM-R-base + CRF + ORG/PER head, 250k silver + Telegram ×10 | CRF | H300 0.917 | 0.831 (0.711 / 1.000) | — | 0.64634 |
| 3 | 27 Nov | mDeBERTa, v1 labels + 20k silver | argmax | H300 0.891 (0.856 / 0.930) | 0.889 (0.800 / 1.000) | 686 | 0.67286 |
| 4 | 27 Nov | XLM-R-large, v1 labels + 20k silver (submitted twice) | argmax | H300 0.889 (0.827 / 0.960) | 0.865 (0.762 / 1.000) | 727 | 0.66369 |
| 5 | 27 Nov | Intersection of 3 and 4 | sets | H300 0.895 (0.871 / 0.921) | 0.901 (0.821 / 1.000) | 645 | 0.67520 |
| 6 | 27 Nov | Union of 3 and 4 | sets | H300 0.885 (0.814 / 0.970) | 0.853 (0.744 / 1.000) | 768 | 0.66184 |
| 7 | 27 Nov | Average of 3 and 4 (the v1 pair) | argmax | H300 0.898 (0.842 / 0.960) | 0.901 (0.821 / 1.000) | 705 | 0.67069 |
| 8 | 27 Nov | v1 pair | t0.2 | H300 0.883 (0.805 / 0.977) | 0.831 (0.711 / 1.000) | 775 | 0.66565 |
| 9 | 27 Nov | v1 pair | t0.6 e0.8 | H300 0.893 (0.881 / 0.905) | 0.901 (0.821 / 1.000) | 642 | 0.68789 |
| 10 | 27 Nov | v1 pair | t0.7 e0.85 | H300 0.890 (0.886 / 0.894) | 0.901 (0.821 / 1.000) | 631 | 0.68057 |
| 11 | 28 Nov | Average of five v2 runs | t0.6 e0.8 | H300 0.917 (0.951 / 0.885) | 0.912 (0.861 / 0.969) | 560 | 0.68620 |
| 12 | 28 Nov | Best 3 on the holdout (XLM-R-large s43, XLM-R-NER v2, XLM-R-large v1) | t0.45 e0.7 | H300 0.931 (0.927 / 0.936) | 0.928 (0.865 / 1.000) | 611 | 0.67642 |
| 13 | 28 Nov | Average of all 7 (v1 pair + five v2) | t0.6 e0.8 | H300 0.921 (0.952 / 0.892) | 0.912 (0.861 / 0.969) | 570 | 0.68483 |
| 14 | 28 Nov | Probe: #9 without country names | t0.6 e0.8 | H300 0.883 (0.897 / 0.870) | 0.914 (0.842 / 1.000) | 596 | 0.66666 |
| 15 | 28 Nov | XLM-R-large, v3 labels, Telegram only | argmax | H300 0.920 (0.892 / 0.951) | 0.901 (0.821 / 1.000) | 624 | 0.66558 |
| 16 | 28 Nov | #9 + stops filter | t0.6 e0.8 | H300 0.890 (0.880 / 0.900) | 0.939 (0.912 / 0.969) | 634 | 0.68269 |
| 17 | 28 Nov | Best 4 on the holdout + filter | t0.6 e0.8 | H300 0.926 (0.952 / 0.902) | 0.969 (0.969 / 0.969) | 555 | 0.67697 |
| 18 | 28 Nov | XLM-R-large, v5 labels, 5 epochs | t0.6 e0.8 | H2023 (v5 labels) 0.926 | 0.901 | — | 0.64036 |
| 19 | 28 Nov | mDeBERTa (Kaggle), only the 2,444 test-like v6 posts, 8 epochs | t0.6 e0.8 | H2023 0.906 | 0.836 (0.800 / 0.875) | — | 0.66101 |
| 20 | 28 Nov | v1 pair + Kaggle mDeBERTa (all v6 posts, test-like ×3) at weight 0.5 | t0.6 e0.8 | — | 0.914 (0.842 / 1.000) | 610 | 0.69508 |
| 21 | 29 Nov | mDeBERTa, v7 labels | t0.6 e0.8 | H2023 0.925 (0.929 / 0.921) | 0.941 (0.889 / 1.000) | 583 | 0.68350 |
| 22 | 29 Nov | #20 + mDeBERTa v7 | t0.6 e0.8 | — | 0.928 (0.865 / 1.000) | 579 | 0.69491 |
| **23** | 29 Nov | **#20 + four v7 runs, + countries of #20** | t0.6 e0.8 | — | 0.928 (0.865 / 1.000) | 590 | **0.71140** |
| 24 | 29 Nov | Rule: #23 + every country mention outside organisation names (+92) | t0.6 e0.8 | — | 0.928 | 682 | 0.70458 |
| 25 | 29 Nov | Rule: #23 + foreign-country mentions (+26) | t0.6 e0.8 | — | 0.928 | 616 | 0.70529 |
| 26 | 29 Nov | #23 + the five v2 runs at weight 0.5 (12 runs) | t0.6 e0.8 | — | 0.912 (0.861 / 0.969) | 583 | 0.70389 |
| 27 | 29 Nov | #23 without the countries step (seven runs only) | t0.6 e0.8 | — | 0.928 (0.865 / 1.000) | 576 | 0.70508 |
| 28 | 29 Nov | #23, looser decoding | t0.55 e0.75 | — | 0.928 (0.865 / 1.000) | 602 | 0.69983 |
| 29 | 29 Nov | #23, stricter decoding | t0.65 e0.85 | — | 0.928 (0.865 / 1.000) | 580 | 0.70288 |
| **30** | 29 Nov | **#23 + countries of the v1 pair — final** | t0.6 e0.8 | — | 0.914 (0.842 / 1.000) | 600 | **0.71333** |

The four v7 runs alone (not submitted) score H2023 **0.933** (P 0.937, R 0.928) and gold 0.928, with 589 test strings.

## 5. All fine-tuning runs

CV = gold F1; holdout as in section 4. Decoding: argmax for v1–v5, t0.6 e0.8 for v6–v7 (the submitted file).
Runs of notebook 13 are in section 2.

| Labels / data | Encoder | Epochs | Holdout F1 | Gold F1 | Public LB (alone) |
|---|---|---|---|---|---|
| silver 400k uk + 100k ru (nb 11) | XLM-R-base + CRF + aux | 2 | — (val 0.931) | 0.750 | 0.61212 (probably) |
| silver 250k + Telegram ×10 (nb 11) | XLM-R-base + CRF + aux | 2 | H300 0.917 | 0.831 | 0.64634 |
| v1 + 20k silver, Telegram ×3 | XLM-R-large | 4 | H300 0.889 | 0.865 | 0.66369 |
| v1 + 20k silver, Telegram ×3 | mDeBERTa-v3-base | 4 | H300 0.891 | 0.889 | 0.67286 |
| v2 + 20k silver, Telegram ×2 | XLM-R-large (seed 42 / 43) | 2 | H300 0.913 / 0.918 | 0.889 / 0.914 | — |
| v2 + 20k silver, Telegram ×2 | XLM-R-large-NER (Davlan) | 2 | H300 0.910 | 0.886 | — |
| v2 + 20k silver, Telegram ×2 | WECHSEL RoBERTa-large uk | 2 | H300 0.911 | 0.886 | — |
| v2 + 20k silver, Telegram ×2 | XLM-R-base uk NER (EvanD) | 2 | H300 0.910 | 0.865 | — |
| v2 + 20k silver, Telegram ×2 | ukr-roberta-base | 2 | H300 0.884 | 0.822 | — |
| v2 + 20k silver, Telegram ×2 | mBERT cased | 2 | H300 0.895 | 0.877 | — |
| v3, Telegram only, ×2 | XLM-R-large | 2 | H300 0.920 | 0.901 | 0.66558 |
| v5 (drifted round 5) | XLM-R-large (seed 42 / 43) | 5 | H2023-v5 0.924 / 0.929 | 0.901 / 0.914 | 0.64036 (s42) |
| v5 | mDeBERTa-v3-base | 5 | H2023-v5 0.925 | 0.889 | — |
| v5 | WECHSEL RoBERTa-large uk | 5 | H2023-v5 0.936 | 0.889 | — |
| v6, 2,444 test-like posts only (Kaggle) | mDeBERTa-v3-base | 8 | H2023 0.906 | 0.836 | 0.66101 |
| v6, all + test-like ×3 (Kaggle) | mDeBERTa-v3-base | 3 | H2023 0.904 | 0.882 | — |
| v7 | mDeBERTa-v3-base | 3 | H2023 0.925 | 0.941 | 0.68350 |
| v7 | XLM-R-large | 3 | H2023 0.932 | 0.928 | — |
| v7 | WECHSEL RoBERTa-large uk | 3 | H2023 0.930 | 0.939 | — |
| v7 | XLM-R-large-NER (Davlan) | 3 | H2023 0.934 | 0.912 | — |

## 6. Use of AI tools

As the assignment requires, all AI use is listed here; every team member can explain the code of their notebooks.

- **Claude Code (Claude Opus), in this repository, by Ivan:** planning, writing and debugging notebooks 19–21 and the
  data-collection code, the analysis of results (holdout vs LB correlation, the break-even rule, the country probe),
  choosing submissions, and drafting this report. The session transcripts are kept by Claude Code
  (`~/.claude/projects/`) and are available on request at the defense.
- **LLM labelers (training data):** Claude (default model) and Claude Haiku, through chats and subagents, for every
  label version; Gemini and ChatGPT for part of rounds 3–4; a friend's AI agents for round 5 (later relabeled). The
  prompt is an instruction line, the guideline ([v1](labeling_guideline.md), [v2](labeling_guideline_v2.md)) and the
  posts as `<post id="N">…</post>`; the answer is one JSON line per post, `{"id": N, "locations": [...]}`. Prompt and
  answer files are kept in the shared Drive folder (`data/labeling/`, not committed: they contain scraped texts).
  Test posts and gold answers were never put into a prompt.
- **What AI did not do:** label test data, choose the final submissions without the team, or replace our own
  understanding of the code.
