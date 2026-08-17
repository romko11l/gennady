# Task: TSK-96 — author `ai/directives/testing/go-test.xml`

<!--SECTION:META-->

## 1. Meta

- **Task-ID:** TSK-96
- **Status:** [ ] TODO
- **Purpose:** Написать testing-правило `go-test.xml` (research-and-author): дельты Go-раннера поверх testing-common — `go test -race -count=1`, table-driven, testify для assert-ов (D-004)
- **Scope:** `infra-golang`
- **Module:** —
- **Dependencies:** None
- **Reopens:** 0
- **Spec References:**
  - Scope spec: [infra-golang.spec.md §2 (Tool Stack), §5 (Effective Rules), §6 (Verification Commands), §7 (D-004), §9 (Bootstrap), §10 (Handoff)](../../../specs/infra-golang/infra-golang.spec.md)
  - Registry-образец: [knowledge.xml — записи testing-common / node-test](../../../ai/directives/knowledge.xml)
- **Runtime Backing:** `real-runtime`
- **Verification Levels:** `static`
- **Deferred Runtime Scope:** None

<!--/SECTION:META-->

<!--SECTION:PHASES_OVERVIEW-->

## 2. Phases Overview

| ID  | Kind | Deps | Status |
| --- | ---- | ---- | ------ |
| P1  | doc  | —    | [ ]    |

<!--/SECTION:PHASES_OVERVIEW-->

## 3. Phases

<!--SECTION:PHASE_P1-->

### P1 — doc

- **Objective:** Research-and-author: (1) WebFetch источников (Effective Go — раздел про тесты, Go Wiki CodeReviewComments, uber-go/guide, testify docs при необходимости); (2) написать `ai/directives/testing/go-test.xml` по структуре `node-test.xml`. Содержание — только дельты Go-раннера поверх testing-common: дефолтная команда `go test -race -count=1 ./...` с rationale флагов, table-driven стиль, testify ограничен assert-ами, явный отказ от ginkgo/gomega (D-004), семантика `./...` относительно корня Go-модуля, известное ограничение `-race` (CGO) с допустимым fallback. Регистрация в knowledge.xml — НЕ в этом тикете (TSK-98).
- **Rules:** None (authoring-фаза rule-less — Cascade Table `tasks/infra-golang/README.md`)
- **Target Files:**
  - `ai/directives/testing/go-test.xml`
- **Inputs:** infra-golang.spec.md §2/§5/§6/§7/§9/§10; образцы `ai/directives/testing/common.xml`, `ai/directives/testing/node-test.xml`
- **Exit:** файл написан; XML well-formed; источники research перечислены в Execution Log; §5 Verification — pass

<!--/SECTION:PHASE_P1-->

<!--SECTION:BDD-->

## 4. Acceptance Criteria (BDD)

**Feature:** testing-правило go-test — дельты Go-раннера поверх testing-common

**Scenario:** Структура, путь и язык [`static`]

- **Given** конвенции директив репозитория
- **When** файл написан
- **Then** путь ровно `ai/directives/testing/go-test.xml`; XML well-formed; структура повторяет `node-test.xml`; директивный текст — English-only

**Scenario:** Наследование без дублирования [`static`]

- **Given** testing-common уже покрывает case flow, phase anchors, unified context + factory, BDD mapping, file budget
- **When** агент читает go-test.xml
- **Then** заявлено наследование testing-common; перечисленные разделы НЕ повторяются дословно — только ссылка и дельты
- **And** противоречий с testing-common нет, либо каждое явно помечено как осознанное переопределение

**Scenario:** Дефолтная команда и флаги [`static`]

- **Given** D-004 и test-command из §6
- **When** агент читает правило
- **Then** дефолтная команда — `go test -race -count=1 ./...`, побайтово совпадает с §6
- **And** есть rationale для `-race` (гонки не маскируются) и `-count=1` (кэш не маскирует падения)
- **And** `./...` трактуется относительно корня Go-модуля (mixed-монорепо: `services/<go-svc>/`, D-001)

**Scenario:** Table-driven + testify с границей доверия [`static`]

- **Given** D-004
- **When** агент читает правило
- **Then** описан table-driven стиль; testify — для assert-ов, без обязательных suite/mock
- **And** ginkgo/gomega явно отклонены со ссылкой на D-004 (не просто «не упомянуты»)

**Scenario:** Без Node-зависимостей [`static`]

- **Given** Vision §1 (стек без Node в целевом проекте)
- **When** агент читает правило
- **Then** правило не предписывает npm-пакеты и Node-раннеры

**Scenario:** Недоступность race detector — известное ограничение [`static`]

- **Given** платформа без CGO/поддержки `-race`
- **When** агент читает правило
- **Then** ограничение зафиксировано и указан допустимый fallback (иначе дефолтная команда §6 нерабочая без объяснения)

**Scenario:** Research источников без фабрикации [`static`]

- **Given** bootstrap §9 (research-and-author через WebFetch)
- **When** источник недоступен или research частичный
- **Then** контент не фабрикуется из памяти LLM; использованные источники перечислены в Execution Log

**Scenario:** Не-регрессия репозитория без Go toolchain [`static`]

- **Given** Go toolchain в этом репо не установлен (§9)
- **When** файл добавлен
- **Then** существующие проверки репозитория (lint/format-гейты) проходят без установки Go

<!--/SECTION:BDD-->

<!--SECTION:VERIFICATION-->

## 5. Verification

| Command                                                                                                       | Required by          |
| ------------------------------------------------------------------------------------------------------------- | -------------------- |
| `test -f ai/directives/testing/go-test.xml`                                                                   | scaffold (структура) |
| `python3 -c "import xml.etree.ElementTree as ET; ET.parse('ai/directives/testing/go-test.xml')"`              | scaffold (XML)       |
| `grep -qF "go test -race -count=1 ./..." ai/directives/testing/go-test.xml`                                   | spec §6 / D-004      |
| `grep -qi "testify" ai/directives/testing/go-test.xml && grep -qi "ginkgo" ai/directives/testing/go-test.xml` | spec D-004           |
| `npm run format:check`                                                                                        | repo gate            |

- **Task-specific Completion additions:** список реально использованных источников research записан в Execution Log

<!--/SECTION:VERIFICATION-->

<!--SECTION:TEST_COVERAGE-->

## 6. Test Scenario Coverage

- Структура, путь и язык → `test -f …` + `python3 … ET.parse(…)`; English-only — при `sdd-audit`
- Наследование без дублирования → содержательная проверка при `sdd-audit` (дельты vs common.xml)
- Дефолтная команда и флаги → `grep -qF "go test -race -count=1 ./..." …`; rationale и cwd-семантика — при `sdd-audit`
- Table-driven + testify → `grep -qi "testify" … && grep -qi "ginkgo" …`; граница testify — при `sdd-audit`
- Без Node-зависимостей → содержательная проверка при `sdd-audit`
- Race-detector fallback → содержательная проверка при `sdd-audit`
- Research источников → запись в Execution Log; при `sdd-audit`
- Не-регрессия репозитория → `npm run format:check`

<!--/SECTION:TEST_COVERAGE-->

<!--SECTION:EXECUTION_LOG-->

## 7. Execution Log

### Round 1 — 2026-08-16, initial

#### P1

- [ ] `[<ts>]` ver `<command>` → `<pass|fail>` [`exit=<code>`]
- [ ] `[<ts>]` DONE
      **Handoff →** artifacts: []; decisions: []; open: []

#### Round close

- [ ] `[<ts>]` DONE

<!--/SECTION:EXECUTION_LOG-->
