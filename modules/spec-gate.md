# Spec gate

Module id: `spec-gate`. Required. Depends on `core-and-interfaces` and `scheduler`.

## Purpose

On each task attempt, run the team's test command, classify the results against the work order's `known_failures`, and record a gate result. When a known failure passes, retire it (Q306). A failure that is not on the list sends the task back for another attempt until `max_attempts`, and then stops the task and blocks the work order.

## Responsibilities

This module owns the test-command port, the GateResult for an attempt, retirement of known failures, and the events `gate.decided` and `known_failure.retired`.

The [scheduler](scheduler.md) starts the attempt, increments `attempt`, and writes task state and work-order state from the gate status. [Core and interfaces](core-and-interfaces.md) stores the work order, the gate result, and the log, and assigns `seq`. The review lane runs only after this module reports `pass`. This module does not merge and does not record a review.

It backs no operation. `work_order.run` has already returned when the gate runs. A gate failure is not an error envelope on that call.

## Contracts read and written

Read the work order's current `known_failures` and the task's `attempt` and `max_attempts`. Write one GateResult for the attempt and, when a known failure passes, remove that id from the work order's `known_failures`.

The document shape is [GateResult](../docs/contracts.md#25-gateresult). The behaviour across documents is [Contracts, section 4.1](../docs/contracts.md#41-gateresult-and-known-failures).

| Field | Rule |
| --- | --- |
| `status` | `pass` if and only if `new_failures` is empty. |
| `checks` | One item per result from the test command: `test_id` and `result` (`pass`, `fail`, or `skip`). |
| `new_failures` | Failed, and not on the work order's current `known_failures`. |
| `known_failures_still_failing` | Failed, and still on that list. |
| `known_failures_retired` | On that list, and passed on this attempt. |
| `attempt` | The attempt this decision covers. |
| `decided_at` | RFC 3339 date-time with a timezone offset. |

`task.get` returns one gate result, the latest stored for the task. A later attempt replaces what that operation returns. `known-failure-ratchet` is written so a later passing attempt cannot wipe the failing result under test. The case does not itself read two results for one task.

After submit, `known_failures` only shrinks. This module never adds an id to it.

## Ports

| Port | Role |
| --- | --- |
| Storage | Read `known_failures`. Write the GateResult. Remove a retired id from the work order. Append events through storage so core assigns `seq`. |
| Test command | Run once per task attempt. The result is a set of test ids, each `pass`, `fail`, or `skip`. The command itself is a team choice. |

In conformance mode the test-command port is the scripted adapter. Results are the `tests` object on that attempt in the loaded script. Names are test ids. Values are `pass` or `fail`. The script does not carry `skip`. When the attempt number is greater than the script's `attempts` length, the last element is used again. That reuse is part of the [case format](../conformance/case-format.md#7-conformance-script).

This module does not call the harness, a reviewer, a tracker, the CI port, or a repository host.

## Required behaviours

1. MUST run the test command once per attempt the scheduler starts, and MUST classify every returned result against the work order's `known_failures` as that list stands when the attempt's gate runs. In conformance mode those results are the attempt's `tests` object. `known-failure-ratchet` is decided from scripted pass and fail values, not from a live command. Case: `known-failure-ratchet`.

2. MUST list a failing test that is not in `known_failures` in `new_failures`, and a failing test that is in the list in `known_failures_still_failing`. MUST set `status` to `pass` when `new_failures` is empty, and to `fail` when it is not. On order A task 1, `t-legacy-1` is still failing, `t-legacy-2` is retired, `t-new` passed and is on none of the three lists, and `status` is `pass`. On order B, `t-other` is a new failure, `t-legacy-1` is still failing, and `status` is `fail`. Case: `known-failure-ratchet`.

3. MUST, when a known failure passes, remove it from the work order's `known_failures`, list it in `known_failures_retired`, and append `known_failure.retired` with `data.test_id` set to that id. The removal is stored before a later task in the same work order is gated. On order A, task 1 retires `t-legacy-2` and leaves `t-legacy-1`. Task 2 then fails `t-legacy-2`, and that id is a new failure, not a still-failing known failure and not a second retirement. The list after task 1 is `t-legacy-1` only. Case: `known-failure-ratchet`.

4. MUST NOT add an id to `known_failures` after submit. A new failure is recorded on the gate result only. Order B starts with `t-legacy-1`, fails `t-legacy-1` and `t-other`, and the work order's list is still `t-legacy-1`. Case: `known-failure-ratchet`.

5. MUST NOT append `known_failure.retired` for a known failure that still fails. Order B's log has no `known_failure.retired`. Case: `known-failure-ratchet`.

6. MUST append one `known_failure.retired` per retired test id when a single attempt retires more than one id. `task_id` on that event may be set or omitted. Case: not yet covered.

7. MUST NOT, from a check result of `skip` alone, put that test id on `new_failures`, `known_failures_still_failing`, or `known_failures_retired`. An attempt whose results are all `skip`, or whose `checks` array is empty, has an empty `new_failures` and therefore `status` `pass`. Case: not yet covered.

8. MUST, when the same test id is reported more than once for one attempt, treat the id as failing if any report is `fail`, and retire it only when every report is `pass`. `skip` does not retire it and does not by itself count as a failure. Case: not yet covered.

9. MUST, when the test command returns no usable results, write no GateResult and invent no test id. `status` `fail` would require a non-empty `new_failures`. The scheduler counts the attempt and may start another while `attempt` is below `max_attempts`. Case: not yet covered.

10. MUST, in conformance mode, use the last scripted attempt again when the factory's attempt number is past the end of the script's `attempts` array. Case: not yet covered.

11. MUST, on `status` `fail` while the task's `attempt` is below `max_attempts`, leave the task unfinished so the scheduler starts another attempt. Case: not yet covered.

12. MUST, on `status` `fail` when that attempt has reached `max_attempts`, cause the work order to be set to `blocked`. `known-failure-ratchet` waits until order A and order B are `blocked`. Both failing tasks have `max_attempts` 1. The work order state for this path is `blocked`, not `failed`. Case: `known-failure-ratchet`.

13. MUST treat the task state after that exhausted failure as `failed`. The scheduler writes that state. The contracts describe `failed` as the stop that does not complete, and they do not require a transition table. `known-failure-ratchet` does not read the task state after the exhausted attempt. Case: not yet covered.

14. MUST append `gate.decided` with `task_id` set and `data` holding `gate_result_id` and `status` (`pass` or `fail`) whenever a GateResult is stored. Case: not yet covered.

15. MUST keep prompts, agent replies, secrets, and file contents out of the gate result and out of the events this module appends. Case: not yet covered.

## Operations backed

This module backs none of the twelve operations. The assignment is in [Modules](README.md#operations-backed). The gate runs during the scheduler's attempt, after `work_order.run` has returned.

## Events emitted

| Type | When | `task_id` | `data` |
| --- | --- | --- | --- |
| `gate.decided` | A GateResult is stored | set | `gate_result_id`, `status` |
| `known_failure.retired` | One known failure id is removed because it passed | either | `test_id` |

This module does not append `task.started`, `task.finished`, `budget.exceeded`, `review.recorded`, `cost.recorded`, or the merge and run events.

## Failure modes

| Situation | How it surfaces |
| --- | --- |
| One or more new failures | GateResult `status` `fail`. The scheduler starts another attempt while `attempt` is below `max_attempts`. |
| Fail and `attempt` has reached `max_attempts` | No further attempt. Task state `failed`. Work order `blocked`. |
| Known failure still failing | Listed in `known_failures_still_failing`. The id stays on the work order. No `known_failure.retired`. This is not by itself a new failure. |
| Known failure passes | Id removed from the work order. Listed in `known_failures_retired`. `known_failure.retired` appended. `status` still follows `new_failures` only, so a retirement can sit on a failing gate when a different test is a new failure. |
| All results `skip`, or no checks | `status` `pass`, unless some other test is a new failure. Not yet covered by a case. |
| Test command returns nothing usable | No GateResult. The scheduler still counts the attempt. Not yet covered by a case. |
| Work order `failed` | Not used for this path. The exhausted gate blocks the work order. |

`invalid_input`, `conflict`, and `policy_denied` are not gate results. They belong to the operation that was called.

## Build checklist

1. Add the test-command port. In conformance mode, read `tests` from the loaded script, and reuse the last attempt element past the end of the array.
2. Classify each result with the rules in Contracts section 4.1. Write a GateResult whose `status` matches whether `new_failures` is empty.
3. Remove a passing known failure from the work order before any later task is gated. Append one `known_failure.retired` per retired id. Never add an id to the list after submit.
4. Append `gate.decided` for every stored GateResult.
5. On `fail`, tell the scheduler the attempt did not pass so it can retry or stop. On `pass`, leave the task for the review lane.
6. Put no prompts, agent replies, secrets, or file contents in the gate result or the events.
7. Confirm `known-failure-ratchet`: retirement of `t-legacy-2`, the later new failure of that id, order B's new failure `t-other`, both work orders `blocked`, and no retirement event on order B.

## Extension points

- The test command the port runs outside conformance mode. The factory sees results, not the command's own text.
- `checks` may be empty. Team policy may want a stricter reading. v0 does not: empty `new_failures` is `pass`.
- `extensions` on the GateResult. Ignore unknown keys.
- A gate can retire one id and fail on another. Do not force `status` to `pass` just because something was retired.

## Related practices

- [P01](../playbook/P01-write-spec-and-acceptance-before-code.md). Write the spec and the acceptance checks before implementation, and gate on them. The playbook says this practice has no case yet. v0 does not define a separate document or error code for a missing spec. The acceptance record this module gates on is the test command's results and the work order's `known_failures`. Case: not yet covered.
- [P02](../playbook/P02-ratchet-known-failures.md). Allowed failures only shrink. Case: `known-failure-ratchet`.
