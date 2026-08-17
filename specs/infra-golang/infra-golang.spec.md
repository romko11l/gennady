# infra-golang: Infrastructure Specification

<!--SECTION:SCOPE_TYPE-->

## scope-type

infrastructure

<!--/SECTION:SCOPE_TYPE-->

<!--SECTION:VISION-->

## 1. Vision

Go-проект под SDD получает воспроизводимый стек без Node-зависимостей в самом проекте: один линтер-агрегатор, stdlib-тесты и один словарь команд на всех — хуки гоняют быстрое подмножество, полный check одинаков локально и в CI.

<!--/SECTION:VISION-->

<!--SECTION:DIAGRAMS-->

## Diagrams

<details>
<summary>Поток dev-workflow: локальный check, pre-commit и CI гоняют один и тот же набор команд</summary>

```mermaid
flowchart LR
    code[код] --> build[go build]
    build --> test[go test -race]
    test --> lint[golangci-lint]
    lint --> fmt["gofmt -l пусто"]
    fmt --> commit[commit]
    build -. fail .-> fix[fix]
    test -. fail .-> fix
    lint -. fail .-> fix
    fmt -. fail .-> fix
    fix --> code
```

Один и тот же полный `check-command` гоняется перед push и в CI. Pre-commit хук (lefthook/husky) запускает только быстрое подмножество — lint + format-check: `go test -race` на каждый коммит слишком медленный, и хук начнут обходить через `--no-verify`.

</details>
<!--/SECTION:DIAGRAMS-->

<!--SECTION:TOOL_STACK-->

## 2. Tool Stack

### 2.1 Categories Covered

Обязательные: vcs, package-management, git-hooks — все закрыты.
Опциональные взяты: type-check (компилятор Go), linting, formatting, test-unit, ci.

Исключения:

- **test-e2e** — ✗ skip: для базового стека не нужен; появится с первым Go-сервисом, отдельным refine.
- **bundler** — ✗ skip: компилятор Go собирает статический бинарь, сборщика нет.
- **docs** — ✗ skip: конвенции doc-комментариев (pkg.go.dev) зашиты в правило `golang-rules`, отдельного инструмента нет.
- **monorepo-tool** — ✗ skip: mixed-монорепо живёт на уже существующем Node-стеке; go workspaces вводим только при появлении реального multi-module репо.

### 2.2 Tool Choices

| Category           | Tool                                               | Rationale                                                     |
| ------------------ | -------------------------------------------------- | ------------------------------------------------------------- |
| vcs                | git                                                | обязательная категория; правило `git-setup` уже существует    |
| package-management | go modules (`go.mod`/`go.sum`)                     | встроено в toolchain; живых альтернатив нет                   |
| toolchain pinning  | директива `toolchain` в `go.mod`                   | D-007                                                         |
| type-check         | `go build ./...` (компилятор)                      | компилятор и есть type-checker; отдельный инструмент не нужен |
| linting            | golangci-lint                                      | D-002                                                         |
| formatting         | gofmt + goimports                                  | D-003                                                         |
| test-unit          | `go test` + table-driven + testify                 | D-004                                                         |
| git-hooks          | lefthook (чистый Go-репо) / husky (mixed-монорепо) | D-005                                                         |
| ci                 | GitHub Actions + шаблон GitLab CI                  | D-006                                                         |

<!--/SECTION:TOOL_STACK-->

<!--SECTION:WORKFLOW_EXAMPLE-->

## 3. Developer Workflow Example

```bash
# setup (чистый Go-репо)
git clone <repo> && cd <repo>
go mod download
lefthook install

# daily
go build ./...
go test -race -count=1 ./...
golangci-lint run ./...

# commit flow — pre-commit хук гоняет lint + format-check
# (lefthook в чистом репо, husky в mixed)

# before push — check-command, он же в CI
go build ./... && go test -race -count=1 ./... && golangci-lint run ./... && test -z "$(gofmt -l .)"
```

Mixed-монорепо: те же команды, но из корня Go-модуля (`services/<go-svc>/`); husky-хук в корне репо делает `cd services/<go-svc> && golangci-lint run ./... && test -z "$(gofmt -l .)"`.

<!--/SECTION:WORKFLOW_EXAMPLE-->

<!--SECTION:FILE_STRUCTURE-->

## 4. File Structure

Чистый Go-репо:

```
<repo>/
├── go.mod / go.sum          # toolchain-пин здесь
├── cmd/<app>/main.go        # entrypoints
├── internal/<domain>/...    # весь прикладной код
├── .golangci.yml            # линт + формат-чек в одном конфиге
├── lefthook.yml             # pre-commit: lint + format-check
└── .github/workflows/ci.yml # или .gitlab-ci.yml
```

