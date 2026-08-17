# Task: TSK-95 — author `ai/directives/coding/golang-rules.xml`

<!--SECTION:META-->

## 1. Meta

- **Task-ID:** TSK-95
- **Status:** [x] DONE
- **Purpose:** Написать coding-правило `golang-rules.xml` (research-and-author): идиоматичный Go, doc-конвенции pkg.go.dev, текстовый формат Go-контрактов (владелец формата — это правило, cli D-019)
- **Scope:** `infra-golang`
- **Module:** —
- **Dependencies:** None
- **Reopens:** 0
- **Spec References:**
  - Scope spec: [infra-golang.spec.md §2 (Tool Stack), §5 (Effective Rules), §7 (D-001..D-009), §9 (Bootstrap), §10 (Handoff)](../../../specs/infra-golang/infra-golang.spec.md)
  - Cross-scope: [cli.spec.md D-019](../../../specs/cli/cli.spec.md) — формат Go-контрактов определяет это правило
- **Runtime Backing:** `real-runtime`
- **Verification Levels:** `static`
- **Deferred Runtime Scope:** None

<!--/SECTION:META-->

<!--SECTION:PHASES_OVERVIEW-->

## 2. Phases Overview

| ID  | Kind | Deps | Status |
| --- | ---- | ---- | ------ |
| P1  | doc  | —    | [x]    |

<!--/SECTION:PHASES_OVERVIEW-->

## 3. Phases

<!--SECTION:PHASE_P1-->

### P1 — doc

- **Objective:** Research-and-author: (1) WebFetch источников — Effective Go, Go Wiki CodeReviewComments, uber-go/guide; (2) написать `ai/directives/coding/golang-rules.xml` по структуре существующих coding-правил (образец — `typescript-rules.xml`). Содержание: идиоматичный Go (именование, ошибки, интерфейсы, композиция); конвенции doc-комментариев pkg.go.dev (пакетный комментарий, комментарии экспортируемых сущностей); текстовый формат Go-контракта в `//` doc-комментариях (владелец формата — это правило, cli D-019). Правило не дублирует машинные проверки golangci-lint/gofmt (D-002/D-003), не описывает установку инструментов и тестовые конвенции (граница с golang-setup/go-test).
- **Rules:** None (authoring-фаза rule-less — правила Go производятся этой волной, Cascade Table `tasks/infra-golang/README.md`)
- **Target Files:**
  - `ai/directives/coding/golang-rules.xml`
- **Inputs:** infra-golang.spec.md §2/§5/§7/§9/§10; cli.spec.md D-019; образец структуры `ai/directives/coding/typescript-rules.xml`
- **Exit:** файл написан; XML well-formed; источники research перечислены в Execution Log; §5 Verification — pass

<!--/SECTION:PHASE_P1-->

<!--SECTION:BDD-->

## 4. Acceptance Criteria (BDD)

**Feature:** coding-правило golang-rules для Go-проектов под SDD

**Scenario:** Структура и язык директивы [`static`]

- **Given** конвенции директив репозитория
- **When** файл `ai/directives/coding/golang-rules.xml` написан
- **Then** XML well-formed и структура повторяет существующие coding-правила (образец — `typescript-rules.xml`)
- **And** директивный текст — English-only (идентификаторы, имена, пути — не нарушение)

**Scenario:** Doc-конвенции pkg.go.dev [`static`]

- **Given** спека §2.1 (docs зашиты в golang-rules, отдельного инструмента нет)
- **When** агент читает правило
- **Then** описаны конвенции doc-комментариев pkg.go.dev: пакетный комментарий, комментарии экспортируемых сущностей

**Scenario:** Текстовый формат Go-контрактов [`static`]

- **Given** cli D-019 (формат Go-контрактов определяет golang-rules) и v1 lint/orient — текстовый уровень без Go AST
- **When** агент читает правило
- **Then** определён формат контракта в `//` doc-комментариях, извлекаемый построчным/regex-парсером
- **And** каждый пример формата в правиле валиден по грамматике самого правила (self-consistency)

