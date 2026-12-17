# Публичный экспорт агентных инструкций УИТ → 1c-feature-dev — план реализации

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Скрипт в репозитории УИТ, который одной командой собирает обобщённую (без специфики УИТ) версию скиллов, правил и ролей в публичный репозиторий `1c-feature-dev`, пригодную для установки в любые агенты.

**Architecture:** Канон остаётся в `it/.agents/`. Экспорт — конвейер чистых функций (вырезание пометок → замены → переписывание ссылок → проверка утечек/ссылок) над белым списком файлов из конфига, плюс генерация нативных адаптеров ролей (Claude `.md`, Codex `.toml`) и запись с манифестом. Публичная структура — только папки скиллов по стандарту Agent Skills; всё, на что ссылается скилл, лежит в его папке, межскилловые ссылки — по имени скилла.

**Tech Stack:** Node.js ≥ 22, ES-модули `.mjs`, `node:test`, без внешних зависимостей.

**Spec:** `docs/superpowers/specs/2026-12-17-public-export-design.md` (в репозитории 1c-feature-dev).

## Global Constraints

- Утилиты УИТ — по `it/.agents/rules/tools.md`: Node ≥ 22, `.mjs`, запуск `node tools/<script>.mjs`, тесты `node --test`, временные фикстуры, `--help`, диагностика в stderr, код ≠ 0 при ошибке, валидация до записи.
- Работа в УИТ — в отдельном worktree `c:\Projects\it-export` на ветке `chore/public-export` от `main`. Рабочую копию `c:\Projects\it` (ветка `bugfix/55051` с незакоммиченными правками пользователя) не трогать. Коммиты в УИТ — только в этой ветке; merge/push — решение пользователя.
- Работа в 1c-feature-dev — на ветке `feature/v2-export`.
- Пометки в исходниках УИТ: `<!-- uit-only -->…<!-- /uit-only -->` (вырезать), `<!-- public: текст -->` (вставить текст публично). Других видов пометок нет.
- После любых правок `.agents/` в УИТ: `node tools/agents/sync.mjs --check` и `node --test tools/agents/` — зелёные.
- Запрещённые шаблоны (вне `skills/uit-*`): `УИТ`, `\bUIT\b`, `Управление IT-отделом`, `it_dev`, `uit3`, `it\.miko`, `\.agents/`, `project-contracts`, `\.docs/(api|web|syncbitrix)`, `syncbitrix`, `ref_[a-z_-]+_[0-9a-f]{8}-`, `edt-mcp-messengers`, `ПользовательАссистент`, `as_assistant`, `tracker-assistant`. В `skills/uit-*` разрешены: `УИТ`, `Управление IT-отделом`, `ПользовательАссистент`, `as_assistant`, `tracker-assistant`.
- Баннер сгенерированных Markdown-файлов (после frontmatter, если он есть): `<!-- Generated from UIT export. Edit upstream, not here. -->`; в `.toml` — `# Generated from UIT export. Edit upstream, not here.`
- Публичная версия плагина — `2.0.0`, лицензия MIT.

## Review Focus

1. Файл с CRLF и BOM (типично для Windows-правок в УИТ) — пометки и ссылки распознаются так же, как в LF; вывод всегда LF без BOM.
2. Незакрытая или вложенная пометка `uit-only` — ошибка с файлом и строкой, а не молчаливое вырезание до конца файла.
3. Ссылка на файл, который не экспортируется и не обёрнут в `uit-only` — ошибка с файлом и строкой, а не битая ссылка в публичной версии.
4. Повторный экспорт без изменений в УИТ — ноль изменений в целевой копии; `--check` код 0.
5. Файл, удалённый из белого списка, — удаляется из целевой копии на следующем экспорте; ручные файлы вне манифеста (README, LICENSE, docs/) не трогаются никогда.

---

## Файловая структура

В `it` (worktree `c:\Projects\it-export`):

