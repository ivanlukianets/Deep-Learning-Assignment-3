# Index

## Overview
- [[overview]] — current stage (A4), plus the A3 competition, constraints, best result and errors.

## Architecture
*(empty)*

## Components
- [[notebook-08-fasttext-bigru-crf]] — fastText + BiGRU + CRF + case: results, FP/FN breakdown on gold.
- [[notebook-10-preprocessing-v3]] — builds `dataset_v3`: cleaning counts, splits, vocabulary coverage.
- [[notebook-11-transformer-crf]] — A4: XLM-R + CRF with auxiliary ORG/PER head; no results recorded.

## Domain concepts
- [[gold-annotation-convention]] — what the 26-post gold labels and does not label, and its inconsistencies.
- [[ner-uk-external-dataset]] — human-labelled NER-UK 2.0, what it shows, what it cannot fix.

## Decisions
- [[decision-fix-silver-labels]] — proposed: fix error types through training data, not test rules.

## Sources
- [[src-error-analysis-session-2026-11-24]] — the session that seeded this wiki.
- [[src-assignment-4-spec]] — transformers assignment: deadlines, requirements, metric not named.

## Open questions
- [[open-questions]] — external-data rules, ORG class, `Місяць`, gold inconsistencies.

## Syntheses
- [[silver-train-audit]] — countries, ORG/LOC overlap, word-level inconsistencies, `Місяць` in context.
- [[codex-loc-label-audit]] — LLM check of 830 conflicting LOC spans; not applied.
