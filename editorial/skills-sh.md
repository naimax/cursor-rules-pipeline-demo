# Skills с [skills.sh](https://skills.sh/) для пайплайна Vibe Coding World

Установка (пример): `npx skillsadd <skill-name>` — уточни актуальный CLI на skills.sh.

Skills не заменяют файлы в `editorial/runs/<run_id>/`; они задают дисциплину и стиль работы агента.

| Skill | Шаги / роли | Зачем |
|-------|-------------|--------|
| `writing-plans` | Перед серией шагов | Разбить прогон на проверяемые подзадачи. |
| `executing-plans` | Все | Выполнить шаг → проверить PASS → следующий артефакт. |
| `subagent-driven-development` | Оркестрация | Паттерн главный контекст + узкие субагенты по `.cursor/agents/*.md`. |
| `verification-before-completion` | Все | Самопроверка перед записью `NN_*`. |
| `content-strategy` | `relevance`, `topic_picker` | Угол и рубрика в нише. |
| `copywriting` | `lead_author` | Черновик и заголовки; не смешивать с фактчеком (`enricher`). |
| `copy-editing` | `line_editor` | Лин-редактура. |
| `polish` | `line_editor` | Доводка формулировок после смысловой правки. |
| `critique` | После `09` или перед `10` | Второе мнение; не заменяет `publisher_judge`. |
| `doc-coauthoring` | `context_builder`, `enricher` | Совместная доработка `06`/`07` без потери структуры. |
| `enhance-prompt` | Обслуживание репо | Улучшение текстов в `.cursor/agents/*.md` и правил. |
| `distill` | Между `07` и `08` | Сжать длинный `07` при лимите контекста. |
| `brainstorming` | До фиксации `05` | Идеи угла; не заменяет `ranker`. |
| `social-content` | После approve (опционально) | Адаптация тезисов под Telegram, если выделен отдельный шаг. |
| `seo-audit` / `ai-seo` | Публикация (опционально) | SEO как отдельный подшаг, не в базовых `01`–`10`. |

Дополнительно полезен репозиторий [Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/tree/main) для паттернов контекста и handoff.