| Файл | Ответственность |
|---|---|
| `tools/agents/export-public.mjs` | CLI: аргументы, вызов build/apply, вывод, коды возврата |
| `tools/agents/export-public/transform.mjs` | Чистые функции над текстом одного файла |
| `tools/agents/export-public/build.mjs` | Конфиг + исходники → `Map<целевой путь, текст>`, адаптеры ролей |
| `tools/agents/export-public/apply.mjs` | Сравнение/запись в целевую копию, манифест, `--adopt` |
| `tools/agents/export-public/config.json` | Белый список, карта путей, замены, запреты, `adoptRemove` |
| `tools/agents/export-public/overlay/skills/1c-standards/SKILL.md` | Только-публичный маршрутизатор правил (копируется как есть) |
| `tools/agents/export-public/*.test.mjs` | Тесты |
| `.agents/skills/tracker-workflow/feature-dev.md` | Шаги трекера для `1c-feature-dev` (вынесены из process/phases) |
| `.agents/**` (правки) | Пометки, параметр `tracker_project` |
| `AGENTS.md` | Строка `tracker_project: it_dev` |

В `1c-feature-dev`: сгенерированное `skills/`, `agents/`, `.codex/agents/`, `.export-manifest.json`; ручные `README.md`, `LICENSE`, `CHANGELOG.md`, `CLAUDE.md`, `AGENTS.md`, `.claude-plugin/*.json`.

---

### Task 1: Функции преобразования текста

**Files:**
- Create: `tools/agents/export-public/transform.mjs`
- Test: `tools/agents/export-public/transform.test.mjs`

**Interfaces:**
- Produces:
  - `normalize(text: string) -> string` — убрать BOM, CRLF→LF.
  - `stripMarkers(text: string, file: string) -> string` — вырезать `uit-only` блоки (строчные и многострочные; если блок занимал целые строки — удалить и эти строки), раскрыть `<!-- public: … -->` в `…`. Бросает `ExportError` с `file:line` на незакрытую/вложенную пометку.
  - `applyReplacements(text: string, rules: {pattern: string, flags?: string, with: string}[]) -> string`.
  - `rewriteRefs(text: string, ctx: {file: string, sourceFile: string, ownerSkill: string|null, resolve: (sourcePath: string) => string|null}) -> string` — находит ссылки двух видов: пути в обратных кавычках, начинающиеся с `.agents/`, и Markdown-ссылки `[t](rel)` на `.md`-файлы (rel — от `sourceFile`). Для каждой: `resolve(путь в УИТ от корня)` → целевой путь в публичном репо или `null`. Если цель в `skills/<ownerSkill>/` — подставить относительный путь от `file`; если в другом скилле `skills/<s>/<rest>` — заменить ссылку на текст ``скилл `<s>`, файл `<rest>` `` (для `<rest> = SKILL.md` — просто ``скилл `<s>` ``); если `null` — `ExportError` `file:line: unexported reference <путь>`. Пути, не начинающиеся с `.agents/` и не являющиеся Markdown-ссылками, не трогает.
  - `findForbidden(text: string, file: string, patterns: string[], allow: string[]) -> string[]` — список `file:line: forbidden "<pattern>"`.
  - `class ExportError extends Error`.

