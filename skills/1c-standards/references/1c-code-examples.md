<!-- Generated from UIT export. Edit upstream, not here. -->
# Примеры BSL по теме

Read the relevant section before changing the corresponding construct. Normative rules remain in `../rules/1c-rules.md`; this file contains the supporting examples extracted from those rules.

The historical transaction example contains `ПодробноеПредставлениеОшибки()` and logging. The explicit core rules still apply: use `ОбработкаОшибок.*`; `ЗаписьЖурналаРегистрации()` requires an explicit user request. The example is not permission to log or to use a deprecated global method.

## Query formatting

```bsl
Запрос = Новый Запрос;
Запрос.Текст =
    "текст запроса";
```

## User-facing strings

```bsl
// WRONG: concatenation inside a function call argument
Результат = НовыйРезультатВыполнения(
    Истина, "Записано для " + Количество + " пользователей" + ТекстОшибки);

// CORRECT: СтрШаблон + НСтр, extracted to a variable
ТекстРезультата = СтрШаблон(НСтр("ru = 'Записано для %1 пользователей %2'"), Количество, ТекстОшибки);
Результат = НовыйРезультатВыполнения(Истина, ТекстРезультата);
```

## Transactions (Canonical Pattern)

```bsl
НачатьТранзакцию();
Попытка
    // Блокировка (если нужна) → Чтение → Запись
    ЗафиксироватьТранзакцию();
Исключение
    ОтменитьТранзакцию();
    ЗаписьЖурналаРегистрации(НСтр("ru = 'Событие'"),
        УровеньЖурналаРегистрации.Ошибка, , ,
        ПодробноеПредставлениеОшибки(ИнформацияОбОшибке()));
    ВызватьИсключение;
КонецПопытки;
```

## String Performance

```bsl
ЧастиСтроки = Новый Массив;
Для Каждого Элемент Из Коллекция Цикл
    ЧастиСтроки.Добавить(Элемент.Наименование);
КонецЦикла;
Результат = СтрСоединить(ЧастиСтроки, ", ");
```

## СЛС examples

// WRONG: СтрШаблон(НСтр("ru = 'Текст %1'"), Значение)
// CORRECT: СтрШаблон(СЛСЛокализация.Текст(), Значение)
