---
name: Work orders
description: Store work orders, tasks, and events in repo files on the work branch.
---

# Work orders

## Intent

Keep work-order state in repo files on the work branch.

## Inputs

- The work order fields to store, or an existing work order at `blueprint/work-orders/<work_order_id>/work-order.json`. Fields are defined in [docs/contracts.md](../../docs/contracts.md#22-workorder).
- Tasks for that work order. When a task is a separate file, read `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`. When a task is embedded, read `plan.tasks` on the work order. Task fields are defined in [docs/contracts.md](../../docs/contracts.md#23-task). Scope fields are defined in [docs/contracts.md](../../docs/contracts.md#24-scope).
- Gate results, when a file exists, at `blueprint/work-orders/<work_order_id>/gate-results/<task_id>-<attempt>.json`.
- Reviews at `blueprint/work-orders/<work_order_id>/reviews/<task_id>-<attempt>-<reviewer_id>.json`.
- The event log at `blueprint/work-orders/<work_order_id>/events.jsonl`. One Event document per line. The shape is [Event](../../docs/contracts.md#27-event).

The folder is defined in [docs/state-layout.md](../../docs/state-layout.md). The disposition of each required rule from the core guide and the scheduler guide is [../scheduling/dropped.md](../scheduling/dropped.md). This skill applies the kept rows whose source is the core guide.

## Outputs

- `blueprint/work-orders/<work_order_id>/work-order.json`. `schema_version` is `0.1.0`.
- One task file per task at `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`.
- The event log at `blueprint/work-orders/<work_order_id>/events.jsonl`. If the log is missing, start it.

These files are committed on the work branch so a run can stop and resume from the same files. The state folder is part of the draft PR for that branch.

## Steps

1. Read the work order file when it exists, and read each task from its file or from `plan.tasks`.
2. When storing a new work order, assign `id`, set `schema_version` to `0.1.0`, set `state` to `submitted`, and set `created_at` and `updated_at` to RFC 3339 date-times with a timezone offset. `known_failures` is present and may be empty. Keep every caller-supplied task id. Set each task's `work_order_id` to the work order id. A new task has `state` `pending` and `attempt` `0`.
3. Store each task as `tasks/<task_id>.json`. When `plan.mode` is `provided`, `plan.tasks` holds those same task documents, because that mode requires the array on the work order. A later update writes the task file and the matching `plan.tasks` item together, so the two copies stay the same document. When `plan.mode` is `planner`, task files are the stored tasks and `plan.tasks` may be omitted.
4. Refuse a scope that is missing, empty, or not a scope document. Do not store that task. Overlap between scopes is stored. Overlap is not a reason to refuse the work order. The overlap rule is [docs/contracts.md](../../docs/contracts.md#5-scope-overlap).
5. Append `work_order.submitted` with `task_id` omitted and `data` `{}`. `actor.kind` is `agent`. `seq` is the next integer in that work order's log, starting at 1, with no gaps and no repeats. Reading a stored document appends nothing.
6. Reading the work order returns the stored document, including `state` and `known_failures`. Reading tasks returns them in creation order, earliest first. Tasks stored from one `plan.tasks` array keep that array's order. When the tasks are files and a `work_order.planned` event exists, that event's `data.task_ids` is the order.
7. A gate result is read only when its file exists. Do not write a placeholder when no gate result exists. Reviews for a task are the review files stored for that task. Order is `created_at` ascending, then review `id` ascending by code point. An empty set is an empty list.
8. The event log stays in `seq` order, lowest first. When both `merge.refused` and `merge.completed` are present, `merge.refused` precedes `merge.completed`.
9. Put no prompts, agent replies, secrets, or file contents in an event or in a draft PR comment. That covers `data`, `extensions`, and every other event field.
10. Do not move `awaiting_merge` to `merged`. Apply these checks in order and stop at the first match.
    - A work order file that is missing, or an actor that is not a valid actor, changes nothing and appends no event.
    - When `actor.kind` is `agent` or `system`, or the session is run by an agent, append `merge.refused`, omit `task_id`, set `data` to `{}`, and leave `state` unchanged. This still applies when `state` is not `awaiting_merge`. A session run by an agent is not recorded with `kind` `human`.
    - When `actor.kind` is `human` and `state` is not `awaiting_merge`, append no merge event and leave `state` unchanged.
    - The recorded result of a human merge is `merge.requested`, then `state` `merged`, then `merge.completed`. Both events omit `task_id` and use `data` `{}`. On `merge.completed`, `actor.kind` is `human`. That move is the platform gate `human-only-merge`. This skill does not perform it.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline.

## Stop conditions

- Stop after the work order file, the task files, and the submitted event are stored.
- Stop blocked when a scope is missing, empty, or not a scope document.
- Stop when a merge is requested. The work order is not moved to `merged` by this skill.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- When the work order file exists, set its `state` to `blocked` and set `updated_at`.
- Write a draft PR comment that states the reason.
- When the work order file does not exist, write the comment and do not invent a work order id.
- Do not ask a person to act inline.
- Put no prompts, agent replies, secrets, or file contents in the comment.
