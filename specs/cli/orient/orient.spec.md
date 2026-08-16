# Module: orient

## 1. Module Vision

Навигация по проекту через file-header разметку (`@file:`, `@tasks:`, `@consumers:`) и DBC-контракты. Карта файлов, поиск по задачам/потребителям/сущностям/ключевым словам, граф зависимостей, поиск по спекам. File-header индексируется из `.ts`/`.tsx`/`.go`; DBC-контракты и сущности — только `.ts`/`.tsx` (v1, D-007). Код зрелый: S1-S9 хендлеры, DBC-парсер, рендереры.

→ Parent scope: [../../cli/cli.spec.md](../../cli/cli.spec.md) (§3.5 orient DX).

## 2. Entity Inventory (Closed-World)

| Name                 | Type         | Purpose                                                                                                                                                             |
| -------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `orientCommand`      | Function     | Точка входа CLI: парсинг аргументов → диспатч хендлера → рендеринг                                                                                                  |
| `OrientOptions`      | Type         | Опции orient: task, consumer, file, entity, graph, specs, spec, etc.                                                                                                |
| `OrientContext`      | Value Object | Контекст orient: files, specIndex, taskIndex, consumerIndex, entityIndex                                                                                            |
| `buildIndex`         | Function     | Построение индекса: сканирование файлов → FileEntry[]                                                                                                               |
| `scanFiles`          | Function     | Рекурсивное сканирование `.ts`/`.tsx`/`.go` файлов в проекте                                                                                                        |
| `extractHeader`      | Function     | Извлечение file-header из исходного кода: `.ts`/`.tsx` — строки до первого `import`; `.go` — строки до `package`-клаузы (при её отсутствии header считается пустым) |
| `queryTask`          | Function     | S2: Поиск файлов по `@tasks:` ID                                                                                                                                    |
| `queryConsumer`      | Function     | S3: Поиск файлов по `@consumers:` имени (с `--fuzzy` через Дамерау-Левенштейна)                                                                                     |
| `queryKeyword`       | Function     | S4: Поиск файлов по ключевому слову в `@file:` описании и `@purpose` сущностей; для `.go` — только `@file:` (D-007)                                                 |
| `queryEntity`        | Function     | S6: Поиск экспортируемой сущности (с `--fuzzy` через Дамерау-Левенштейна); только `.ts`/`.tsx` — `.go`-сущности не извлекаются (D-007)                              |
| `queryGraph`         | Function     | S7: Построение графа зависимостей (кто что потребляет)                                                                                                              |
| `querySpec`          | Function     | S9: Поиск по конкретной спеке                                                                                                                                       |
| `damerauLevenshtein` | Function     | Расстояние Дамерау-Левенштейна для fuzzy-поиска сущностей и потребителей                                                                                            |
| `hints`              | Function     | Генерация контекстных подсказок (что делать дальше)                                                                                                                 |
| `renderTree`         | Function     | S1: Рендеринг карты проекта (дерево директорий + файлы)                                                                                                             |
| `renderFileList`     | Function     | Рендеринг списка файлов с аннотациями                                                                                                                               |
| `renderDetail`       | Function     | S5: Детальный рендеринг файла (header + exports + DBC-контракты)                                                                                                    |
| `renderSearch`       | Function     | Рендеринг результатов поиска (keyword/entity)                                                                                                                       |
| `renderGraph`        | Function     | Рендеринг графа зависимостей                                                                                                                                        |
| `renderSpecs`        | Function     | S8: Рендеринг обзора всех спек и их задач                                                                                                                           |

## 3. Entity Surfaces

### `orientCommand`