Mixed-монорепо (TS + Go):

```
<repo>/
├── package.json
├── .husky/                  # husky зовёт lint + format-check Go-модуля (pre-commit-подмножество)
└── services/<go-svc>/
    ├── go.mod
    ├── cmd/... / internal/...
    └── .golangci.yml
```

File Mapping:

| Файл                                 | Что держит                                     |
| ------------------------------------ | ---------------------------------------------- |
| `go.mod`                             | module path, версия Go, `toolchain`-пин        |
| `.golangci.yml`                      | набор линтеров + форматтеры (gofmt, goimports) |
| `lefthook.yml` / `.husky/pre-commit` | быстрое подмножество: lint + format-check      |
| CI-конфиг                            | setup-go → check-command                       |

<!--/SECTION:FILE_STRUCTURE-->

<!--SECTION:EFFECTIVE_RULES-->

## 5. Effective Rules (for cascade)

| Rule           | Category | Source                                                                    |
| -------------- | -------- | ------------------------------------------------------------------------- |
| golang-rules   | coding   | infra (D-002) — authoring в рамках этого scope                            |
| go-test        | testing  | infra (D-004) — authoring в рамках этого scope; наследует testing-common  |
| golang-setup   | infra    | infra (D-005) — authoring в рамках этого scope                            |
| git-setup      | infra    | существует: `ai/directives/infra/git-setup.xml`                           |
| testing-common | testing  | существует: `ai/directives/testing/common.xml`; наследуется через go-test |

<!--/SECTION:EFFECTIVE_RULES-->

<!--SECTION:VERIFICATION_COMMANDS-->

## 6. Verification Commands

Каскадятся в тикеты Go-проектов как алиасы верификации.

| Command Name      | Invocation                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| typecheck-command | `go build ./...`                                                                                       |
| test-command      | `go test -race -count=1 ./...`                                                                         |
| lint-command      | `golangci-lint run ./...`                                                                              |
| format-command    | `test -z "$(gofmt -l .)"`                                                                              |
| check-command     | `go build ./... && go test -race -count=1 ./... && golangci-lint run ./... && test -z "$(gofmt -l .)"` |

`check-command` собран по `CheckPhaseOrder` (typecheck → test → lint → format; определён в `ai/directives/knowledge.xml`). Форматтеры включены в `.golangci.yml`, поэтому lint-command дополнительно ловит неформатированный код; отдельный format-command оставлен как быстрая ранняя проверка.

<!--/SECTION:VERIFICATION_COMMANDS-->

<!--SECTION:DECISION_LOG-->

## 7. Decision Log

### D-001 — Два контура репозиториев: чистый Go и mixed-монорепо

