# Task: TSK-99 — lint: поддержка `.go` (текстовый набор проверок)

<!--SECTION:META-->

## 1. Meta

- **Task-ID:** TSK-99
- **Status:** [ ] TODO
- **Purpose:** `gennady lint` понимает `.go` на текстовом уровне (v1): `.go` в дефолтных расширениях, граница header = package-клауза, текстовый набор проверок активен, JSDoc/AST-проверки пропускаются (FR-14/15/16, D-013)
- **Scope:** `cli`
- **Module:** `lint` (refine)
- **Dependencies:** TSK-98
- **Reopens:** 0
- **Spec References:**
  - Module spec: [lint.spec.md §3 (LintCommand, FileHeaderEndLine, FileHeaderCheck, LanguageCheck, WordCountCheck), §5 (Supported Extensions, применимость по языкам, механизм пропуска), §6.1 (UT-25..UT-36, IT-20..22), §7 D-013](../../../specs/cli/lint/lint.spec.md)
  - Scope spec: [cli.spec.md FR-14/15/16 (§4.1), D-005, D-007, D-019](../../../specs/cli/cli.spec.md)
- **Runtime Backing:** `real-runtime`
- **Verification Levels:** `unit`, `integration`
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

- **Objective:** (1) Новый `cli/cmd/lint/utils/file-header-end.fn.ts` — FileHeaderEndLine `(content, filePath) → number`: `.ts`/`.tsx` — строка первого `import`, fallback — первая строка ПОСЛЕ leading-блока `//`-строк (блок = непрерывная последовательность `//`-строк от первой строки файла; `//`-строка определяется после trimStart; первая не-`//` строка, включая пустую, завершает блок и является границей; блок до EOF → `lines.length + 1`; shebang/`/*` первой строкой → 1 — намеренно); `.go` — строка package-клаузы (текстово: строка вида `package <name>`; подстрока «package» в комментарии — не граница); `.go` без `package` → 1; `.ts`-fallback к `.go` НЕ применяется. (2) `lint.cmd.ts`: resolveTargets — `.go` в дефолтных расширениях (регистро-независимо); LintCommand — выбор набора проверок по расширению: для `.go` только текстовый набор (file-header, anchors + AnchorThinCheck, word-count file-header часть, region-comments, disables, language file-header часть); DbcContractCheck/InvariantCountCheck/AnchorClassBodyCheck и JSDoc-части word-count/language для `.go` не вызываются. (3) `file-header.check.ts` / `word-count.check.ts` / `language.check.ts`: граница header через FileHeaderEndLine; file-header части работают на `.go`.
- **Rules:**
  - [typescript-rules](../../../ai/directives/coding/typescript-rules.xml)
- **Target Files:**
  - `cli/cmd/lint/utils/file-header-end.fn.ts` (NEW)
  - `cli/cmd/lint/lint.cmd.ts`
  - `cli/cmd/lint/checks/file-header.check.ts`
  - `cli/cmd/lint/checks/word-count.check.ts`
  - `cli/cmd/lint/checks/language.check.ts`
- **Inputs:** lint.spec.md §3/§5; cli.spec.md FR-14/15/16
- **Exit:** реализация по спеке; `tsc --noEmit` pass

<!--/SECTION:PHASE_P1-->

<!--SECTION:PHASE_P2-->

### P2 — test

- **Objective:** Тесты по lint.spec.md §6.1: в `resolve-targets.test.ts` — обновлённые UT-05/06/07 (`.go`/`.GO` в сборе) + новые UT-25/26; новый `file-header-end.test.ts` — UT-27..UT-30 + UT-28a; в `lint.cmd.test.ts` — UT-31..UT-36 (mock-set: текстовые проверки реальные, JSDoc/AST замоканы; ассерт — какие проверки вызваны для `.go` и что ошибки текстовых попадают в отчёт) + IT-20..IT-22. Плюс тикетные дополнения из BDD-review (новые ID): UT-37/38 (file-header-end), UT-39/45/46 (lint.cmd), UT-40..42 (file-header.check), UT-43 (language.check), UT-44 (word-count.check), IT-23..IT-25 (lint.cmd).
- **Rules:**
  - [node-test](../../../ai/directives/testing/node-test.xml)
