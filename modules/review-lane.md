# Review lane

Module id: `review-lane`. Required. Depends on `core-and-interfaces`.

## Purpose

Record a review for every reviewer configured on the work order, and accept a task only when every one of them has passed on the latest attempt. A fail does not accept the task. It sends the task to `changes_requested` and another attempt, while attempts remain.

This module is required. A case that lists `review-lane` in `requires_modules` and finds this module not built fails on both bindings. It is not skipped. [all-must-pass-review](../conformance/cases/README.md#all-must-pass-review) lists this module. Not built means the manifest has no entry with that name and `build_progress` `passing`.

## Responsibilities

This module owns the Review documents for an attempt, the findings on those documents, and `review.recorded`.

The [spec gate](spec-gate.md) runs first. This module runs only after that gate reports `pass`. The [scheduler](scheduler.md) starts the attempt, increments `attempt`, and writes task state and work-order state from this module's outcome, as it does from the gate status. [Core and interfaces](core-and-interfaces.md) stores the reviews, assigns `seq`, and returns them on `task.get`.

It does not merge, does not classify tests, and does not append `gate.decided`. It backs no operation. `work_order.run` has already returned when review runs.

The configured set is `policies.review.reviewers`. `policies.review.mode` is `all_must_pass`, the only v0 mode. One Review is one reviewer on one attempt.

Recommend, as a generic practice, at least one reviewer on a different model from the other reviewers ([P04](../playbook/P04-every-reviewer-must-pass.md)). `model_ref` is the optional opaque label for that, and this module does not interpret it. The contracts do not store a model for the builder, and they do not require `model_ref`. [all-must-pass-review](../conformance/cases/all-must-pass-review.json) omits `model_ref` on both reviewers and still reaches `done`. A missing label is not a rejection.

## Contracts read and written

Contracts version `0.1.0`. The document shape is [Review](../docs/contracts.md#26-review). The set rule is [Contracts, section 4.2](../docs/contracts.md#42-review). Task state names are in [Contracts, section 3.2](../docs/contracts.md#32-task).

Read `policies.review` and the task's `attempt` and `max_attempts`. Write one Review per configured reviewer for the attempt.

| Field | Rule |
| --- | --- |
| `reviewer` | Copied from the configured reviewer with that id: `id`, `kind`, and `model_ref` when the configuration has it. |
| `verdict` | `pass` or `fail`. No other value. |
| `findings` | The findings that reviewer supplied. May be empty for either verdict. |
| `findings[].severity` | `blocker`, `major`, `minor`, or `info`. |
| `findings[].message` | Non-empty text. |
| `findings[].location` | Optional non-empty text. |
| `attempt` | The attempt this review covers. |
| `created_at` | RFC 3339 date-time with a timezone offset. |

`task.get` returns every stored review for the task, ordered by `created_at` ascending, then by review `id` ascending by Unicode code point. Core owns that order.

The schema checks one Review. It does not check the set, and it does not require `findings` to be non-empty when `verdict` is `fail`.

## Ports

| Port | Role |
| --- | --- |
| Storage | Read the configured reviewers and the task. Write Review documents. Append events through storage so core assigns `seq`. |
| Reviewers | One verdict, and that reviewer's findings, for each configured reviewer on the attempt. The adapter behind the port is a team choice. |

In conformance mode the reviewers port is the scripted adapter. Verdicts are the `reviews` array on that attempt in the loaded script. Each entry is `reviewer_id`, `verdict`, and `findings`. The case format defines that shape. [all-must-pass-review](../conformance/cases/all-must-pass-review.json) supplies it.

This module does not call the test command or a repository host.

## Required behaviours

`all-must-pass-review` is the shipped case. It configures reviewers `r1` and `r2`, both `kind` `human`, with no `model_ref`. `max_attempts` is 2. The task id is `task-review` and the title is `Review task`. Attempt 1 scripts `r1` as `pass` with no findings and `r2` as `fail` with one `blocker` finding. Attempt 2 scripts both as `pass` with no findings. The test `t-review` passes on both attempts. `task.get` expects state `done` and four reviews. The event rule expects `review.recorded` for that title to equal 4. The case notes name `changes_requested` after attempt 1 and state that a wait cannot read it.

1. MUST run only after the spec gate has reported `pass` for that attempt. The case scripts `t-review` as `pass` on both attempts, and the reviews are recorded for those attempts. Case: `all-must-pass-review`.

2. MUST record one Review for each configured reviewer on each attempt that reaches review. The case has two reviewers and two attempts, and `task.get` returns four reviews for `task-review`. Case: `all-must-pass-review`.

3. MUST accept the task's review only when every configured reviewer has a Review with `verdict` `pass` for the latest attempt. The mode is `all_must_pass`. Attempt 1 does not pass, because `r2` is `fail`. Attempt 2 passes, because `r1` and `r2` are both `pass`. The task is then `done`. Case: `all-must-pass-review`.

4. MUST, when a configured reviewer has `verdict` `fail` on the attempt, treat that attempt's review as not passed, and MUST NOT leave the task `done` on the strength of that attempt. While `attempt` is below `max_attempts`, another attempt follows. The case sets `max_attempts` to 2, records a second attempt after `r2` fails, and reaches `done` only on that second attempt. The intended task state after the fail is `changes_requested`. The case states that midpoint and does not wait on it. The scheduler writes the task state from this outcome and starts the next attempt. This module does not append `task.started`. Case: `all-must-pass-review`.

5. MUST store the verdict and the findings supplied for that reviewer on that attempt. Attempt 1 stores an empty `findings` array for `r1` and one finding of severity `blocker` for `r2`. Attempt 2 stores an empty `findings` array and `pass` for both. `task.get` checks the review count and the task state. It matches each review as an empty partial object, so it does not check finding text. Case: `all-must-pass-review`.

6. MUST append `review.recorded` once per stored Review, with `task_id` set. `data.review_id` is the review id and `data.verdict` is `pass` or `fail`. The case expects the count of `review.recorded` for `Review task` to equal 4, which is two reviewers on each of two attempts. Case: `all-must-pass-review`.

7. MUST NOT require `model_ref`. The case omits it on `r1` and on `r2`, and the task still reaches `done`. Case: `all-must-pass-review`.

8. MUST, when every configured reviewer has `verdict` `pass` on the latest attempt, leave the task able to reach `done`. The work order can then leave `running`. The case waits until `awaiting_merge` and then reads the task as `done`. The scheduler moves the work order when the tasks that will run are `done`. Case: `all-must-pass-review`.

## Operations backed

This module backs none of the twelve operations. The assignment is in [Modules](README.md#operations-backed). Review runs during the scheduler's attempt, after `work_order.run` has returned.

## Events emitted

| Type | When | `task_id` | `data` |
| --- | --- | --- | --- |
| `review.recorded` | A Review is stored | set | `review_id`, `verdict` |

Payloads are in [Contracts, section 4.3](../docs/contracts.md#43-events).

This module does not append `task.started`, `task.finished`, `gate.decided`, `known_failure.retired`, `budget.exceeded`, `cost.recorded`, or the merge and run events.

`actor` on `review.recorded` uses the reviewer's `kind` and `id`. The case's reviewers are `human`, so those events carry `actor.kind` `human`.

## Failure modes

Outcomes the shipped case does not take are marked as not yet covered. They are not a second pass rule.

| Situation | How it surfaces |
| --- | --- |
| One configured reviewer fails the latest attempt, and `attempt` is below `max_attempts` | The review does not pass. The intended task state is `changes_requested`. Another attempt starts. Observed by `all-must-pass-review` as a second attempt and a final `done`, not as a waited midpoint state. |
| Every configured reviewer passes the latest attempt | Task can reach `done`. Work order can reach `awaiting_merge`. The case waits on that. |
| Review fails on the attempt that reaches `max_attempts` | No further attempt. The contracts call this stop `blocked`: a task failed its review past its attempts. The task state for a stop that does not complete is `failed`. The scheduler guide writes `blocked` for an exhausted gate and does not restate it for review. This module does not add a work-order writer and does not add an error code. Not yet covered. |
| A configured reviewer has no verdict on the attempt | That reviewer has not passed, so the attempt's review does not pass. Not yet covered. The case supplies both reviewers on both attempts. |
| `verdict` `fail` with an empty `findings` array | Valid on the document. The schema does not require a finding. The case's failing review includes one blocker. Not yet covered as an empty fail. |
| Gate `fail` | This module does not record a review for that attempt. |
| `invalid_input`, `conflict`, `policy_denied` | Not review results. They belong to the operation that was called. |

Prompts, agent replies, secrets, and file contents stay out of the Review and out of `review.recorded`. The finding `message` and optional `location` are the finding text the reviewers port returned, which the case stores for `r2` on attempt 1. That exclusion is not yet covered as its own case. Core states the same exclusion for every event.

## Build checklist

1. After a passing gate, ask the reviewers port for each configured reviewer on that attempt. In conformance mode, read `reviews` from the loaded script and match `reviewer_id`.
2. Write one Review per configured reviewer. Copy `kind` and `model_ref` from the configuration. Store `verdict` and `findings` as supplied, including an empty findings array.
3. Append `review.recorded` for each stored Review, with `task_id`, `review_id`, and `verdict`.
4. Pass the attempt's review only when every configured reviewer is `pass`. Otherwise report `changes_requested` and, while attempts remain, leave the scheduler to start another attempt.
5. Do not reject a reviewer set that omits `model_ref`. Recommend a different model from the other reviewers as a practice, and do not interpret the label.
6. Do not append gate, task, budget, cost, or merge events. Do not call `merge.request`.
7. Confirm `all-must-pass-review`: four reviews, task `done`, work order `awaiting_merge`, and `review.recorded` count 4.

## Extension points

- The adapter behind the reviewers port outside conformance mode.
- `model_ref` labels a team uses to tell reviewers apart. This module does not read the label.
- `extensions` on the Review. Ignore unknown keys.
- Findings on a passing review. The schema allows them. The case uses an empty array on every pass.
- How the factory shows a reviewer the change. The stored contract is the Review document, not that channel.

## Related practices

- [P04](../playbook/P04-every-reviewer-must-pass.md). Every configured reviewer must pass. The practice also asks for at least one reviewer on a different model from the others. The shipped case covers the pass rule and does not supply `model_ref`. Case: `all-must-pass-review`.
