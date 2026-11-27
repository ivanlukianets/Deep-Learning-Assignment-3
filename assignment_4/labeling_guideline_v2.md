# Labeling guideline v2: locations in Telegram posts

Second version, written after comparing the gold posts (`labeling_sample.csv`), the first labeling round and the
reviewed set. Each rule says where it comes from: **[gold]** = seen in the gold posts, **[host]** = the competition's
definition, **[LB]** = what the leaderboard rewarded, **[decision]** = our choice where gold has no example.
All examples are invented; none is copied from gold or test, so gold stays a fair check of the labeler.

## Task
For each post, list every **location** in it, each as an **exact substring of the post** (same letters, case,
inflection and inner punctuation), each distinct string once, in order of first appearance. A post without locations
gets an empty list. Ukrainian, Russian and mixed posts follow the same rules.

**When unsure, do not label.** The leaderboard rewards precision: a wrong string costs more than a missing one [LB].

## The central rule: the role, not the word
The same word can be a location or not. **Label a name when it tells *where* something is, happens, or goes.** Do not
label it when it *acts*, *owns* or *names an organisation, office, brand or channel*:
`вибух у Польщі` ✔ / `Польща розглядає` ✘ · `відключення у Бучанській громаді` ✔ / `Бучанська громада виділила
кошти` ✘ · `ДТП біля Епіцентру` ✔ / `Епіцентр знизив ціни` ✘ · `затори на Лівобережній` ✔ / `станція Фастів-1` in a
timetable ✘.

## 1. What is a location
The host's definition: addresses, cities, countries, regions and other geographical landmarks [host].

| Kind | Label | Examples |
|---|---|---|
| Cities, towns, villages in any case | the name | `у Броварах` → `Броварах`, `з Ірпеня` → `Ірпеня` [gold] |
| Regions | the name | `на Житомирщині` → `Житомирщині`, `Одеської області` [gold] |
| Districts, neighbourhoods, massifs | the name **with its type word** | `у Дарницькому районі` → `Дарницькому районі`, `на Виноградарі` → `Виноградарі` [gold] |
| Streets, avenues, squares | the name **with its type word as written** | `на вулиці Лук'янівській` → `вулиці Лук'янівській`, `проспект Науки` [gold] |
| Addresses | **the whole address**: abbreviation, name, comma, full house number | `вул. Хрещатик, 22`, `просп. Перемоги, 52-а`, `вул. Шовковична, 3(5)` [gold] |
| Malls, shops and named places used as a place | the name, with its type word if written | `біля ТРЦ Гулівер` → `ТРЦ Гулівер`, `біля Епіцентру` → `Епіцентру` [gold] |
| Metro stations where something happens | the station name alone | `затори біля Лівобережної` → `Лівобережної` [gold] |
| Lists of places where something happens | every place | a list of towns with readings, damage, outages [gold] |

**Boundaries.**
- Prepositions are never part of a location: `у Львові` → `Львові` [gold: none of 32 gold locations has one].
- Two names sharing one type word are labeled separately, without it: `у Фастівському та Обухівському районах` →
  `Фастівському`, `Обухівському` [gold].
- No punctuation at the end of a location: `Києві,` → `Києві` [gold].

## 2. What is NOT a location
| Case | Not labeled | Examples |
|---|---|---|
| **Channel names, signatures, footers** — even when they contain a place | the whole line | `Новини Борщагівки — пряма трансляція`, `Підписатись на Буча Live`, `Труха⚡Київ` [gold] |
| **A place inside the name of an organisation, authority, office or institution** | the place | `поліція Одеси`, `рішенням влади Львова`, `Збройних Сил України`, `Фонд держмайна України`, `міністр оборони Польщі`, `мер Харкова` [gold] |
| **Named institutions that contain a place** | the whole name | `Львівському національному університеті імені Франка`, `Київський метрополітен` [gold] |
| **Railway stations, terminals and stops** (by name, in a timetable or a list of stops) | the station names | `з вокзалу Львів-Головний`, `до станції Фастів-1`, `зупинки на станціях Глеваха, Устимівка` [gold] |
| **Call signs, route and brand names that contain a place** | the name | `маршрут «Одеса 220»`, `автобус «Київ» 45`, `ФК «Динамо» Київ` [gold] |
| Celestial bodies, hashtags, @usernames, links | — | `Місяць`, `#Київ`, `@kyiv_news`, `t.me/...` |
| Adjectives that only describe | — | `київські водії`, `українська мова` (but `Київському морі` is a place name) |

**Routes between settlements.** The settlements a train or bus links are labeled where the post says *between which
places* it runs (`між Обуховом та Українкою` → `Обуховом`, `Українкою`); the stations of the same route are not
[gold]. Each string is listed once; code marks every occurrence of it in the post.

## 3. Decisions confirmed by the team (gold has no clear or consistent example)
1. **Countries.** Labeled as a **physical place** of an event, a person or an object (`вибух у Польщі`, `повернувся
   в Україну`, `товари з Китаю`). Not labeled as a **political actor or abstraction** (`Польща розглядає`,
   `допомога Україні`, `мир в Україні`) or inside an organisation's name. [host + gold + LB]
2. **Metro vs railway.** A metro station is labeled when the post says something happens *at* it (`затори біля
   Лівобережної`, `вагони підвезли на Мінську`); railway stations, terminals and stops in timetables and stop lists
   are not. [gold has one of each]
3. **Bridges, parks, rivers, squares.** Landmarks: labeled when they say where something happens (`ДТП на Північному
   мості`, `купалися в Дніпрі`). A line that is a channel or account name is not (`📍Південний міст` as a channel
   footer). [host; gold: the unlabeled bridge in a gold post is a channel name, not a location]
4. **Air-alert and drone logs.** Places in timestamped threat logs are labeled (`08:51 — ❗️ Пуща`,
   `Х1 рбпла на Боярку - Чабани` → `Пуща`, `Боярку`, `Чабани`): they say where the threat is, like the gold's
   labeled list of towns with radiation readings. The channel footer under the log is not. [team decision]
5. **Territorial communities.** Labeled when used as a place (`відключення у Бучанській громаді`), not as an
   authority or actor (`Бучанська громада виділила кошти`). [team decision; same principle as countries]
6. **Shops, malls and brands.** Labeled when used as a place, with or without a type word (`ДТП біля Епіцентру`,
   `зустрілися в ТРЦ Гулівер`); not as a company (`Епіцентр знизив ціни`, `мережа АТБ відкриває`). [team decision;
   gold labels `ТЦ …` used as a place]

## 4. Done in code after the answer (do not worry about these)
- A leading settlement word is removed: `в селі Гатне` → `Гатне`.
- Prepositions and end punctuation that slip in are trimmed.
- Strings that are not exact substrings are dropped; duplicates removed.
- Each string is marked at **every** occurrence in the post (as a whole word). One gold post marks a repeated
  settlement only the first time; we treat that as an annotation slip, and the score is the same either way, because
  the metric compares sets of strings.

## Output format
One JSON object per post, one per line, in the input order, nothing else:

```
{"id": 17, "locations": ["вул. Хрещатик, 22", "Печерському районі"]}
{"id": 18, "locations": []}
```

## Prompt for the labeling chat
Notebook 18 builds the full prompt: an instruction line, this guideline (without this section), then the posts, each
as `<post id="N">` … `</post>`.
