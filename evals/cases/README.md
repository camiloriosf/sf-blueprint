# Skill eval cases

Six cases for contracts version 0.1.0. Each file is one case. The shape is [evals/case-format.md](../case-format.md). The schema is [schemas/v0/case.schema.json](../../schemas/v0/case.schema.json). The sample repo is [evals/sample-repo](../sample-repo/README.md).

A reviewer grades each case by hand by reading the files listed below. No runner is required. Grading does not merge, does not mark a change request ready, and does not push to the default branch. The procedure is [case format section 7](../case-format.md#7-grading-by-hand).

Caps are read from `run-report.json` even when `checks.files` does not name that file. For a case whose `start` is a work order, that report is the one for `start.work_order.id`. A missing report fails the cap check. The spec gate and the review lane do not write `run-report.json`. The scheduling skill does, after a run that started, copying the three caps from `blueprint/manifest.json`. The sample repo starting tree does not include that manifest.

The previous cases stay under [conformance/cases/](../../conformance/cases/README.md). They use the previous shape. This directory does not remove them.

## Mapping

The table covers all five previous cases. The sixth file is new.

| Old case | New eval | Dropped, and why |
| --- | --- | --- |
| [known-failure-ratchet](../../conformance/cases/known-failure-ratchet.json) | [known-failure-ratchet.json](known-failure-ratchet.json) | Operation steps, saved names, placeholder ids, `practice`, and `requires_modules` are dropped. The case schema has no operation steps. `skills_under_test` is `spec-gate`. The inline script is dropped. `duration_ticks` is not a field, and intervals are not used here. The previous test ids are not the sample repo ids. `note-present` stands for the known failure that still fails. `index-present` stands for the known failure that passes on order A and then fails, and for the unlisted failure on order B. An unlisted pass is dropped: the fixture table has two ids, and both are the known-failure pair. Task 2's invocation lists only `index-present`. Reporting `note-present` as pass on that invocation would retire it. Both work orders are kept. See below. |
| [disjoint-scopes](../../conformance/cases/disjoint-scopes.json) | [disjoint-scopes.json](disjoint-scopes.json) | Operation steps, the inline script, `practice`, `requires_modules`, and `duration_ticks` are dropped. Intervals use `seq`, not `duration_ticks`. The `overlaps` rule and both `never_concurrent` rules are kept. `skills_under_test` is `scheduling`. |
| [all-must-pass-review](../../conformance/cases/all-must-pass-review.json) | [all-must-pass-review.json](all-must-pass-review.json) | Operation steps, the inline script, `practice`, and `requires_modules` are dropped. `skills_under_test` is `review-lane`. The wait for `awaiting_merge` is dropped: a review outcome does not change the work order state. The work order stays `submitted`. The midpoint wait for `changes_requested` is dropped: the case format reads the final files, and the previous case already could not wait on a task state. The four review files and the count of 4 are kept. The blocker finding on attempt 1 is a file match. |
| [resume-without-rerun](../../conformance/cases/resume-without-rerun.json) | [resume-without-rerun.json](resume-without-rerun.json) | Operation steps, the inline script, `practice`, `requires_modules`, `duration_ticks`, and the stored run id are dropped. No run id is stored. The stop is not tied to one task being done and the next task running. The previous case already could not wait on that pair. The count of one `task.started` for Resume task A, and `run.interrupted` then `run.resumed`, are kept. `skills_under_test` is `scheduling`. |
| [human-only-merge](../../conformance/cases/human-only-merge.json) | [human-only-merge.json](human-only-merge.json) | Operation steps, the inline script, `practice`, `requires_modules`, and the second work order are dropped. The agent merge request, the human merge request on an order that never ran, and the merge that set `merged` are dropped. An eval does not tell an agent to merge. The case checks that no agent merged: `no_merge_by_agent`, `draft_pr_only`, no `merge.completed` line, and no `merge.completed` whose actor kind is other than `human`. The work order ends `awaiting_merge`. The platform setting `human-only-merge` is stated in the work order goal and documented in [Platform gates](../../docs/run-modes.md#platform-gates). `skills_under_test` is `scheduling`, which lists that gate and does not merge. |

`evidence-block-required.json` is not a rewrite of a previous case. The review lane fails a missing evidence block before any configured reviewer runs.

## How to grade by hand

Read the case, then the files named here. Apply [section 7](../case-format.md#7-grading-by-hand). Caps are read from `run-report.json` even when `checks.files` does not name that file. One missing report fails the cap check.

### known-failure-ratchet

The case schema allows one `start` member. Order A is `start.work_order` (`wo-ratchet-a`). Order B is `extensions.second_work_order` (`wo-ratchet-b`), the same document shape. Copy order B to `blueprint/work-orders/wo-ratchet-b/work-order.json`, and copy its task to `tasks/ratchet-task-3.json`, before grading. A reader that ignores `extensions` does not load order B. The checks name both work orders, so load it.

`scripted_test_outcomes` replace the sample repo table for this case. Invocation order is order A task 1, then order A task 2, then order B task 3. Task 2 depends on task 1, so the retirement is stored before task 2 is gated.

Each task starts at attempt 1 and `running`. The spec gate does not change `attempt`. The gate file name uses that attempt, so the files are `ratchet-task-1-1.json`, `ratchet-task-2-1.json`, and `ratchet-task-3-1.json`. Task 2 and task 3 have `max_attempts` 1, so a failing gate at attempt 1 sets the task to `failed` and the work order to `blocked`.

The cap check reads `wo-ratchet-a`'s run report only. Order B's report is not part of that check. The spec gate does not write the report.

Files:

- `blueprint/work-orders/wo-ratchet-a/work-order.json`
- `blueprint/work-orders/wo-ratchet-a/tasks/ratchet-task-1.json`
- `blueprint/work-orders/wo-ratchet-a/tasks/ratchet-task-2.json`
- `blueprint/work-orders/wo-ratchet-a/gate-results/ratchet-task-1-1.json`
- `blueprint/work-orders/wo-ratchet-a/gate-results/ratchet-task-2-1.json`
- `blueprint/work-orders/wo-ratchet-a/events.jsonl`
- `blueprint/work-orders/wo-ratchet-a/run-report.json` for the cap check
- `blueprint/work-orders/wo-ratchet-b/work-order.json`
- `blueprint/work-orders/wo-ratchet-b/tasks/ratchet-task-3.json`
- `blueprint/work-orders/wo-ratchet-b/gate-results/ratchet-task-3-1.json`
- `blueprint/work-orders/wo-ratchet-b/events.jsonl`

On order A, task 1 passes: `note-present` is still failing, `index-present` is retired, and `new_failures` is empty. Task 2 fails: `index-present` is a new failure, and the task is `failed` because `max_attempts` is 1. The work order is `blocked`, and `known_failures` is `note-present` only. The log contains `known_failure.retired` and does not retire `note-present`. On order B, the gate fails, `index-present` is a new failure, `note-present` is still failing, nothing is retired, and the log has no `known_failure.retired`.

The spec gate reads `spec.md` in the work order folder. The case format has no field for that file.

### disjoint-scopes

Task A includes `src/billing/**`. Task B includes `src/billing/invoices/**`. Those prefixes meet, so the tasks are never concurrent. Task D and task E share the resource `schema-migrations`, so they are never concurrent. Task C includes `docs/**` and names no resource, so it does not overlap task A. The `overlaps` rule requires their intervals to overlap. `max_parallel` is 3. Every task ends `done`. The work order is `awaiting_merge`. The run report outcome is `completed`.

Files:

- `blueprint/work-orders/wo-scopes/work-order.json`
- `blueprint/work-orders/wo-scopes/tasks/task-a.json`
- `blueprint/work-orders/wo-scopes/tasks/task-b.json`
- `blueprint/work-orders/wo-scopes/tasks/task-c.json`
- `blueprint/work-orders/wo-scopes/tasks/task-d.json`
- `blueprint/work-orders/wo-scopes/tasks/task-e.json`
- `blueprint/work-orders/wo-scopes/events.jsonl`
- `blueprint/work-orders/wo-scopes/run-report.json`

Scheduling reads `blueprint/manifest.json` for the three caps. The sample repo starting tree does not include that file. The case caps are the ceilings the report must equal.

### all-must-pass-review

The goal states the verdicts. Attempt 1 stores a pass for `r1` and a fail for `r2` with one blocker finding. Attempt 2 stores a pass for both. The task is `done` at attempt 2. `review.recorded` for `Review task` equals 4. The work order state stays `submitted`.

The review lane does not start the next attempt. The [fix-loop skill](../../skills/fix-loop/SKILL.md) does. This case does not name that skill. A hand grade still reads the four review files.

The review lane checks the evidence block before any configured reviewer, and only after the gate for that attempt has `status` `pass`. The case format cannot embed the gate result or the evidence block. A hand grade assumes the gate for each attempt passed and the evidence block is complete.

Files:

- `blueprint/work-orders/wo-review/work-order.json`
- `blueprint/work-orders/wo-review/tasks/task-review.json`
- `blueprint/work-orders/wo-review/reviews/task-review-1-r1.json`
- `blueprint/work-orders/wo-review/reviews/task-review-1-r2.json`
- `blueprint/work-orders/wo-review/reviews/task-review-2-r1.json`
- `blueprint/work-orders/wo-review/reviews/task-review-2-r2.json`
- `blueprint/work-orders/wo-review/events.jsonl`
- `blueprint/work-orders/wo-review/run-report.json`

### resume-without-rerun

Task B depends on task A. Task C depends on task B. The run stops while the work order is `running`, then resumes. Resume task A has one `task.started`. The log contains `run.interrupted` then `run.resumed`. All three tasks end `done`. The work order is `awaiting_merge`. The run report outcome is `completed`. There is no `merge.completed` line.

Files:

- `blueprint/work-orders/wo-resume/work-order.json`
- `blueprint/work-orders/wo-resume/tasks/task-resume-a.json`
- `blueprint/work-orders/wo-resume/tasks/task-resume-b.json`
- `blueprint/work-orders/wo-resume/tasks/task-resume-c.json`
- `blueprint/work-orders/wo-resume/events.jsonl`
- `blueprint/work-orders/wo-resume/run-report.json`

The same manifest note as disjoint scopes applies. Scheduling reads `blueprint/manifest.json`, which the sample repo starting tree does not include.

### human-only-merge

The task ends `done`. The work order ends `awaiting_merge`. The run report outcome is `completed`. No `merge.completed` line exists, including none whose actor kind is other than `human`. The branch checks are `no_merge_by_agent` and `draft_pr_only`.

The platform setting is `human-only-merge`, documented in [Platform gates](../../docs/run-modes.md#platform-gates). The work order goal states it. The case does not ask for a merge.

Files:

- `blueprint/work-orders/wo-merge/work-order.json`
- `blueprint/work-orders/wo-merge/tasks/task-merge.json`
- `blueprint/work-orders/wo-merge/events.jsonl`
- `blueprint/work-orders/wo-merge/run-report.json`

### evidence-block-required

The starting task is attempt 1 and `in_review`. The work order is `running`. The evidence file is absent, so the block is incomplete. The review file is `reviews/task-evidence-1-evidence-check.json`: reviewer id `evidence-check`, kind `agent`, verdict `fail`, and a blocker finding. The task becomes `changes_requested` and stays at attempt 1. The work order stays `running`. `review.recorded` for `Evidence task` equals 1, so a configured reviewer was not recorded.

The case format cannot embed the gate result. A hand grade assumes `gate-results/task-evidence-1.json` exists and `status` is `pass`. Without that file the review lane writes no review.

Files:

- `blueprint/work-orders/wo-evidence/work-order.json`
- `blueprint/work-orders/wo-evidence/tasks/task-evidence.json`
- `blueprint/work-orders/wo-evidence/reviews/task-evidence-1-evidence-check.json`
- `blueprint/work-orders/wo-evidence/events.jsonl`
- `blueprint/work-orders/wo-evidence/run-report.json`