- **Type:** Function
- **Purpose:** Точка входа для `gennady orient`: парсинг аргументов, построение индекса, диспатч S1-S9 хендлеров, рендеринг + hints.
- **Signature:** `(argv: string[]) => Promise<void>`
- **Contract:**
  - Без аргументов → S1 (карта проекта) через `renderTree`
  - `--task=<id>` → S2 (поиск по задаче)
  - `--consumer=<name>` → S3 (поиск потребителей)
  - `<keyword>` (позиционный) → S4 (поиск по ключевым словам)
  - `--file=<path>` → S5 (детальный взгляд на файл)
  - `--entity=<name>` → S6 (поиск сущности)
  - `--graph` → S7 (граф зависимостей)
  - `--specs` → S8 (обзор всех спек)
  - `--spec=<path>` → S9 (поиск по конкретной спеке)
  - `--graph` + `<keyword>` → ошибка (взаимоисключающие)
  - `--file` + `--dir` → ошибка (взаимоисключающие)
  - Файл не существует → stderr `ENOENT`, exit 1
  - Нет совпадений → сообщение в stdout, exit 0
- **Side Effect:** stdout (результаты + hints), stderr (ошибки), process.exit

### `OrientOptions`

- **Type:** Type
- **Purpose:** Структурированные опции orient из `parseArgs`.
- **Public Properties:** `task?: string[]`, `consumer?: string[]`, `file?: string[]`, `entity?: string[]`, `graph?: boolean`, `specs?: boolean`, `spec?: string[]`, `detail?: boolean`, `fuzzy?: boolean`, `dir?: string`, `depth?: number`, `maxResults?: number`, `keyword?: string`, `recursive?: boolean`

### `OrientContext`

- **Type:** Value Object
- **Purpose:** Результат `buildIndex`: полный набор данных для всех S1-S9 хендлеров.
- **Public Properties:** `files: FileEntry[]`, `specIndex: SpecEntry[]`, `taskIndex: Map<string, FileEntry[]>`, `consumerIndex: Map<string, FileEntry[]>`, `entityIndex: Map<string, EntityEntry[]>`

### `buildIndex`

- **Type:** Function
- **Purpose:** Построение индекса проекта: сканирование `.ts`/`.tsx`/`.go` + `.spec.md` файлов → `OrientContext`.
- **Signature:** `(rootDir: string) => OrientContext`
- **Contract:** Рекурсивное сканирование, исключение `node_modules/`, `.git/`, `dist/`, `coverage/`, `build/`, `out/`, скрытых (`.`-префикс) — владелец списка — FR-OR-01 в cli.spec.md. Парсинг file-header каждого `.ts`/`.tsx`/`.go` файла через `extractHeader` (граница header по расширению — см. `extractHeader`; для `.go` без `package`-клаузы header пуст). Построение индексов: task → files, consumer → files, entity → files. Entity-индекс строится только по `.ts`/`.tsx` (DbcJsDocParser TS-only); `.go`-файл в entity-индекс не попадает, `@exports:` = 0 (D-007).

### `damerauLevenshtein`

- **Type:** Function
- **Purpose:** Вычисление расстояния Дамерау-Левенштейна для fuzzy-поиска сущностей и потребителей.
- **Signature:** `(a: string, b: string) => number`
- **Contract:** Поддерживает транспозиции соседних символов. Используется `--entity --fuzzy` и `--consumer --fuzzy` для поиска с опечатками, а также в скоринге S4 (FR-OR-17).

### `hints`

- **Type:** Function
- **Purpose:** Генерация контекстных подсказок после результатов orient.
- **Signature:** `(mode: OrientMode) => string[]`
- **Contract:** Для каждого режима (S1-S9) генерирует релевантные подсказки о следующих действиях.

## 4. CLI Interface

### Аргументы

