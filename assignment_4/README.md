# Assignment #4: Transformer encoders for location NER

Same competition, data and metric as [assignment 3](../assignment_3/README.md); the model is now a pretrained
multilingual transformer encoder. Specification: [docs/AI301 Deep Learning - Assignment #4 - 2026.pdf](../docs/AI301%20Deep%20Learning%20-%20Assignment%20%234%20-%202026.pdf).

| Notebook | What |
|---|---|
| [`10_preprocessing_v3.ipynb`](10_preprocessing_v3.ipynb) | `dataset_v3`: cleaned uk + ru silver data and ner-uk 2.0 |
| [`11_bert_crf_multitask.ipynb`](11_bert_crf_multitask.ipynb) | Encoder + CRF (LOC) with an auxiliary ORG/PER head, Hugging Face `Trainer` |

## EDA and Metric Analysis
_To be written._

## Validation
_To be written._

## Models
_To be written. Every experiment gets a CV and a public LB score._

| Run | Encoder | CV F1 | Precision | Recall | val F1 | Public LB |
|---|---|---|---|---|---|---|

## Ensembling
_To be written._

## Conclusions
_To be written._

## Use of AI tools
_Required by the assignment: which tools were used, for what, with the prompts and responses (or transcripts)._
