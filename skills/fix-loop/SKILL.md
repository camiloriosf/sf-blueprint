---
name: Fix loop
description: Start another attempt after a failing gate or review, and stop at the attempt cap.
---

# Fix loop

## Intent

Retry a failed task within the attempt cap.

## Inputs

- Work order at `blueprint/work-orders/<work_order_id>/work-order.json`. Fields are defined in [docs/contracts.md](../../docs/contracts.md#22-workorder). Use `state`.
- The task for the current attempt. When the task is a separate file, read `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`. When the task is embedded, read it from `plan.tasks` on the work order. Use `state`, `attempt`, `max_attempts`, and `review_ids`. Task fields are defined in [docs/contracts.md](../../docs/contracts.md#23-task). `attempt` has reached `max_attempts` when it is greater than or equal to `max_attempts`.
- The GateResult for the task's current `attempt`, when that file exists, at `blueprint/work-orders/<work_order_id>/gate-results/<task_id>-<attempt>.json`. The shape is [GateResult](../../docs/contracts.md#25-gateresult).
- The Review files for that attempt at `blueprint/work-orders/<work_order_id>/reviews/<task_id>-<attempt>-<reviewer_id>.json`. The shape is [Review](../../docs/contracts.md#26-review).
- The event log at `blueprint/work-orders/<work_order_id>/events.jsonl`.

Review outcomes are written by the [review lane skill](../review-lane/SKILL.md). Gate outcomes are written by the spec gate. The practice for merge is [P06](../../playbook/P06-only-humans-merge.md). The folder is defined in [docs/state-layout.md](../../docs/state-layout.md).

## Outputs

- The task `attempt` and `state`. Write the task file when the task is stored as a file. Write the embedded task when it is stored on the work order. When `plan.mode` is `provided`, update both so they stay the same document.
- The work order `state` and `updated_at` when this skill stops the task.
- Events appended to the log. One Event document per line. The shape is [Event](../../docs/contracts.md#27-event). If the log is missing, start it. `seq` is the next integer in that work order's log, starting at 1, with no gaps and no repeats. `actor.kind` on events this skill appends is `agent`.

## Cap

The cap is 5.

A new attempt starts only when the stored `attempt` is below `max_attempts` and below the cap. This skill adds 1 to `attempt` only in that start, and only once for that start. It does not add 1 when the stored `attempt` is not below the cap. Starting would store an `attempt` one greater than the cap. That start does not happen. The attempt after the cap never starts.

`max_attempts` is the ceiling stored on the task. The cap is the ceiling for this skill. The next attempt has to clear both.

## Steps

1. Read the work order, the task, the gate result for the task's current `attempt`, the reviews for that attempt, and the event log. When the work order or the task cannot be read, stop blocked. Do not invent a document.
2. When the task `state` is `done`, `failed`, or `skipped`, stop. Do not change `attempt`. Append no event.
3. The gate failed when the task `state` is `gate_failed`, or when a GateResult for this attempt is stored and its `status` is `fail`. The review failed when the task `state` is `changes_requested`, or when a Review for this attempt has `verdict` `fail`. A missing GateResult is not a failing gate. A task `state` of `in_review`, `running`, or `pending` does not by itself start another attempt.
4. When the gate did not fail and the review did not fail, do not start another attempt and do not change `attempt`.
5. When the gate failed or the review failed, and the stored `attempt` is below `max_attempts` and below the cap, start another attempt. Add 1 to `attempt` once for that start. Set the task `state` to `running`. Omit `gate_result_id` until a gate result for the new attempt exists. Append one `task.started` with `task_id` set and `data` `{}`. Do not add 1 a second time for the same start. Do not append a second `task.started` for that same start. This is the one increment for that later attempt.
6. When the gate failed or the review failed, and the stored `attempt` is not below `max_attempts` or is not below the cap, do not start another attempt and do not add 1 to `attempt`. Set the task `state` to `failed`. Set the work order `state` to `blocked` and set `updated_at` to an RFC 3339 date-time with a timezone offset. Append one `task.finished` with `task_id` set and `data.state` `failed`. Stop blocked.
7. Do not move `awaiting_merge` to `merged`. The platform gate `human-only-merge` is the only merge. This skill does not perform it. Do not mark a change request ready. Do not push to the default branch. Do not append `merge.requested`, `merge.refused`, or `merge.completed`.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline.

## Stop conditions

- Stop blocked when the work order or the task cannot be read.
- Stop when the task `state` is `done`, `failed`, or `skipped`.
- Stop when the gate and the review did not fail. No further attempt starts.
- Stop when another attempt has been started and `attempt` was increased once for that start.
- Stop blocked when a failing gate or a failing review is not followed by another attempt because `attempt` is not below `max_attempts` or is not below the cap. The task `state` is `failed`. The work order `state` is `blocked`. The attempt after the cap has not started.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- On the exhausted-attempt path, set the task `state` to `failed` and the work order `state` to `blocked`. Set `updated_at`. Do not add 1 to `attempt`.
- When the work order or the task cannot be read, do not invent a document. When the work order file exists, set its `state` to `blocked` and set `updated_at`.
- Write a draft PR comment that states the reason and includes the failing findings. When the gate failed, name the test ids in `new_failures`. When the review failed, name each finding's `severity` and `message`, including a `blocker` stored for the evidence block. Do not include prompts, agent replies, secrets, or file contents.
- Do not ask a person to act inline.
- Do not start the attempt after the cap.