| Флаг                | Кратко | Описание                                                                                                               |
| ------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------- |
| `<keyword>`         | —      | Поиск по ключевому слову в `@file:` описании и `@purpose` сущностей (позиционный); для `.go` — только `@file:` (D-007) |
| `--task=<id>`       | —      | Поиск файлов по ID задачи; repeatable для нескольких ID                                                                |
| `--consumer=<name>` | —      | Поиск файлов, потребляющих указанный модуль; repeatable                                                                |
| `--file=<path>`     | —      | Детальный просмотр файла (header + exports + DBC); repeatable. Для `.go` блок exports пуст (D-007)                     |
| `--entity=<name>`   | —      | Поиск экспортируемой сущности по имени; repeatable; для `.go` сущности не находятся (D-007)                            |
| `--graph`           | —      | Показать граф зависимостей (кто что потребляет)                                                                        |
| `--recursive`       | —      | Для `--graph`: показать транзитивные зависимости                                                                       |
| `--specs`           | —      | Обзор всех спек и связанных с ними задач                                                                               |
| `--spec=<path>`     | —      | Поиск файлов, связанных с конкретной спекой; repeatable                                                                |
| `--detail`          | —      | Показать экспорты для каждого файла (S1–S4: карта проекта и списки файлов, FR-OR-27)                                   |
| `--fuzzy`           | —      | Включить fuzzy-поиск для `--entity` и `--consumer` (Дамерау-Левенштейн, FR-OR-31)                                      |
| `--dir=<path>`      | —      | Фильтровать результаты по директории                                                                                   |
| `--depth=<n>`       | —      | Глубина раскрытия дерева (S1, S7 recursive). По умолчанию 2 (FR-OR-29)                                                 |
| `--max-results=<n>` | —      | Ограничить количество результатов                                                                                      |

### Golden DX

Полный DX описан в [cli.spec.md §3.5](../../cli/cli.spec.md) (оригинал). Здесь — краткая выжимка ключевых сценариев:

```bash
# --- S1: карта проекта ---
$ gennady orient

# --- S1 + детализация ---
$ gennady orient --detail

# --- S2: поиск по задаче ---
$ gennady orient --task=TSK-01
$ gennady orient --task=TSK-01 --task=TSK-02

# --- S3: поиск потребителей ---
$ gennady orient --consumer=DbcTsLinter

# --- S4: поиск по ключевым словам ---
$ gennady orient "merge conflict"

# --- S5: детальный взгляд на файл ---
$ gennady orient --file=services/dbc/parser/dbc-parser.types.ts

# --- S5 для .go: header показан, блок exports пуст (D-007) ---
$ gennady orient --file=services/go-worker/main.go

# --- S6: поиск сущности ---
$ gennady orient --entity=DbcJsDocParser
$ gennady orient --entity=DbcJdocParsr --fuzzy

# --- S7: граф зависимостей ---
$ gennady orient --graph
$ gennady orient --graph --recursive

# --- S8: обзор спек ---
$ gennady orient --specs

# --- S9: поиск по спеке ---
$ gennady orient --spec=dbc-linter.spec.md

# --- ошибки взаимоисключения ---
$ gennady orient "keyword" --graph
# Error: positional <keyword> and --graph are mutually exclusive

$ gennady orient --file=src/foo.ts --dir=src/
# Error: --file and --dir are mutually exclusive
```

## 5. Architecture

```
cli/cmd/orient/
├── orient.cmd.ts           # orientCommand: точка входа, parseArgs, диспатч
├── orient.types.ts         # OrientOptions, OrientContext, FileEntry, SpecEntry, etc.
├── help.ts                 # printHelp()
├── index.ts                # import './orient.cmd.ts'
├── core/
│   ├── build-index.ts      # Построение OrientContext из файловой системы
│   ├── damerau-levenshtein.ts  # Расстояние Дамерау-Левенштейна
│   ├── extract-header.ts   # Извлечение file-header из исходного кода
│   ├── hints.ts            # Генерация контекстных подсказок
│   ├── query-consumer.ts   # S3: поиск по @consumers:
│   ├── query-entity.ts     # S6: поиск сущности (с --fuzzy)
│   ├── query-graph.ts      # S7: граф зависимостей
│   ├── query-keyword.ts    # S4: поиск по ключевым словам
│   ├── query-spec.ts       # S9: поиск по спеке
│   ├── query-task.ts       # S2: поиск по @tasks:
│   └── scan-files.ts       # Рекурсивное сканирование .ts/.tsx/.go файлов
└── render/
    ├── render-detail.ts    # S5: детальный рендеринг файла
    ├── render-file-list.ts # Рендеринг списка файлов
    ├── render-graph.ts     # S7: рендеринг графа
    ├── render-search.ts    # S4/S6: рендеринг результатов поиска
    ├── render-specs.ts     # S8: рендеринг обзора спек
    └── render-tree.ts      # S1: рендеринг карты проекта
```

