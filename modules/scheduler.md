# Scheduler

Module id: `scheduler`. Required. Depends on `core-and-interfaces`.

## Purpose

Decide which tasks of a running work order start, in what order, and how many run at once. Overlapping scopes in one work order run one after the other (Q307). Stop and resume a run without starting finished work again. Stop starting new tasks when a budget ceiling is reached.

## Responsibilities

This module owns `work_order.run`, `work_order.stop`, and `work_order.resume`, dependency order, `policies.max_parallel`, the scope-overlap rule, attempt counts, and budget stop.

It does not classify tests and it does not record reviews. The [spec gate](spec-gate.md) writes the gate result for an attempt this module started. The review lane records verdicts after a gate that passed. [Core and interfaces](core-and-interfaces.md) stores the documents, assigns `seq`, and owns merge.

`work_order.run` returns as soon as the work order is `running` and a new `run_id` exists. Task starts, the gate, and review happen after that response. They are visible through `events.list` and the get operations.

## Contracts read and written

Read and update the WorkOrder and its tasks through the storage port. Do not invent a second copy.

| Fields | Use |
| --- | --- |
| `plan.mode`, `plan.tasks` | `provided` means the tasks are already on the work order. `planner` means the planner fills tasks before this module starts them. This module does not invent tasks when the mode is `planner` and no tasks are stored. |
| `policies.max_parallel` | Integer minimum 1. How many non-overlapping tasks may run at the same time. |
| `policies.budget` | Optional ceilings `max_cost`, `max_tokens`, and `max_wall_minutes`. Absent, or an empty object, means no ceiling. |
| Task `depends_on` | Task ids that must be `done` before this task starts. |
| Task `scope` | Overlap input. The test is [Contracts, section 5](../docs/contracts.md#5-scope-overlap). |
| Task `state`, `attempt`, `max_attempts` | `attempt` is 0 on submit. This module adds 1 at the start of each attempt and does not start an attempt that would pass `max_attempts`. |
| Work order `state` | Transitions this module performs are listed under required behaviours. |

Overlap uses `include` prefixes and `resources` only. `exclude` does not change the result. Comparison is case-sensitive. An empty static prefix meets every prefix. A shared resource name is overlap even when the prefixes do not meet. The algorithm in the contracts is the rule. Do not replace it.

## Ports

| Port | Role |
| --- | --- |
| Storage | Read and update the work order, the tasks, and the log. Append events through it so core assigns `seq`. |
| Harness | Start one attempt of one task, or continue a session the harness can resume. Outcomes and changed paths come back through this port. In conformance mode the scripted adapter answers, including `duration_ticks` as logical time, not as a wall clock. |

The test command and the reviewers are not this module's ports. This module calls the spec gate and the review lane after the harness returns. It does not talk to a repository host.

## Required behaviours

1. MUST, on `work_order.run` from `submitted` or `planned`, return `{run_id}` with a new id before tasks finish, and the work order MUST already be `running` when that response is returned. `resume-without-rerun` waits on `state` `running` immediately after run returns, and that wait is satisfied. Case: `resume-without-rerun`.

2. MUST, when run starts from `submitted`, move `submitted` to `planned`, append `work_order.planned` with `data.task_ids` set to the task ids and `task_id` omitted, then move `planned` to `running` and append `run.started` with `task_id` omitted and `data` `{}`. When run starts from `planned`, append `run.started` the same way and do not append `work_order.planned`. There is no direct move from `submitted` to `running`. Case: not yet covered.

3. MUST, on `work_order.run` from any state other than `submitted` or `planned`, return `conflict` and append no event. That includes `running`, `interrupted`, `awaiting_merge`, `merged`, `blocked`, `failed`, and `cancelled`. Case: not yet covered.

4. MUST, on `work_order.stop` while `running`, set `state` to `interrupted`, append `run.interrupted` with `task_id` omitted and `data` `{}`, and return `{state: "interrupted"}`. The run is not left active. `resume-without-rerun` expects that response and later expects `run.interrupted` before `run.resumed`. Case: `resume-without-rerun`.

5. MUST, on `work_order.stop` from any state other than `running`, return `conflict` and append no event. Case: not yet covered.

6. MUST, on `work_order.resume` while `interrupted`, set `state` to `running`, append `run.resumed` with `task_id` omitted and `data` `{}`, and return `{run_id}` with a new id. Case: `resume-without-rerun`.

7. MUST, on `work_order.resume` from any state other than `interrupted`, return `conflict` and append no event. Case: not yet covered.

8. MUST NOT append a second `task.started` for a task that already has one. `resume-without-rerun` expects `task.started` for the task titled `Resume task A` to equal 1 across the stop and the resume, and it expects the three tasks to be `done`. A task that is `done` is not started again. A task that was `running` at stop is continued when the harness port can resume that session. Starting that task's work again from its beginning is allowed only when the log still has a single `task.started` for it. Case: `resume-without-rerun`.

9. MUST NOT start a task until every id in its `depends_on` is a task in the same work order and that task is `done`. Case: not yet covered.

10. MUST run two tasks in one work order one after the other when their scopes overlap under [Contracts, section 5](../docs/contracts.md#5-scope-overlap), including when `policies.max_parallel` is greater than 1. `disjoint-scopes` uses `max_parallel` 3. Tasks A and B overlap by prefix. Tasks D and E overlap by the resource `schema-migrations`. Their `task.started` to `task.finished` intervals are never concurrent. Case: `disjoint-scopes`.

11. MUST allow tasks whose scopes do not overlap to run at the same time, up to `policies.max_parallel`. `disjoint-scopes` expects task C (`docs/**`) to overlap in the log with task A. Case: `disjoint-scopes`.

12. MUST ignore `exclude` when deciding overlap, and MUST treat an empty static prefix as overlapping every scope. Overlap itself is never `invalid_input`. An empty or invalid scope is rejected at submit by core, before this module starts the task. Case: not yet covered.

13. MUST append `task.started` with `task_id` set and `data` `{}` when an attempt starts, and append `task.finished` with `task_id` set when the task finishes. `data.state` is the task state just reached. `disjoint-scopes` builds its overlap intervals from `task.started` and `task.finished`, and `task.list` shows each task `done`. The case does not match the `data.state` string. Case: `disjoint-scopes`.

14. MUST add 1 to `attempt` when an attempt starts, and MUST NOT start an attempt when `attempt` would become greater than `max_attempts`. The field is required on the task. The documented default 3 applies only when a caller is composing a task; a stored document already has the field. Case: not yet covered.

15. MUST, when the spec gate reports `fail` and `attempt` is still below `max_attempts`, start another attempt. Case: not yet covered.

16. MUST, when the spec gate reports `fail` on the attempt that reaches `max_attempts`, set the work order state to `blocked` and start no further attempt of that task. `known-failure-ratchet` waits until the work order is `blocked`. The failing tasks in that case have `max_attempts` 1. The work order uses `blocked`, not `failed`. The contracts leave which state leads to `blocked` unspecified, and the case waits on `blocked`. Case: `known-failure-ratchet`.

17. MUST set the task state to `failed` when the gate fails on the attempt that reaches `max_attempts`. The contracts describe `failed` as the stop that does not complete. They do not require a transition table, and `known-failure-ratchet` does not read the task state. Case: not yet covered.

18. MUST move `running` to `awaiting_merge` when every task that is going to run has reached `done`. Do not move `interrupted` straight to `awaiting_merge`. Resume first. `disjoint-scopes` waits until `awaiting_merge` after the five tasks finish. Case: `disjoint-scopes`.

19. MUST, when a set ceiling on `policies.budget` is reached, stop starting new tasks and append `budget.exceeded` with `task_id` omitted and `data` `{}`. Tasks already running may finish. Do not start a task that has not started. When nothing is running and at least one task is still not `done` because the ceiling stopped it, set the work order to `blocked`. An absent budget, or an empty budget object, adds no ceiling. `max_wall_minutes` is this module's wall clock. `max_cost` and `max_tokens` are compared with `cost` already stored on the work order's events. This module does not append `cost.recorded`. If no cost has been stored, a cost ceiling and a token ceiling are not observable, and `max_wall_minutes` still applies. Case: not yet covered.

20. MUST, when `depends_on` cannot be satisfied because an id is missing, a task depends on itself, or the links contain a cycle, start no task in that set, set each of those tasks to `failed`, and set the work order to `blocked`. Duplicate ids in one `depends_on` array count once. Case: not yet covered.

## Operations backed

Assigned in [Modules](README.md#operations-backed). This module backs these three and no others.

| Operation | Direct events |
| --- | --- |
| `work_order.run` | `work_order.planned` when the state was `submitted`; `run.started` |
| `work_order.stop` | `run.interrupted` |
| `work_order.resume` | `run.resumed` |

## Events emitted

| Type | When | `task_id` | `data` |
| --- | --- | --- | --- |
| `work_order.planned` | Run from `submitted`, before `run.started` | omit | `task_ids`, the task ids |
| `run.started` | Run, once the state is `running` | omit | `{}` |
| `run.interrupted` | Stop | omit | `{}` |
| `run.resumed` | Resume | omit | `{}` |
| `task.started` | An attempt starts | set | `{}` |
| `task.finished` | The task reaches a state this module sets, including `done` and `failed` | set | `state`, one of the eight task states |
| `budget.exceeded` | A budget ceiling is reached | omit | `{}` |

This module does not append `gate.decided`, `known_failure.retired`, `review.recorded`, `cost.recorded`, or the merge events.

## Failure modes

`work_order.run` has already returned when a task fails. A gate failure, an exhausted attempt, an unsatisfiable dependency, and a budget ceiling do not change that response. They show up as task state, work-order state, and events.

| Situation | How it surfaces |
| --- | --- |
| Run from a state other than `submitted` or `planned` | `conflict`, no event |
| Stop from a state other than `running` | `conflict`, no event |
| Resume from a state other than `interrupted` | `conflict`, no event |
| Unknown work order, or a bad input | `not_found` or `invalid_input`, as on `work_order.get` |
| Operation exceeds the time allowed | `timeout` |
| Unexpected failure of the operation | `internal` |
| Overlapping scopes | Not an error. The tasks run one after the other. |
| Empty or invalid scope | `invalid_input` at submit, from core. This module does not start that task. |
| Gate fail with attempts left | Another attempt. No new error code. |
| Gate fail at `max_attempts` | Task `failed`. Work order `blocked`. |
| Budget ceiling reached | `budget.exceeded`. No further task starts. Work order `blocked` once nothing is running and work remains. |
| Dependency missing or cyclic | Those tasks `failed`. Work order `blocked`. |

## Build checklist

1. Implement `work_order.run`, `work_order.stop`, and `work_order.resume` with the state checks and the direct events above. Return from run and from resume before the tasks finish.
2. Implement the overlap test from Contracts section 5 without changing it. Cap concurrent non-overlapping tasks with `max_parallel`.
3. Start tasks only when their dependencies are `done`. Keep `attempt` within `max_attempts`.
4. On stop, leave finished tasks finished. On resume, do not append a second `task.started` for a task that already has one. Continue a harness session when the port can resume it.
5. After the harness returns, hand the attempt to the spec gate. Apply the fail, retry, `failed`, and `blocked` outcomes from the gate status. After a passing gate, hand the attempt to the review lane. Move the work order to `awaiting_merge` only when the tasks that will run are `done`.
6. Enforce `policies.budget` by stopping new tasks and appending `budget.exceeded`. Leave cost recording to telemetry.
7. Confirm `disjoint-scopes`, `resume-without-rerun`, and the `blocked` waits in `known-failure-ratchet`.

## Extension points

- Whether the harness adapter can resume a session. The event rule does not change: no second `task.started` for a task that already started.
- How the wall clock for `max_wall_minutes` is read. The figure is minutes. Logical `duration_ticks` in a conformance script are not that clock.
- `plan.mode` `planner`. This module waits until tasks are stored. It does not call a model itself.
- Team fields under `extensions` on the work order and the task. Ignore keys this module does not know.
- A task already running when a budget ceiling is reached may finish. Cancelling it is not required.

## Related practices

- [P03](../playbook/P03-disjoint-scopes-for-parallel-tasks.md). Disjoint scopes for tasks that run together. Case: `disjoint-scopes`.
- [P05](../playbook/P05-checkpoint-and-resume.md). Resume without rerunning finished work. Case: `resume-without-rerun`.
- [P08](../playbook/P08-record-cost-and-enforce-budgets.md). The playbook places cost recording and the refusal of a call past the budget on telemetry, and it has no case yet. This module owns the part that stops starting tasks and appends `budget.exceeded`. Case: not yet covered.
