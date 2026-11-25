---
category: domain-concepts
created: 2026-11-25
updated: 2026-11-25
tags: [gold, metric, annotation]
sources: ["[[src-error-analysis-session-2026-11-24]]"]
---

# Gold annotation convention

Source: `labeling_sample.csv`, 26 Telegram posts (the CV; 16 with ≥1 location, 10 without). Inferred from reading all 26; with this few texts the rules below are **observations, not verified rules**.

**Metric.** Micro-F1 over sets of normalized strings per text, after `hard_processing` (lowercase, digits and single letters removed). A wrong boundary costs an FP and an FN. Inflection matters (`Києві` ≠ `Київ`).

**What gold labels**
- real geographic places in prose: `Києвом`, `Васильковом`, `з Києва до Хелма`, `Пскові`, `Троєщині`, `Подолі`;
- lists of settlements: the whole radiation list in text 2 (10 locations, including `Київщині`);
- streets with their type word and house numbers: `вул. Солом'янська, 28`, `вулиці Здолбунівській`, `проспекті Івасюка`;
- some venues and metro stations: `ТЦ Аркадія`, `Героїв Дніпра`.

**What gold does not label**
- **Countries:** `України`, `Україні` (texts 5, 6, 21).
- **Metonymy, a city as an institution:** `Владою Києва`, `поліція Києва` (texts 5, 11), vs labeled `районах Києва`.
- **Station names in a schedule:** only `Києвом`, `Васильковом` from the first sentence of text 18 are labeled; `Київ-Пасажирський`, `Васильків-Центр`, `Боярка`, `Тарасівка`, `Вишневе`, `Караваєві Дачі` are not.
- **Channel signatures:** `Київ — пряма трансляція`, `Хуйовий Київ | Надіслати новину`, `Життя🫶Оболонь` (also 14 lines repeated in ≥5 test posts, see README).
- **Names of organisations:** `«Київ» 450`, `Київський метрополітен`, `Київському національному університеті…`.
- **Celestial bodies:** `Місяць` (text 17).

**Inconsistencies inside gold** (so no model can be fully right):
- `ТЦ Аркадія` labeled, `Індустріальний міст` in the same post not;
- the list of cities in text 2 is labeled, the list of stations in text 18 is not;
- the Russian text 9 labels `Бучанском` without `районах`, text 11 labels `Шевченківському районі` with the type word.

How the silver train disagrees with this convention: [[silver-train-audit]]. Effect on the model's errors: [[notebook-08-fasttext-bigru-crf]].
