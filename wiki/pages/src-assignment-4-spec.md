---
category: sources
created: 2026-11-26
updated: 2026-11-26
tags: [assignment-4]
sources: []
---

# Source: Assignment #4 spec (Transformers)

`AI301 Deep Learning - Assignment #4 - 2026.pdf` in the repo root. Available 2026-11-18, **code deadline 2026-11-29**, defense by 2026-12-08. 15 points (code and quality 6, practical question 4, theory 5). Teams of up to 3.

- **Task:** a dedicated Kaggle in-class competition. The task section requires a transformer-encoder NER solution.
- **Metric:** the PDF **does not name it**. It asks to analyse "the proposed target metric", suggest complementary metrics and propose an alternative. [[notebook-11-transformer-crf]] reuses the Assignment #3 micro-F1 over string sets ([[gold-annotation-convention]]); not verified against the Assignment #4 competition page.
- **Required:** EDA and metric analysis; validation design with the same splits across approaches; Hugging Face `transformers` + W&B (preferred over Lightning); several multilingual encoders that support Ukrainian; optimizer/scheduler experiments; threshold optimisation and entity merging; curves and gradient flow; ensembling by averaging, not stacking (maybe with the Lab 3 recurrent models); report with CV **and** LB for every experiment, failed ones included.
- **Banned:** Keras, TensorFlow, Chainer.
- **AI policy:** partial help only; disclose all use with prompts and responses; authors must be able to explain the code.
- The extracted PDF text says nothing about external data.