- [ ] **Step 1: Написать падающие тесты** в `transform.test.mjs`:
  - `normalize` убирает `\uFEFF` и `\r\n`.
  - `stripMarkers('a\n<!-- uit-only -->\nb\n<!-- /uit-only -->\nc\n')` → `'a\nc\n'`; строчный `'x <!-- uit-only -->y<!-- /uit-only --> z'` → `'x  z'`; `'<!-- public: Общий текст -->'` → `'Общий текст'`; незакрытый блок → `ExportError`, сообщение содержит `f.md:2`; вложенный `uit-only` → `ExportError`.
  - `rewriteRefs` с `resolve` из таблицы `{'.agents/rules/1c-rules.md': 'skills/1c-standards/rules/1c-rules.md', '.agents/skills/1c-feature-dev/process.md': 'skills/1c-feature-dev/process.md'}`:
    - в `skills/1c-feature-dev/phases/01-understand.md` (owner `1c-feature-dev`) `` `.agents/skills/1c-feature-dev/process.md` `` → `` `../process.md` ``;
    - там же `` `.agents/rules/1c-rules.md` `` → ``скилл `1c-standards`, файл `rules/1c-rules.md` ``;
    - `[x](../../rules/1c-rules.md)` при `sourceFile='.agents/skills/1c-queries/SKILL.md'` → ``скилл `1c-standards`, файл `rules/1c-rules.md` ``;
    - `` `.agents/references/project-contracts.md` `` (resolve → null) → `ExportError` с `:line`;
    - `` `process.md` `` и `` `.docs/INDEX.md` `` не меняются.
  - `findForbidden('ok\nпроект УИТ\n', 'f.md', ['УИТ'], [])` → `['f.md:2: forbidden "УИТ"']`; с `allow=['УИТ']` → `[]`.
- [ ] **Step 2:** `node --test tools/agents/export-public/transform.test.mjs` → FAIL (модуль не найден).
- [ ] **Step 3:** Реализовать функции по интерфейсам выше. Номер строки считать по нормализованному тексту до вырезания (для `stripMarkers`) и по текущему тексту (для `rewriteRefs`, `findForbidden`).
- [ ] **Step 4:** Тест → PASS.
- [ ] **Step 5:** Commit `feat(tools): text transforms for public agents export`.

### Task 2: Сборка выходных файлов и адаптеров ролей

**Files:**
- Create: `tools/agents/export-public/build.mjs`, `tools/agents/export-public/config.json` (начальная версия), `tools/agents/export-public/overlay/skills/1c-standards/SKILL.md` (заготовка, наполняется в Task 5)
- Test: `tools/agents/export-public/build.test.mjs`

**Interfaces:**
- Consumes: всё из Task 1.
- Produces: `buildOutputs(root: string, config: Config) -> {outputs: Map<string,string>, errors: string[]}`; `type Config` — форма `config.json`:

```json
{
  "map": [
    {"from": ".agents/skills/1c-feature-dev/", "to": "skills/1c-feature-dev/"},
    {"from": ".agents/rules/1c-rules.md", "to": "skills/1c-standards/rules/1c-rules.md"},
    {"from": ".agents/skills/COMMON.md", "to": ["skills/edt-mcp-project-session/COMMON.md", "..."]}
  ],
  "exclude": [".agents/skills/tracker-triage/DESIGN.md", ".agents/skills/tracker-triage/state/"],
  "roles": [{"from": ".agents/roles/1c-code-writer.md", "skill": "1c-feature-dev"}],
  "overlay": "tools/agents/export-public/overlay",
  "replacements": [{"pattern": "в этом 1C-проекте \\(УИТ\\)", "with": "в 1C-проекте"}],
  "forbidden": ["УИТ", "..."],
  "allow": {"skills/uit-": ["УИТ", "..."]},
  "adoptRemove": ["rules/", "agents/", "skills/1c-docs/"]
}
```

  Правила `buildOutputs`: `map` с `/` на конце — префиксное отображение каталога; файл попадает в выход, если не в `exclude`. Роль копируется в `skills/<skill>/roles/<name>.md` и дополнительно генерирует `agents/<name>.md` (frontmatter `name`, `description`, `color` из роли + баннер + тело, переписанное с `ownerSkill=null`) и `.codex/agents/<name>.toml` (`name`, `description`, `developer_instructions` = то же тело; строки через `JSON.stringify`, как в `sync.mjs`). `ownerSkill` файла — второй сегмент целевого пути `skills/<owner>/…`. Конвейер на файл: `normalize → stripMarkers → applyReplacements → rewriteRefs → findForbidden(allow по префиксу пути) → баннер`. Ошибки собираются со всех файлов, не останавливаются на первой. Overlay копируется без преобразований, но проходит `findForbidden`. `resolve` строится по `map`+`roles`.
