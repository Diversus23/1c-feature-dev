---
paths:
  - "**/*.{mdo,form,cmi,schedule}"
  - "**/Help/*.html"
---
<!-- Generated from UIT export. Edit upstream, not here. -->

# 1C EDT Metadata Rules

Rules for working with 1C metadata files in EDT format (`.mdo`, `.form`, and other XML files 1C:EDT).

## UUIDs in Metadata Objects

When creating or adding **any** metadata elements to `.mdo` files — **always generate cryptographically random UUID v4 values**.

This applies to all XML elements containing a `uuid=` attribute:
- `<attributes uuid="...">` — object attributes
- `<tabularSections uuid="...">` — tabular sections
- `<forms uuid="...">` — forms
- `<commands uuid="...">` — commands
- `<templates uuid="...">` — templates
- Any other elements with `uuid=`

This also applies to `typeId` and `valueTypeId` inside `<producedTypes>`.

**Never** use:
- Template/placeholder UUIDs like `a1b2c3d4-...`, `00000000-...`, `11111111-...`
- Identical UUIDs for different elements
- Sequential or predictable UUIDs

```xml
<!-- WRONG: placeholder UUID -->
<attributes uuid="a1b2c3d4-e5f6-7890-abcd-ef1234567890">

<!-- CORRECT: random UUID v4 -->
<attributes uuid="e8faf55f-f1ec-4203-af79-cf9aa977b457">
```

## UUID Generation

To generate a random UUID v4, use PowerShell:

```powershell
[guid]::NewGuid().ToString()
```

Or generate multiple at once:

```powershell
1..5 | ForEach-Object { [guid]::NewGuid().ToString() }
```

### Attribute Structure

When adding a new attribute to an `.mdo` file, follow the standard structure:

```xml
<attributes uuid="<random-uuid>">
  <name>AttributeName</name>
  <synonym>
    <key>ru</key>
    <value>Attribute display name</value>
  </synonym>
  <type>
    <types>DataType</types>
  </type>
  <minValue xsi:type="core:UndefinedValue"/>
  <maxValue xsi:type="core:UndefinedValue"/>
  <fillValue xsi:type="core:UndefinedValue"/>
  <fullTextSearch>Use</fullTextSearch>
  <dataHistory>Use</dataHistory>
</attributes>
```

## Element Ordering

Preserve XML section order: attributes stay with attributes, tabular sections with tabular sections, and so on. This schema order is separate from the order of objects inside a metadata collection.

After creating, cloning, adopting, or renaming metadata, verify the affected collection's stored order through `sort_metadata(mode="list")` in the exact project. `get_metadata_objects` sorts its output and is not evidence of model or file order. Read the current `sort_metadata` guide before changing order and retain the original list.

Common modules must remain alphabetical by programmatic Name. After adding or renaming a CommonModule, call `sort_metadata(projectName=<target>, fqn="Configuration.CommonModules", mode="alphabetical", recursive=false)`, even when creation succeeded, then read that same collection with `mode="list"`. This bounded ordering step is part of the authorized module change; do not sort the whole configuration or descendants. For an extension, use that extension's project, not the base configuration.

For other collections, preserve their established ordering contract. Alphabetize only the affected collection when its required order is alphabetical; retain intentional positional order otherwise. Register dimensions define indexes, enum values affect comparisons, subsystem content controls command order, and web-service parameter positions define signatures. Recursive sorting is not a default cleanup step.

Active EDT autosort is reported by `sort_metadata(mode="list")` and uses its own comparator; respect that policy. Without an `autosort` block, `create_metadata`'s default insertion does not guarantee alphabetical order. `insertPosition` places one new object but does not sort existing siblings, and active autosort refuses it. Leave project autosort settings to the user; explicit sorting through MCP supplies the required CommonModule order without changing those settings.

After sorting, compare the model order with the corresponding collection in the exported owner `.mdo` (for CommonModules, `src/Configuration/Configuration.mdo`) and inspect the full diff. Verify the same names and object identities remain and only the intended collection moved. `persisted:true` alone is not a byte-content check. On a committed or unknown error, read the actual model/file state before retrying; do not repeat a relative move blindly. For a permitted file-created object, refresh its owner into EDT before this procedure.

