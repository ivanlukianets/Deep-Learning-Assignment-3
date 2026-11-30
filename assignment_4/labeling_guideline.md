# Labeling guideline: locations in Telegram posts

Used to label scraped Telegram posts (see the README, *Telegram data*) with an LLM, in the same convention as the competition's
`labeling_sample` (gold). The rules come from the competition description and from reading the 26 gold posts; the
examples below are invented, none is taken from gold or test.

## Task
For each post, list every **location** mentioned in it, each as an **exact substring of the post**: same letters, same
case, same inflection, same punctuation inside the span. Each distinct string once, in order of first appearance.
A post without locations gets an empty list. Posts can be Ukrainian, Russian or a mix; the rules are the same.

## What is a location
The competition defines it as "address1/address2 fields, cities, countries, regions, and other geographical
landmarks". Label:

| Kind | Examples (as they would appear in a post) |
|---|---|
| Cities, towns, villages, in any case form | `Києві`, `з Броварів`, `до Ірпеня`, `в Обухові`, `Борисполем` |
| Countries and regions used as places | `до Польщі`, `в Румунії`, `на Київщині`, `Житомирської області`, `Донеччині` |
| Districts and neighbourhoods | `на Оболоні`, `Дарницькому районі`, `на Виноградарі`, `Лісовому масиві` |
| Streets and addresses, **with the type word and house number as written** | `вул. Хрещатик, 22`, `на вулиці Лук'янівській`, `проспекті Перемоги`, `бульвару Лесі Українки, 5` |
| Metro stations, squares, parks, malls and other landmarks used as places | `станції метро Лук'янівська` → `Лук'янівська`; `біля ТРЦ Ocean Plaza`; `на Майдані Незалежності`; `у парку Наталка` |

**Boundaries**
- The type word goes into the span when it stands next to the name in the post: `вулиці Січових Стрільців`,
  `Голосіївському районі`, `проспекті Науки`. Prepositions never do: `у Львові` → `Львові`.
  Settlement type words never do either: `у місті Обухові` → `Обухові`, `в селі Гатне` → `Гатне`.
- When one type word is shared by several names (`у Фастівському та Обухівському районах`), label each name
  alone: `Фастівському`, `Обухівському`.
- Keep house numbers and their comma as written: `вул. Саксаганського, 41`. No trailing punctuation: `Києві,` → `Києві`.
- Words joined by a hyphen are one span: `Івано-Франківську`, `Київ-Пасажирський` (if it is a location in context).

## What is NOT a location
- **Places inside the name of an organisation, office or institution:** `Збройних Сил України`, `міністр оборони
  Польщі`, `поліція Києва`, `Київська міська рада`, `Київський метрополітен`, `ФК «Динамо» Київ`, `Укрзалізниця`,
  `рішенням влади Одеси`. Here the city or country names who acts, not where.
- **Channel names, signatures and footers**: the repeated line at the end of a post with the channel's name, a
  "subscribe" or "send news" link (`Підписатись на Новини Бучі`, `Київ онлайн | Надіслати новину`). A place inside
  it is not labeled, even if it is a real place.
- **Timetables and lists of stops**: station or stop names in a schedule ("Київ-Пасажирський 07:15 → Фастів 08:40")
  are not labeled. A list of towns in a sentence (where something happened) is labeled.
- **Celestial bodies**: `Місяць`, `Сонце`, `Марс` (and `місяць` = month).
- **People, events, products**: `Київ` as a newspaper or a ship name, `Євробачення`, `iPhone`.
- Adjectives that only describe (`київські водії`, `українська мова`) are not locations; adjectives that are part of
  a place name are (`Київському морі`, `Броварському районі`).
- Hashtags, links and @usernames (`#Київ`, `t.me/...`) are not labeled.

When unsure, prefer **not** labeling: a wrong string costs more than a missing one under the metric.

## Output format
One JSON object per post, one per line, nothing else:

```
{"id": 17, "locations": ["вул. Хрещатик, 22", "Печерському районі"]}
{"id": 18, "locations": []}
```

## Prompt for the labeling chat
Notebook 18 builds the full prompt: an instruction line, this guideline (without this section), then the posts, each
as `<post id="N">` … `</post>`, since posts span several lines. The chat answers with the JSON lines above.
