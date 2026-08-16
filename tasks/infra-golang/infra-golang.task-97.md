# Task: TSK-97 — author `ai/directives/infra/golang-setup.xml`

<!--SECTION:META-->

## 1. Meta

- **Task-ID:** TSK-97
- **Status:** [ ] TODO
- **Purpose:** Написать infra-правило `golang-setup.xml` (research-and-author): toolchain-пин (D-007), единый источник версий golangci-lint/lefthook (D-009), хуки lefthook/husky (D-005), CI-шаблоны (D-006), сборка check-command (§6)
- **Scope:** `infra-golang`
- **Module:** —
- **Dependencies:** None
- **Reopens:** 0
- **Spec References:**
  - Scope spec: [infra-golang.spec.md §2 (Tool Stack), §3 (Workflow), §4 (File Structure), §6 (Verification Commands), §7 (D-005/D-006/D-007/D-009), §9 (Bootstrap), §10 (Handoff)](../../../specs/infra-golang/infra-golang.spec.md)
  - Registry-образец: [knowledge.xml — записи git-setup / nodejs-npm-setup](../../../ai/directives/knowledge.xml)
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

- **Objective:** Research-and-author: (1) WebFetch источников (документация golangci-lint — установка и version-pin, lefthook, setup-go / golangci-lint-action, Go toolchain directive); (2) написать `ai/directives/infra/golang-setup.xml` по структуре `git-setup.xml` / `nodejs-npm-setup.xml`. Содержание: пин Go директивой `toolchain` в go.mod (D-007); единый файл-источник версии golangci-lint (`.golangci-version` в корне модуля), читаемый локальной установкой и CI, тот же механизм для lefthook (D-009); хуки — lefthook в чистом Go-репо, husky в mixed, pre-commit = быстрое подмножество lint + format-check (D-005); CI — шаблон GitHub Actions (setup-go + golangci-lint-action) и шаблон GitLab CI с тем же check-command (D-006); check-command по CheckPhaseOrder (§6); оба контура репо (D-001) включая multi-module `services/`.
- **Rules:** None (authoring-фаза rule-less — Cascade Table `tasks/infra-golang/README.md`)
- **Target Files:**
  - `ai/directives/infra/golang-setup.xml`
- **Inputs:** infra-golang.spec.md целиком; образцы `ai/directives/infra/git-setup.xml`, `ai/directives/infra/nodejs-npm-setup.xml`
- **Exit:** файл написан; XML well-formed; источники research перечислены в Execution Log; §5 Verification — pass

<!--/SECTION:PHASE_P1-->

<!--SECTION:BDD-->

## 4. Acceptance Criteria (BDD)

**Feature:** infra-правило golang-setup — воспроизводимый Go-стек целевого репозитория

**Scenario:** Структура, путь и язык [`static`]

- **Given** конвенции директив репозитория
- **When** файл написан
- **Then** путь ровно `ai/directives/infra/golang-setup.xml`; XML well-formed; структура повторяет `git-setup.xml`/`nodejs-npm-setup.xml`; директивный текст — English-only

**Scenario:** Toolchain-пин [`static`]

- **Given** D-007
- **When** агент читает правило
- **Then** версия Go пинится директивой `toolchain` в go.mod; предписан `GOTOOLCHAIN=auto` (или минимальный bootstrap-Go); менеджеры версий (asdf/mise) не требуются; тихая сборка не той версией запрещена

**Scenario:** Единый источник версии линтера [`static`]

- **Given** D-009
- **When** агент читает правило
- **Then** версия golangci-lint фиксируется в одном файле-источнике (`.golangci-version`) в корне Go-модуля; его читают и локальный скрипт установки, и CI; для lefthook — тот же механизм; unpinned `latest` запрещён

**Scenario:** Дрейф версии — fail-fast [`static`]

- **Given** локально установлен golangci-lint версии X, а `.golangci-version` = Y≠X
- **When** агент читает правило
- **Then** предписана переустановка по файлу / явный fail, не молчаливый прогон версией X
- **And** отсутствующий/пустой файл версии в CI → явное падение, не подтягивание `latest`