- **Target Files:**
  - `cli/cmd/lint/__tests__/file-header-end.test.ts` (NEW)
  - `cli/cmd/lint/__tests__/resolve-targets.test.ts`
  - `cli/cmd/lint/__tests__/lint.cmd.test.ts`
  - `cli/cmd/lint/__tests__/file-header.check.test.ts`
  - `cli/cmd/lint/__tests__/language.check.test.ts`
  - `cli/cmd/lint/__tests__/word-count.check.test.ts`
- **Inputs:** P1 handoff; lint.spec.md §6.1
- **Exit:** все сценарии §4 покрыты; tests pass; существующие тесты lint не сломаны

<!--/SECTION:PHASE_P2-->

<!--SECTION:BDD-->

## 4. Acceptance Criteria (BDD)

**Feature:** `gennady lint` поддерживает `.go` на текстовом уровне (v1)

**Scenario:** `.go` в дефолтных расширениях [`unit`]

- **Given** директория с файлами `.ts` и `.go`
- **When** `gennady lint <dir>` без флагов
- **Then** собраны и `.ts`, и `.go` файлы
- **And** регистро-независимо: `.GO` ≡ `.go`

**Scenario:** Граница header для `.go` — package-клауза [`unit`]

- **Given** `.go` с header (`// @file:` / `// @consumers:`) перед `package`-клаузой
- **When** lint выполняется
- **Then** header засчитан, ошибок нет
- **And** Given header после `package`-клаузы → `ERR_CLI_LINT_MISSING_FILE` + `ERR_CLI_LINT_MISSING_CONSUMERS`

**Scenario:** Контракт FileHeaderEndLine [`contract`]

- **Given** сигнатура `(content: string, filePath: string) → number`
- **When** определяется граница header
- **Then** номер 1-based, header-зона строго выше границы
- **And** для `.ts`/`.tsx`: строка первого `import`; fallback — первая строка ПОСЛЕ leading-блока `//`-строк (trimStart; блок до EOF → `lines.length + 1`; shebang/`/*` первой строкой → 1)
- **And** для `.go`: строка package-клаузы; без `package` → 1; `.ts`-fallback к `.go` НЕ применяется (зона = все строки выше клаузы, включая пустые и `//go:build`)

**Scenario:** «package» в комментарии — не граница [`unit`]

- **Given** `.go` с `// @consumers: package-lock.json` или `// package doc` до настоящей клаузы
- **When** FileHeaderEndLine вызывается
- **Then** граница = строка настоящей клаузы; header засчитан; ложного `ERR_CLI_LINT_MISSING_FILE` нет

**Scenario:** `package main` на первой строке [`unit`]

- **Given** `.go`, начинающийся сразу с `package main` (без comment-строк)
- **When** lint выполняется
- **Then** граница = 1, header-зона пуста → обе file-header ошибки с позицией line 1

**Scenario:** `.go` без `package` и пустой файл [`unit`]

- **Given** `.go` без package-клаузы (включая пустой файл, 0 байт)
- **When** lint выполняется
- **Then** без падения; header-зона пуста → `ERR_CLI_LINT_MISSING_FILE` + `ERR_CLI_LINT_MISSING_CONSUMERS`

**Scenario:** Пропуск JSDoc/AST-проверок для `.go` [`unit`]

- **Given** `.go` с JSDoc-подобным комментарием (`/** @purpose … */`)
- **When** lint выполняется
- **Then** `DbcContractCheck` / `InvariantCountCheck` / `AnchorClassBodyCheck` не вызываются; `ERR_DBC_LINT_*` нет — это не ошибка
- **And** Given `.go` с 4+ регионами `// #region START_X — invariant: …` → нет `ERR_CLI_LINT_TOO_MANY_INVARIANTS` (InvariantCountCheck не вызван)
- **And** выбор набора регистро-независим: `foo.GO` → текстовый набор

**Scenario:** Текстовые проверки работают на `.go` [`unit`]

