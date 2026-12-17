# 1c-feature-dev — скиллы AI-агентов для разработки на 1С:Предприятие

Набор скиллов, правил и ролей субагентов для доработки существующих конфигураций 1С:Предприятие 8.3 в EDT. Агент проходит полный цикл: разведка кода, требования, план с одобрением, реализация по этапам, ревью и приёмка. По дороге он соблюдает стандарты 1С и БСП и работает с кодом только через EDT MCP.

Скиллы написаны в открытом формате [Agent Skills](https://agentskills.io) (`SKILL.md`). Их можно установить в Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, ZCode и другие агенты, которые поддерживают этот формат.

## Требования

- Конфигурация, выгруженная в проект 1C:EDT.
- [EDT MCP Server](https://github.com/DitriXNew/EDT-MCP). Без него скиллы не читают и не меняют BSL: правила запрещают обходить MCP прямой правкой файлов.
- Для тестов: расширение [YAXUnit](https://github.com/bia-technologies/yaxunit) в EDT-проекте.
- Необязательно: MCP-сервер трекера «Управление IT-отделом 8» (см. [Для пользователей УИТ](#для-пользователей-уит)).

## Установка

### Любой агент: `npx skills`

```bash
# посмотреть состав
npx skills add Diversus23/1c-feature-dev --list

# установить всё в проект для нужных агентов
npx skills add Diversus23/1c-feature-dev -a claude-code codex cursor

# только отдельные скиллы
npx skills add Diversus23/1c-feature-dev --skill 1c-standards --skill 1c-queries
```

[`skills`](https://github.com/vercel-labs/skills) раскладывает скиллы по каталогам выбранных агентов. Ставьте вместе со скиллом `1c-standards`: в нём лежат нормы, на которые ссылаются остальные.

### Claude Code: плагин

```bash
/plugin marketplace add Diversus23/1c-feature-dev
/plugin install 1c-feature-dev@1c-feature-dev-marketplace
# для пользователей УИТ
/plugin install uit-tracker@1c-feature-dev-marketplace
```

Плагин устанавливает и скиллы, и роли субагентов (`agents/`).

### Codex: маркетплейс плагинов

```bash
codex plugin marketplace add Diversus23/1c-feature-dev
codex plugin add 1c-feature-dev@1c-feature-dev-marketplace
```

Codex читает манифест `.claude-plugin/` этого репозитория. Чтобы роли стали нативными субагентами Codex, скопируйте файлы `.codex/agents/*.toml` в `.codex/agents/` проекта и зарегистрируйте их в `.codex/config.toml`:

```toml
[agents."1c-code-writer"]
description = "Write and modify 1C BSL through EDT MCP with validation."
config_file = "agents/1c-code-writer.toml"
```

### Вручную

Скопируйте нужные папки из `skills/` в каталог скиллов агента, например `.claude/skills/`, `.agents/skills/` или `~/.codex/skills/`. Скиллы ссылаются друг на друга путями вида `1c-standards/rules/1c-rules.md` от каталога скиллов, поэтому кладите их рядом.

## Подключение к проекту

Добавьте в `AGENTS.md` или `CLAUDE.md` вашего проекта:

```markdown
Перед работой с кодом, запросами и метаданными 1С загрузи скилл `1c-standards` и следуй его маршрутам.
BSL читать, искать и менять только через EDT MCP; если MCP недоступен — остановить работу с BSL.
```

## Состав

### Процесс

| Скилл | Назначение |
|---|---|
| `1c-feature-dev` | Доработка в 4 фазах: понимание → план (с явным одобрением) → реализация по этапам → приёмка. Работу можно прервать и продолжить с места остановки. Сложность оценивается по уровням, для простых задач есть ускоренный путь (fast-track) |
| `brainstorm` | Уточнение намерения и требований до начала проектирования |
| `1c-standards` | Обязательные нормы: стандарты кода 1С, БСП, метаданные EDT, тесты, требования к MCP, чек-лист ревью, оптимизация запросов |

### Платформа 1С (что и как писать)

| Скилл | Тема |
|---|---|
| `1c-queries` | Запросы: пакеты, временные таблицы, виртуальные таблицы, RLS и `РАЗРЕШЕННЫЕ` |
| `1c-dcs` | Отчёты на СКД: наборы, ресурсы, параметры, варианты |
| `1c-forms` | Модуль управляемой формы: директивы, серверные вызовы, асинхронность, `Подключаемый_*` |
| `1c-obj-lifecycle` | Модули объектов и наборов записей, подписки, проведение |
| `1c-transactions` | Транзакции, управляемые блокировки, исключения, привилегированный режим |
| `1c-attachable-commands` | Подключаемые команды БСП: печать, отчёты, заполнение |
| `yaxunit-testing` | Решить → написать → запустить → починить тесты YAXUnit; справочник API фреймворка |
| `1c-dev-docs` | Техническая документация для разработчиков и AI в `.docs/` |
| `1c-users-docs` | Пользовательские статьи в `docs/` (только по явному запросу) |

### Инструменты EDT MCP (каким инструментом делать)

`edt-mcp-project-session`, `-code-research`, `-local-fix`, `-metadata`, `-forms`, `-query-dcs`, `-comparison`, `-external-objects`, `-maintenance`, `-runtime-debug`, `-profiling`, `-translation`, `-workmate`. Это безопасные сценарии работы с инструментами EDT-MCP: идентификаторы заданий, предпросмотры, защита от потерянных обновлений, проверка результата.

### Роли субагентов

`1c-code-explorer`, `1c-code-architect`, `1c-code-writer`, `1c-code-reviewer`, `1c-code-simplifier`, `1c-code-test-yaxunit`, `1c-code-test-vanessa`.

Тексты ролей лежат в `skills/1c-feature-dev/roles/`. Если у агента нет нативных субагентов с такими именами, оркестратор передаёт текст роли универсальному субагенту. Нативные адаптеры: `agents/*.md` для Claude Code и `.codex/agents/*.toml` для Codex.

## Соглашение `.docs/`

Скиллы рассчитывают на базу знаний проекта для AI в `.docs/`: `.docs/INDEX.md` → `INDEX.md` главы → страница. Разведка в `1c-feature-dev` начинается с неё, а потом идёт в код. Если `.docs/` нет, скиллы работают по коду и отмечают «пробелы `.docs/`». Как вести базу знаний, описано в скилле `1c-dev-docs`.

## Для пользователей УИТ

Плагин `uit-tracker` (скиллы `uit-tracker-workflow`, `uit-tracker-triage` и роль `ticket-responder`) работает с MCP-сервером трекера конфигурации «Управление IT-отделом 8». Возможности:

- в `1c-feature-dev` задача берётся из трекера по номеру: исполнитель, ветка `feature/<номер>`, итоговый комментарий от «Ассистента», отметки `DoD:`;
- автономный режим: агент сам берёт задачи из очереди;
- пакетный разбор бэклога (`uit-tracker-triage`).

Укажите проект трекера в `AGENTS.md`/`CLAUDE.md`:

```markdown
tracker_project: <символьный код проекта>
```

Без MCP трекера эти шаги в `1c-feature-dev` пропускаются.

## Как устроен репозиторий

Файлы в `skills/`, `agents/` и `.codex/agents/` генерируются экспортом из рабочего проекта автора (баннер `Generated from UIT export`). Список сгенерированных файлов лежит в `.export-manifest.json`. Правки присылайте через issue или PR с описанием: при следующем экспорте их перенесут в исходники. Прямая правка сгенерированного файла перезапишется.

Похожие проекты: [cc-1c-skills](https://github.com/Nikolay-Shirokov/cc-1c-skills) (работа с XML-форматами и конфигуратором), [bsl-ai-toolkit](https://github.com/vgtitov/bsl-ai-toolkit).

## Лицензия

[MIT](LICENSE)
