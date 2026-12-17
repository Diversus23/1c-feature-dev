<!-- Generated from UIT export. Edit upstream, not here. -->
# Обязательный чек-лист BSL

Read before writing, simplifying or reviewing BSL; check every applicable item. Canonical norms: `../rules/1c-rules.md` and `../rules/1c-ssl.md`.

## Code Review Checklist

One list for writing and for reviewing: agents `1c-code-writer`, `1c-code-reviewer`, `1c-code-simplifier` and the main session all check against it, so acceptance criteria never drift from authoring criteria. Every item follows from a rule above; if the wording diverges, the rule wins, not the checklist.

**Data and performance**
- [ ] No queries in loops and no server calls in loops
- [ ] No reference attributes accessed via dot notation — use `ОбщегоНазначения.ЗначениеРеквизитаОбъекта` and its siblings
- [ ] Query result assigned to an intermediate variable; every field aliased with `КАК`
- [ ] Values passed via `УстановитьПараметр()`, never concatenated into the query text
- [ ] Every new or modified query run through `validate_query`
- [ ] Repeated computations in loops cached in a `Соответствие`; lookups in large collections are not linear scans
- [ ] `ПЕРВЫЕ N` used where only a limited number of records is needed
- [ ] Large strings assembled with `Массив` + `СтрСоединить()` or a stream, not by concatenation

**Rights and access**
- [ ] Reading attributes of an RLS-restricted object by an external reference uses `ВыбратьРазрешенные = Истина` or an explicit `ВЫБРАТЬ РАЗРЕШЕННЫЕ`; an `Неопределено` result is handled explicitly
- [ ] Ad-hoc query against an RLS-restricted object verified to have the `Чтение` right in every role that can reach it
- [ ] `УстановитьПривилегированныйРежим(Истина)` scoped to the minimum needed and switched off after the operation

**Transactions and errors**
- [ ] Transaction follows the canonical pattern: no code between `НачатьТранзакцию()` and `Попытка`, rollback first in `Исключение`, logging after the rollback
- [ ] No HTTP calls, e-mail or user interaction inside a transaction
- [ ] Accounted for the code possibly running inside an outer transaction
- [ ] Lock taken before reading the data to be modified; lock order consistent with the rest of the codebase
- [ ] Exceptions are not silently swallowed; re-throwing preserves the stack in intermediate code

**Object lifecycle**
- [ ] Logic sits in the handler that matches its purpose; object attributes are not modified after the write to the database
- [ ] Write handlers and event subscriptions start with the `ОбменДанными.Загрузка` guard
- [ ] A check that must also apply to programmatic and API writes lives in the object module, not only in the form

**Forms**
- [ ] `&НаСервереБезКонтекста` wherever the form context is not needed; server calls batched
- [ ] Event handler registered in `Form.form`, not merely declared in the module
- [ ] `Подключаемый_*` declaration verified against a working example (see `1c-ssl.md`)
- [ ] `РеквизитФормыВЗначение` paired with `ЗначениеВРеквизитФормы`

**Project standards**
- [ ] No `Сообщить()`, no ternary `?()`, no `ё`/`Ё`, no em dash in BSL
- [ ] No Hungarian notation, no global context names, no names shadowing built-in methods
- [ ] No variable declared by assignment shares a name with a common module of the configuration or its extensions, or — in a `&НаСервере` form method — with a form attribute; a new common module's name is checked against existing such variables. The assignment fails only at runtime with «Поле объекта недоступно для записи» (`module-name-collisions.md`)
- [ ] Full names without abbreviations in code, query text and comments
- [ ] User-facing strings built with `СтрШаблон()` + `НСтр()` and extracted into a variable
- [ ] Edits to modules of library objects (SSL (БСП), БИП, БПО, ПТ20) wrapped in `// <<ПРЕФИКС` … `// >>` markers, with the replaced line kept as a comment; no markers in project-owned objects, even around pasted library code (`1c-ssl.md`, «When to apply»)
- [ ] Export methods documented; objects prefixed with `Удалить` left untouched
- [ ] Verified via `get_project_errors`; no ERROR-level problems remain

**Tests**
- [ ] Affected key logic is covered by a test; a bugfix has a regression test that failed before the fix
- [ ] Assertions not weakened to make the run green
