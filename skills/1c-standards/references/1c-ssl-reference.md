<!-- Generated from UIT export. Edit upstream, not here. -->
# Справочник БСП: поиск, история и примеры

Use by topic triggers in `../rules/1c-ssl.md`; normative contracts and marker ownership remain there. Sections below are preserved verbatim.

## Key SSL Modules

- `Пользователи` — users, roles, access rights
- `РаботаСФайлами` — file storage and attachments
- `УправлениеПечатью` — print forms
- `ДлительныеОперации` — background jobs with progress
- `ВерсионированиеОбъектов` — object versioning history
- `РаботаСПочтовымиСообщениями` — email sending
- `ОбщегоНазначения` / `ОбщегоНазначенияКлиентСервер` / `ОбщегоНазначенияКлиент` — common utilities
- `СтроковыеФункцииКлиентСервер` — string functions
- `РаботаСКурсамиВалют` — currency rates

## Key Utility Functions (use instead of custom code)

| Function | Purpose | Example |
|----------|---------|---------|
| `ОбщегоНазначенияКлиентСервер.СвойствоСтруктуры(Стр, "Ключ", Умолч)` | Safe structure access (no exception if key missing) | Instead of `Стр.Ключ` which throws |
| `ОбщегоНазначенияКлиентСервер.УдалитьЗначениеИзМассива(Массив, Знач)` | Remove from array; used in `ОбработкаПроверкиЗаполнения` to exclude attributes | `УдалитьЗначениеИзМассива(ПроверяемыеРеквизиты, "Склад")` |
| `ОбщегоНазначения.МенеджерОбъектаПоСсылке(Ссылка)` | Get manager by reference (instead of `Выполнить("Справочники." + Имя)`) | |
| `ОбщегоНазначения.ПодсистемаСуществует(Имя)` | Check subsystem existence before conditional module call | |
| `ОбщегоНазначения.ОбщийМодуль(Имя)` | Get module by name for dynamic calls | |
| `ОбщегоНазначения.ЭтоСсылка(Значение)` | Type check — is it a reference? | Parameter validation |
| `ОбщегоНазначения.СсылкаСуществует(Ссылка)` | Does object exist in DB? | Check before access |
| `СтроковыеФункцииКлиентСервер.СтрокаСЧисломПредметов(Кол, "документ, документа, документов")` | Word declension by number | "5 документов", "1 документ" |
| `ОбщегоНазначенияКлиентСервер.УстановитьЭлементОтбораДинамическогоСписка(...)` | Dynamic list filter setup | |

## Module Suffix Convention

| Suffix | Environment | Cache | Example |
|--------|-------------|-------|---------|
| (none) | Server | No | `ОбщегоНазначения` |
| `Клиент` | Client | No | `ОбщегоНазначенияКлиент` |
| `КлиентСервер` | Both | No | `ОбщегоНазначенияКлиентСервер` |
| `ПовтИсп` | Server | Session | `ОбщегоНазначенияПовтИсп` |

- Client code: search `*КлиентСервер` first, then `*Клиент`
- Server code: search base module (no suffix) or `*Сервер`
- `*ПовтИсп` — cached per session, use for frequently queried reference data

## Handler regression history

Cost of getting this wrong is measured, and in БИП both cases came from one library update. The БИП 2.9.2.13 update changed how `ПроверкаКонтрагентовКлиент` calls two form methods, and the integration code in the forms was not adapted. T-51406: `Подключаемый_ОбработатьРезультатПроверкиКонтрагентов` moved from `ПодключитьОбработчикОжидания` to `ОписаниеОповещения`, and the declaration without `Экспорт`, correct for the old call, failed in all 11 forms. T-51700, the second half of the same regression: `ОтобразитьРезультатПроверкиКонтрагента` moved from a direct call to `ПодключитьОбработчикОжидания`, while 10 document forms still declared it `&НаСервере` for the old direct call, so every attach failed. Neither defect is visible to static analysis. The claim that a server target is legal for `ПодключитьОбработчикОжидания` rested on reasoning, not on a run (the line was unreachable until T-51406 was fixed); the T-51700 regression test, red on all 10 forms before the fix, disproved it. Another instance of the missing-`Экспорт` defect (`Подключаемый_ПродолжитьВыполнениеКомандыНаСервере`, 7 forms) was found in the T-51406 pass.

## Marker examples

### Replacement

```bsl
// <<ПРЕФИКС
//	ШаблоныЗаданий.Добавить(Метаданные.РегламентныеЗадания.ПолучениеИОтправкаЭлектронныхПисем.Имя);
ШаблоныЗаданий.Добавить("ПолучениеИОтправкаЭлектронныхПисем");
// >>
```

### Addition

```bsl
// <<ПРЕФИКС - Заполнение списка доступных для связи документов.
ПРЕФИКС_СписокДокументов.Добавить("#Задание", НСтр("ru = 'Задание'"));
ПРЕФИКС_СписокДокументов.Добавить("#ЗаказКлиента", НСтр("ru = 'Заказ клиента'"));
// >>
```
