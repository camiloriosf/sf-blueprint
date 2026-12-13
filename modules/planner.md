# Planner

Module id: `planner`. Optional. Depends on `core-and-interfaces`.

## Purpose

Turn a work order's goal into Task documents the scheduler can run. Prefer scopes that do not overlap. Where two tasks must overlap, record `depends_on` so one waits for the other. Write an explicit acceptance on each task. A human can change the stored tasks before `work_order.run`.

This module is optional. When it is not built, a case whose unmet `requires_modules` ids are all optional, including a case that requires `planner`, is skipped on both bindings and listed. Not built means the manifest has no entry with that name and `build_progress` `passing`. Any other `build_progress`, or a missing name, means the same. The runner decides the skip from the manifest before either binding runs, and it does not call the factory for that case. The rule is in the [runner specification](../conformance/runner-spec.md#3-lifecycle) and the [case format](../conformance/case-format.md#2-case-fields). No case under [conformance/cases/](../conformance/cases/) names this module.

## Responsibilities

This module owns the step that fills `plan.tasks` when `plan.mode` is `planner` and no tasks are stored yet.

It does not start tasks, classify tests, record reviews, append `work_order.planned`, or merge. The [scheduler](scheduler.md) starts work on the tasks that are stored, and it does not invent tasks when the mode is `planner` and the list is empty. [Core and interfaces](core-and-interfaces.md) stores the documents and assigns ids and `seq` on events. Overlap during a run is the scheduler's rule. This module uses the same overlap test only to decide the plan.

When `plan.mode` is `provided`, the tasks are already on the work order. This module does not replace them.

## Contracts read and written

Contracts version `0.1.0`. Field rules are in [Contracts](../docs/contracts.md).

Read the WorkOrder `goal`, `plan.mode`, and `plan.tasks`. Write full Task documents, each including its Scope, onto the stored work order.

| Field | Rule |
| --- | --- |
| `plan.mode` | `planner` is the mode this module fills. `provided` is left untouched. When the mode is `planner`, `plan.tasks` may be omitted or empty until this module, or a human edit, stores tasks. |
| Task | Every stored task validates as a Task document. Required members are present. Unknown fields sit only under `extensions`. |
| `instructions` | The task's acceptance, in words. The Task schema has no separate acceptance field. The text is non-empty. The spec gate still classifies the test command; it does not read this text. |
| `scope` | A full Scope. `schema_version` is `0.1.0`. `include` has at least one entry. `mode` is `exclusive_write`. |
| `depends_on` | Task ids in this work order. Empty when the task waits for nobody. Set when the task's scope must overlap another task's scope. |
| `state`, `attempt`, `review_ids` | A new task is `pending`, `attempt` is 0, and `review_ids` is empty. |
| `max_attempts` | Set on the document. The documented default when a task is composed is 3. |
| `schema_version` | `0.1.0` on the task and on the scope. |
| `work_order_id` | The stored work order id. |

The overlap test is [Contracts, section 5](../docs/contracts.md#5-scope-overlap). `include` prefixes and `resources` count. `exclude` does not. Comparison is case-sensitive. An empty static prefix meets every prefix. A shared resource name is overlap even when the prefixes do not meet.

`work_order.planned` is not this module's event. The scheduler appends it on run, with `data.task_ids` set to the task ids then stored.

## Ports

| Port | Role |
| --- | --- |
| Storage | Read the work order. Store Task documents on it. This is the only path that writes the plan. |
| Planner | The only path that proposes tasks from the goal. The adapter behind the port is a team choice. In conformance mode the factory calls no model, so an adapter that would call one is not used. The case format does not define a scripted plan. Tasks already stored stay stored. |

This module does not call the test command, a reviewer, or a repository host.

## Required behaviours

No shipped case requires `planner`. Each rule ends with `not yet covered`.

1. MUST, when `plan.mode` is `planner` and `plan.tasks` is omitted or empty, produce one or more Task documents from the work order `goal` and store them before `work_order.run`. MUST NOT invent tasks when `plan.mode` is `provided`. Case: not yet covered.

2. MUST store only tasks that validate as Task documents, including a Scope that validates. A task that does not validate is not stored. `schema_version` on the task and on the scope is `0.1.0`. `work_order_id` is the work order's id. `state` is `pending`. `attempt` is 0. `review_ids` is empty. `max_attempts` is 3 unless the stored task already carries another value. `id` values match the id pattern and are unique in the work order. Case: not yet covered.

3. MUST write the task's acceptance in `instructions`. The goal alone is not the acceptance. The text is specific to that task. Case: not yet covered.

4. MUST give each task a scope that does not overlap the other tasks' scopes under [Contracts, section 5](../docs/contracts.md#5-scope-overlap), when the goal can be split that way. Overlap is not an error. The scheduler still runs overlapping tasks one after the other. Case: not yet covered.

5. MUST, when two tasks must overlap, set `depends_on` so one of them waits for the other. The dependency is a task id in the same work order. The list has no self-dependency and no cycle. Duplicate ids in one array count once. Case: not yet covered.

6. MUST leave a non-empty stored task list in place. A later pass does not overwrite it. A human may replace the stored tasks before `work_order.run`. The replacement is a write through the storage port. It is not a new operation. Every task in the replacement validates the same way. After `work_order.run` has been accepted, this module does not change the tasks. Case: not yet covered.

7. MUST, when no valid task can be produced, store nothing and append no event. The work order stays as core stored it. This module does not add an error code. An empty task list is valid for `plan.mode` `planner`. What `work_order.run` does with no tasks is the scheduler's rule. Case: not yet covered.

8. MUST keep prompts, agent replies, secrets, and file contents out of the stored tasks except for the acceptance and the other task fields the contracts already allow. Case: not yet covered.

## Operations backed

This module backs none of the twelve operations. The assignment is in [Modules](README.md#operations-backed). Planning is not a call in the catalogue. It finishes, or a human finishes the edit, before `work_order.run`.

## Events emitted

This module appends no event.

`work_order.planned` is appended by the scheduler when a run starts from `submitted`. `task.started` and `task.finished` are appended by the scheduler. This module does not append `cost.recorded`, `review.recorded`, `gate.decided`, or the merge events.

## Failure modes

A planning failure is not an error envelope. The catalogue has no planner operation to return one.

| Situation | How it surfaces |
| --- | --- |
| `plan.mode` is `provided` | Stored tasks stay as submitted. This module writes nothing. |
| Goal cannot be split into valid tasks | No tasks stored. No event. Work order state unchanged by this module. |
| A proposed task fails the Task schema | That task is not stored. |
| Human replacement fails the Task schema | The invalid document is not stored. |
| Overlapping scopes | Not an error. `depends_on` records the wait. The scheduler also serializes the overlap. |
| Run with an empty task list | This module adds no code. The scheduler does not invent tasks. |

## Build checklist

1. Read `plan.mode`. When it is `provided`, stop.
2. When it is `planner` and no tasks are stored, propose tasks from the goal through the planner port and store only documents that validate as Task, including Scope.
3. Write each task's acceptance in `instructions`. Set `pending`, attempt 0, empty `review_ids`, and `max_attempts`.
4. Choose scopes that do not overlap when the goal allows it. Where they must overlap, set `depends_on` without a cycle.
5. Allow a human to replace the stored tasks through the storage port until `work_order.run` is accepted. Do not add an operation.
6. Leave `work_order.planned` to the scheduler.
7. Put no prompts, agent replies, secrets, or file contents into the plan beyond the task fields the contracts allow.

## Extension points

- The adapter behind the planner port.
- `max_attempts` on a task a human edits. The composed default is 3. The schema does not fill a missing value.
- `extensions` on the task and on the scope. Ignore unknown keys.
- How a human replacement is offered. The contract is the stored tasks, not a new operation name.
- `scope.exclude` and extra `resources`. Exclude does not remove overlap.

## Related practices

- [P01](../playbook/P01-write-spec-and-acceptance-before-code.md). Write the acceptance before implementation. On a task this module writes, that record is `instructions`. The playbook says this practice has no case yet. Case: not yet covered.
- [P03](../playbook/P03-disjoint-scopes-for-parallel-tasks.md). Disjoint scopes for tasks that can run together. The scheduler proves the overlap test with `disjoint-scopes`. This module's own output has no case yet. Case: not yet covered.