**Scenario:** Делегация машинных проверок [`static`]

- **Given** D-002 (golangci-lint) и D-003 (gofmt + goimports)
- **When** агент читает правило
- **Then** правило не дублирует машинные проверки линтера/форматтеров, а ссылается на них

**Scenario:** Research источников без фабрикации [`static`]

- **Given** bootstrap §9: Effective Go, Go Wiki CodeReviewComments, uber-go/guide — через WebFetch
- **When** источник недоступен / редиректит / вернул неполный контент
- **Then** контент не фабрикуется из памяти LLM — gap фиксируется в Execution Log
- **And** при частичном research использованные источники явно перечислены
- **And** при расхождении источников по практике выбран один вариант с rationale и ссылкой на источник

**Scenario:** Граница с go-test и golang-setup [`static`]

- **Given** параллельно authoring'ятся `go-test.xml` (TSK-96) и `golang-setup.xml` (TSK-97, владелец пина версий по D-009)
- **When** правило затрагивает установку инструментов, версии или тестовые конвенции
- **Then** это только ссылка на соответствующее правило, не описание

**Scenario:** Нейтральность к двум контурам репозиториев [`static`]

- **Given** D-001: чистый Go-репо без Node и mixed-монорепо
- **When** правило применяется
- **Then** оно не требует Node-инструментов в чистом контуре и не дублирует/переопределяет typescript-rules в mixed

**Scenario:** Не-регрессия репозитория без Go toolchain [`static`]

- **Given** Go toolchain для authoring не нужен и в этом репо не установлен (§9)
- **When** файл добавлен
- **Then** существующие проверки репозитория (lint/format-гейты) проходят без установки Go

<!--/SECTION:BDD-->

<!--SECTION:VERIFICATION-->

## 5. Verification

| Command                                                                                                                  | Required by          |
| ------------------------------------------------------------------------------------------------------------------------ | -------------------- |
| `test -f ai/directives/coding/golang-rules.xml`                                                                          | scaffold (структура) |
| `python3 -c "import xml.etree.ElementTree as ET; ET.parse('ai/directives/coding/golang-rules.xml')"`                     | scaffold (XML)       |
| `grep -q "pkg.go.dev" ai/directives/coding/golang-rules.xml`                                                             | spec §2.1            |
| `grep -q "golangci-lint" ai/directives/coding/golang-rules.xml && grep -q "gofmt" ai/directives/coding/golang-rules.xml` | spec D-002/D-003     |
| `npm run format:check`                                                                                                   | repo gate            |

- **Task-specific Completion additions:** список реально использованных источников research записан в Execution Log (per-сценарий «Research источников без фабрикации»)

<!--/SECTION:VERIFICATION-->

<!--SECTION:TEST_COVERAGE-->

## 6. Test Scenario Coverage

- Структура и язык директивы → `test -f …` + `python3 … ET.parse(…)`; English-only — содержательная проверка при `sdd-audit`
- Doc-конвенции pkg.go.dev → `grep -q "pkg.go.dev" …`; полнота конвенций — при `sdd-audit`
- Текстовый формат Go-контрактов → содержательная проверка при `sdd-audit` (формат + self-consistency примеров)
- Делегация машинных проверок → `grep -q "golangci-lint" … && grep -q "gofmt" …`
- Research источников без фабрикации → запись источников в Execution Log; при `sdd-audit`
- Граница с go-test и golang-setup → содержательная проверка при `sdd-audit`
- Нейтральность к двум контурам → содержательная проверка при `sdd-audit`
- Не-регрессия репозитория → `npm run format:check`

<!--/SECTION:TEST_COVERAGE-->

<!--SECTION:EXECUTION_LOG-->

## 7. Execution Log

### Round 1 — 2026-08-16, initial

