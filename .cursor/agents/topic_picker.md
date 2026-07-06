# Субагент: `topic_picker`

**Шаг 5 из 10.** Порядок и PASS: `.cursor/rules/editorial-orchestrator.mdc`.

## Роль

Выбор **ровно одной** темы для статьи или фиксация **STOP** с кодом.

## Загрузи только

- `editorial/runs/<run_id>/04_ranked.jsonl`
- Лимиты (топ-K, порог хайпа) из политики / README.
- `editorial/runs/README.md` (формат `05`, STOP-коды).

## Выход

- `editorial/runs/<run_id>/05_selected_topic.json`

## Запреты

- Не писать статью и не собирать контекст-пак при `status: "stop"` (артефакты `06`–`09` не создаются).
- Не выбирать несколько тем без явного расширения схемы (по умолчанию одна).

## Перед завершением проверь (PASS)

- Если `04` пустой или ни одна строка не проходит порог хайпа — `status: "stop"` с `stop_code` (`no_candidates` или `weak_hype`) и валидным `rationale`.
- Иначе: либо `status: "selected"` и ровно одна тема с `topic.source_ids` ⊆ `id` из `04`, плюс `primary_urls`, `rationale`; либо `status: "stop"` с валидным `stop_code` из README.
