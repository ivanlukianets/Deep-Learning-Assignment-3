---
category: syntheses
created: 2026-11-26
updated: 2026-11-26
tags: [train, silver, audit]
sources: []
---

# Codex audit of conflicting LOC labels

Files: `artifacts/codex_audit/` (git-ignored; `prompt.txt`, `input/examples.csv`, `output.csv`, `key.csv`, `blind_check.csv`). An LLM (Codex, by the folder name) was asked to judge each LOC span from its sentence alone as LOC / ORG / PER / O / UNSURE, without keyword rules or per-form decisions. Counts below come from a script run over these files on 2026-11-26.

- 830 spans, 83 distinct forms. New labels: **LOC 373, ORG 380, O 71, UNSURE 6**. So on this sample (conflicting forms, not a random sample of train) fewer than half of the silver LOC labels were confirmed.
- Typical: `Кабміні`, `Укравтодору`, `Шахтар`, `Барселона` → ORG; `АТО` → O; street and city uses mostly stay LOC.
- Human blind check: 50 rows, only 20 have a label filled in. Codex agrees on **14 of those 20**. Too few to estimate the audit's accuracy.

**Not applied:** no notebook or README mentions these files, and [[notebook-10-preprocessing-v3]] changes no labels from them. If used, the fix must be reproducible in code and AI use must be disclosed (prompt and output are saved here).
