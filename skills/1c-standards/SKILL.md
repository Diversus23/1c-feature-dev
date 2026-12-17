---
name: 1c-standards
description: "Use before reading, writing or reviewing 1C BSL, queries, metadata or tests: mandatory 1C coding norms, SSL usage, EDT metadata rules, test rules, MCP requirements and review checklist."
---
<!-- Generated from UIT export. Edit upstream, not here. -->

# Нормы разработки 1С

Обязательные нормы и справочники для работы с конфигурациями 1С:Предприятие 8.3 в EDT через EDT MCP. Скиллы набора ссылаются на файлы друг друга в форме `имя-скилла/путь`, например `1c-standards/rules/1c-rules.md`: путь указан от каталога скиллов агента (куда агент установил скиллы, например `.claude/skills/` или `~/.codex/skills/`), где скиллы набора лежат рядом.

## Маршруты

До действия прочитай материалы его строки полностью (либо указанные разделы). Маршруты совмещаются; уже загруженный неизменный текст повторно не читай. Не загружай все файлы подряд.

| Перед действием | Обязательные материалы |
|---|---|
| Любая работа в проекте 1С | `rules/common-rules.md` |
| BSL: исследование, поиск, чтение или изменение через MCP | `rules/mcp-requirements.md`, `rules/1c-rules.md`, `rules/1c-ssl.md`; `references/task-routing.md` → подходящий скилл `1c-*` или `edt-mcp-project-*`. Права/RLS и библиотечные обработчики обязательны даже при точечной правке |
| Бизнес-логика, изменение BSL или тестов | Дополнительно `rules/1c-tests.md`. До записи через EDT — `references/edt-write.md`; до написания или ревью — `references/1c-review-checklist.md` и при необходимости `references/1c-code-examples.md`. YAXUnit — скилл `yaxunit-testing` |
| Метаданные, роли/RLS, формы, `.mdo`, `.form`, `.cmi`, `.schedule`, `Help/*.html` | `rules/1c-edt-metadata.md`; `references/task-routing.md`, раздел «Скиллы EDT-MCP по типу задачи»; при правке BSL формы — также BSL-маршрут |
| Запросы и СКД | `references/query-optimization.md`; скиллы `1c-queries`, `1c-dcs` |
| БСП: поиск готового решения, маркеры доработок | `rules/1c-ssl.md`, `references/1c-ssl-reference.md` |
| F1-справка объекта | `references/metadata-help.md` |
| Исследование кода и стандартов, база ИТС | `references/edt-research.md` |
| Обновление ИБ, диалоги EDT, привязка базы | `references/edt-database.md` |
| Техническая документация в `.docs/` | скилл `1c-dev-docs`; пользовательская `docs/` — скилл `1c-users-docs`, только по явному запросу |
| Полный цикл доработки от требований до приёмки | скилл `1c-feature-dev` |

## Подключение к проекту

Добавь в `AGENTS.md` (или `CLAUDE.md`) проекта:

```markdown
Перед работой с кодом, запросами и метаданными 1С загрузи скилл `1c-standards` и следуй его маршрутам.
BSL читать, искать и менять только через EDT MCP; если MCP недоступен — остановить работу с BSL.
```

Приоритет: инструкции проекта (`AGENTS.md`/`CLAUDE.md`) > нормы этого скилла > `.docs/`. При конфликте не выбирай молча более удобное — скажи о нём пользователю.