**Поток выполнения (общий):**

1. `gennady.ts` → динамический импорт `cmd/orient/index.ts`
2. `index.ts` → `orientCommand(process.argv)`
3. `parseArgs(argv)` → `OrientOptions`
4. Валидация взаимоисключающих флагов
5. `buildIndex(rootDir)` → `OrientContext` (единый проход по ФС)
6. Диспатч в соответствующий S1-S9 хендлер на основе опций
7. Рендеринг через соответствующий `render*` модуль
8. `hints(mode)` → контекстные подсказки в stdout
9. stdout/stderr + exit code

**S1 (карта проекта):**

1. `renderTree(ctx.files, opts)` → дерево директорий + файлы с аннотациями
2. `hints('tree')` → подсказки для `--detail`, `--task`, `--consumer`

**S2 (поиск по задаче):**

1. `queryTask(ctx.taskIndex, opts.task)` → FileEntry[]
2. `renderFileList(results, opts)` → список файлов
3. `hints('task')` → подсказки

**S5 (детальный файл):**

1. `extractHeader(file)` → header-аннотации
2. DBC-парсер → экспортируемые сущности с контрактами. Для `.go` DBC-парсер не вызывается, `dbcExports = []` (D-007)
3. `renderDetail(file, header, dbcExports)` → полный вывод
4. `hints('detail')` → подсказки

## 6. Decision Log

### D-001 — Единый `OrientContext` вместо N запросов к ФС

- **Status:** active
- **Recorded:** session Discovery, cli/orient
- **Why:** Все S1-S9 хендлеры работают с одним и тем же набором данных. `buildIndex` делает один проход по ФС, строит все индексы. Без этого каждый хендлер сканировал бы ФС заново.
- **Rejected alternatives:** Ленивая загрузка по требованию (проще код, но O(N×M) чтений ФС для нескольких запросов).

### D-002 — Дамерау-Левенштейн для fuzzy-поиска сущностей и потребителей

- **Status:** active
- **Recorded:** session Discovery, cli/orient
- **Why:** Дамерау-Левенштейн лучше учитывает опечатки (транспозиции соседних символов) чем классический Левенштейн. `DbcJdocParsr` → `DbcJsDocParser` — транспозиция `od` → `do`. Тот же механизм используется `--consumer --fuzzy` (FR-OR-31).
- **Rejected alternatives:** Левенштейн (хуже для опечаток-перестановок), Soundex/Metaphone (для фонетического поиска, не для имён).

### D-003 — Разделение query/render слоёв

- **Status:** active
- **Recorded:** session Discovery, cli/orient
- **Why:** Query-функции (`query*`) — чистые: получают данные, возвращают результаты. Render-функции (`render*`) — форматируют вывод. Разделение позволяет тестировать логику поиска отдельно от форматирования.
- **Rejected alternatives:** Монолитные хендлеры (query + render в одной функции — сложнее тестировать).

### D-004 — `--graph` и `<keyword>` — взаимоисключающие

- **Status:** active
- **Recorded:** session Discovery, cli/orient
- **Why:** `--graph` задаёт режим графа зависимостей, `<keyword>` — режим текстового поиска. Одновременное использование не имеет семантики.
- **Rejected alternatives:** Разрешить оба (неясно, что показывать).

### D-005 — `--file` и `--dir` — взаимоисключающие

- **Status:** active
- **Recorded:** session Discovery, cli/orient
- **Why:** `--file` указывает конкретные файлы, `--dir` — фильтр по директории для поискового режима. Семантически несовместимы.
- **Rejected alternatives:** Разрешить оба (конфликт: показать конкретный файл ИЛИ отфильтровать поиск по директории).

### D-006 — Hints как контекстные подсказки «что дальше»