- [ ] **Step 1: Падающие тесты** на временной фикстуре (`fs.mkdtempSync`): мини-`.agents` с двумя скиллами, правилом, ролью, `COMMON.md`, файлом в `exclude`, overlay.
  - выход содержит `skills/a/SKILL.md`, `skills/1c-standards/rules/r.md`, `skills/a/roles/role-x.md`, `agents/role-x.md`, `.codex/agents/role-x.toml`, `COMMON.md` в обеих целях, файл overlay; не содержит исключённого;
  - `agents/role-x.md` начинается с `---\nname: role-x\n`, содержит баннер, не содержит `.agents/`;
  - `.toml` парсится построчно: `name = "role-x"`;
  - запрещённое слово в `skills/a/SKILL.md` → `errors` содержит `skills/a/SKILL.md:`; то же слово в `skills/uit-t/SKILL.md` с allow → нет ошибки;
  - два файла с ошибками → обе ошибки в `errors`;
  - исходник с BOM и CRLF, содержащий блок `uit-only` и ссылку `` `.agents/rules/r.md` `` → блок вырезан, ссылка переписана, в выходе нет `\r` и `﻿`.
- [ ] **Step 2:** `node --test tools/agents/export-public/build.test.mjs` → FAIL.
- [ ] **Step 3:** Реализовать `buildOutputs`. Начальный `config.json` — полный белый список из спеки: скиллы `1c-feature-dev`, `1c-queries`, `1c-dcs`, `1c-forms`, `1c-obj-lifecycle`, `1c-transactions`, `1c-attachable-commands`, `1c-dev-docs`, `1c-users-docs`, `yaxunit-testing`, `brainstorm`, 13 `edt-mcp-project-*` (те же имена), `tracker-workflow`→`uit-tracker-workflow`, `tracker-triage`→`uit-tracker-triage`; правила `1c-rules`, `1c-ssl`, `1c-edt-metadata`, `1c-tests`, `mcp-requirements`, `common-rules` → `skills/1c-standards/rules/`, `tracker-workflow` → `skills/uit-tracker-workflow/rules/`; справочники `1c-code-examples`, `1c-review-checklist`, `1c-ssl-reference`, `edt-database`, `edt-research`, `edt-write`, `query-optimization`, `task-routing` → `skills/1c-standards/references/`; роли `1c-code-{explorer,architect,writer,reviewer,simplifier,test-yaxunit,test-vanessa}` → `1c-feature-dev`, `ticket-responder` → `uit-tracker-workflow`; `.agents/INDEX.md` → `skills/1c-standards/SKILL.md` **не** отображать (его заменяет overlay), но `resolve('.agents/INDEX.md')` → `skills/1c-standards/SKILL.md`; запреты и allow — из Global Constraints; `adoptRemove`: `rules/`, `agents/`, `skills/1c-docs/`.
- [ ] **Step 4:** Тест → PASS.
- [ ] **Step 5:** Commit `feat(tools): build public export outputs and role adapters`.

### Task 3: Запись, манифест, CLI

**Files:**
- Create: `tools/agents/export-public/apply.mjs`, `tools/agents/export-public.mjs`
- Test: `tools/agents/export-public/apply.test.mjs`

