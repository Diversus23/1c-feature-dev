<!-- Generated from UIT export. Edit upstream, not here. -->
# 1C Coding Rules

Normative core: read in full for every BSL route. Examples are loaded by topic below; the mandatory writing/review checklist has its own explicit trigger.

## Comments
- Prefer self-documenting code over comments. Avoid comments that simply repeat what the code does
- Comments are appropriate only when they add value: explaining motivation, describing non-trivial algorithms or constraints/side effects, marking technical debt, or providing context that cannot be expressed clearly in code
- Do not write tracker ticket numbers (`T-48299`, `(T-NNN)`, etc.) in BSL comments. Ticket numbers belong to the commit/PR and rot quickly in code. If context is needed, explain *why* the change was made, not *which ticket* it came from. Exception — SSL modification markers `// <<ПРЕФИКС` (see `1c-ssl.md`), which serve a different purpose and still carry no ticket numbers

## Code Quality
- After any code edit, perform an internal code review (style, readability, correctness, edge cases, security, concurrency, best practices). If issues are found, fix them and repeat the cycle until the code is clean, correct, and stable
- Check code for concurrency issues and proper use of locks/transactions. Always consider whether an external transaction exists (e.g., object write transaction)
- Module region purposes: `ПрограммныйИнтерфейс` — public, `СлужебныйПрограммныйИнтерфейс` — private, `СлужебныеПроцедурыИФункции` — protected
- Before writing code, check common modules and manager modules for existing export methods to avoid duplicating logic
- When writing queries, verify metadata attributes (existence, names, types) used in the query
- Start query text on a new line after `Запрос.Текст =`; before formatting a query, read [Query formatting](../references/1c-code-examples.md#query-formatting) for the indentation example.

- Do not use `Сообщить()`. Use `ОбщегоНазначения.СообщитьПользователю` (server-side) or `ОбщегоНазначенияКлиент.СообщитьПользователю` (client-side) instead
- Use `ОбработкаОшибок.*` instead of deprecated global error methods (`DeprecatedMethods8317`). Example: `ОбработкаОшибок.ПодробноеПредставлениеОшибки()` instead of `ПодробноеПредставлениеОшибки()`
- Use a 120-character line limit where the line can be correctly wrapped
- Keep procedures/functions under 200 lines; if over 100, consider decomposition. When adding new code to a common module, prefer creating a new focused module if the existing one already exceeds ~3000 lines. This applies to new code only — do not refactor existing large modules unless explicitly requested
- In form modules, minimize client-server round trips
- In form modules, methods can have the following compilation directives: `&НаКлиенте`, `&НаСервере` (with form context), `&НаСервереБезКонтекста` (without form context — preferred, as it does not transfer form context to the server), `&НаКлиентеНаСервереБезКонтекста`
- In form modules, prefer `Асинх` over `ОписаниеОповещения` where an async equivalent method exists, except in cancellable events (`ПередЗаписью`, `ПередЗакрытием`): `Отказ` is set before an async handler answers, so use the classic notification scheme there (see `1c-forms`)
- Always use an intermediate variable for query results: `РезультатЗапроса = Запрос.Выполнить()`. Do not chain calls like `Запрос.Выполнить().Выгрузить()` or `Запрос.Выполнить().Выбрать()`
- Always alias query fields with `КАК`, e.g. `Контрагенты.ИНН КАК ИНН`
- Avoid queries inside loops. Use batch queries and temporary tables instead
- Cache repeated calculations in loops (catalog lookups, attribute retrieval, same-algorithm computations) using `Соответствие` for performance optimization
- Do not access reference attributes via dot notation — this fetches the entire object from the database. For example: `Контрагент.ИНН` — incorrect (if `Контрагент` is a reference), `ОбщегоНазначения.ЗначениеРеквизитаОбъекта(Контрагент, "ИНН")` — correct. Available methods: `ОбщегоНазначения.ЗначениеРеквизитаОбъекта`, `ОбщегоНазначения.ЗначенияРеквизитовОбъекта`, `ОбщегоНазначения.ЗначениеРеквизитаОбъектов`
- Reading attributes of an RLS-restricted object (`Документ.Задание` and other objects with record-level restrictions) by a reference obtained from outside the current object (`Родитель`, a register dimension, a form parameter, an API argument) MUST use `ВыбратьРазрешенные = Истина` in `ОбщегоНазначения.ЗначениеРеквизитаОбъекта`/`ЗначенияРеквизитовОбъекта`/`ЗначениеРеквизитаОбъектов`, or an explicit `ВЫБРАТЬ РАЗРЕШЕННЫЕ` query. The default (`Ложь`) strips `РАЗРЕШЕННЫЕ` from the query, and the platform throws «недостаточно прав на исполнение операции над базой данных» on a restricted row — crashing the calling form or write. `Истина` returns `Неопределено` for a restricted or dead reference — handle it explicitly (mask, skip, or deny), never assume the fields are filled. Integrity checks that must see the full chain regardless of the user's rights (cycle guards, cascade updates) use privileged mode instead of `РАЗРЕШЕННЫЕ` — filtering there would silently break the check
- The `РАЗРЕШЕННЫЕ` rule above is not limited to reading a single attribute by reference — it applies to **any** ad-hoc query against an RLS-restricted object (reports, batch processing, list-building code). And `ВЫБРАТЬ РАЗРЕШЕННЫЕ` does **not** substitute for the `Чтение` (Read) role right on the object: it row-filters by RLS conditions, it does not grant the right itself. If the current user's roles have no `Чтение` on the queried object/register at all, the platform throws «недостаточно прав на исполнение операции над базой данных» regardless of `РАЗРЕШЕННЫЕ` — the query does not degrade to an empty result. Before writing a query against an object a role may lack `Чтение` on, verify the right exists in every role that can reach the query, or split execution: gate the row set under the user's rights with `РАЗРЕШЕННЫЕ` against sources the role can read, then enrich privileged and strictly scoped to the keys the gate already returned (example: `Reports/РасчетныйЛисток/Forms/ФормаОтчета/Module.bsl`, `ВыполнитьЗапрос`)
- Do not build user-facing strings with concatenation (`+`). Use `СтрШаблон()` with `НСтр()` and extract the result into a variable before passing it as an argument. This improves readability, localizability, and keeps function calls clean

- Do not use ternary operators: `ИНН = ?(Контрагент.ИНН <> "", Контрагент.ИНН, "Не указан")`
- Do not use Hungarian notation for variables. Example: `МассивКонтрагентов` — incorrect, `Контрагенты` — correct.
- Use full names for metadata objects, attributes, variables, and query aliases (`КАК`) in BSL code, query text, and comments. Do not abbreviate to acronyms, even when the acronym is widely used in the industry or domain. Example: `АктВыполненныхРабот` — correct, `АВР` — incorrect.
- Do not use 1C global context names for variables (`Документы`, `Справочники`, `Пользователи`, `Регистры`, `Метаданные`, `Константы`, etc.). This creates name collisions and reduces readability.
- Do not name procedures, functions, or variables with names that match 1C built-in global context methods and functions (`Выполнить`, `ЗначениеЗаполнено`, `Тип`, `Строка`, `Число`, `Дата`, `Формат`, `Мин`, `Макс`, `Цел`, `Окр`, `Вычислить`, `ОписаниеОшибки`, `ПолучитьФорму`, `Подключить`, etc.). This shadows built-in functions, causes EDT errors, and produces unpredictable behavior. If a domain concept matches a built-in name, add a qualifying suffix — e.g. `ВыполнитьШаг` instead of `Выполнить`.
- Do not use `Попытка...Исключение` for database read/write operations without justified transaction management needs.
- Do not use `ЗаписьЖурналаРегистрации()` unless explicitly requested by the user.
- Do not compare boolean values to `Истина`/`Ложь` — use boolean expressions directly. Example: `Если Активен Тогда` instead of `Если Активен = Истина Тогда`.
- Use query parameters (`Запрос.УстановитьПараметр()`) instead of string concatenation to prevent injection and improve performance.
- Use `ПЕРВЫЕ N` when only a limited number of records is needed.
- Use `УстановитьПривилегированныйРежим(Истина)` sparingly and only when necessary. Always disable after the operation: `УстановитьПривилегированныйРежим(Ложь)`
- Use `ЗаполнитьЗначенияСвойств()` for bulk property assignment
- For lookups in large collections, use `Соответствие` (O(1)) instead of array iteration (O(n))
- Document public procedures and functions: purpose, parameters, return value
- Don't use letter "ё" (U+0451) or "Ё" (U+0401) in BSL code — use "е" or "Е" instead. The same applies to user documentation (`docs/`): see `1c-users-docs`, section «Буква «ё» не используется»
- Don't use em dash "—" (U+2014) in BSL code — use hyphen-minus "-" (U+002D)

## Transactions (Canonical Pattern)
- `НачатьТранзакцию()` immediately before `Попытка`. Between them — NO code
- `ЗафиксироватьТранзакцию()` — LAST statement before `Исключение`
- `ОтменитьТранзакцию()` — FIRST statement in `Исключение` (before logging!)
- `ЗаписьЖурналаРегистрации` AFTER `ОтменитьТранзакцию()` (otherwise lost on rollback)
- Always `ВызватьИсключение` after logging (propagate to caller)
- Minimize transaction duration — no HTTP calls, heavy queries, or user interaction inside
- No code between `ЗафиксироватьТранзакцию()` and `Исключение`


## Locking
- `БлокировкаДанных` — BEFORE reading data inside transaction to prevent race conditions (read-lock-modify-write)
- `ЗаблокироватьДанныеДляРедактирования(Ссылка)` — for programmatic object modification (prevents lost update)
- Lock order must be consistent across codebase to prevent deadlocks

## Exception Re-throwing
- `ВызватьИсключение;` (no parameter) — preserves original stack trace. Use in intermediate code
- `ВызватьИсключение "Текст";` — creates NEW exception, original stack lost. Use on user boundary
- `КраткоеПредставлениеОшибки()` — for user messages, `ПодробноеПредставлениеОшибки()` — for logs

## String Performance
- In loops use `Массив` + `СтрСоединить()` instead of `+` concatenation — O(N) vs O(N²)

- Do not concatenate large strings (HTML templates, CSS) with `+`. Use `ПотокВПамяти` + `ЗаписьТекста.ЗаписатьСтроку()` or `Массив` + `СтрСоединить()`. For HTML assembly prefer stream methods (`РаботаСВебСервер.ОткрытьDiv`, `ДобавитьHTML`, etc.)

## Date Functions
- Use `ТекущаяДатаСеанса()` instead of `ТекущаяДата()` — correct timezone handling

## Form Module Patterns
- Prefer `&НаСервереБезКонтекста` over `&НаСервере` — avoids serializing entire form context (can be MBs for large tables)
- Batch server calls: one `&НаСервереБезКонтекста` returning `Структура` instead of multiple separate calls
- After `РеквизитФормыВЗначение("Объект")` ALWAYS call `ЗначениеВРеквизитФормы(ОбъектДокумент, "Объект")` — otherwise changes are lost
- Group visibility/availability changes in one `&НаСервере` procedure `УправлениеВидимостью()`
- Use async dialogs (`ПоказатьВопрос` + `ОписаниеОповещения`) instead of modal (`Вопрос()`) — modal blocked in web client
- Use `Оповестить()` / `ОбработкаОповещения()` for inter-form communication after writes
- Form event order — opening: `ПриСозданииНаСервере` → `ПриОткрытии`; writing: `ПередЗаписьюНаКлиенте` → `ПередЗаписьюНаСервере` → `ПриЗаписиНаСервере` → `ПослеЗаписиНаСервере` → `ПослеЗаписи`

## Formatting
- Do not break a line if only a single variable would remain on the new line
- Add blank lines before and after code inside condition and loop blocks for readability

## Metadata Conventions

- Metadata objects and attributes prefixed with `Удалить` (e.g. `УдалитьКонтрагент`, `УдалитьАдрес`) are deprecated stubs kept for backward compatibility. Treat them as non-existent: do not read, write, reference, or extend them in new code

## Related Rules

Read these companion rule files according to the action routes in `../SKILL.md`:

- **`common-rules.md`** — general safety, tooling, and file management rules (applies to ALL code, not just BSL)
- **`1c-ssl.md`** — SSL (БСП) usage: always check if SSL has an existing solution before writing custom code
- **`1c-edt-metadata.md`** — working with `.mdo`, `Form.form`, and other EDT XML files: UUID generation, attribute structure, element ordering

## СЛС-Specific Rules

In module `СЛС`, never call `НСтр()` directly — define strings as functions in
`СЛСЛокализация` (returning `НСтр(...)`) and call them via `СЛСЛокализация.Текст()`.



## Code Review Checklist

Before writing, simplifying or reviewing BSL, read `../references/1c-review-checklist.md` in full and check every applicable item. This is the shared mandatory checklist for writer, reviewer and the main session; read-only code research does not load it. The rules above retain priority if wording differs.

## On-demand references

- `../references/query-optimization.md` — query optimization rules (read when writing/modifying queries)

- Before writing/modifying query formatting, user-facing strings, transaction handling, string assembly in loops or СЛС localization, read the corresponding section of `../references/1c-code-examples.md`. These examples illustrate the rules above; they do not override them.
