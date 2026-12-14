---
name: Ablation replay
description: Replay past merged work orders with guidance skills removed and recommend keep, trim, or remove for each skill and model.
---

# Ablation replay

## Intent

Replay past merged work orders with guidance skills removed and recommend keep, trim, or remove for each skill and model.

The recommendation is evidence. This skill does not apply it, does not edit a skill folder, and does not open a draft PR that retires or trims a skill. A team decides. A later skill may open that draft. A human merges.

## Inputs

- The protocol [evals/ablation.md](../../evals/ablation.md). That file states the replay set, the withheld checks, the guidance-skill rule, the variants, the runs, the metrics, the caps, the triggers, and the report. This skill does not restate a second guidance-skill rule.
- Merged work orders at `blueprint/work-orders/<work_order_id>/work-order.json`, and their tasks, reviews, evidence blocks, and run reports. Shapes are in [docs/contracts.md](../../docs/contracts.md).
- The readiness report at `blueprint/readiness-report.json`, when that file exists. The shape is [schemas/v0/readiness-report.schema.json](../../schemas/v0/readiness-report.schema.json). A cloud replay needs a passing report, as [Readiness prerequisite](../../docs/run-modes.md#readiness-prerequisite) describes.
- Resolved skill folders. Resolution follows the [lookup order](../../docs/skill-format.md#lookup-order). Each `skill.json` supplies `id`, `required`, and `relies_on_gates`.
- The platform gate table in [docs/run-modes.md](../../docs/run-modes.md#platform-gates).
- The models, the replay ceilings, and the optional replay size the trigger names. A model is an opaque label. This skill does not interpret it.

## Outputs

- `evals/reports/ablation-<date>.json`. `<date>` is the UTC calendar date of `generated_at`, `YYYY-MM-DD`. The shape is [schemas/v0/ablation-report.schema.json](../../schemas/v0/ablation-report.schema.json). `schema_version` is `0.1.0`.
- A later replay on the same UTC date replaces that file. It does not append a second report.
- No change to a skill folder. No draft PR whose purpose is to apply keep, trim, or remove.

A replayed work-order run that starts records its own caps in that work order's `run-report.json`. This skill does not write that file. The scheduling skill does, after a run that started.

## Steps

1. Read the protocol and apply it. The outcomes below name the stops. The protocol names the counts, the paths, and the comparison.
2. When the trigger names no replay ceiling for time, tokens, or cost, stop. Write no report.
3. When `blueprint/readiness-report.json` is missing, any check is not `pass`, or any evidence type has `blocking_gap`, stop. Write no report. Do not replay.
4. Choose the replay set from merged work orders. The default size is 10 and the maximum is 20. When fewer than 10 exist, replay all of them and set `low_confidence` to true.
5. Reset each replay to that work order's starting revision, `repo.base_revision`. Hold the acceptance criteria and the tests that shipped outside the working copy the replayed agent can read. The grader applies them only after that agent has stopped.
6. Build the variants the protocol allows: the full pack, one variant for each guidance skill removed alone, and a minimal baseline with every optional skill removed. Keep every platform gate on. Do not remove a skill the protocol refuses.
7. Run each variant at least 3 times for each model, on the sandboxed stack, with mock data only. Record mean and spread. A cap on one run, or on the whole replay, stops further runs.
8. Write the report. One row per completed skill and model, with `keep`, `trim`, or `remove`, and with `pass_rate_spread`. Leave `skills` empty when no row is complete, and set `low_confidence` to true. Set `stopped_by_cap` when a ceiling stopped the replay.
9. Do not edit a skill. Do not open a draft PR that applies a recommendation. Do not merge. Do not mark a change request ready. Do not push to the default branch.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline.

## Stop conditions

- Stop after the report is written.
- Stop when a replay ceiling is missing or the readiness report is not a pass. Write no report on that path.
- Stop when a run ceiling or a replay ceiling is hit. Write the report for the rows that finished, set `low_confidence` to true, and set `stopped_by_cap`.
- Stop when a requested removal is a skill the protocol refuses. Do not build that variant. The rest of the replay continues.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- When no report is written, do not invent rows.
- When a report is written after a cap stop, the blocked fact is `stopped_by_cap` on that report, and `low_confidence` is true.
- When a change request already exists, write a draft PR comment that states the reason: the missing ceiling, the readiness gap, the refused skill id, or the ceiling that stopped the replay.
- When no change request exists, the report is the record of a cap stop. A missing report plus a missing change request leaves no second file.
- Do not ask a person to act inline.
- Put no prompts, agent replies, secrets, or file contents in the report or the comment.