**Interfaces:**
- Consumes: `buildOutputs` (Task 2).
- Produces:
  - `applyOutputs(target: string, outputs: Map<string,string>, opts: {check: boolean, adopt: boolean, adoptRemove: string[]}) -> {written: string[], removed: string[], drift: string[]}`. Манифест `<target>/.export-manifest.json` = `{"generatedBy": "tools/agents/export-public.mjs", "files": [отсортированные пути]}`. Удаляются только пути из старого манифеста, отсутствующие в новых `outputs`; при `adopt` — дополнительно всё под `adoptRemove`, что не входит в `outputs`. При `check` ничего не пишет, `drift` = пути, которые были бы записаны/удалены, включая сам манифест. Перед записью: `target` существует и содержит `.git`, иначе ошибка. Пути вне `target` (после `path.resolve`) — ошибка.
  - CLI: `node tools/agents/export-public.mjs <target> [--check] [--adopt] [--help]`. При `errors` из build — печать всех в stderr, код 1, ничего не пишет. `--check` с `drift` — список в stderr, код 1. Успех — краткая сводка JSON в stdout `{"written":N,"removed":M}`.
- [ ] **Step 1: Падающие тесты** (временный `target` с пустым `.git/`):
  - первый `applyOutputs` пишет файлы и манифест; второй с теми же `outputs` → `written=[]`, `removed=[]`;
  - убрали путь из `outputs` → он удалён и исчез из манифеста; ручной `README.md` в `target` не тронут;
  - `adopt` с `adoptRemove=['rules/']` удаляет `rules/old.md`, не трогает `README.md`; без `adopt` — не удаляет;
  - `check` после ручной правки сгенерированного файла → `drift` содержит его, файл не перезаписан;
  - `target` без `.git` → ошибка; путь `../x.md` в `outputs` → ошибка.
- [ ] **Step 2:** `node --test tools/agents/export-public/apply.test.mjs` → FAIL.
- [ ] **Step 3:** Реализовать `applyOutputs` и CLI.
- [ ] **Step 4:** `node --test tools/agents/` → PASS (все тесты УИТ, включая старые).
- [ ] **Step 5:** Commit `feat(tools): export-public CLI with manifest and adopt`.

### Task 4: Вынести шаги трекера из `1c-feature-dev`; параметр проекта трекера

**Files:**
- Create: `.agents/skills/tracker-workflow/feature-dev.md`
- Modify: `.agents/skills/1c-feature-dev/process.md` (раздел «Текущий исполнитель в трекере»), `.agents/skills/1c-feature-dev/phases/01-understand.md` (шаг 0), `.agents/skills/1c-feature-dev/phases/04-accept.md` (шаг 8 и перенос в секцию), `.agents/skills/tracker-workflow/SKILL.md` (таблица маршрутов), все файлы `.agents/skills/tracker-workflow/*`, `.agents/skills/tracker-triage/SKILL.md`, `.agents/rules/tracker-workflow.md`, `AGENTS.md`

**Interfaces:**
- Produces: `tracker-workflow/feature-dev.md` с тремя разделами — «Шаг A. Исполнитель» (бывший раздел process.md), «Шаг B. Задача и ветка» (бывший шаг 0 фазы 1, включая нужную часть `git-workflow.md` про `bugfix/<номер>`/`feature/<номер>`), «Шаг C. Итог в трекер» (бывший шаг 8 фазы 4 и перенос в секцию). Параметр `tracker_project` — строка `tracker_project: <код>` в `AGENTS.md`/`CLAUDE.md` целевого проекта; если не задана — спросить пользователя.

