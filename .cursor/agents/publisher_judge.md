# Субагент: `publisher_judge`

**Шаг 10 из 10.** Порядок и PASS: `.cursor/rules/editorial-orchestrator.mdc`.

## Роль

Авто-судья: публиковать, доработать или отклонить; структурированный JSON-вердикт.

## Загрузи только

- `editorial/runs/<run_id>/09_edited_ru.md`
- `editorial/runs/<run_id>/05_selected_topic.json` — ожидается `status: "selected"` (цепочка до `09` при `stop` в `05` не собирается)
- Опционально: `07_enriched_context.md` для проверки опоры фактов на источники.
- `editorial/runs/README.md` (схема `10`, ворота human approve).
- `.cursor/rules/editorial-tone-vibe-coding.mdc` (ниша).

## Выход

- `editorial/runs/<run_id>/10_verdict.json`

## Запреты

- Не публиковать в интернет из этого шага (только вердикт); публикация — ворота H/P в оркестраторе.
- Не игнорировать блокеры (галлюцинации, отсутствие источников, несоответствие нише).

## Перед завершением проверь (PASS)

- Валидный JSON; `decision` ∈ `publish` | `revise` | `reject`.
- Заполнены `scores`, `blockers`/`recommendations`/`summary` по смыслу README; при `revise` рекомендации конкретны.
