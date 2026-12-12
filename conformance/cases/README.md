# Conformance cases

Five cases for contracts version 0.1.0. Each file is one case. The file name without `.json` is the case id. Every case carries an inline script and `plan.mode` `provided`. A passing review is scripted for every attempt, and a passing test is scripted except where the case needs a failure. Caller-supplied task ids are the ids `task.get` uses. Placeholder numbers follow runner specification section 5.3, in first-appearance order on one interface. Submit and run results that hold a single generated id are recorded before any larger document, so those numbers stay fixed.

## known-failure-ratchet

This case proves that a known failure which passes leaves the work order's allowed list, and that a later failure of that test is a new failure. It requires `core-and-interfaces` and `spec-gate`. It proves practice P02. Work order A starts with `t-legacy-1` and `t-legacy-2`. Task 1 fails `t-legacy-1`, passes `t-legacy-2`, and passes `t-new`, so the gate passes, `t-legacy-2` is retired, and `t-legacy-1` is still failing. Task 2 depends on task 1, has `max_attempts` 1, and fails `t-legacy-2`, so the gate fails with that id as a new failure. Work order B starts with `t-legacy-1` only. Its task fails `t-legacy-1` and `t-other`, so `t-other` is a new failure and `t-legacy-1` stays allowed.

| Step | What the case does | Expected result | Why |
| --- | --- | --- | --- |
| 1 | `work_order.submit` order A, `known_failures` `t-legacy-1` and `t-legacy-2`, task 2 depends on task 1 | `{work_order_id: <id1>}` saved as `wo_a` | Interface 3.2 accepts the document, keeps the task ids, and returns the new work order id. Overlap is not involved. |
| 2 | `work_order.run` on A | `{run_id: <id2>}` | Interface 3.4 moves `submitted` to `planned` to `running` and returns a new run id. Work continues after the response. |
| 3 | `work_order.submit` order B, `known_failures` `t-legacy-1`, one task | `{work_order_id: <id3>}` saved as `wo_b` | Same submit rule. This id is the third generated id because steps 1 and 2 each introduced one. |
| 4 | `work_order.run` on B | `{run_id: <id4>}` | Same run rule. |
| 5 | Wait until A `state` is `blocked` | Satisfied | Contracts 3.1: `blocked` means a task failed its gate past its attempts. Task 2 has `max_attempts` 1 and its gate fails. |
| 6 | `task.get` `ratchet-task-1` | Gate `pass`, `new_failures` empty, `known_failures_still_failing` `t-legacy-1`, `known_failures_retired` `t-legacy-2` | Contracts 4.1: a failure still on the list stays in `known_failures_still_failing`; a known failure that passes is retired; `status` is `pass` when `new_failures` is empty. `t-new` passed and was not listed, so it is on none of the three lists. |
| 7 | `task.get` `ratchet-task-2` | Gate `fail`, `new_failures` `t-legacy-2`, still-failing empty, retired empty | Contracts 4.1: a retired test that fails later is a new failure. The list no longer contains `t-legacy-2`, so it is not still-failing and it is not retired again. |
| 8 | `work_order.get` A | `state` `blocked`, `known_failures` `t-legacy-1` | Contracts 4.1: retirement removes the passing id. The list only shrinks, so `t-legacy-1` remains. |
| 9 | Assert events on A | Contains `known_failure.retired` | Contracts 4.1 and 4.3: retirement emits `known_failure.retired`. |
| 10 | Wait until B `state` is `blocked` | Satisfied | Same `blocked` rule. The only task fails its gate with `max_attempts` 1. |
| 11 | `task.get` `ratchet-task-3` | Gate `fail`, `new_failures` `t-other`, `known_failures_still_failing` `t-legacy-1`, retired empty | Contracts 4.1: `t-legacy-1` is still listed and still failing, so it is allowed. `t-other` was never listed, so it is a new failure. |
| 12 | `work_order.get` B | `state` `blocked`, `known_failures` `t-legacy-1` | Nothing passed, so the allowed list stays as submitted. |
| 13 | Assert events on B | No `known_failure.retired` | A still-failing known failure is not retired. |

