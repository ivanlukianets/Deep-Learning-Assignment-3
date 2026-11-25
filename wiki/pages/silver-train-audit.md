---
category: syntheses
created: 2026-11-25
updated: 2026-11-25
tags: [train, silver, audit]
sources: ["[[src-error-analysis-session-2026-11-24]]"]
---

# Silver train audit

Run on `train_v2.parquet` (train split `is_valid == 0`, 1.25M sentences; 1.0M uk, 250k ru). Stats marked *sample* come from a random 300k uk sentences, the rest from the whole split.

**Size and shape**
- 442 580 LOC spans, 24.4% of sentences have ≥1.
- **Countries are ~31% of all LOC spans** (regex over country stems, an estimate): `України` 23.6k, `Україні` 16.6k, `США` 15.3k, `России` 9.8k, `Росії`, `РФ`. In 27% of sentences with a location the only location is a country. Gold does not label countries ([[gold-annotation-convention]]), so the model is taught the opposite convention.
- 1.63% of spans start lowercase and include the type word (`вулиці Грушевського`, `аеропорту "Бориспіль"`); 0.08% have more than 4 words (coordinated lists glued into one span).

**ORG / PER**
- *sample:* LOC spans nested in or overlapping ORG: 0.03% / 0.05%; in PER: ~0. ORG and LOC are essentially flat and disjoint.
- We only used `loc_markers`, so ORG spans (`Київради` 115, `Львівської міської ради` 55, `Дніпро-1` 46 in the sample) are tagged `O`: implicit negatives, never an explicit ORG class.
- Forms like `«Київ»`, `"Київ"` and `Київ N` (the pattern of FP `«Київ» 450`): only 190 occurrences in the 1.0M uk sentences. `"Київ"` in quotes is ORG in 53 cases and LOC in 49; `“Київ”` 23 / 5; `«Київ»` 19 / 13. So the model sees about 50/50 for the quoted form and little signal.

**Word-level inconsistencies** (share tagged LOC; *sample* silver vs NER-UK, see [[ner-uk-external-dataset]]; many NER-UK counts are small)

| Word | silver | NER-UK |
|---|---|---|
| Києва | 84% (1492) | 51% (79, ORG 32) |
| України | 59% (12 283) | 38% (304, ORG 135) |
| Крим | 92% (324) | 44% (32) |
| Місяць | 43% (70) | 0% (3) |
| Сонце | 41% (37) | 0% (11) |
| Землі | 94% (179) | 60% (5) |
| Києві, Україні, Криму, Донбасі, Росії | 91–100% | 92–100% |

**`Місяць` in context** (443 sentences in the uk train): 263 mentions are tagged LOC, almost all of them the Moon as a celestial body («орбіти Місяця», «польотів на Місяць і Марс»). 196 are not tagged: the word meaning "month" («Місяць тому мешканці…») and some astronomical uses («Місяць і Сатурн», «траекторію до Місяця»). The labeling is inconsistent even for the Moon; gold text 17 (Moon, not labeled) shows the competition convention. A word-list fix is risky because of the "month" sense.

**Telegram-style negatives are missing**: station schedules and signatures hardly occur in train, so the model generalizes "settlement name → location" (the 8 FP of the schedule post).

What to do: [[decision-fix-silver-labels]]. Open questions: [[open-questions]].
