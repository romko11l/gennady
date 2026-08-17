# Task: TSK-100 — orient: индексация `.go` на уровне file-header

<!--SECTION:META-->

## 1. Meta

- **Task-ID:** TSK-100
- **Status:** [ ] TODO
- **Purpose:** `gennady orient` индексирует `.go` на уровне file-header (v1, D-007): scanFiles собирает `.go`, extractHeader — граница по package-клаузе, entity-индекс остаётся TS-only (FR-OR-39/40)
- **Scope:** `cli`
- **Module:** `orient` (refine)
- **Dependencies:** TSK-98
- **Reopens:** 0
- **Spec References:**
  - Module spec: [orient.spec.md §2 (extractHeader, scanFiles, queryKeyword, queryEntity), §3 (buildIndex), §5 (S5 flow), §6 D-007](../../../specs/cli/orient/orient.spec.md)
  - Scope spec: [cli.spec.md FR-OR-39/40 (§4.1.5)](../../../specs/cli/cli.spec.md)
- **Runtime Backing:** `real-runtime`
- **Verification Levels:** `unit`
- **Deferred Runtime Scope:** None

<!--/SECTION:META-->

<!--SECTION:PHASES_OVERVIEW-->

## 2. Phases Overview

| ID  | Kind | Deps | Status |
| --- | ---- | ---- | ------ |
| P1  | impl | —    | [ ]    |
| P2  | test | P1   | [ ]    |

<!--/SECTION:PHASES_OVERVIEW-->

## 3. Phases

<!--SECTION:PHASE_P1-->

### P1 — impl

- **Objective:** (1) `core/extract-header.ts` — двойная граница: `.ts`/`.tsx` — строки до первого `import`; `.go` — строки до package-клаузы (текстово: первая строка вида `package <name>`; подстрока «package» в комментарии — не граница); `.go` без package-клаузы → header пуст. (2) `core/scan-files.ts` — `.go` в сканируемых расширениях наравне с `.ts`/`.tsx`; матч по суффиксу ровно `.go` (`x.go.tmpl`, `x.go.bak` не попадают); исключения (node_modules/, .git/, dist/, coverage/, build/, out/, скрытые) действуют и на `.go`. (3) `core/build-index.ts` — header-индексы (task, consumer, карта S1) включают `.go`. (4) `orient.cmd.ts` — entity-индекс остаётся TS-only: `extractEntities` (DbcJsDocParser) для `.go` не вызывается — ни при наполнении `file.exports` (entity-индекс, `@exports:` = 0), ни в S5 (`dbcExports = []`, блок exports пуст, header показан); DBC-аннотации (`@purpose:` и пр.) в `.go`-header не попадают в keyword-индекс (S4 по `.go` — только `@file:`).
- **Rules:**
  - [typescript-rules](../../../ai/directives/coding/typescript-rules.xml)
- **Target Files:**
  - `cli/cmd/orient/core/extract-header.ts`
  - `cli/cmd/orient/core/scan-files.ts`
  - `cli/cmd/orient/core/build-index.ts`
  - `cli/cmd/orient/orient.cmd.ts`
- **Inputs:** orient.spec.md §2/§3/§5/D-007; cli.spec.md FR-OR-39/40
- **Exit:** реализация по спеке; `tsc --noEmit` pass

<!--/SECTION:PHASE_P1-->

<!--SECTION:PHASE_P2-->

### P2 — test

- **Objective:** Тесты сценариев §4: extract-header (граница `.go`, package в комментарии, без package, build-директивы/BOM/CRLF), scan-files (сбор `.go`, суффикс-матч, исключения), build-index (task/consumer-индексы с `.go`, entity TS-only, `@exports:` 0, `@purpose:` не индексируется, S8/S9 резолв, `(missing)` без `@file:`), orient.cmd — новый тест-файл (S5 для `.go`: DBC-парсер не вызывается, блок exports пуст, header показан; S6 no-match для Go-only имени → stdout, exit 0). Регрессия: существующие тесты orient не сломаны.
- **Rules:**
  - [node-test](../../../ai/directives/testing/node-test.xml)
- **Target Files:**
  - `cli/cmd/orient/__tests__/extract-header.test.ts`
  - `cli/cmd/orient/__tests__/scan-files.test.ts`
  - `cli/cmd/orient/__tests__/build-index.test.ts`
  - `cli/cmd/orient/__tests__/orient.cmd.test.ts` (NEW)