- **Recorded:** session Discovery, infra-golang
- **Why:** оператор: «Сразу оба кейса» — не хотим возвращаться к спеке при первом смешанном проекте
- **Risk accepted:** две ветки File Structure и хуков без подтверждённого mixed-потребителя
- **Rejected alternatives:** только чистые Go-репо (mixed — refine'ом позже)

### D-002 — golangci-lint единственным линтером

- **Recorded:** session Discovery, infra-golang
- **Why:** один бинарь-агрегатор (govet, staticcheck, errcheck, revive) вместо зоопарка отдельных инструментов; `go vet` отдельно не гоняем — он внутри govet, иначе двойная работа и разнобой в находках
- **Rejected alternatives:** revive + staticcheck по отдельности; отдельный прогон `go vet`

### D-003 — gofmt + goimports, формат-чек внутри golangci-lint

- **Recorded:** session Discovery, infra-golang
- **Why:** каноничный вид кода, zero-config; gofumpt ломает «стандартный» вид и требует объяснять расхождения с остальной экосистемой
- **Rejected alternatives:** gofumpt

### D-004 — go test + table-driven + testify для проверок

- **Recorded:** session Discovery, infra-golang
- **Why:** stdlib-раннер first; testify — де-факто стандарт assert-ов без BDD-машинерии; флаги `-race -count=1` по умолчанию, чтобы гонки и кэш не маскировали падения
- **Rejected alternatives:** ginkgo/gomega (тяжёлый BDD-фреймворк)

### D-005 — lefthook в чистых Go-репо, husky в mixed

- **Recorded:** session Discovery, infra-golang
- **Why:** lefthook — Go-бинарь, не тащит Node в чистый Go-проект; в mixed-репо husky уже есть от Node-стека, второй менеджер хуков не нужен
- **Rejected alternatives:** pre-commit framework (тащит python-зависимость)

### D-006 — CI: GitHub Actions как базовый вариант + шаблон GitLab CI

- **Recorded:** session Discovery, infra-golang
- **Why:** setup-go + golangci-lint-action покрывают основной случай; GitLab-шаблон — тот же набор команд другим синтаксисом, обе платформы у потребителей встречаются
- **Rejected alternatives:** только одна платформа

### D-007 — Пин toolchain директивой `toolchain` в go.mod

- **Recorded:** session Discovery, infra-golang
- **Why:** версия живёт в манифесте проекта, `GOTOOLCHAIN=auto` сам переключает toolchain — менеджер версий не нужен
- **Rejected alternatives:** asdf/mise (`.tool-versions`)

### D-008 — Адаптация проверки `sdd verify` под Go отложена следующей волной

- **Recorded:** session Discovery, infra-golang
- **Why:** оператор: «Гейт — следующей волной» — сначала спека и правила, тулинг отдельно
- **Risk accepted:** до починки `verify.sh` (сейчас жёстко требует npm/node) execute Go-тикетов невозможен — scaffold и написание правил при этом работают
- **Rejected alternatives:** чинить гейт в этой волне (расширяло бы фронт на scope ai-skills)

### D-009 — Версии golangci-lint и lefthook пинятся явно

- **Recorded:** session Discovery, infra-golang, post-critic R1
- **Why:** критик R1: воспроизводимость — главное обещание спеки, а набор находок golangci-lint меняется от версии к версии; без пина CI подтянет свежую минорку, и код, прошедший локально, упадёт в CI — ровно тот сценарий, который спека обещает исключить
- **Решение:** версия golangci-lint фиксируется в одном месте (переменная/поле, которое читают и локальная установка, и CI-action); `golang-setup.xml` обязан этот пин реализовать. Для lefthook механизм тот же, риск ниже
- **Механика:** один файл-источник версии (например, `.golangci-version` в корне модуля); локальный скрипт установки читает его, CI-workflow читает его же — два потребителя, одно значение
- **Rejected alternatives:** unpinned `latest` (расходится локально vs CI); менеджер версий как обязательное требование (достаточно одного источника правды)

<!--/SECTION:DECISION_LOG-->

<!--SECTION:SCOPE_DEPENDENCIES-->

## 8. Scope Dependencies

- **Depends on:** None (infrastructure-scope — лист графа)
- **Provides rules to:** будущие Go product/library scopes; первый подтверждённый потребитель — refine scope `cli` (поддержка `.go` в lint/orient/cat)

<!--/SECTION:SCOPE_DEPENDENCIES-->

<!--SECTION:BOOTSTRAP_REQUIREMENTS-->

## 9. Bootstrap Requirements

| Requirement                                                                                 | Kind    | Owner                 | Resolution                                                                                          |
| ------------------------------------------------------------------------------------------- | ------- | --------------------- | --------------------------------------------------------------------------------------------------- |
| Источники для research-and-author (Effective Go, Go Wiki CodeReviewComments, uber-go/guide) | service | this-scope-task       | WebFetch при написании правил                                                                       |
| Go toolchain ≥ 1.22 на машине оператора                                                     | tool    | operator-action       | оператор ставит сам; для написания правил не нужен, нужен для прогона стека на своих проектах позже |
| Node в целевых Go-репо                                                                      | tool    | operator-action       | подтверждено в discovery: `npx gennady sync`, Node — только тулинг                                  |
| golangci-lint / lefthook бинари в целевых репо                                              | tool    | external-prereq-scope | установка описывается в `golang-setup.xml`; в этом репо не ставятся                                 |

<!--/SECTION:BOOTSTRAP_REQUIREMENTS-->

<!--SECTION:HANDOFF-->

## 10. Handoff

- **Setup tasks to scaffold:**
  - author `ai/directives/coding/golang-rules.xml` (research-and-author)
  - author `ai/directives/testing/go-test.xml` (research-and-author)
  - author `ai/directives/infra/golang-setup.xml` (research-and-author; обязан реализовать пин версий golangci-lint/lefthook по D-009)
  - регистрация трёх правил в `ai/directives/knowledge.xml`
- **Effective rules ready for cascade:** see 5 (после authoring трёх файлов)
- **Verification Commands ready for cascade:** see 6
- **Bootstrap tickets ready for cascade:** see 9
- **Open risks:**
  - Проверка `sdd verify` не работает без npm/node (D-008) — execute Go-тикетов невозможен до адаптации. `Owner: operator-action`, следующая волна.
  - `ai/directives/language/` в репо отсутствует — формальный lang-lint прогон по директиве невозможен; язык спеки проверен вручную по правилам стиля. `Owner: operator-action`.

<!--/SECTION:HANDOFF-->