- [ ] **Step 1:** Перенести текст шагов в `feature-dev.md` дословно, заменив `it_dev` на «проект из `tracker_project`». Ссылку на `git-workflow.md` в шаге B обернуть в `uit-only`, а рядом `<!-- public: … -->` с двумя строками правила имён веток.
- [ ] **Step 2:** В `process.md`, фазах 1 и 4 заменить перенесённый текст одной строкой: «Если в сессии доступен MCP трекера (инструмент `whoami` сервера трекера) — выполни шаг A/B/C из `.agents/skills/tracker-workflow/feature-dev.md`; иначе пропусти и работай без трекера (папка артефактов — короткий slug задачи).» В УИТ поведение то же: трекер подключён всегда.
- [ ] **Step 3:** В `tracker-workflow/*`, `tracker-triage/SKILL.md`, `rules/tracker-workflow.md` заменить `it_dev` на ссылку на `tracker_project`; fallback-ref проекта в `tracker-triage` обернуть в `uit-only`. Командные соглашения (`uit3`, исходники MCP-сервера в этом репозитории, конкретное имя секции «Тестирование», путь `.agents/state/…`) — в `uit-only` с `public:`-альтернативой там, где без неё смысл ломается (секция → «секция тестирования проекта, если есть»; state → `.agents/state/tracker-triage/progress.json` остаётся, т.к. `.agents/` — каталог проекта пользователя: заменить на `<!-- public: .tracker-triage/progress.json -->`).
- [ ] **Step 4:** Добавить в `AGENTS.md` (раздел про трекер или «Начало») строку `tracker_project: it_dev`.
- [ ] **Step 5:** `node tools/agents/sync.mjs` (перегенерировать адаптеры), затем `node tools/agents/sync.mjs --check` и `node --test tools/agents/` → PASS.
- [ ] **Step 6:** Commit `refactor(agents): move tracker steps of 1c-feature-dev to tracker-workflow; tracker_project parameter`.

### Task 5: Пометки и `1c-standards` — до зелёного экспорта

**Files:**
- Modify: экспортируемые файлы `.agents/**` из белого списка (только добавление пометок и нейтральные формулировки), `tools/agents/export-public/config.json` (`replacements`), `tools/agents/export-public/overlay/skills/1c-standards/SKILL.md`

**Interfaces:**
- Consumes: CLI (Task 3).
- Produces: `node tools/agents/export-public.mjs c:/Projects/1c-feature-dev --check` без ошибок build (drift допустим — целевая копия ещё старая).

- [ ] **Step 1:** Написать overlay `1c-standards/SKILL.md`: frontmatter `name: 1c-standards`, `description: "Use before reading, writing or reviewing 1C BSL, queries, metadata or tests: mandatory 1C coding norms, SSL usage, EDT metadata rules, test rules, MCP requirements and review checklist."`; тело — таблица «Перед действием → прочитай» по образцу `.agents/INDEX.md` (строки BSL/MCP, бизнес-логика/тесты, метаданные), только с путями `rules/…`, `references/…` внутри скилла и ссылками на скиллы по имени (`yaxunit-testing`, `edt-mcp-project-*`, `1c-dev-docs`). Без строк про REST API, CSS/JS, RTK, `tools/`, git, changelog.
- [ ] **Step 2:** Запустить `--check`, взять первый блок ошибок, исправить пометками/`replacements`, повторить. Порядок: сначала `unexported reference` (решение для каждой: обернуть в `uit-only`, добавить файл в белый список, либо сменить формулировку), затем `forbidden`. Специфичные для УИТ примеры кода (имена объектов УИТ в примерах) — заменять нейтральными через `public:`, не удалять пример целиком. Описания frontmatter («in this 1C project (УИТ)», «in UIT») — только через `replacements`.
- [ ] **Step 3:** В `1c-dev-docs` обернуть главы `api/`, `web/`, `syncbitrix/` в `uit-only`.
- [ ] **Step 4:** Проверить `edt-mcp-project-workmate` по https://github.com/DitriXNew/EDT-MCP/blob/master/docs/tools/README.md: если `ask_workmate` нет в публичном списке — убрать скилл из `config.json` и ссылки на него из overlay.
- [ ] **Step 5:** `node tools/agents/sync.mjs --check`, `node --test tools/agents/`, `export-public.mjs … --check` (ошибок build нет) → зелёные. Прочитать в выводе build 3–4 случайных файла (`agents/1c-code-writer.md`, `skills/1c-feature-dev/phases/01-understand.md`, `skills/1c-queries/SKILL.md`, `skills/uit-tracker-workflow/feature-dev.md`) — текст связный, ссылки осмысленные.
- [ ] **Step 6:** Commit `chore(agents): public export markers`.

