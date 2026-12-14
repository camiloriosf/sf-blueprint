---
name: Evidence capture
description: Record the strongest evidence a change allows and fill the evidence block on the draft PR.
---

# Evidence capture

## Intent

Record the strongest evidence a change allows and fill the evidence block on the draft PR.

## Inputs

- The readiness report at `blueprint/readiness-report.json`, when that file exists. The shape is [schemas/v0/readiness-report.schema.json](../../schemas/v0/readiness-report.schema.json). Ladder names are in [docs/evidence.md](../../docs/evidence.md#ladder).
- The work order at `blueprint/work-orders/<work_order_id>/work-order.json`. Fields are defined in [docs/contracts.md](../../docs/contracts.md#22-workorder).
- The task. When the task is a separate file, read `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`. When the task is embedded, read it from `plan.tasks` on the work order. Task fields are defined in [docs/contracts.md](../../docs/contracts.md#23-task).
- The spec at `blueprint/work-orders/<work_order_id>/spec.md`, when that file exists. The acceptance criteria in that file are the criteria the block lists.
- The gate result for this attempt at `blueprint/work-orders/<work_order_id>/gate-results/<task_id>-<attempt>.json`, when that file exists. The shape is [GateResult](../../docs/contracts.md#25-gateresult).
- `options.evidence` on `blueprint/manifest.json`, when that object is present. Field rules are in [docs/manifest-and-drift.md](../../docs/manifest-and-drift.md#27-optionsevidence).

The work-order folder is defined in [docs/state-layout.md](../../docs/state-layout.md). This skill does not fix readiness gaps. The readiness audit is [skills/evidence-readiness-audit/SKILL.md](../evidence-readiness-audit/SKILL.md). A headless run that produces evidence follows the readiness prerequisite in [docs/run-modes.md](../../docs/run-modes.md#readiness-prerequisite).

## Outputs

- One evidence block per task at `blueprint/work-orders/<work_order_id>/evidence/<task_id>.json`. The shape is [schemas/v0/evidence-block.schema.json](../../schemas/v0/evidence-block.schema.json) and [docs/evidence.md](../../docs/evidence.md). `schema_version` is `0.1.0`.
- Artifact files for that task at `blueprint/work-orders/<work_order_id>/evidence/<task_id>/`. Proof refs point at those files. The block file stays `evidence/<task_id>.json`, beside that directory.
- The `## Evidence` section on the draft PR, derived from the JSON by the rendering rules in [docs/evidence.md](../../docs/evidence.md#rendering). The section is not edited by hand.
- On the blocked path only: the work order `state` and `updated_at`.

A run that follows this skill records per-run caps on time, tokens, and cost in the run report. This skill does not write that report.

## Change types

Apply the table in [docs/evidence.md](../../docs/evidence.md#change-types). Classify the change by the first row that fits.

1. Backend module feeding the UI. The change includes a request, stored data, and a rendered UI. The target is `video`: a short captioned record of the request, the backend log, the stored data, and the rendered UI. The fallback is `traces_logs`.
2. Visible UI change. The change has a visible surface and is not row 1. The target is `screenshots`. The target is `video` when the change is an end-to-end flow. The fallback is `screenshots`.
3. API. The change is a request and response surface and has no rendered UI. The target is `traces_logs`: recorded requests and responses. The fallback is `test_output`.
4. Command-line tool. The target is `video`: a terminal recording. The fallback is `test_output`.
5. Data change. Stored data changes and the rows above do not fit. The target is `test_output`: a before and after diff of the stored data. The fallback is `text`.
6. Other. The target is `test_output`. The fallback is `text`. `why_not_higher` says why.

A backend module that feeds a rendered UI is also a visible change. When the captioned record is not produced and still pictures of that UI were kept, the level is `screenshots`, and `why_not_higher` says the captioned record was not produced. Use `traces_logs` when neither the captioned record nor still pictures were kept. `visual` is present only when the level is `video` or `screenshots`.

When `options.evidence.video_for_end_to_end` is false, a visible UI change that is an end-to-end flow keeps the target `screenshots`. A row whose own target is already `video` stays at `video`. When the flag is true, an end-to-end flow uses target `video`. When `minimum_level` is present, do not stop below that level if it was reachable. When it was not reachable, stop at the highest reachable level and say so in `why_not_higher`. When `options.evidence` is absent, the change-type table is the only target.

## Ceiling

The ladder, highest first, is `video`, `screenshots`, `traces_logs`, `test_output`, `text`.

When the report is missing, is not a readiness report, any check `result` is not `pass`, or any evidence type has `blocking_gap`, do not treat `video`, `screenshots`, or `traces_logs` as reachable. `test_output` is reachable when the change already has check output that is kept. `text` is always reachable.

When the report passes, every check `result` is `pass` and no evidence type has `blocking_gap`. A level is then reachable when the evidence type with that same `type` has `highest_level_reachable` at that level or higher.

Start at the target and walk down through the fallback to `text`. Record the highest reachable level whose artifact was kept. Do not claim a level whose artifact was dropped.

## What the block contains

`schema_version` is `0.1.0`. `work_order_id` and `task_id` are copied from the task.

`summary` says what changed and why, in plain words.

`criteria` lists every acceptance criterion in the spec. `result` is `pass`, `fail`, or `not_verified`. A `pass` criterion has at least one proof ref. A criterion with no kept proof is `not_verified` and its `proof` is empty. When the spec is missing or lists no criteria, `criteria` is empty and `not_verified` says so.

`visual` is present only for a visible change whose kept artifacts support `video` or `screenshots`. `before` and `after` are the still-picture refs and may be empty. `clip` is the moving-record ref. Omit `clip` when there is none. Omit `visual` when the level is `traces_logs`, `test_output`, or `text`.

`tests.passed`, `tests.failed`, `tests.new_failures`, and `tests.known_failures_still_failing` are copied from the gate result when that file exists. When it does not, `passed` and `failed` are `0`, both id lists are empty, and `not_verified` says the gate result was missing.

`risks` and `not_verified` are arrays of plain words. Either may be empty. Omit `evals` when there is no eval ref. Omit `extensions`.

`ladder.level` is the level reached. `ladder.why_not_higher` is non-empty at every level. At `video` it states that the ladder has no higher level. Below `video` it states why capture stopped. `ladder.readiness_fix` is the report's `fix_pr` when the level is below the target and `fix_pr` is present. Omit `readiness_fix` when the target was reached or the report has no `fix_pr`.

Before writing, keep the block inside the schema rules. Every required field is present. An unknown key is not written. A `pass` criterion has at least one proof. `visual` is present only with `ladder.level` of `video` or `screenshots`. A ref is non-empty and contains no backslash. An id matches the shared id pattern. `schema_version` is `0.1.0`. Do not write a block that fails those rules.

Mock data only. A proof, a visual ref, a clip, an eval ref, or a readiness fix ref that would show a secret or real user data is not written. The same rule is in [docs/evidence.md](../../docs/evidence.md#mock-data-and-secrets).

## Steps

1. Read the inputs. When the work order or the task cannot be read, or is not that document, stop blocked. Do not invent a work order, a task, or a block.
2. Classify the change with the change-type list. Take the target and the fallback from that row, then apply `options.evidence` when that object is present.
3. Read the ceiling from the readiness report. Do not change the report. Do not open a readiness draft. Do not fix a readiness gap.
4. Record the target artifact when the ceiling allows it. Otherwise record the fallback, then walk down until an artifact is kept or the level is `text`. A visible change that kept still pictures does not go below `screenshots`. An end-to-end flow that kept a moving record stops at `video`.
5. Before saving, check recordings, logs, and every other artifact for a secret or real user data. Drop any artifact that shows either. Do not save it and do not cite it. When the dropped artifact was required for this level, walk down and keep the next level that still has an artifact.
6. Write the kept artifact files under `blueprint/work-orders/<work_order_id>/evidence/<task_id>/`.
7. Fill one evidence block for this task, as the block section describes. Write the file only when the schema rules above hold. A later capture for the same task replaces that file.
8. Derive the `## Evidence` section from the JSON and place it on the draft PR. When the draft already has a section derived from this task, replace that section from the JSON. Do not edit the section by hand. When the work order has more than one task, write one block per task and one derived section per block.
9. Put no prompts, agent replies, secrets, or real user data in the block, the artifacts, the section, or a comment.
10. Do not merge. Do not mark a change request ready. Do not push to the default branch. A human merges.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline. The run is headless.

## Stop conditions

- Stop after the block is written and the derived section is on the draft PR.
- Stop blocked when the work order or the task cannot be read, or is not that document.
- Stop blocked when no block can be written that passes the schema rules above.
- A level below the target is not a blocked stop. That path still writes the block, with `why_not_higher` and with `readiness_fix` when a fix ref exists.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- When the work order file exists, set its `state` to `blocked` and set `updated_at` to an RFC 3339 date-time with a timezone offset.
- When the work order file does not exist, do not invent a document.
- Write no evidence block on this path.
- Write a draft PR comment that states the reason.
- Do not ask a person to act inline.
- Put no prompts, agent replies, secrets, or file contents in the comment.
