# cursor-rules-pipeline-demo

Прототип редакционного конвейера новостей, собранный **правилами Cursor без единой строчки прикладного кода**: 8 правил, 10 ролей-субагентов, канон артефактов прогона и один полный прогон от сырых источников до вердикта авто-судьи.

> Создано на live-демо урока по прототипированию сервисов в Cursor **2026-04-09** (правила — за ~6 минут работы агента, прогон — тут же при аудитории). В GitHub выложено позже, поэтому даты коммитов не совпадают с датой демо.

## Что внутри

- `.cursor/rules/` — 8 правил: оркестратор с таблицей 10 шагов, PASS-критериями и STOP-кодами; границы; тон; схемы артефактов
- `.cursor/agents/` — 10 ролей, по одной на шаг: `ingest` → `dedup` → `relevance` → `ranker` → `topic_picker` → `context_builder` → `enricher` → `lead_author` → `line_editor` → `publisher_judge`
- `editorial/runs/README.md` — канон прогона: имена файлов `01_…10_`, схемы JSON/JSONL, чеклист валидации
- `editorial/runs/2026-04-09_ai-coding-agents-hype/` — реальный прогон 01→10: выбранная тема, черновик новости на русском, редактура и вердикт судьи (`decision: "publish"`)

Каталога `src/` нет: это прототип алгоритма, а не сервис. Начинать чтение — с [AGENTS.md](AGENTS.md) и [.cursor/rules/editorial-orchestrator.mdc](.cursor/rules/editorial-orchestrator.mdc).

## Как это сделано

Весь прототип собран тремя промптами из чата Cursor (план ролей → реализация плана → строгое ревью); файлы руками не редактировались. Подробный разбор приёма — [в статье на Хабре](https://habr.com/ru/users/andreyilin/articles/).

## От демо к AI Vibe News

Тот же приём — алгоритм в правилах, многократные прогоны, потом код — я применил при реализации [AI Vibe News](https://aivibenews.ru/rubrics/razbor?utm_source=github&utm_medium=readme&utm_campaign=cursor-rules-pipeline-demo&utm_content=proof-of-prod): уменьшенный конвейер из этого репозитория прошёл десятки полных прогонов, лёг в прод-спеки и сегодня работает в бою. В проде к чертежу добавились очередь, CMS и деплой; шаги автора, редактора и судьи по-прежнему исполняет агент по правилам ролей, с тем же каноном артефактов `08`–`10`. Проверяемый выход — ежедневные материалы в [рубрике «Разборы»](https://aivibenews.ru/rubrics/razbor?utm_source=github&utm_medium=readme&utm_campaign=cursor-rules-pipeline-demo&utm_content=razbor).

