# Tasks: infra-golang

## Scope Spec

- [Scope spec](../../specs/infra-golang/infra-golang.spec.md)

## Ticket ID Convention

Плоские legacy-идентификаторы TSK-NN (см. Decision Log в [tasks/README.md](../README.md)); per-scope префиксы из актуальной scaffold-директивы в этом репо не внедрены. Файлы: `tasks/infra-golang/infra-golang.task-NN.md`.

## Cascade Table

Effective rules for tasks in this scope. Derived from scope graph (depends-on transitive closure).

Tier order (low → high priority on collision): `traversed-scopes` → `target-scope` → `module:<name>` → `task`.

| Tier                  | coding | testing |
| --------------------- | ------ | ------- |
| (traversed — нет)     | —      | —       |
| infra-golang (target) | —      | —       |

Scope — лист графа зависимостей (Depends on: none). Правила `golang-rules` / `go-test` / `golang-setup` **производятся** в этом scope (TSK-95..97) и каскадятся только вниз — на будущие Go product/library scopes и refine scope `cli` (TSK-99/TSK-100); на задачи самого scope они не действуют (authoring-фазы rule-less). Существующие правила контура — см. [spec §5](../../specs/infra-golang/infra-golang.spec.md): `git-setup`, `testing-common` (наследуется через `go-test`).

### Rule Sources

- Target scope: [infra-golang spec §5](../../specs/infra-golang/infra-golang.spec.md)
- Files (после TSK-95..98): `ai/directives/coding/golang-rules.xml`, `ai/directives/testing/go-test.xml`, `ai/directives/infra/golang-setup.xml`

## Intra-Scope DAG

```mermaid
graph TD
    TSK-95[TSK-95: author golang-rules.xml]
    TSK-96[TSK-96: author go-test.xml]
    TSK-97[TSK-97: author golang-setup.xml]
    TSK-98[TSK-98: регистрация в knowledge.xml]
    TSK-95 --> TSK-98
    TSK-96 --> TSK-98
    TSK-97 --> TSK-98
```

## Tracker

| Task-ID                           | Title                                          | Module | Dependencies           | Status     | Reopens |
| --------------------------------- | ---------------------------------------------- | ------ | ---------------------- | ---------- | ------- |
| [TSK-95](infra-golang.task-95.md) | author `ai/directives/coding/golang-rules.xml` | —      | None                   | `[ ]` TODO | 0       |
| [TSK-96](infra-golang.task-96.md) | author `ai/directives/testing/go-test.xml`     | —      | None                   | `[ ]` TODO | 0       |
| [TSK-97](infra-golang.task-97.md) | author `ai/directives/infra/golang-setup.xml`  | —      | None                   | `[ ]` TODO | 0       |
| [TSK-98](infra-golang.task-98.md) | регистрация трёх Go-правил в `knowledge.xml`   | —      | TSK-95, TSK-96, TSK-97 | `[ ]` TODO | 0       |

## Notes

- **Внешние prerequisites (не тикеты, Decision Log tasks/README.md):** Go toolchain ≥ 1.22 на машине оператора — `operator-action`; бинари golangci-lint/lefthook в целевых репо — `external-prereq-scope` (их установка описывается в `golang-setup.xml`, в этом репо не ставятся).
- **`sdd verify` не работает без npm/node (D-008):** execute Go-тикетов в целевых репо невозможен до адаптации гейта — следующая волна, `operator-action`. На TSK-95..98 (authoring файлов в этом репо) не влияет.
- **`ai/directives/language/` отсутствует** — формальный lang-lint прогон по директиве невозможен, `operator-action`.
- Research источников (Effective Go, Go Wiki CodeReviewComments, uber-go/guide) — внутри authoring-фаз TSK-95..97 через WebFetch, а не отдельным тикетом (Decision Log tasks/README.md).
- Downstream: TSK-99 (lint `.go`) и TSK-100 (orient `.go`) живут в [cli](../cli/README.md) и зависят от TSK-98.