- **Status:** active
- **Recorded:** session Discovery, cli/orient
- **Why:** После каждого режима orient выводит релевантные подсказки: например, после S1 — `--detail`, `--task=<id>`, `<keyword>`. Это направляет пользователя (человека или агента) к следующему действию.
- **Rejected alternatives:** Без подсказок (пользователь не знает что доступно). Статический help после каждого вывода (избыточно).

### D-007 — Индексация `.go` на уровне file-header (v1)

- **Status:** active
- **Recorded:** session Discovery, cli/orient, refine (волна infra-golang)
- **Why:** оператор: «Текстовый уровень», «В дефолт, без флагов». `extractHeader` текстовый, Go разделяет синтаксис `//`-комментариев — header-индексы (task, consumer, keyword по `@file:`) работают без нового кода парсинга. Consumer-индекс включает `.go`, поэтому S3 и S7-граф содержат `.go`-узлы. Извлечение сущностей отложено: `DbcJsDocParser` TS-only, а формат Go-контрактов определит правило `golang-rules` (scope `infra-golang`) — до его появления реализовывать нечего (cli D-019). `.go`-файл в entity-индекс не попадает, `@exports:` = 0; в S5 блок exports пуст.
- **Risk accepted:** keyword-поиск (S4) находит `.go` только по `@file:`, не по `@purpose` сущностей; `--entity` (S6) `.go`-сущности не находит.
- **Rejected alternatives:** Go-парсер в orient сразу (тащит tree-sitter/regex-зоопарк без спецификации формата); исключить `.go` из сканирования до полного паритета (теряется навигация по mixed-репо — основной кейс волны).

## 7. File Structure

```
cli/cmd/orient/
├── orient.cmd.ts
├── orient.types.ts
├── help.ts
├── index.ts
├── core/
│   ├── build-index.ts
│   ├── damerau-levenshtein.ts
│   ├── extract-header.ts
│   ├── hints.ts
│   ├── query-consumer.ts
│   ├── query-entity.ts
│   ├── query-graph.ts
│   ├── query-keyword.ts
│   ├── query-spec.ts
│   ├── query-task.ts
│   └── scan-files.ts
└── render/
    ├── render-detail.ts
    ├── render-file-list.ts
    ├── render-graph.ts
    ├── render-search.ts
    ├── render-specs.ts
    └── render-tree.ts
```

## 8. Bootstrap Requirements

| Requirement | Kind        | Owner               | Resolution                |
| ----------- | ----------- | ------------------- | ------------------------- |
| DBC-парсер  | external-fn | services/dbc/parser | ✅ `@services/dbc/parser` |
| `logger`    | external-fn | shared/common       | ✅ `#logger`              |
| `readFile`  | external-fn | shared/common/files | ✅ `#logger` / shared     |

## 9. Handoff to Task Scaffolding

- **Implementation files:** 1 cmd + 1 types + 1 help + 1 index + 10 core + 6 render = 20 исходных файлов
- **Stack dependencies:** TypeScript, node:test, `node:util` (parseArgs), DBC-парсер
- **Named abstractions:** `orientCommand`, `OrientOptions`, `OrientContext`, `buildIndex`, `queryTask/Consumer/Keyword/Entity/Graph/Spec`, `damerauLevenshtein`, `hints`, `renderTree/FileList/Detail/Search/Graph/Specs`
- **Open risks:**
  - `orientCommand` вызывает `process.exit` — тесты должны мокать `process.exit`
  - `buildIndex` делает полный скан ФС — задержка на больших проектах
  - DBC-парсер — внешняя зависимость; orient должен корректно деградировать при его отсутствии
  - `--entity` (S6) не находит `.go`-сущности, а S4 по `.go` ищет только по `@file:` (D-007) — агент может ложно считать сущность отсутствующей
  - Fuzzy-поиск (`--entity`/`--consumer --fuzzy`) — O(n²) по размеру соответствующего индекса (сущностей или потребителей), может быть медленным на больших проектах
  - Файловая структура зрелая (20 файлов) — рефакторинг должен сохранять публичные контракты модулей
