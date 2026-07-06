# Агенты и редакционный контур

Редакционный пайплайн **Vibe Coding World** (источники → нормализация → … → вердикт) описан в:

- Оркестратор (таблица шагов 1–10 + ворота H/P): [.cursor/rules/editorial-orchestrator.mdc](.cursor/rules/editorial-orchestrator.mdc)
- Канон артефактов и схемы: [editorial/runs/README.md](editorial/runs/README.md)
- Субагенты по шагам: [.cursor/agents/](.cursor/agents/) — ровно **10** ролей от `ingest` до `publisher_judge`; шагов без роли нет
- Границы и тон: [.cursor/rules/editorial-boundaries.mdc](.cursor/rules/editorial-boundaries.mdc), [.cursor/rules/editorial-tone-vibe-coding.mdc](.cursor/rules/editorial-tone-vibe-coding.mdc)
- Подбор skills.sh: [editorial/skills-sh.md](editorial/skills-sh.md)

Запуск субагента в Cursor: один шаг = один агент; вход/выход — имена файлов из оркестратора и README. После `10` — **human approve**, затем публикация вне репозитория (см. оркестратор).