- **Given** `.go` с нарушениями текстовых проверок
- **When** lint выполняется
- **Then** anchors (парность), anchor-thin, region-comments, disables срабатывают как на `.ts`
- **And** word-count/language активны только file-header частями: нарушение в header → ошибка; нарушение в теле ниже `package` (кириллица, > maxWords в обычном `//`-комментарии) → не ошибка

**Scenario:** Go-директивы — не disable-маркеры [`unit`]

- **Given** `.go` с `//nolint` и `//go:generate` без `D-NNN`
- **When** lint выполняется
- **Then** нет `ERR_CLI_LINT_UNAUTHORIZED_DISABLE` (распознавание Go-директив отложено, D-013)

**Scenario:** BOM и CRLF [`unit`]

- **Given** `.go` с BOM перед `// @file:` или с CRLF-окончаниями
- **When** lint выполняется
- **Then** header распознан (нет ложного `MISSING_FILE`); номера строк в ошибках корректны

**Scenario:** Явный `.go` файл позиционно [`integration`]

- **Given** валидный чистый `a.go` с header
- **When** `gennady lint a.go`
- **Then** файл пролинчен текстовым набором; пустой stdout; exit 0

**Scenario:** Ошибки `.go` в ESLint-формате [`integration`]

- **Given** `.go` с header-ошибками
- **When** lint выполняется
- **Then** ошибки в едином ESLint-формате; позиция до `package`-клаузы (IT-20)

**Scenario:** Смешанная директория [`integration`]

- **Given** директория с `.ts` и `.go` за один проход без флагов (IT-21): чистый `.ts` + `.go` с header-ошибкой (и зеркально)
- **When** `gennady lint <dir>`
- **Then** оба файла проверены; ошибки атрибутированы правильным файлам; exit 1 при ошибке в любом

**Scenario:** `--staged` с `.go` [`integration`]

- **Given** staged `.go`-файлы
- **When** `gennady lint --staged`
- **Then** `.go` попадают в набор и линтуются (IT-22)

**Scenario:** `--autofix` на `.go` — no-op [`integration`]

- **Given** `.go` с текстовыми ошибками
- **When** `gennady lint --autofix a.go`
- **Then** без падения; файл не изменён; `Auto-fixed: 0`; exit определяется оставшимися ошибками

**Scenario:** Паритет ошибок резолвинга [`integration`]

- **Given** явно переданный несуществующий `missing.go`
- **When** lint выполняется
- **Then** `ERR_CLI_LINT_RESOLVE_FAILED` в stderr; поведение идентично `.ts`-ветке (расширение не влияет на ветку ошибок резолвинга)

<!--/SECTION:BDD-->

<!--SECTION:VERIFICATION-->

## 5. Verification

| Command                                                                                                      | Required by      |
| ------------------------------------------------------------------------------------------------------------ | ---------------- |
| `tsc --noEmit`                                                                                               | typescript-rules |
| `node --import tsx --test --experimental-test-module-mocks cli/cmd/lint/__tests__/file-header-end.test.ts`   | node-test        |
| `node --import tsx --test --experimental-test-module-mocks cli/cmd/lint/__tests__/resolve-targets.test.ts`   | node-test        |
| `node --import tsx --test --experimental-test-module-mocks cli/cmd/lint/__tests__/lint.cmd.test.ts`          | node-test        |
| `node --import tsx --test --experimental-test-module-mocks cli/cmd/lint/__tests__/file-header.check.test.ts` | node-test        |
| `node --import tsx --test --experimental-test-module-mocks cli/cmd/lint/__tests__/language.check.test.ts`    | node-test        |
| `node --import tsx --test --experimental-test-module-mocks cli/cmd/lint/__tests__/word-count.check.test.ts`  | node-test        |

- **Task-specific Completion additions:** None

<!--/SECTION:VERIFICATION-->

<!--SECTION:TEST_COVERAGE-->

## 6. Test Scenario Coverage