### Task 6: Первый экспорт и ручные файлы публичного репозитория

**Files (в `c:\Projects\1c-feature-dev`, ветка `feature/v2-export`):**
- Generated: `skills/**`, `agents/*.md`, `.codex/agents/*.toml`, `.export-manifest.json`
- Create: `LICENSE` (MIT, `Copyright (c) 2026 Barilko Vitaly`), `CHANGELOG.md`, `AGENTS.md`
- Modify: `README.md`, `CLAUDE.md`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.gitignore`

- [ ] **Step 1:** `git switch -c feature/v2-export`; `node c:/Projects/it-export/tools/agents/export-public.mjs c:/Projects/1c-feature-dev --adopt` → код 0. `git status` — удалены `rules/`, старые `agents/*.md`, `skills/1c-docs/`; `docs/` не тронут.
- [ ] **Step 2:** Проверить формат плагинов: (а) Claude Code — поддерживают ли `plugin.json`/`marketplace.json` перечисление подмножества `skills`/`agents` для второго плагина `uit-tracker` из того же репозитория (документация Claude Code plugins / `claude-code-guide`); (б) Codex — формат манифеста плагина для `codex plugin marketplace add`. Если подмножество поддерживается — два плагина: `1c-feature-dev` (всё, кроме `skills/uit-*` и `agents/ticket-responder.md`) и `uit-tracker`; иначе один плагин, а `uit-*` инертны без MCP трекера (в README так и сказать). Codex-манифест добавить, только если формат подтверждён документацией.
- [ ] **Step 3:** Обновить `.claude-plugin/*.json`: версия `2.0.0`, описание «4-фазный воркфлоу…»; `README.md` (рус.): что это, требования (EDT + EDT-MCP обязательны для BSL), установка тремя каналами (`npx skills add Diversus23/1c-feature-dev` с примерами `--skill` и `-a codex claude-code cursor`; плагин Claude; Codex), фрагмент для `AGENTS.md`/`CLAUDE.md` целевого проекта («Перед работой с 1С загрузи скилл `1c-standards`»; `tracker_project: <код>` для пользователей УИТ), соглашение `.docs/`, список скиллов и ролей, раздел «Для пользователей УИТ», «Как устроено: файлы генерируются экспортом, правки — через issue/PR в описание, не в сгенерированные файлы». `CLAUDE.md` и новый `AGENTS.md` — короткое описание структуры для агентов, работающих с этим репо. `CHANGELOG.md` — `2.0.0`: 4 фазы, новые скиллы, роли test-yaxunit/test-vanessa вместо test-generator, `1c-dev-docs`/`1c-users-docs` вместо `1c-docs`, мультиагентная установка, MIT.
- [ ] **Step 4:** Повторный `export-public.mjs … --check` → код 0 (идемпотентность). Проверка утечек по всему репо, кроме `docs/superpowers/`: `grep -rnE 'it_dev|uit3|it\.miko|\.agents/|project-contracts|edt-mcp-messengers|ref_[a-z_-]+_[0-9a-f]{8}-' --exclude-dir=.git --exclude-dir=docs .` → пусто.
- [ ] **Step 5:** Установка в чистый временный каталог: `npx skills add c:/Projects/1c-feature-dev --list` перечисляет все скиллы; `npx skills add c:/Projects/1c-feature-dev --skill 1c-queries -a codex claude-code -y` в `mktemp -d` создаёт `.agents/skills/1c-queries/SKILL.md`. В установленной папке нет ссылок `../` наружу: `grep -rn '\.\./\.\./' <tmp>/.agents/skills` → пусто.
- [ ] **Step 6:** Commit в 1c-feature-dev: `feat!: v2.0.0 — export from UIT, Agent Skills layout, multi-agent install, MIT` (в теле — хэш коммита УИТ-источника). Push/PR — по решению пользователя.
