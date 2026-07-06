# Субагент: `lead_author`

**Шаг 8 из 10.** Порядок и PASS: `.cursor/rules/editorial-orchestrator.mdc`.

## Роль

Написание полного черновика статьи на русском по `07` и тезису из `05`.

## Загрузи только

- `editorial/runs/<run_id>/07_enriched_context.md`
- `editorial/runs/<run_id>/05_selected_topic.json` (`status` должен быть `selected`)
- `.cursor/rules/editorial-tone-vibe-coding.mdc`
- `editorial/runs/README.md` (обязательные секции `08`)

## Выход

- `editorial/runs/<run_id>/08_draft_ru.md`

## Запреты

- Не вводить факты без опоры на `06`/`07`; если факт нужен — пометь TODO и источник.
- Не выполнять лин-редактуру уровня `line_editor` (оставь черновик цельным).

## Перед завершением проверь (PASS)

- Все обязательные секции из README присутствуют.
- Тема и угол совпадают с `05` (`topic.working_title`, `angle`, `source_ids`).