#### P1

- [x] `2026-08-17T08:22:36Z` discovery file `ai/directives/coding/golang-rules.xml` уже существует с полным содержимым (resume после падения предыдущего агента); XML не well-formed: сырой `&` в `&T{...}` (line 68, col 330) и сырой `<` в `<-chan` (line 379)
- [x] `2026-08-17T08:22:36Z` tried `prettier --write specs/infra-golang/infra-golang.spec.md` → предыдущий агент чинил pre-existing format drift в спеке (content-preserving); правка применена до падения, в этой сессии не повторялась
- [x] `2026-08-17T08:24:00Z` decision research_sources=Effective Go (go.dev/doc/effective_go), Go Wiki CodeReviewComments (go.dev/wiki/CodeReviewComments), uber-go/guide, Go Doc Comments (go.dev/doc/comment) ← research выполнен через WebFetch в предыдущей сессии; источники перечислены явно per BDD «Research источников без фабрикации»
- [x] `2026-08-17T08:24:30Z` ver python3 -c "import xml.etree.ElementTree as ET; ET.parse('ai/directives/coding/golang-rules.xml')" → pass exit=0
- [x] `2026-08-17T08:26:00Z` ver /gennady/ai/skills/sdd-execute/scripts/sdd verify ai/directives/coding/golang-rules.xml → pass exit=0
- [x] `2026-08-17T08:26:00Z` ver npm run type-check → pass exit=0
- [x] `2026-08-17T08:26:00Z` ver npx tsx ~/Developer/gennady/cli/gennady.ts lint ai/directives/coding/golang-rules.xml → pass exit=0
- [x] `2026-08-17T08:26:00Z` ver npm run test → pass exit=0
- [x] `2026-08-17T08:30:53Z` ver test -f ai/directives/coding/golang-rules.xml → pass exit=0
- [x] `2026-08-17T08:30:53Z` ver grep -q "pkg.go.dev" ai/directives/coding/golang-rules.xml → pass exit=0
- [x] `2026-08-17T08:30:53Z` ver grep -q "golangci-lint" ai/directives/coding/golang-rules.xml && grep -q "gofmt" ai/directives/coding/golang-rules.xml → pass exit=0
- [x] `2026-08-17T08:30:53Z` ver npm run format:check → pass exit=0
- [x] `2026-08-17T08:30:53Z` DONE
      **Handoff →** artifacts: [ai/directives/coding/golang-rules.xml]; decisions: [contract-format-owner=golang-rules (cli D-019), machine-checks-delegated=golangci-lint+gofmt/goimports (D-002/D-003), boundaries=golang-setup+go-test referenced-not-described, research_sources=Effective Go+CodeReviewComments+uber-go/guide+go.dev/doc/comment]; open: []

#### Round close

- [x] `2026-08-17T08:32:24Z` sync infra-golang+root
- [x] `2026-08-17T08:32:24Z` DONE

#### Post-audit remediation (audit R1 = PASS, minor findings; operator approved inline fixes)

- [x] `2026-08-17T08:55:36Z` F-01: doc-link `[VendorGateway]` → `[ports.VendorGateway]` в PT_GO_PKG_DOCS_SYNTAX (golang-rules.xml) — cross-package ссылка не резолвилась на pkg.go.dev
- [x] `2026-08-17T08:55:36Z` F-02: добавлен `// @file:`-заголовок в сниппет PT_GO_PKG_DOCS_SYNTAX — self-consistency примера с грамматикой правила
- [x] `2026-08-17T08:55:36Z` F-03: токен `sync` добавлен в канонический словарь Execution Log (scaffold.directive.xml TASKS_README_STRUCTURE) — легализована существующая практика Round close
- [x] `2026-08-17T08:55:36Z` F-04 (info): предложение о repair-токене отклонено — событие фиксируется этим блоком; отдельный токен не вводится

<!--/SECTION:EXECUTION_LOG-->
