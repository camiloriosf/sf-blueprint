---
name: Planner
description: Propose a task plan for a work order and store it for review in a draft PR.
---

# Planner

## Intent

Propose a task plan for a work order.

## Inputs

- Work order at `blueprint/work-orders/<work_order_id>/work-order.json`. Fields are defined in [docs/contracts.md](../../docs/contracts.md#22-workorder). Use `goal`, `plan.mode`, `plan.tasks`, and `state`.
- Task files already stored at `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`. Task fields are defined in [docs/contracts.md](../../docs/contracts.md#23-task). Scope fields are defined in [docs/contracts.md](../../docs/contracts.md#24-scope).

The folder is defined in [docs/state-layout.md](../../docs/state-layout.md). This skill does not read a telemetry record or a run report.

## Outputs

- One task file per new task at `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`. `schema_version` is `0.1.0` on the task and on its scope.
- The work order `updated_at`, when this skill stores tasks. `plan.tasks` stays omitted. `state` stays as stored.
- No event. This skill does not append `work_order.planned`.

The task files are committed on the work branch. That branch's draft PR is where the plan is reviewed. This skill does not start the tasks.

## Steps

1. Read the work order and any task files in its folder.
2. When the work order file cannot be read, or is not a work order document, stop blocked. Do not invent a work order. Do not invent tasks.
3. When `plan.mode` is `provided`, stop. The stored tasks stay as they are. Write nothing.
4. When `state` is not `submitted`, stop. Write nothing. Do not change tasks after a run has started.
5. When a task file is already stored, or `plan.tasks` is present and not empty, stop. A later pass does not overwrite a stored task list. Write nothing.
6. When `plan.mode` is `planner`, `state` is `submitted`, and no tasks are stored, propose one or more tasks from the `goal`. The goal alone is not a task's acceptance.
7. Store only a task that is a Task document, including a Scope. Do not store a task that does not validate. On each stored task set `schema_version` to `0.1.0`, `work_order_id` to the work order id, `state` to `pending`, `attempt` to `0`, `review_ids` to `[]`, and `max_attempts` to `3`. `id` values match the id pattern and are unique in the work order. `instructions` is that task's acceptance. The text is non-empty and specific to that task. `scope.schema_version` is `0.1.0`. `scope.include` has at least one entry. `scope.mode` is `exclusive_write`. `depends_on` is task ids in this work order, or empty when the task waits for nobody.
8. Give each task a scope that does not overlap the other tasks' scopes when the goal can be split that way. Overlap is the test in [docs/contracts.md](../../docs/contracts.md#5-scope-overlap). Use `include` and `resources`. `exclude` does not remove overlap. Comparison is case-sensitive. An empty static prefix meets every prefix. A shared resource name is overlap. Overlap is not an error.
9. When two tasks must overlap, set `depends_on` so one of them waits for the other. The list has no self-dependency and no cycle. Duplicate ids in one array count once.
10. When no valid task can be produced, store nothing and append no event. Leave the work order `state` unchanged. Write a draft PR comment that states the reason.
11. When one or more tasks are stored, set the work order `updated_at` to an RFC 3339 date-time with a timezone offset. Do not set `plan.tasks`. Do not change `state`. Do not append an event. The stored files are the plan on the draft PR.
12. Put no prompts, agent replies, secrets, or file contents in a task except the acceptance and the other task fields the contracts already allow.
13. Do not move `awaiting_merge` to `merged`. Do not mark a change request ready. Do not push to the default branch.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline.

## Stop conditions

- Stop after the new task files are stored and `updated_at` is set.
- Stop when `plan.mode` is `provided`, when `state` is not `submitted`, or when tasks are already stored. Write nothing on those paths.
- Stop when the goal yields no valid task. The work order `state` stays unchanged. No task file is written.
- Stop blocked when the work order cannot be read or is not a work order document.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- When the work order file exists, set its `state` to `blocked` and set `updated_at`.
- When the work order file does not exist, do not invent a document.
- Write a draft PR comment that states the reason.
- Do not ask a person to act inline.
- Put no prompts, agent replies, secrets, or file contents in the comment.