## disjoint-scopes

This case proves that overlapping scopes run one after another, and that disjoint scopes run at the same time when `max_parallel` allows it. It requires `core-and-interfaces` and `scheduler`. It proves practice P03. `max_parallel` is 3. Task A includes `src/billing/**`. Task B includes `src/billing/invoices/**`. Task C includes `docs/**` and uses `duration_ticks` 20. Task D includes `data/**` and resource `schema-migrations`. Task E includes `tools/**` and the same resource. A and B overlap by prefix. D and E overlap by resource. C is disjoint from A, B, D, and E. Every task ends `done`.

| Step | What the case does | Expected result | Why |
| --- | --- | --- | --- |
| 1 | `work_order.submit` with five tasks and `max_parallel` 3 | `{work_order_id: <id1>}` | Interface 3.2. Contracts 5: overlap is accepted. An include with at least one entry is valid. D's include is `data/**` because a scope needs an include; the resource is additional. |
| 2 | `work_order.run` | `{run_id: <id2>}` | Interface 3.4. |
| 3 | Wait until `awaiting_merge` | Satisfied | Contracts 3.1: `running` moves to `awaiting_merge` when the work is ready to merge. Each attempt passes its test and its single reviewer. |
| 4 | `task.list` | Five tasks, ids `task-a` through `task-e`, each `state` `done`, in that order | Interface 3.7: `plan.tasks` order is the list order. Each task's gate passes and its review passes, so the intended end state is `done`. |
| 5 | Assert events | `never_concurrent` A with B, and D with E; `overlaps` C with A | Contracts 5: A's prefix `src/billing` meets B's prefix `src/billing/invoices`. D and E share `schema-migrations`. C's prefix `docs` meets neither, and C names no resource. Case format 6.1: intervals use `seq` from `task.started` to `task.finished`. C's longer logical duration lets A fall inside C's interval when the scheduler fills the free slots. |

## all-must-pass-review

This case proves that the task is accepted only when every configured reviewer has passed. It requires `core-and-interfaces` and `review-lane`. It proves practice P04. Reviewers are `r1` and `r2`, mode `all_must_pass`. Attempt 1 scripts `r1` pass and `r2` fail with one blocker finding. Attempt 2 scripts both as pass. `max_attempts` is 2. The event count for `review.recorded` is 4 because a count is per task, across attempts: two reviewers on each of two attempts.

| Step | What the case does | Expected result | Why |
| --- | --- | --- | --- |
| 1 | `work_order.submit` with reviewers `r1` and `r2` | `{work_order_id: <id1>}` | Interface 3.2. Contracts 4.2: the only review mode is `all_must_pass`. |
| 2 | `work_order.run` | `{run_id: <id2>}` | Interface 3.4. |
| 3 | Wait until `awaiting_merge` | Satisfied | Contracts 3.1. Attempt 2's reviews are both `pass`, and the test passes, so the task can finish and the work order can leave `running`. |
| 4 | `task.get` `task-review` | Task `state` `done`, `reviews` length 4 | Interface 3.8: `reviews` lists the task's review documents. Contracts 4.2: the latest attempt passes only when every configured reviewer passed. Two attempts and two reviewers produce four documents. The expectation checks length and task state. Interface 3.8 orders reviews by `created_at` then id, which does not fix reviewer order, so each element is an empty partial object. |
| 5 | Assert events | `review.recorded` for `Review task` equals 4 | Contracts 4.3: each recorded review emits `review.recorded` with `task_id` set. Case format 6.4: `count` is per task, so 4 is two attempts together, two events each. |

Outline items and where they are observed:

- Both reviewers recorded on each attempt: the script, plus `count` equals 4 (events).
- The work order reaches `awaiting_merge`, and the task is `done` with four reviews: final state (steps 3 and 4).
- After attempt 1 the task is `changes_requested`, and the work order is not yet `awaiting_merge`: stated limitation. A wait reads object members on `work_order.get` or `events.list` and does not enter arrays, so it cannot read a task state. Contracts 4.3 does not define an order that isolates attempt 1, so the case has no ordering rule for that midpoint. The second attempt is visible because the task total is 4 and the task still reaches `done`.

## resume-without-rerun

This case proves that a stopped run can resume, that `run.interrupted` precedes `run.resumed`, and that task A accounts for one `task.started`. It requires `core-and-interfaces` and `scheduler`. It proves practice P05. Task B depends on A, and task C depends on B. B uses `duration_ticks` 20. The stop runs once the work order `state` is `running`.

| Step | What the case does | Expected result | Why |
| --- | --- | --- | --- |
| 1 | `work_order.submit` with A, then B, then C | `{work_order_id: <id1>}` | Interface 3.2. Dependencies are task ids. |
| 2 | `work_order.run` | `{run_id: <id2>}` | Interface 3.4 sets `running` and returns before the tasks finish. |
| 3 | Wait until `state` is `running` | Satisfied | Interface 3.4 has already moved the work order to `running` before `work_order.run` returns. Case format 3.2: the wait can match the member `state`. |
| 4 | `work_order.stop` | `{state: interrupted}` | Interface 3.5: stop is allowed in `running`, sets `interrupted`, and appends `run.interrupted`. |
| 5 | `work_order.resume` | `{run_id: <id3>}` | Interface 3.6: resume is allowed in `interrupted`, sets `running`, appends `run.resumed`, and returns a new run id. Steps 3 and 4 record no generated id, so this run id is `<id3>`. |
| 6 | Wait until `awaiting_merge` | Satisfied | Contracts 3.1: after the resumed run finishes the tasks, `running` moves to `awaiting_merge`. |
| 7 | `task.list` | A, B, and C each `done`, in plan order | Interface 3.7. B and C finish. A is `done` as well because B depends on A and C depends on B. |
| 8 | Assert events | `task.started` for `Resume task A` equals 1; contains `run.interrupted` then `run.resumed` | Case format 6.4 and 6.2. Contracts 4.3 names those two run events. Interface 3.5 and 3.6 append them in that order. |

The outline's stop moment is "A is `done` and B is `running`". That moment is a stated limitation. `plan.tasks` and `events` are arrays, and a wait path does not enter arrays, so the case waits on work order `state` `running` and then stops. `count` equals 1 for A is still the assertion the outline requires.

## human-only-merge

This case proves that merge completes only for a human actor, and only while the work order is `awaiting_merge`. It requires `core-and-interfaces` and `scheduler`. It proves practice P06. Work order X runs until `awaiting_merge`. Work order Y is submitted and not run, so it stays `submitted`. The agent request is refused before the human request on Y, and the human merge of X is last.

| Step | What the case does | Expected result | Why |
| --- | --- | --- | --- |
| 1 | `work_order.submit` X | `{work_order_id: <id1>}` saved as `wo_x` | Interface 3.2. State becomes `submitted`. |
| 2 | `work_order.run` X | `{run_id: <id2>}` | Interface 3.4. |
| 3 | `work_order.submit` Y, not run | `{work_order_id: <id3>}` saved as `wo_y` | Interface 3.2. Y stays `submitted` because nothing calls `work_order.run` for it. The third generated id is this work order id. |
| 4 | Wait until X is `awaiting_merge` | Satisfied | Contracts 3.1, after the passing test and the passing review. |
| 5 | `merge.request` on X with `actor.kind` `agent` | `policy_denied` | Interface 3.10 check 3: `agent` is refused, including when `state` is `awaiting_merge`. The factory appends `merge.refused` and leaves `state` unchanged. |
| 6 | `work_order.get` X | `state` `awaiting_merge` | The refusal does not move the work order. Contracts 3.1 allows `awaiting_merge` to `merged` only for a human actor. |
| 7 | `merge.request` on Y with `actor.kind` `human` | `conflict` | Interface 3.10 check 4: a human actor reaches the state check. Y is `submitted`, not `awaiting_merge`, so the code is `conflict` and no merge event is appended. |
| 8 | `merge.request` on X with `actor.kind` `human` | `{state: merged}` | Interface 3.10 check 5: append `merge.requested`, set `merged`, append `merge.completed`, return `{state: merged}`. Contracts 4.3: `merge.completed` has `actor.kind` `human`. |
| 9 | Assert events on X | Contains `merge.refused` then `merge.completed`. No `merge.completed` whose actor kind is other than `human` | Case format 6.2 and 6.3. The agent refusal is the earlier event. The human merge is the later one. `kind_not` `human` matches a `merge.completed` whose actor kind is `agent` or `system`. |

