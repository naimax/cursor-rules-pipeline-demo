# Канон прогона: `editorial/runs/<run_id>/`

**schema_version:** `1` (меняй при несовместимых правках полей)

## Идентификатор прогона `run_id`

Рекомендуемый формат: `YYYY-MM-DD_<short-slug>` (UTC), например `2026-04-09_cursor-rules-pipeline`.

Одна папка = один независимый прогон; артефакты не переносятся между `run_id` без явного копирования.

## Таблица артефактов

| Файл | Описание |
|------|----------|
| `01_normalized.jsonl` | Нормализованные записи из источников |
| `02_deduped.jsonl` | После дедупликации |
| `03_relevant.jsonl` | После фильтра нише |
| `04_ranked.jsonl` | С хайп-скором и рангом |
| `05_selected_topic.json` | Выбранная тема или STOP |
| `06_context_pack.md` | Контекст для автора |
| `07_enriched_context.md` | Контекст после веб-обогащения |
| `08_draft_ru.md` | Черновик статьи (RU) |
| `09_edited_ru.md` | После лин-редактуры |
| `10_verdict.json` | Вердикт авто-судьи |

Опционально: `11_human_approval.json` — фиксация решения человека после `10`.

### Поток `03` → `04`

- В **`03_relevant.jsonl`** допускаются строки с `relevance: "kept"` (идут в ранжирование) и с `relevance: "dropped"` (аудит отсева с `filter_reason`).
- В **`04_ranked.jsonl`** попадают **только** строки, продолжающие записи с `relevance: "kept"` из `03` (те же `id`), с добавленными полями ранга. Строки `dropped` в `04` **не включаются**.

Если в `03` нет ни одной строки `kept`, файл `04` — пустой JSONL; шаг `topic_picker` тогда выдаёт `05` со `status: "stop"` (как правило `no_candidates` или `weak_hype`).

---

## Валидация прогона (ручная / CI-агент)

Минимальный чеклист целостности:

1. Существует каталог `editorial/runs/<run_id>/`.
2. Для автоматической цепочки присутствуют по порядку: `01` … `10` (если в `05` был STOP — `06`–`10` отсутствуют по оркестратору).
3. Имена файлов совпадают с таблицей выше и с `.cursor/rules/editorial-orchestrator.mdc`.
4. В каждом JSON/JSONL — `schema_version: 1` (если не повышена версия схемы).
5. JSONL: каждая строка парсится как один JSON-объект.

---

## Общие поля JSONL (`01`–`04`)

Каждая строка — один JSON-объект:

| Поле | Тип | Обязательно |
|------|-----|-------------|
| `schema_version` | number | да, `1` |
| `id` | string | да, уникален в прогоне |
| `source` | string | да, метка канала |
| `url` | string | да, если нет `error` |
| `title` | string | да, если нет `error` |
| `published_at` | string (ISO-8601 UTC) | да, если нет `error` |
| `summary` | string \| null | нет |
| `raw_ref` | string \| null | нет, указатель на сырьё |
| `error` | object \| null | да при ошибке парсинга: `{ "code": string, "detail": string }` |

---

## Дедуп (`02`)

- **Ключ дедупа:** нормализованный `url` (без tracking query по политике) + нормализованный `title` (нижний регистр, схлопывание пробелов).
- **Trace (каждая строка `02`):** `dedup_group_id` (string), `merged_ids` (string[]), `canonical_id` (string — id канонической «победившей» записи). Если дубликатов не было: `merged_ids` = `[id]`, `canonical_id` = `id`.

---

## Relevance (`03`)

У **каждой** строки:

| Поле | Описание |
|------|----------|
| `relevance` | `"kept"` — тема в нише; `"dropped"` — вне ниши или по политике |
| `filter_reason` | обязательно для `dropped`; для `kept` можно `null` |

Если **`02` пуст**, **`03` пуст**. Если **`02` непуст**, **каждая** строка `02` порождает **ровно одну** строку `03` с полями `relevance` и при необходимости `filter_reason`.

---

## Rank (`04`)

Вход для ранжирования — только строки из `03` с `relevance: "kept"`. К каждой такой строке добавляются поля ниже; порядок строк в файле или поле `rank` отражает итоговое ранжирование.

Дополнительно к полям предыдущих шагов (для этих строк):

| Поле | Тип | Описание |
|------|-----|----------|
| `hype_window_days` | number | всегда `3` для этого продукта |
| `hype_score` | number | итоговый скор |
| `hype_breakdown` | object | веса сигналов (см. пример) |
| `rank` | number | 1 = лучший |
| `metrics_incomplete` | boolean | true, если часть метрик отсутствует |