- **Inputs:** P1 handoff
- **Exit:** все сценарии §4 покрыты; tests pass; существующие тесты orient не сломаны

<!--/SECTION:PHASE_P2-->

<!--SECTION:BDD-->

## 4. Acceptance Criteria (BDD)

**Feature:** orient индексирует `.go` на уровне file-header (v1, D-007)

**Scenario:** Индексация header `.go` [`unit`]

- **Given** `.go` с `@file:` / `@tasks:` / `@consumers:` до package-клаузы
- **When** buildIndex выполняется
- **Then** файл присутствует в task-индексе, consumer-индексе и карте S1 (FR-OR-39)

**Scenario:** Контракт границы extractHeader [`contract`]

- **Given** файл `.ts`/`.tsx` или `.go`
- **When** extractHeader вызывается
- **Then** для `.ts`/`.tsx` — строки до первого `import`
- **And** для `.go` — строки до package-клаузы (текстово: первая строка вида `package <name>`); подстрока «package» в комментарии (`// package main does X`) — не граница
- **And** `.go` без package-клаузы → header пуст

**Scenario:** Аннотации после package-клаузы не индексируются [`unit`]

- **Given** `.go`, где `@file:` / `@tasks:` стоят после строки `package main` (doc-комментарий пакета над `package`, теги ниже)
- **When** buildIndex выполняется
- **Then** header пуст; файл не попадает в task/consumer-индексы; в S1 — `(missing)`

**Scenario:** Build-директивы и BOM/CRLF не обрывают header [`unit`]

- **Given** `.go` со строками `//go:build` / `// +build` и/или BOM/CRLF перед `@file:` и package-клаузой
- **When** extractHeader вызывается
- **Then** `@file:` извлечён полностью (граница — только package-клауза)

**Scenario:** Entity-индекс TS-only, DBC-аннотации `.go` игнорируются [`unit`]

- **Given** `.go`-header, содержащий `@purpose:` / `@throws:` (DBC-стиль в Go)
- **When** buildIndex выполняется
- **Then** `.go` не попадает в entity-индекс; `@exports:` = 0 (FR-OR-40)
- **And** слова из `@purpose:` не попадают в keyword-индекс — файл по ним не находится (S4)

**Scenario:** S5 для `.go` — exports пуст, header показан [`unit`]

- **Given** `.go` с валидным header
- **When** `gennady orient --file=<path>.go`
- **Then** DBC-парсер не вызывается; `dbcExports = []`; блок exports пуст; header показан (D-007)

**Scenario:** Keyword-поиск по `.go` — только `@file:` [`unit`]

- **Given** `.go` с `@file:` и `@purpose:` в header
- **When** S4 keyword-поиск
- **Then** файл находится по словам из `@file:`, не по `@purpose:` (D-007)
- **And** в выводе S4 у `.go`-строк нет entity-подстроки вида `- entity()  @purpose: …` (она — только у `.ts`/`.tsx`)

**Scenario:** `.go` без `@file:` → `(missing)` [`unit`]

- **Given** `.go` с package-клаузой и `@tasks:`, но без `@file:`
- **When** S1/S5
- **Then** описание рендерится как `(missing)`; файл при этом в task-индексе присутствует

**Scenario:** S6 no-match для Go-only имени — не ошибка [`unit`]

- **Given** имя сущности существует только в `.go`-файле
- **When** `--entity=<name>` (и с `--fuzzy`)
- **Then** сообщение «нет совпадений» в stdout; exit 0; без stderr/ENOENT

**Scenario:** `.go`-узлы в S3 и S7 [`unit`]

- **Given** `.go` с `@consumers:`
- **When** S3 (`--consumer`) / S7 (`--graph`)
- **Then** consumer-индекс включает `.go`; граф зависимостей содержит `.go`-файлы

**Scenario:** S8/S9 обратный резолв включает `.go` [`unit`]

- **Given** `.go` с `@tasks: TSK-NN` и спека, содержащая TSK-NN
- **When** `--specs` / `--spec=<path>`
- **Then** `.go`-файл присутствует в резолве spec → tasks → files наравне с `.ts` (FR-OR-39)

**Scenario:** Сканирование `.go` [`unit`]

