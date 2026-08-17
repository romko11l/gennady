# Task: TSK-98 — регистрация Go-правил в `ai/directives/knowledge.xml`

<!--SECTION:META-->

## 1. Meta

- **Task-ID:** TSK-98
- **Status:** [ ] TODO
- **Purpose:** Зарегистрировать три Go-правила в реестре `knowledge.xml`: golang-rules (Coding), go-test (Testing), golang-setup (Infra) — с File/Purpose/Triggers/SkipWhen/ActivationHint/CheckPhase/RequiresVerification/CrossRef по конвенциям категорий
- **Scope:** `infra-golang`
- **Module:** —
- **Dependencies:** TSK-95, TSK-96, TSK-97
- **Reopens:** 0
- **Spec References:**
  - Scope spec: [infra-golang.spec.md §5 (Effective Rules), §6 (Verification Commands), §10 (Handoff)](../../../specs/infra-golang/infra-golang.spec.md)
  - Registry: [knowledge.xml](../../../ai/directives/knowledge.xml) (формат Rule, CheckPhaseOrder)
- **Runtime Backing:** `real-runtime`
- **Verification Levels:** `static`
- **Deferred Runtime Scope:** None

<!--/SECTION:META-->

<!--SECTION:PHASES_OVERVIEW-->

## 2. Phases Overview

| ID  | Kind   | Deps | Status |
| --- | ------ | ---- | ------ |
| P1  | config | —    | [ ]    |

<!--/SECTION:PHASES_OVERVIEW-->

## 3. Phases

<!--SECTION:PHASE_P1-->

### P1 — config

- **Objective:** Добавить в `<Rules>` три записи (diff строго аддитивный): (1) `golang-rules` в `<Coding>` — по образцу typescript-rules (CheckPhase=typecheck, RequiresVerification=check-command); (2) `go-test` в `<Testing>` — зеркалит node-test (CheckPhase=test, RequiresVerification=check-command, CrossRef→testing-common); (3) `golang-setup` в `<Infra>` — по конвенции Infra как git-setup/nodejs-npm-setup (CheckPhase/RequiresVerification пустые). Triggers/SkipWhen — выбор по стеку проекта: go-test активируется для `*_test.go`/Go-стека и не пересекается с node-test/vitest-rules. Значения CheckPhase ∈ CheckPhaseOrder; RequiresVerification — только алиасы из §6 infra-golang.
- **Rules:** None (config-only правка реестра)
- **Target Files:**
  - `ai/directives/knowledge.xml`
- **Inputs:** TSK-95/96/97 handoffs (файлы правил на диске); knowledge.xml; infra-golang.spec.md §5/§6
- **Exit:** три записи добавлены; XML well-formed; файлы правил существуют; §5 Verification — pass

<!--/SECTION:PHASE_P1-->

<!--SECTION:BDD-->

## 4. Acceptance Criteria (BDD)

**Feature:** регистрация golang-rules, go-test, golang-setup в knowledge.xml

**Scenario:** Три записи в правильных категориях [`static`]

- **Given** §5 Effective Rules спеки infra-golang
- **When** регистрация выполнена
- **Then** golang-rules добавлен в `<Coding>`, go-test — в `<Testing>`, golang-setup — в `<Infra>` (категория = колонка Category из §5)
- **And** у каждой записи File/Purpose/Triggers/SkipWhen/ActivationHint
- **And** id записей уникальны глобально по всему `<Rules>`

**Scenario:** CheckPhase и RequiresVerification по конвенции [`static`]

- **Given** CheckPhaseOrder = `typecheck test lint format` и конвенции существующих записей
- **When** регистрация выполнена
- **Then** golang-rules: CheckPhase=typecheck, RequiresVerification=check-command (по образцу typescript-rules)
- **And** go-test: CheckPhase=test, RequiresVerification=check-command (зеркалит node-test)
- **And** golang-setup: CheckPhase/RequiresVerification — по Infra-конвенции (пустые, как у git-setup/nodejs-npm-setup)
- **And** каждое непустое CheckPhase ∈ CheckPhaseOrder; RequiresVerification — только алиасы §6 infra-golang, без выдуманных

**Scenario:** CrossRef go-test → testing-common [`static`]

- **Given** наследование go-test от testing-common (§5, TSK-96)
- **When** регистрация выполнена
- **Then** запись go-test содержит `<CrossRef id="testing-common">`
- **And** цель CrossRef существует в реестре (висячих ссылок нет)

**Scenario:** Валидность и наличие файлов [`static`]

- **Given** TSK-95/96/97 закрыты
- **When** регистрация выполнена
- **Then** knowledge.xml — well-formed XML
- **And** все три `<File>` пути существуют на диске; пути относительные, без `..`
- **And** если файлы правил отсутствуют (TSK-95/96/97 не закрыты) — тикет не закрывается (DAG-блокировка явная, не молчаливый зелёный прогон)

**Scenario:** Строго аддитивный diff [`static`]

- **Given** существующие записи, атрибут `<AiKnowledge ver="2.0">` и `<CheckPhaseOrder>`
- **When** добавляются три новые записи
- **Then** ни одна существующая запись, `ver`, CheckPhaseOrder не изменены

**Scenario:** Нет двойной активации runner-правил в mixed-репо [`static`]

- **Given** репо содержит и `package.json`, и `go.mod` (mixed, §4 спеки)
- **When** в Target Test Files одновременно `*.go` и `*.ts`
- **Then** Triggers/SkipWhen записей гарантируют: go-test — только для `*_test.go`/Go-стека, node-test/vitest-rules — только для TS-файлов; ни один файл не покрывается двумя runner-правилами

<!--/SECTION:BDD-->

<!--SECTION:VERIFICATION-->

## 5. Verification

| Command                                                                                                                                      | Required by                    |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| `python3 -c "import xml.etree.ElementTree as ET; ET.parse('ai/directives/knowledge.xml')"`                                                   | scaffold (XML)                 |
| `grep -c 'id="golang-rules"' ai/directives/knowledge.xml` → ровно 1                                                                          | spec §10                       |
| `grep -c 'id="go-test"' ai/directives/knowledge.xml` → ровно 1                                                                               | spec §10                       |
| `grep -c 'id="golang-setup"' ai/directives/knowledge.xml` → ровно 1                                                                          | spec §10                       |
| `test -f ai/directives/coding/golang-rules.xml && test -f ai/directives/testing/go-test.xml && test -f ai/directives/infra/golang-setup.xml` | DAG-зависимости (TSK-95/96/97) |
| `git diff ai/directives/knowledge.xml` — только добавления, ни одного удаления/изменения существующих строк                                  | scaffold (аддитивность)        |

- **Task-specific Completion additions:** None

<!--/SECTION:VERIFICATION-->

<!--SECTION:TEST_COVERAGE-->

## 6. Test Scenario Coverage

- Три записи в правильных категориях → `grep -c` × 3 + содержательная проверка при `sdd-audit`
- CheckPhase и RequiresVerification по конвенции → содержательная проверка при `sdd-audit` (сверка с образцами typescript-rules/node-test/git-setup)
- CrossRef go-test → testing-common → содержательная проверка при `sdd-audit`
- Валидность и наличие файлов → `python3 … ET.parse(…)` + `test -f` × 3
- Строго аддитивный diff → `git diff ai/directives/knowledge.xml`
- Нет двойной активации → содержательная проверка при `sdd-audit` (Triggers/SkipWhen go-test vs node-test)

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
