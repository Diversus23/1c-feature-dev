<!-- Generated from UIT export. Edit upstream, not here. -->
# SSL (БСП / BSL Standard Library) Rules

Normative core: read in full for the BSL route. Catalogs, regression history and code samples are loaded only by the explicit topic triggers below.

## Core Principle

**ALWAYS check if SSL / БСП has an existing solution before writing custom code.** Writing custom code when SSL (БСП) provides a solution is technical debt.

## Workflow for New Functionality

1. **Search SSL first** — use available MCP-tools for:
   - Search for common BSL modules by name
   - Get module details (export methods, properties)
   - Search for examples of usage in the code base
2. **Check existing patterns** — search through EDT MCP (`search_in_code`) to find similar tasks solved in the project
3. **Use SSL if available** — it is tested, optimized, and maintained
4. **Only then write custom code** — and document why SSL was not suitable

## Selecting library modules and functions

Before choosing a library module or writing a custom utility, read `../references/1c-ssl-reference.md`, sections Key SSL Modules, Key Utility Functions and Module Suffix Convention. Use existing library solutions; the catalog includes client/server search order and session-cache guidance.

## `Подключаемый_*` Handlers in Forms (SSL / library extension points)

When you paste a library extension point into a form module (SSL, ИПП/БИП, ПТ20 and the like), the library calls the form method **by its name as a string**. Neither the platform nor EDT links that literal to your form module, so a wrong declaration compiles cleanly, passes `get_project_errors`, and fails only at runtime. Get the declaration right by hand — the three mechanisms have **different** requirements:

| Mechanism used by the library | `Экспорт` | Parameters | Compilation directive |
|---|---|---|---|
| `Новый ОписаниеОповещения(ИмяПроцедуры, Форма)` | **required** | **required**: `(Результат, ДополнительныеПараметры)` | `&НаКлиенте` |
| `Форма.ПодключитьОбработчикОжидания(ИмяПроцедуры, …)` | not required | none | `&НаКлиенте` only. A `&НаСервере` target is rejected at attach time (platform 8.5, compatibility mode 8.5.1: «Недопустимое значение параметра (параметр номер '1')»); for a deferred contextual server call attach a client procedure that calls a `&НаСервере` one (std636). The one SSL form that attaches a server target (`ИзменениеСостоянийОригиналовПервичныхДокументов`) is a known latent defect, not a pattern: SSL's own demo forms declare the same handler as a client procedure that calls a server one |
| Direct call `Форма.Метод(...)` from a client common module | required | as declared by the caller | `&НаКлиенте` or `&НаСервере` (a server method turns into a contextual server call) |

`ОписаниеОповещения` fails **in the constructor** — before any waiting starts — with «Не найден экспортируемый метод: <имя>», so the whole `ПриОткрытии` blows up and the feature never runs. The constructor checks only that an exported method exists; it does **not** check the parameter count, so a handler with the wrong arity survives construction and dies later, on the actual callback. Both halves must be right at once.

Before investigating callback failures or updating a library integration, read `../references/1c-ssl-reference.md`, Handler regression history: static checks did not detect these regressions.

Before pasting an extension-point block, compare the declaration with the same handler in a form that already works — the configuration usually contains dozens of correct copies. After a library update, compare how the library calls form methods before and after it, and re-check every changed call against the form declarations.

## SSL Modification Markers (`// <<ПРЕФИКС ... // >>`)

`ПРЕФИКС` below stands for your project's short marker prefix (for example `// <<ACME`); pick one and use it consistently across the configuration.


Any change to a module of an object that belongs to a library — SSL (БСП), БИП, БПО, ПТ20 (Telephony) and other supplied libraries — **must** be wrapped in markers. A library update brings a new vendor version of exactly these objects; the markers make project-specific patches easy to locate and re-apply when merging it. Project-owned objects get **no** markers — see «When to apply».

### Marker format

- Opening: `// <<ПРЕФИКС` (no space between `<<` and the prefix — that is the established form in this codebase). Optional short note via space or ` - `: `// <<ПРЕФИКС - Расширен список адресатов`
- Closing: `// >>` (no project name)
- For a single-line change (e.g. modified signature, one tweaked line) a trailing marker is allowed: `Процедура ПолучениеИОтправкаЭлектронныхПисем(...) Экспорт // <<ПРЕФИКС`. No `// >>` needed in that case
- Markers are merge metadata, not change-log comments. Do not put ticket numbers, dates, authors, or history in them — git tracks that

### Preserving the original SSL code

When a SSL line is **replaced or deleted**, keep the original commented out inside the block. On SSL upgrade this lets the developer see exactly which line was replaced and with what. See [Replacement](../references/1c-ssl-reference.md#replacement).

For pure **additions** (no SSL line is replaced), wrap the new code as shown in [Addition](../references/1c-ssl-reference.md#addition).

For pure **deletions** keep the SSL line commented out inside markers, with no replacement.

### When to apply

Ownership of the object decides, not the origin of the code: ask whose object the module belongs to, not where the lines came from.

- **Markers required** — modules of library objects: SSL (`СтандартныеПодсистемы.*`, `ОбщегоНазначения`, `Пользователи`, `РаботаСФайлами`, etc.), БИП (`ПроверкаКонтрагентов*`, `РаботаСКонтрагентами*`), БПО, ПТ20 (Telephony), including the libraries' `*Переопределяемый` modules.
- **No markers** — objects created in the project: documents, catalogs, registers and their forms, and common modules that the project itself created. This holds even when the code came from a library: an integration block or a `Подключаемый_*` handler pasted into our form from the SSL/БИП embedding instructions is our code. Our objects are not part of the vendor's delivery: there is no vendor version to merge against, so a marker protects nothing, and a commented-out "original" only clutters the module. What keeps such code working across a library update is the contract check from the `Подключаемый_*` section above.
- **Existing markers in project-owned objects are not a precedent.** Some project forms may carry markers left by earlier work. Do not mark a new edit "for consistency" with them; remove them only when asked.
- **Ownership unclear** — library objects are not limited to `Subsystems/СтандартныеПодсистемы`: БИП, БПО, payments, СПАРК and Новости live in their own top-level subsystems. Infrastructure, integrations, equipment, payments and data exchange are usually library objects; the project's own business domain is ours. Still unsure — ask the user instead of guessing.

Before editing a library module, read `../references/1c-ssl-reference.md`, Marker examples. The marker ownership and preservation rules above remain mandatory; examples are not precedent for project-owned objects.
