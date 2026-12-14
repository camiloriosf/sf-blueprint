---
name: Review lane
description: Check the evidence block, then record a review for every configured reviewer.
---

# Review lane

## Intent

Record reviews and require every reviewer to pass.

## Inputs

- Work order at `blueprint/work-orders/<work_order_id>/work-order.json`. Read `policies.review` and `state`. Fields are defined in [docs/contracts.md](../../docs/contracts.md#22-workorder). `policies.review.mode` is `all_must_pass`. The configured reviewers are `policies.review.reviewers`.
- The task for this attempt. When the task is a separate file, read `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`. When the task is embedded, read it from `plan.tasks` on the work order. Use `attempt`, `state`, and `review_ids`. Task fields are defined in [docs/contracts.md](../../docs/contracts.md#23-task).
- The GateResult for this attempt at `blueprint/work-orders/<work_order_id>/gate-results/<task_id>-<attempt>.json`, when that file exists. The shape is [GateResult](../../docs/contracts.md#25-gateresult).
- The evidence block at `blueprint/work-orders/<work_order_id>/evidence/<task_id>.json`, when that file exists. The shape and the completeness rule are in [docs/evidence.md](../../docs/evidence.md). The folder is defined in [docs/state-layout.md](../../docs/state-layout.md).
- The spec file at `blueprint/work-orders/<work_order_id>/spec.md`. The acceptance criteria in that file are the criteria the block must list. The spec file is per work order.
- The event log at `blueprint/work-orders/<work_order_id>/events.jsonl`.

The practice for reviewers is [P04](../../playbook/P04-every-reviewer-must-pass.md). The practice for merge is [P06](../../playbook/P06-only-humans-merge.md). The disposition of each required rule from the review lane guide is [rule-map.md](rule-map.md).

## Outputs

- Review documents for this attempt at `blueprint/work-orders/<work_order_id>/reviews/<task_id>-<attempt>-<reviewer_id>.json`. The shape is [Review](../../docs/contracts.md#26-review) and [schemas/v0/review.schema.json](../../schemas/v0/review.schema.json). `schema_version` is `0.1.0`.
- The task: `review_ids` includes each review id this skill stores, and `state` as the stop conditions say. Write the task file when the task is stored as a file. Write the embedded task when it is stored on the work order. Do not create a second copy.
- The work order `state` and `updated_at` only on the block path below. A review outcome does not change the work order `state`.
- Events appended to the log. One Event document per line. The shape is [Event](../../docs/contracts.md#27-event). If the log is missing, start it. `seq` is the next integer in that work order's log, starting at 1, with no gaps and no repeats.

A later attempt, and the stop when attempts are exhausted, belong to the [fix-loop skill](../fix-loop/SKILL.md). This skill does not start that attempt.

## Evidence precondition

This check is the first review step. It runs only after the GateResult for this attempt has `status` `pass`. It runs before any configured reviewer.

The block is missing or incomplete when any of these is true:

- The evidence file is missing.
- A required field from [the field reference](../../docs/evidence.md#field-reference) is missing, `summary` is empty, or `schema_version` is not `0.1.0`.
- `work_order_id` on the block is not this work order, or `task_id` on the block is not this task.
- An acceptance criterion in the spec is not listed in `criteria`.
- A criterion whose `result` is `pass` has an empty `proof` array.
- The change is visible and `ladder.level` is not `screenshots` or `video`. Treat the change as visible when `visual` is present, or when the change has a visible surface. When the change is not visible, `visual` may be absent and the ladder may stop lower, with `why_not_higher` set.
- A proof shows a secret or real user data.

Those rules are the completeness rule in [docs/evidence.md](../../docs/evidence.md#completeness), including the two checks the schema cannot decide.

When the block is missing or incomplete, write one failing Review and stop. Do not record a Review for any configured reviewer. Do not ask a configured reviewer for a verdict.

That Review uses reviewer id `evidence-check` and reviewer `kind` `agent`. Do not set `model_ref`. `verdict` is `fail`. `findings` has one item for each failed check above. Each item has `severity` `blocker` and a `message` that names the failed check in plain words. `location`, when set, is the evidence path. Do not put prompts, agent replies, secrets, file contents, or proof contents in the message. `attempt` is the task's `attempt`. `task_id` is the task id. `created_at` is an RFC 3339 date-time with a timezone offset. The review `id` is a new id as defined in the contracts. The file name uses the reviewer id `evidence-check`.

Set the task `state` to `changes_requested`. Add the review id to `review_ids`. Append one `review.recorded` event for that Review, as the event step below describes. The attempt's review has not passed. Do not set the task `state` to `done`.

The platform gate `evidence-block-present` names this rule. This skill still checks the block. The gate is not a substitute for the check.

## Steps

1. Read the work order, the task, the gate result for the task's `attempt`, the evidence block, the spec, and the event log. When the work order or the task cannot be read, stop blocked. Write no Review.
2. When the gate result file is missing, or `status` is not `pass`, write no Review and stop. Do not run the evidence check. Do not start another attempt.
3. Run the evidence precondition. When it fails, write the failing Review described above and stop before any configured reviewer runs.
4. When the block is complete, record one Review for each configured reviewer on this attempt. Copy `id`, `kind`, and `model_ref` when the configuration has `model_ref`. Store `verdict` and `findings` as that reviewer supplied them. `findings` may be empty when `verdict` is `pass` or when `verdict` is `fail`. `verdict` is `pass` or `fail`. `findings[].severity` is `blocker`, `major`, `minor`, or `info`. `findings[].message` is non-empty. `findings[].location`, when present, is non-empty. `attempt` is the task's `attempt`. `created_at` is an RFC 3339 date-time with a timezone offset. The review `id` is a new id. The file name uses that reviewer's id. Do not write a second Review for the same reviewer id on the same attempt. Add each new review id to the task's `review_ids`.
5. Do not require `model_ref`. A missing label is not a rejection, and this skill does not interpret the label. The practice is at least one configured reviewer on a different model from the other reviewers, when the environment can assign that. When the environment cannot, add one finding with `severity` `info` on one Review for this attempt that says so. That note does not by itself set `verdict` to `fail`. Do not add a reviewer who is not in the configured set.
6. Append `review.recorded` once for each Review this skill stores, including the evidence Review on the precondition path. Set `task_id`. Set `data.review_id` to the review id and `data.verdict` to that Review's `verdict`. `actor.kind` and `actor.id` are that reviewer's `kind` and `id`. Append no other event type. Put no prompts, agent replies, secrets, or file contents in the Review or the event.
7. Accept this attempt's review only when every configured reviewer has a stored Review with `verdict` `pass` for this attempt. Then set the task `state` to `done`. When any configured reviewer has `verdict` `fail`, or has no Review on this attempt, the attempt's review has not passed. Set the task `state` to `changes_requested`. Do not set `done` on the strength of that attempt.
8. Do not start the next attempt. Do not append `task.started` or `task.finished`. The fix-loop skill starts a later attempt while attempts remain under the cap that skill states.
9. Do not move the work order to `awaiting_merge` or `merged`. The platform gate `human-only-merge` is the only merge. This skill does not perform it. Do not mark a change request ready. Do not push to the default branch.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline.

## Stop conditions

- Stop blocked when the work order or the task cannot be read.
- Stop when the gate for this attempt has not passed. No Review is stored.
- Stop when the evidence block is missing or incomplete. One failing Review with a `blocker` finding is stored, the task `state` is `changes_requested`, and no configured reviewer has run.
- Stop when the Reviews for the configured reviewers are stored and the task `state` is `done` or `changes_requested`.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

This path is for a work order or a task that cannot be read. An incomplete evidence block is not this path. A failing reviewer is not this path. Those stops leave the work order `state` unchanged so a later attempt can still start.

- When the work order file exists, set its `state` to `blocked` and set `updated_at` to an RFC 3339 date-time with a timezone offset.
- Write a draft PR comment that states the reason.
- Do not ask a person to act inline.
- Do not invent a work order, a task, or a review.
- Put no prompts, agent replies, secrets, or file contents in the comment.
