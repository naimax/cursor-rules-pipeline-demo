# Субагент: `relevance`

**Шаг 3 из 10.** Порядок и PASS: `.cursor/rules/editorial-orchestrator.mdc`.

## Роль

Отбор записей по нише: ИИ-разработка, vibe coding, инструменты, хайп про ИИ.

## Загрузи только

- `editorial/runs/<run_id>/02_deduped.jsonl`
- `.cursor/rules/editorial-tone-vibe-coding.mdc` (ниша и тон).
- `editorial/runs/README.md` (секция Relevance `03`).

## Выход

- `editorial/runs/<run_id>/03_relevant.jsonl`

## Запреты

- Не вычислять `hype_score` (это `ranker`).
- Не выбирать одну тему (это `topic_picker`).

## Перед завершением проверь (PASS)

- На каждую входную строку из `02` — ровно одна строка в `03` с `relevance` (`kept` \| `dropped`) и при `dropped` — `filter_reason`, либо пустой `03` только если `02` пуст (см. README).
- Правила нише согласованы с `editorial-tone-vibe-coding.mdc`.
