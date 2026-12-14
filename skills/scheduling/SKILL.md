---
name: Scheduling
description: Schedule tasks by scope overlap, resume from stored state, and record run caps.
---

# Scheduling

## Intent

Order work so overlapping scopes run one after another.

## Inputs

- Manifest at `blueprint/manifest.json`. Caps are `options.policies.budget`: `max_wall_minutes`, `max_tokens`, and `max_cost`.
- Work order at `blueprint/work-orders/<work_order_id>/work-order.json`. Fields are defined in [docs/contracts.md](../../docs/contracts.md#22-workorder). Use `state`, `policies.max_parallel`, and the task list.
- Each task at `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`, or the matching item in `plan.tasks` when the task is embedded. Use `state`, `depends_on`, `scope`, `attempt`, and `max_attempts`. Task fields are defined in [docs/contracts.md](../../docs/contracts.md#23-task). Scope fields are defined in [docs/contracts.md](../../docs/contracts.md#24-scope).
- Event log at `blueprint/work-orders/<work_order_id>/events.jsonl`.

The folder is defined in [docs/state-layout.md](../../docs/state-layout.md). The disposition of each required rule from the core guide and the scheduler guide is [dropped.md](dropped.md). This skill applies the kept rows whose source is the scheduler guide.

## Outputs

- The work order `state`, updated in place.
- Task files, or the embedded task when that is the stored copy. Update both when `plan.mode` is `provided`, so they stay the same document.
- Events appended to the log. One Event document per line. `seq` is the next integer in that work order, starting at 1, with no gaps and no repeats. `actor.kind` on events this skill appends is `agent`.
- `blueprint/work-orders/<work_order_id>/run-report.json` after a run that started. The shape is [schemas/v0/run-report.schema.json](../../schemas/v0/run-report.schema.json). `schema_version` is `0.1.0`.

The state files are committed on the work branch so a run can stop and resume from the same files.

## Caps

A run that follows this skill has no person at the keyboard. Read the three caps from the manifest budget. All three must be set: `max_wall_minutes`, `max_tokens`, and `max_cost` with `amount` and `currency`. If any is missing, do not start. Do not write `run-report.json`, because that document requires all three caps.

When the run starts, copy those three values into `caps` on the report. They are the ceilings this run enforces. `max_wall_minutes` is elapsed minutes of this run. Compare `max_tokens` and `max_cost` with `cost` already stored on the work order's events. Sum `tokens_in` and `tokens_out`. A missing token field on an event counts as zero. Sum `cost.amount` when `currency` equals the cap currency. This skill does not append `cost.recorded`. If no cost has been stored, do not treat the token ceiling or the cost ceiling as reached. The wall-time ceiling still applies.

When more than one ceiling is reached at the same observation, record them in this order: `max_wall_minutes`, then `max_tokens`, then `max_cost`.

## Scope and resume

Overlap is the test in [docs/contracts.md](../../docs/contracts.md#5-scope-overlap). Use `include` only. `exclude` does not change the result. An empty static prefix meets every prefix. A shared resource name is overlap. Comparison is case-sensitive. Overlap is not a reason to refuse the work order. An empty or invalid scope is refused when the work order is stored, before this skill starts the task.

Tasks whose scopes overlap run one after another. That still holds when `policies.max_parallel` is greater than 1. Tasks whose scopes do not overlap may run at the same time, up to `policies.max_parallel`. At most that many tasks are in `state` `running` at once, and no two running tasks have overlapping scopes.

Resume reads the state folder. Do not start a task whose `state` is `done`. Do not append a second `task.started` for a task that already has one. A task that was `running` when the run stopped is continued from the stored task file. Beginning that task's work again is allowed only when the log still has a single `task.started` for it.

## Steps

1. Read the manifest budget, the work order, the tasks, and the event log.
2. When any of the three caps is missing, stop blocked. Append no run event.
3. Start a run only from `submitted` or `planned`. From any other state, do not change `state` and append no event. Write a draft PR comment that states the reason.
4. From `submitted`, set `state` to `planned` and append `work_order.planned` with `task_id` omitted and `data.task_ids` set to the task ids. Then set `state` to `running` and append `run.started` with `task_id` omitted and `data` `{}`. From `planned`, append `run.started` the same way and do not append `work_order.planned`. There is no direct move from `submitted` to `running`. The work order is `running` before any task is marked finished.
5. Do not start a task until every id in its `depends_on` is a task in the same work order and that task is `done`. Duplicate ids in one `depends_on` array count once. When an id is missing, a task depends on itself, or the links contain a cycle, start no task in that set, set each of those tasks to `failed`, set the work order to `blocked`, and stop blocked.
6. Start a ready task only when fewer than `policies.max_parallel` tasks are `running` and no `running` task has an overlapping scope. Append `task.started` with `task_id` set and `data` `{}`. Set the task `state` to `running`. Add 1 to `attempt`. Do not start an attempt when `attempt` would become greater than `max_attempts`.
7. When the task finishes, append `task.finished` with `task_id` set. `data.state` is the task state just reached.
8. When the spec gate records `status` `fail` and `attempt` is still below `max_attempts`, the task may be started again. This skill starts that later attempt. The spec gate does not.
9. When the spec gate records `status` `fail` on the attempt that has reached `max_attempts`, set the task `state` to `failed`, set the work order `state` to `blocked`, and start no further attempt of that task. `attempt` has reached `max_attempts` when it is greater than or equal to `max_attempts`.
10. When a ceiling is reached, stop starting new tasks and append `budget.exceeded` with `task_id` omitted and `data` `{}`. Tasks already `running` may finish. Do not start a task that has not started. When nothing is `running` and at least one task is still not `done` because the ceiling stopped it, set the work order to `blocked`.
11. While `running`, a stop sets `state` to `interrupted` and appends `run.interrupted` with `task_id` omitted and `data` `{}`. The run is not left active. A stop from any other state does not change `state` and appends no event.
12. While `interrupted`, a resume sets `state` to `running` and appends `run.resumed` with `task_id` omitted and `data` `{}`. Then continue from the stored files under the resume rule. A resume from any other state does not change `state` and appends no event.
13. Move `running` to `awaiting_merge` when every task that is going to run has reached `done`. Do not move `interrupted` straight to `awaiting_merge`. Resume first.
14. After a run that started, write `run-report.json` for the latest run. `caps` are the manifest values. `actuals.wall_minutes` is the elapsed minutes. `actuals.tokens` is the token sum. `actuals.cost` is the spend sum in the cap currency. Set `outcome` from how the run ended:
    - `completed` when the work order moves to `awaiting_merge`.
    - `blocked` when the work order is `blocked` and a cap did not stop it.
    - `failed` when the work order `state` is `failed`.
    - `stopped_by_cap` when a ceiling stopped the run. Set `stopped_by_cap` to that cap name. The work order `state` is `blocked`.
    - `interrupted` when the run was stopped and the work order `state` is `interrupted`.
    Omit `stopped_by_cap` unless the outcome is `stopped_by_cap`.
15. Do not move `awaiting_merge` to `merged`. Do not append `merge.completed`.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline.

## Stop conditions

- Stop when the work order is `awaiting_merge` and the run report outcome is `completed`.
- Stop when the work order is `interrupted` and the run report outcome is `interrupted`.
- Stop blocked when caps are missing, when `depends_on` cannot be satisfied, when a failing attempt has reached `max_attempts`, or when a ceiling leaves a task not `done`.
- Stop without changing `state` when a start, stop, or resume does not apply to the stored state.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- When caps are missing, `depends_on` cannot be satisfied, or a failing attempt has reached `max_attempts`, set the work order `state` to `blocked` and set `updated_at`. On the missing-caps path, append no run event and do not write `run-report.json`.
- On a ceiling path, set the work order `state` to `blocked`. The run report outcome is `stopped_by_cap` and `stopped_by_cap` names the ceiling.
- When a start, stop, or resume does not apply to the stored state, leave `state` unchanged and append no event.
- Write a draft PR comment that states the reason.
- Do not ask a person to act inline.
- Put no prompts, agent replies, secrets, or file contents in the comment or in the run report.
