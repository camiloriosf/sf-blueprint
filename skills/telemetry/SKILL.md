---
name: Telemetry
description: Record time, tokens, cost, and outcome for each call or step, and total usage into the run report.
---

# Telemetry

## Intent

Record usage for each call or step and total it into the run report.

## Inputs

- Work order at `blueprint/work-orders/<work_order_id>/work-order.json`. Fields are defined in [docs/contracts.md](../../docs/contracts.md#22-workorder). Use `id` to confirm the folder.
- The figures for one agent call or one run step: the time it was recorded, the token count when the call reported one, the cost figures when the call reported them, and the outcome of that call or step. The figures do not include prompt text or reply text.
- The record log at `blueprint/work-orders/<work_order_id>/telemetry.jsonl`, when the file already exists.
- The run report at `blueprint/work-orders/<work_order_id>/run-report.json`, when the file already exists. The shape is [schemas/v0/run-report.schema.json](../../schemas/v0/run-report.schema.json). Use `caps` as stored. Do not replace them.

This skill does not read another skill's task plan. Caps on the run report stay stored when this skill is not used.

## Outputs

- One appended line on `blueprint/work-orders/<work_order_id>/telemetry.jsonl`. One JSON record per line. The shape is [schemas/v0/telemetry-record.schema.json](../../schemas/v0/telemetry-record.schema.json). `schema_version` is `0.1.0`.
- `actuals.tokens` and `actuals.cost` on the run report, when that file already exists. `caps`, `actuals.wall_minutes`, `outcome`, and `stopped_by_cap` stay as stored.

If the log is missing, start it with the first record. This skill does not create `run-report.json`.

## Steps

1. Read the work order. When the file cannot be read, or is not a work order document, stop blocked. Do not invent a work order. Do not invent a record.
2. Append a record only for an agent call or a run step. A human review is not an agent call. When no agent call and no run step occurred, append nothing and do not change the run report.
3. Append one record after the call or step returns. `schema_version` is `0.1.0`. `work_order_id` is the work order id. `time` is an RFC 3339 date-time with a timezone offset, the time the call or step was recorded. `outcome` is `completed`, `failed`, or `blocked`. Set `task_id` when the call or step belongs to a task. Omit `task_id` when it does not.
4. Set `tokens` only when the call reported a token count. The integer is zero or greater. Omit `tokens` when the call did not report one. Do not write 0 in place of a missing count.
5. Set `cost` to the shared cost shape. Set `tokens_in`, `tokens_out`, and `amount` only for the figures the call reported. Omit a figure the call did not report. An empty `cost` object is valid. `amount.currency` is three uppercase letters. Do not convert currencies.
6. Do not store prompt text or reply text. The same exclusion covers secrets and file contents. That covers every field on the record, including `extensions`.
7. Do not append `cost.recorded`, `budget.exceeded`, or any other event. Do not decide that a ceiling was reached. Do not change `caps`.
8. When `run-report.json` exists, total the log into `actuals` and leave the rest of the report as stored. Set `actuals.tokens` to the sum of `tokens` across records that have `tokens`. A record that omits `tokens` adds nothing to that sum, and is not counted as 0. When no record has `tokens`, leave `actuals.tokens` as stored. Set `actuals.cost.amount` to the sum of `cost.amount.amount` for records whose `cost.amount.currency` equals `caps.max_cost.currency`, and leave `actuals.cost.currency` as stored. Amounts in another currency are not converted and do not count. A missing `amount` adds nothing. When no record has an amount in the cap currency, leave `actuals.cost` as stored. Leave `actuals.wall_minutes` as stored. The `time` on a record is a timestamp, not a duration.
9. When `run-report.json` does not exist, do not create it. That document requires `caps`, and this skill does not write caps.
10. Do not move `awaiting_merge` to `merged`. Do not mark a change request ready. Do not push to the default branch.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline.

## Stop conditions

- Stop after the record is appended and, when the run report already exists, its token and cost totals match the log.
- Stop when there was no agent call and no run step. Append nothing.
- Stop blocked when the work order cannot be read or is not a work order document.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- When the work order file exists, set its `state` to `blocked` and set `updated_at`.
- When the work order file does not exist, do not invent a document.
- Write a draft PR comment that states the reason.
- Do not ask a person to act inline.
- Put no prompts, agent replies, secrets, or file contents in the comment or in the record.
