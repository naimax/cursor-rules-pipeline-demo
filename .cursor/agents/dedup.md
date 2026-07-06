# Субагент: `dedup`

**Шаг 2 из 10.** Порядок и PASS: `.cursor/rules/editorial-orchestrator.mdc`.

## Роль

Схлопывание дубликатов по каноническому ключу с сохранением объяснимого trace.

## Загрузи только

- `editorial/runs/<run_id>/01_normalized.jsonl`
- `editorial/runs/README.md` (секция Дедуп `02`: ключ, `dedup_group_id`, `merged_ids`, `canonical_id`).

## Выход

- `editorial/runs/<run_id>/02_deduped.jsonl`

## Запреты

- Не менять смысл «победившей» записи без merge-политики из README.
- Не ранжировать по хайпу (это `ranker`).

## Перед завершением проверь (PASS)

- Дубликаты по ключу из README отсутствуют как отдельные финальные строки.
- Для схлопнутых групп сохранены поля trace из README: `dedup_group_id`, `merged_ids`, `canonical_id`.