- `.go` в дефолтных расширениях → `resolve-targets.test.ts` :: `UT-05` (обновлён: `.ts`/`.tsx`/`.go` в сборе, `.js`/`.json` пропущены) + `UT-07` (обновлён: `.TS`/`.TSX`/`.GO` регистро-независимо) + `UT-25` (явно переданный `.go`) + `UT-26` (директория с `.go` и `.mod`/`.sum`)
- Граница header для `.go` → `lint.cmd.test.ts` :: `UT-31` (без `// @file:` перед `package` → MISSING_FILE) + `UT-32` (header после `package` → обе ошибки)
- Контракт FileHeaderEndLine → `file-header-end.test.ts` :: `UT-27` (`.ts`: первый `import`) + `UT-28` (`.go`: package-клауза) + `UT-28a` (`.go`: package, а не `import` ниже) + `UT-29` (`.go` без `import`) + `UT-30` (`.ts` fallback: после leading-блока `//`-строк) + `UT-37` (тикетное: `.ts`-fallback НЕ применяется к `.go` — пустые строки и `//go:build` выше клаузы входят в header-зону) + `UT-38` (тикетное: подстрока «package» в комментарии — не граница)
- «package» в комментарии — не граница → `file-header-end.test.ts` :: `UT-38`
- `package main` на первой строке → `file-header.check.test.ts` :: `UT-40` (тикетное: граница 1 → обе ошибки с line 1)
- `.go` без `package` и пустой файл → `lint.cmd.test.ts` :: `UT-36` (без package → обе ошибки) + `file-header.check.test.ts` :: `UT-41` (тикетное: пустой файл 0 байт → обе ошибки, без падения)
- Пропуск JSDoc/AST-проверок → `lint.cmd.test.ts` :: `UT-33` (JSDoc-подобный комментарий → нет `ERR_DBC_LINT_*`, DbcContractCheck не вызван) + `UT-39` (тикетное: `.GO` → текстовый набор, регистро-независимость выбора) + `UT-46` (тикетное: 4+ region-invariant в `.go` → нет `ERR_CLI_LINT_TOO_MANY_INVARIANTS`, InvariantCountCheck не вызван)
- Текстовые проверки работают на `.go` → `lint.cmd.test.ts` :: `UT-34` (непарный `// #region` → ANCHOR_UNPAIRED_START) + `UT-35` (`@ts-ignore` → UNAUTHORIZED_DISABLE) + `language.check.test.ts` :: `UT-43` (тикетное: file-header часть активна — кириллица в header → ошибка, в теле ниже `package` → не ошибка) + `word-count.check.test.ts` :: `UT-44` (тикетное: file-header часть — > maxWords в `@file:` → ошибка, в теле → не ошибка)
- Go-директивы — не disable-маркеры → `lint.cmd.test.ts` :: `UT-45` (тикетное: `//nolint`, `//go:generate` без D-NNN → нет UNAUTHORIZED_DISABLE)
- BOM и CRLF → `file-header.check.test.ts` :: `UT-42` (тикетное: BOM/CRLF — header распознан, номера строк корректны)
- Явный `.go` файл позиционно → `lint.cmd.test.ts` :: `IT-23` (тикетное: чистый `a.go` → пустой stdout, exit 0)
- Ошибки `.go` в ESLint-формате → `lint.cmd.test.ts` :: `IT-20` (`.go` без header → MISSING_FILE/MISSING_CONSUMERS в stdout, exit 1)
- Смешанная директория → `lint.cmd.test.ts` :: `IT-21` (`.ts` + `.go` за один проход; `.go` — только текстовые ошибки, без `ERR_DBC_LINT_*`)
- `--staged` с `.go` → `lint.cmd.test.ts` :: `IT-22` (staged `.go` пролинчен наравне с `.ts`)
- `--autofix` на `.go` — no-op → `lint.cmd.test.ts` :: `IT-24` (тикетное: файл не изменён, `Auto-fixed: 0`, без падения)
- Паритет ошибок резолвинга → `lint.cmd.test.ts` :: `IT-25` (тикетное: `missing.go` → ERR_CLI_LINT_RESOLVE_FAILED, ветка как у `.ts`)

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