- **Given** проект с `.go`, `.go.tmpl`, `.go.bak` и исключёнными директориями
- **When** scanFiles выполняется
- **Then** `.go` собираются наравне с `.ts`/`.tsx`; матч по суффиксу ровно `.go` (`x.go.tmpl`, `x.go.bak` не попадают); исключения (node_modules/, .git/, dist/, coverage/, build/, out/, скрытые) действуют и на `.go`

<!--/SECTION:BDD-->

<!--SECTION:VERIFICATION-->

## 5. Verification

| Command                                                                                                     | Required by      |
| ----------------------------------------------------------------------------------------------------------- | ---------------- |
| `tsc --noEmit`                                                                                              | typescript-rules |
| `node --import tsx --test --experimental-test-module-mocks cli/cmd/orient/__tests__/extract-header.test.ts` | node-test        |
| `node --import tsx --test --experimental-test-module-mocks cli/cmd/orient/__tests__/scan-files.test.ts`     | node-test        |
| `node --import tsx --test --experimental-test-module-mocks cli/cmd/orient/__tests__/build-index.test.ts`    | node-test        |
| `node --import tsx --test --experimental-test-module-mocks cli/cmd/orient/__tests__/orient.cmd.test.ts`     | node-test        |

- **Task-specific Completion additions:** None

<!--/SECTION:VERIFICATION-->

<!--SECTION:TEST_COVERAGE-->

## 6. Test Scenario Coverage

- Индексация header `.go` → `build-index.test.ts` :: `go: file in task/consumer indexes and S1 map`
- Контракт границы extractHeader → `extract-header.test.ts` :: `go: boundary at package clause` + `go: package word in comment is not boundary` + `go: no package clause → empty header` + `ts: boundary at first import (regression)`
- Аннотации после клаузы → `build-index.test.ts` :: `go: annotations below package clause not indexed, S1 shows (missing)`
- Build-директивы и BOM/CRLF → `extract-header.test.ts` :: `go: //go:build and BOM/CRLF do not break header`
- Entity TS-only, DBC игнорируется → `build-index.test.ts` :: `go: not in entity index, @exports: 0` + `go: @purpose in go header not keyword-indexed`
- S5 для `.go` → `orient.cmd.test.ts` :: `go: S5 — dbc parser not called, exports block empty, header rendered`
- Keyword только по `@file:` → `build-index.test.ts` :: `go: S4 finds by @file: words only` + `go: S4 row has no entity substring`
- `.go` без `@file:` → `build-index.test.ts` :: `go: without @file: → (missing) in S1/S5, present in task index`
- S6 no-match → `orient.cmd.test.ts` :: `go: --entity go-only name (and --fuzzy) → no-match message in stdout, exit 0`
- `.go`-узлы в S3/S7 → `build-index.test.ts` :: `go: consumer index includes .go; graph contains .go nodes`
- S8/S9 резолв → `build-index.test.ts` :: `go: --specs/--spec reverse resolve includes .go`
- Сканирование `.go` → `scan-files.test.ts` :: `go: collected alongside .ts/.tsx` + `go: suffix match — .go.tmpl/.go.bak skipped` + `go: exclusions apply`

<!--/SECTION:TEST_COVERAGE-->

<!--SECTION:EXECUTION_LOG-->

## 7. Execution Log

### Round 1 — 2026-08-16, initial

#### P1

- [ ] `[<ts>]` ver `<command>` → `<pass|fail>` [`exit=<code>`]
- [ ] `[<ts>]` DONE
      **Handoff →** artifacts: []; decisions: []; open: []

#### P2

- [ ] `[<ts>]` ver `<command>` → `<pass|fail>` [`exit=<code>`]
- [ ] `[<ts>]` DONE
      **Handoff →** artifacts: []; decisions: []; open: []

#### Round close

- [ ] `[<ts>]` DONE

<!--/SECTION:EXECUTION_LOG-->

<!--SECTION:NOTES-->

## 8. Notes

Отложено BDD-review как не специфицированное в orient.spec.md (кандидаты на будущий refine спеки, НЕ реализовывать в этом тикете):

- `/* */`-блоки в `.go`-header (D-007 говорит только про `//`-синтаксис; поведение текстового парсера на block-комментариях не зафиксировано)
- Регистр расширения в orient (`.GO`) — в отличие от lint (FR-14 регистро-независим), для scanFiles спека молчит
- Деградация при нечитаемом/битом `.go` (EACCES, невалидный UTF-8) — спека молчит; применять существующее поведение scanFiles без `.go`-специфики

<!--/SECTION:NOTES-->