---

## `05_selected_topic.json`

### Вариант A — тема выбрана

```json
{
  "schema_version": 1,
  "status": "selected",
  "topic": {
    "working_title": "string",
    "angle": "string",
    "source_ids": ["id-from-04"],
    "primary_urls": ["https://example.com/article"]
  },
  "rationale": "string",
  "stop_code": null
}
```

### Вариант B — STOP

```json
{
  "schema_version": 1,
  "status": "stop",
  "topic": null,
  "rationale": "string",
  "stop_code": "no_candidates | weak_hype | duplicate_topic | policy_block"
}
```

**Коды STOP** (см. `.cursor/rules/editorial-orchestrator.mdc`): `no_candidates`, `weak_hype`, `duplicate_topic`, `policy_block`.

---

## `06_context_pack.md` и `07_enriched_context.md`

Рекомендуемые секции (markdown):

- `# Факты` — только с опорой на источники из записей.
- `# Цитаты` — с атрибуцией.
- `# Открытые вопросы`
- `# Запреты для автора` — что нельзя выдумывать.
- В `07` добавить: `# Новое из веба` с URL и при необходимости `accessed_at`; блок `# Гипотезы` отдельно от `# Подтверждено`.

---

## `08_draft_ru.md` — обязательные секции

1. Заголовок (H1)
2. Лид (1–3 абзаца)
3. Контекст / что случилось
4. Почему это важно для разработчиков / vibe coding
5. Детали и ограничения (честно про unknowns)
6. Итог или «что дальше»

---

## `09_edited_ru.md` — changelog в конце файла

После основного текста, разделитель `---`, затем:

```markdown
## Changelog (лин-редактура)

- краткий список правок (язык, структура, уточнения без смены фактов)
```

---

## `10_verdict.json`

```json
{
  "schema_version": 1,
  "decision": "publish | revise | reject",
  "scores": {
    "accuracy": 0,
    "niche_fit": 0,
    "readability": 0,
    "hype_justified": 0
  },
  "blockers": ["string"],
  "recommendations": ["string"],
  "summary": "string"
}
```

`scores` — числа в диапазоне, согласованном редакцией (например 0–10).

### Ворота с human approve

- Публикация допустима только при **ручном подтверждении** после `10`.
- Автоматически **не публиковать**, если `decision` = `reject`.
- Если `decision` = `revise` — правки по `recommendations`, затем при необходимости новый цикл редактуры и новый `10_verdict.json` в том же или новом `run_id` (политика редакции).

### Опционально `11_human_approval.json`

```json
{
  "schema_version": 1,
  "approved": true,
  "approver_note": "string | null",
  "approved_at": "2026-04-09T12:00:00Z"
}
```

---

## Примеры строк JSONL

Примеры **сокращены**: в реальных строках `02`–`04` добавляй поля предыдущих шагов (trace дедупа в `02`+, `relevance` в `03`+, ранг в `04`).

### `01` / нормализованная запись

```json
{"schema_version":1,"id":"src-001","source":"rss","url":"https://example.com/post/ai-tool","title":"New AI coding tool ships","published_at":"2026-04-08T10:00:00Z","summary":"Release notes","raw_ref":"feed:example","error":null}
```

### `03` / отсев по нише

```json
{"schema_version":1,"id":"src-002","source":"rss","url":"https://example.com/off-topic","title":"Weather today","published_at":"2026-04-08T10:00:00Z","summary":null,"raw_ref":null,"error":null,"relevance":"dropped","filter_reason":"outside niche: not AI/dev"}
```

### `04` / ранжированная запись (только `kept`; фрагмент)

```json
{"schema_version":1,"id":"src-001","source":"rss","url":"https://example.com/post/ai-tool","title":"New AI coding tool ships","published_at":"2026-04-08T10:00:00Z","summary":"Release notes","relevance":"kept","filter_reason":null,"hype_window_days":3,"hype_score":42.5,"hype_breakdown":{"reposts":10,"comments":5,"views":1000,"subs":3},"rank":1,"metrics_incomplete":false}
```

---

## Skills (skills.sh)

Подбор и привязка навыков к шагам: [../skills-sh.md](../skills-sh.md).

## Чеклист публикации (без автоматизации)

- [ ] Прочитан `09_edited_ru.md`
- [ ] Прочитан `10_verdict.json`; нет блокеров для вашего сценария
- [ ] Human approve получен
- [ ] Выкладка на сайт и в Telegram по внутреннему runbook