**Scenario:** Хуки и их обход [`static`]

- **Given** D-005 и §3 (pre-commit — быстрое подмножество)
- **When** агент читает правило
- **Then** lefthook — для чистого Go-репо, husky — для mixed; pre-commit = lint + format-check, без `go test -race`
- **And** в mixed-репо husky-хук выполняет команды из корня Go-модуля (`cd services/<go-svc>`); запуск `golangci-lint run ./...` из корня репо явно обработан/запрещён
- **And** обход хука (`--no-verify`, `LEFTHOOK=0`, свежий clone без install) ловится CI: полный check-command в CI зафиксирован как backstop

**Scenario:** CI-шаблоны с паритетом [`static`]

- **Given** D-006
- **When** агент читает правило
- **Then** есть шаблон GitHub Actions (setup-go + golangci-lint-action, версия из файла-источника) и шаблон GitLab CI
- **And** оба шаблона исполняют один и тот же check-command побуквенно (порядок CheckPhaseOrder, флаги `-race -count=1`)
- **And** мажор `.golangci.yml` (`version:`) согласован с запиненной версией бинаря

**Scenario:** Check-command по CheckPhaseOrder [`static`]

- **Given** §6 и CheckPhaseOrder (typecheck → test → lint → format)
- **When** агент читает правило
- **Then** check-command = `go build ./... && go test -race -count=1 ./... && golangci-lint run ./... && test -z "$(gofmt -l .)"` в указанном порядке
- **And** поведение format-check при `vendor/` определено (исключение vendor или запрет vendoring — одно из двух зафиксировано)

**Scenario:** Оба контура и multi-module [`static`]

- **Given** D-001 и §4
- **When** агент читает правило
- **Then** покрыты чистый Go-репо и mixed-монорепо (команды из корня модуля `services/<go-svc>/`; файл версии живёт в корне модуля, CI в корне репо читает его по этому пути)
- **And** при нескольких Go-модулях в `services/` поведение определено (per-service конфиги и version-файлы / перебор модулей), а не молчаливая проверка только первого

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

| Command                                                                                                             | Required by          |
| ------------------------------------------------------------------------------------------------------------------- | -------------------- |
| `test -f ai/directives/infra/golang-setup.xml`                                                                      | scaffold (структура) |
| `python3 -c "import xml.etree.ElementTree as ET; ET.parse('ai/directives/infra/golang-setup.xml')"`                 | scaffold (XML)       |
| `grep -q "toolchain" ai/directives/infra/golang-setup.xml`                                                          | spec D-007           |
| `grep -q ".golangci-version" ai/directives/infra/golang-setup.xml`                                                  | spec D-009           |
| `grep -qi "lefthook" ai/directives/infra/golang-setup.xml && grep -qi "husky" ai/directives/infra/golang-setup.xml` | spec D-005           |
| `npm run format:check`                                                                                              | repo gate            |

- **Task-specific Completion additions:** список реально использованных источников research записан в Execution Log

<!--/SECTION:VERIFICATION-->

<!--SECTION:TEST_COVERAGE-->

## 6. Test Scenario Coverage

- Структура, путь и язык → `test -f …` + `python3 … ET.parse(…)`; English-only — при `sdd-audit`
- Toolchain-пин → `grep -q "toolchain" …`; GOTOOLCHAIN-семантика — при `sdd-audit`
- Единый источник версии → `grep -q ".golangci-version" …`; lefthook-механизм — при `sdd-audit`
- Дрейф версии fail-fast → содержательная проверка при `sdd-audit`
- Хуки и их обход → `grep -qi "lefthook" … && grep -qi "husky" …`; backstop и cwd-семантика — при `sdd-audit`
- CI-шаблоны с паритетом → содержательная проверка при `sdd-audit`
- Check-command по CheckPhaseOrder → содержательная проверка при `sdd-audit`
- Оба контура и multi-module → содержательная проверка при `sdd-audit`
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
