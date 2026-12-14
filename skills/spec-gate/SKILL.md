---
name: Spec gate
description: Check the spec, run the repo's test command, and record a gate result.
---

# Spec gate

## Intent

Gate work on the spec and keep known failures from growing.

## Inputs

- Work order at `blueprint/work-orders/<work_order_id>/work-order.json`. Fields are defined in [docs/contracts.md](../../docs/contracts.md#22-workorder). Read `known_failures`, `state`, and any embedded tasks as that list and those tasks stand when this attempt's gate runs.
- The task for this attempt. When the task is a separate file, read `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`. When the task is embedded, read it from `plan.tasks` on the work order. Use that task's `attempt` and `max_attempts`. Task fields are defined in [docs/contracts.md](../../docs/contracts.md#23-task).
- Spec file at `blueprint/work-orders/<work_order_id>/spec.md`.

## Outputs

- A GateResult for this attempt, when the spec is testable and the test command returns usable results, at `blueprint/work-orders/<work_order_id>/gate-results/<task_id>-<attempt>.json`. The shape is [GateResult](../../docs/contracts.md#25-gateresult). `schema_version` is `0.1.0`.
- The work order: `known_failures` with retired ids removed, and `state` set to `blocked` on a block. The list only shrinks.
- The task: `gate_result_id` when a GateResult is stored, and `state` as the stop conditions say. Write the task file when the task is stored as a file. Write the embedded task when it is stored on the work order. Do not create a second copy.
- Events appended to `blueprint/work-orders/<work_order_id>/events.jsonl`. One Event document per line. The shape is [Event](../../docs/contracts.md#27-event). If the log is missing, start it. `seq` is the next integer in that work order's log, starting at 1, with no gaps and no repeats.

The disposition of each required rule from the spec gate guide is [rule-map.md](rule-map.md).

## Ratchet

These rules match [docs/contracts.md](../../docs/contracts.md#41-gateresult-and-known-failures) section 4.1. The practice is [P02](../../playbook/P02-ratchet-known-failures.md).

`status` is `pass` if and only if `new_failures` is empty.

- A failing test that is not in the work order's `known_failures` is listed in `new_failures`.
- A failing test that is in `known_failures` is listed in `known_failures_still_failing`.
- A known failure that passes is retired. Remove it from the work order's `known_failures`, list it in `known_failures_retired`, and append `known_failure.retired`.
- If a retired test fails later, it is a new failure.
- After the work order is submitted, `known_failures` only shrinks.
- A check result of `skip` does not by itself put that test id on `new_failures`, `known_failures_still_failing`, or `known_failures_retired`.

A pass can retire known failures. Retirement does not by itself set `status`. `status` follows only whether `new_failures` is empty, so a gate can retire one test, record a different new failure, and have `status` `fail`.

A test that passed and is not a known failure is on none of the three lists.

When the same test id is reported more than once for one attempt, treat the id as failing if any report is `fail`, and retire it only when every report is `pass`. `skip` does not retire it and does not by itself count as a failure. An id goes on at most one of the three lists.

## Steps

1. Read the work order, the task, and the spec file.
2. Treat the spec as missing or untestable, and stop blocked, when any of these is true. Do not run the test command. Do not write a GateResult.
   - The spec file is missing.
   - The goal section is missing or empty.
   - There is no acceptance criterion, a criterion has no id, or a criterion's text does not state an outcome a check can decide as pass or fail.
   - The interface agreements heading is missing. Zero agreements under that heading is allowed.
   - The known failures heading is missing in the spec, or the work order has no `known_failures` array. An empty array is present and is allowed.
3. Run the repo's test command once for this attempt.
4. A usable result is a list of checks. The list may be empty. Each check has a test id and a result of `pass`, `fail`, or `skip`. When the command returns no usable results, write no GateResult and invent no test id. Leave the task unfinished. Stop. The attempt still counts. Do not start another attempt.
5. Classify every returned check against the work order's `known_failures` using the ratchet rules. An attempt whose results are all `skip`, or whose checks list is empty, has an empty `new_failures` and therefore `status` `pass`.
6. Write one GateResult. Its `id` is a new id as defined in the contracts. The file name is the task id, a hyphen, and the attempt. `attempt` on the document is the task's `attempt`. Do not change the task's `attempt`. `decided_at` is an RFC 3339 date-time with a timezone offset. `checks` has one item per returned result. `status` is `pass` when `new_failures` is empty, and `fail` when it is not. Put no prompts, agent replies, secrets, or file contents in the document.
7. When a known failure passes, remove that id from the work order's `known_failures` before any later task in this work order is gated. Do not add an id. Append one `known_failure.retired` event per retired id, with `data.test_id` set to that id. `task_id` on that event may be set or omitted. Do not append `known_failure.retired` for a known failure that still fails.
8. Append one `gate.decided` event whenever a GateResult is stored. Set `task_id`. Set `data.gate_result_id` to the gate result id and `data.status` to `pass` or `fail`. Append no such event when no GateResult is stored. `actor.kind` is `agent`. Put no prompts, agent replies, secrets, or file contents in the event.
9. On `status` `pass`, set the task `state` to `in_review` and set `gate_result_id` to the gate result id. Stop. Leave the review itself unwritten.
10. On `status` `fail` while `attempt` is below `max_attempts`, set the task `state` to `gate_failed` and leave the task unfinished. Do not start another attempt.
11. On `status` `fail` when `attempt` has reached `max_attempts`, set the task `state` to `failed` and the work order `state` to `blocked`. `attempt` has reached `max_attempts` when it is greater than or equal to `max_attempts`. The work order state for this path is `blocked`, not `failed`. Stop blocked.

Steps are outcomes. They do not name a tool. No step asks a person to act inline.

## Stop conditions

- Stop after a passing GateResult is stored and the task `state` is `in_review`.
- Stop when a failing GateResult is stored and `attempt` is below `max_attempts`, with the task left unfinished.
- Stop when the command returns no usable results. No GateResult is stored.
- Stop blocked when the spec is missing or untestable, or when a failing attempt has reached `max_attempts`.
- Do not record a review. Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- Set the work order `state` to `blocked`.
- Write a draft PR comment that states the reason. The reason names the missing spec, the part that is not testable, or the attempt cap, as applicable.
- Do not ask a person to act inline.
- On the missing or untestable spec path, do not write a GateResult and do not invent a test id.
- Put no prompts, agent replies, secrets, or file contents in the comment.