## Справочная информация объектов (Help)

Устройство механизма, формат HTML, структура и язык текста, критерий «кому справка нужна» —
`../references/metadata-help.md`. Здесь только то, что нужно для правки `.mdo`.

Шаблон вставки — пара смежных элементов, флаг первым:

```xml
<includeHelpInContents>true</includeHelpInContents>
<help>
  <pages>
    <lang>ru</lang>
  </pages>
</help>
```

### Куда вставлять пару элементов

Схема MDO основана на `sequence` — порядок элементов значим. Позиции, подтверждённые на объектах
конфигурации:

| Тип объекта | Пара идёт после |
|-------------|-----------------|
| Catalog, Document | `createOnInput` (то есть после блока `basedOn`) |
| InformationRegister (непериодический) | `defaultListForm` / `defaultRecordForm` / `standardAttributes` |
| InformationRegister (периодический) | `mainFilterOnPeriod` — то есть **после** `informationRegisterPeriodicity` и `mainFilterOnPeriod`, перед `dataLockControlMode` |
| DocumentJournal | последний `registeredDocuments`, перед `standardAttributes` |
| ChartOfCharacteristicTypes | `createOnInput`, перед `dataLockControlMode` |
| InformationRegister (периодический без `mainFilterOnPeriod`) | `informationRegisterPeriodicity` |
| Report | `variantsStorage` |
| DataProcessor | `defaultForm` |
| CommonForm | `synonym` (у начала файла) |
| Форма внутри `<forms>` | `synonym` формы, перед `usePurposes` |

Для типа, которого нет в таблице, позиция берётся с соседа того же типа, у которого справка уже
есть — не угадывать. Неверный порядок соседних элементов даёт расхождение модели EDT, которое
`get_project_errors` ловит не всегда.

### Расписание регламентного задания лежит в отдельном файле

Проверяй `Schedule.schedule` рядом с `<Имя>.mdo` у конкретного задания. Без файла расписания задание само не запускается. Отсутствие `<schedule>` внутри `.mdo` ничего не говорит о наличии расписания.

```
ScheduledJobs/<Имя>/
    <Имя>.mdo            <- use, methodName, restartCountOnFailure
    Schedule.schedule    <- daysRepeatPeriod, beginTime, weekDays, months
```

Для собственного задания используй свойство `schedule` в `properties` у `create_metadata` или `modify_metadata`. Прочитай раздел `Setting a ScheduledJob schedule (schedule)` и текущее расписание через `get_metadata_details` с `assignable:true`. Значение заменяет расписание целиком, пропущенные ключи получают значения EDT по умолчанию, `{}` сбрасывает настройки. Проверь результат в модели и `Schedule.schedule`. Для заимствованного задания эта запись недоступна.

### Достижимость объекта из интерфейса: четыре канала, а не один

Прежде чем писать «откройте раздел X» или объявлять объект недостижимым, проверь все четыре:

1. **Стандартная команда** — элемент `useStandardCommands` в `.mdo`. Элемента нет — команды
   не существует вовсе.
2. **Видимость в подсистеме** — `CommandInterface.cmi`: пустой `<visible/>` означает «скрыта»,
   объект, не упомянутый в `commandsVisibility`, видим по умолчанию.
3. **Собственные команды объекта** — элементы `<commands>` внутри его же `.mdo` (отдельного
   файла у команды нет, в папке `Commands/<Имя>` лежит только `CommandModule.bsl`). Группа
   команды решает, где она появится: `NavigationPanelOrdinary` — панель навигации раздела,
   `ActionsPanelTools` — группа «Сервис», `FormNavigationPanelGoTo` — панель «Перейти»
   **на форме другого объекта**.
4. **Общие команды** (`CommonCommand`) — объявляются отдельными объектами метаданных, входят
   в состав подсистемы и могут быть включены сразу в несколько. Объект в подсистеме
   **без** `includeInCommandInterface` всё равно достижим, если общие команды этой подсистемы
   разложены по разделам, которые в интерфейсе есть. Что именно открывает общая команда,
   написано в её `CommandModule.bsl` — по названию не угадывается.