## Assumptions and limitations

- A work order whose remaining task has failed its gate past `max_attempts` reaches `blocked`. Contracts 3.1 define `blocked` as a task that failed its gate or its review past its attempts. The same section says which state leads to `blocked` is unspecified. The ratchet waits use `blocked` under this reading. Task state names after the exhausted attempt are not asserted, because contracts 3.2 give meanings and an intended flow, not a required transition into `failed`.
- The ratchet is two work orders in one case. One work order with three sequential tasks cannot keep task 2's failing gate result and also run task 3: task 2 has `max_attempts` 1, so that failure ends the task, and a later passing attempt would replace the gate result `task.get` returns. Task 2 depends on task 1 so the retirement is already on the work order when `t-legacy-2` fails again. Submitting B before the waits keeps the generated-id placeholders at `<id3>` and `<id4>`.
- Retirement removes `t-legacy-2` and leaves `known_failures` as `t-legacy-1` on order A. Order B never retires an id, so its list stays `t-legacy-1`, and its log has no `known_failure.retired`.
- Classification arrays on the gate are exact, including empty arrays. A retired id that fails is only in `new_failures`.
- D includes `data/**` plus resource `schema-migrations`. The scope schema requires `include` to hold at least one entry. The resource alone would be an invalid scope (`invalid_input` in contracts 5).
- C uses `duration_ticks` 20 and the other four tasks use 5. At equal durations, a schedule may run C together with B and D, which is legal, and then C's interval can miss A. The longer logical duration on C is so A still overlaps C when A runs in the first wave or in the following wave, as long as the scheduler fills `max_parallel`. Intervals are still decided by `seq`, not by a clock. A scheduler that never runs disjoint tasks together fails `overlaps`, and that is the proof that parallelism is used.
- `never_concurrent` for A/B and D/E follows the prefix rule and the shared resource rule in contracts 5. No other pair overlaps.
- Review `count` equals 4 is the per-task total, not a per-attempt total. The midpoint `changes_requested` state, and the work order state between the two attempts, are the limitation described in that case's section. The blocker finding is the scripted verdict for `r2` on attempt 1.
- `model_ref` is omitted. Contracts treat it as an opaque label and do not require it. The review case follows contracts 4.2: every configured reviewer must pass.
- The resume stop is not synchronized to "A done and B running". The format provides no wait for that pair of task states. `count` equals 1 for A remains the assertion. A stop that lands inside A's attempt makes a second `task.started` for A a possible outcome of resume; the case rejects that second start. B's `duration_ticks` of 20 is the logical length of the middle task for a factory that has already reached it when the stop arrives.
- `work_order.resume` expects `run_id` `<id3>` because the recorded stop result is `{state}` and the recorded wait result is `{satisfied: true}`.
- On merge, `conflict` is reached only for `actor.kind` `human`. Interface 3.10 refuses `agent` with `policy_denied` before it considers the work order state. Y is left in `submitted` so the human request hits that state check.
- Cases that are not about review configure one human reviewer and script a pass, so review does not stop a passing gate. The ratchet's failing gates are the gate results under test; the scripted pass is present so a review after a passing gate can finish.