Инструмент, считающий все четыре канала сразу:

```
node tools/help-openpath.mjs --refs Catalog.Первый,Document.Второй
```


### Когда заполнять

- создан новый объект, с которым пользователь работает напрямую, — справка пишется сразу;
- изменился состав **видимых пользователю** реквизитов существующего объекта со справкой —
  правится раздел «Поля» в той же задаче;
- изменилось поведение, описанное в справке (правила, приоритеты, ограничения), — правится текст.

Не заполнять: служебным объектам без пользовательского интерфейса, объектам с префиксом
`Удалить`, объектам поставляемых библиотек. Отличить библиотечный объект от нашего по подсистемам
нельзя — критерий и перечень библиотек в `../references/metadata-help.md`; перед массовой
правкой список объектов просматривается глазами.

Перед правкой текста справки прочитай `../references/metadata-help.md` — там требования
к файлу и к тексту, которые здесь не повторяются.

## Правка `Form.form` файлом

Сначала структурные операции MCP (`create_metadata`, `modify_metadata`, `delete_metadata`): они сами расставляют `id`, `view`/`edit` реквизитов, тип кнопки и `autoFillAvailableFields` динамического списка. Файл правь, когда операция не выражает изменение, и копируй структуру с соседнего элемента той же формы, а не по памяти.

- **Обработчики.** Событие формы объявляется блоком `<handlers>` (`<event>OnCreateAtServer</event>`, `<name>ПриСозданииНаСервере</name>`) сразу после `</autoCommandBar>`, перед `windowOpeningMode` и `saveWindowSettings`; обработчики элементов лежат внутри своего `<items>`. Процедура в `Module.bsl` без записи в XML не вызывается: форма открывается пустой, `get_project_errors` чист.
- **Реквизиты и колонки.** Нужны непустые `<view><common>true</common></view>` и `<edit>…</edit>`. Реквизит без них делает конфигурацию незагружаемой, а с пустым `<view/>` клиент падает на чтении («Поле объекта недоступно для чтения»), и статическая проверка может его не поймать. Кандидатов ищи `grep -rl --include=Form.form "<view/>" it/src` и сверяй с чтением реквизита в `&НаКлиенте`-методах.
- **Кнопки.** Вне командной панели нужны `<type>UsualButton</type>` и `<representation>` прямым дочерним элементом (порядок полей — как у соседней кнопки). Внутри командной панели `<type>` не добавляй. Без типа появляется маркер `form-legacy-emf-check` «Unsupported button type» (виден без фильтра `severity=ERRORS`), и редактор перестаёт открывать форму.
- **Динамический список.** В `DynamicListExtInfo` обязателен `<autoFillAvailableFields>true</autoFillAvailableFields>`; без него `update_database` падает с «Неверный путь к данным». Копируй `extInfo` с рабочего эталона.
- **Идентификаторы.** `id` элементов уникальны в своём пространстве, у корневой командной панели `-1`. Новые `id` назначай по соседним: записи MCP сбрасывают кешированные счётчики `id` конструктора EDT, правка файла этого не делает, поэтому дубли после неё ловит `validate_form_model`.

После файловой правки: дождись успешного результата `revalidate_objects` по владельцу формы (при `running` через `get_job_status`, владелец должен быть в `Validated`), затем `validate_form_model` (дубли и пропуски `id`, пути данных, кнопки без команд, обработчики без процедур) и `get_project_errors` без фильтра `severity`. `validate_form_model` также перечитывает сам `Form.form` парсером EDT: находки `invalid-source-value`, `unreadable-source-content`, `source-load-warning`, `source-not-checked` с путём `<файл>:<строка>:<колонка>` означают значение, которое EDT молча отбросил при загрузке (например, неизвестный литерал перечисления), а `get_metadata_details` показывает на его месте значение по умолчанию. Исправь их в файле до любой MCP-правки этой формы и до `resync_to_disk` с `objects`/`fullExport`: запись модели обратно в файл теряет такое значение безвозвратно. Загружаемость формы с новым реквизитом или динамическим списком подтверждает только `update_database` по `../references/edt-database.md`, с полномочиями на обновление ИБ. Подробности и причины — `1c-forms`.
