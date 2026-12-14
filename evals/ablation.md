# Skill ablation replay

Replay past merged work orders with skills removed. The report recommends keep, trim, or remove for each skill and each model. The skill is [skills/ablation-replay/SKILL.md](../skills/ablation-replay/SKILL.md). The report shape is [schemas/v0/ablation-report.schema.json](../schemas/v0/ablation-report.schema.json).

The recommendation is evidence for a team. This protocol does not apply it, does not edit a skill folder, and does not open a draft PR that retires or trims a skill. A later skill may open that draft. A human merges. No step merges, marks a change request ready, or pushes to the default branch.

Contracts version 0.1.0. A report carries `schema_version` `0.1.0`.

## 1. Replay set

One report is one team. `team` is the opaque team id the trigger names. A work order has no team field. The pool is the merged work orders in the repo that trigger names: `state` is `merged`.

The set is refreshed each quarter. A quarter is the UTC calendar quarter that contains `generated_at`: January through March, April through June, July through September, or October through December. Do not reuse a set chosen in an earlier quarter. Choose again at the start of the replay.

Sort the pool by `updated_at`, newest first. When `updated_at` ties, the lower `id` comes first. Take 10. That is the default. Take a larger count only when the trigger names an integer from 11 to 20. Never take more than 20.

When the pool is smaller than the count, run every merged work order in the pool. `replay_size` is the count actually replayed. When that count is below 10, set `low_confidence` to true. A count from 10 to 20 may still set `low_confidence` to true for a short variant or a cap stop, as [section 8](#8-caps) describes.

A pool of zero writes a report with `replay_size` 0, `low_confidence` true, and `skills` empty. It does not invent rows.

## 2. Starting revision

Each replay starts from that work order's starting revision. The field is `repo.base_revision` on the work order. The work-order schema calls it an opaque starting revision.

The conductor builds a fresh working copy at that revision for every run. It does not continue from the merged tree. It does not keep files a previous variant wrote.

## 3. Withheld tests

The grader grades against the work order's acceptance criteria and the tests that shipped with the merged work. Both are withheld from the replayed agent.

The conductor keeps them where that agent cannot read them:

1. Read the merged work order, its task acceptance text, and the merged revision, only to build the grader store.
2. Copy into the grader store the acceptance criteria and the tests that shipped. The tests that shipped are the files the merged revision added or changed, relative to `repo.base_revision`, that the acceptance criteria cite as checks.
3. The grader store is not inside the working copy. It is not committed on the work branch. It is not on any path the replayed agent is given to read. It is not copied into `blueprint/work-orders/` in that working copy.
4. Build the working copy from the starting revision only. Do not copy the grader store into it. Do not write the acceptance criteria into the goal, the task instructions, the work order, or any other file in that tree. When the stored goal is itself the acceptance text, replace that goal in the working copy with the sentence `Checks for this replay are withheld.` Keep the original goal only in the grader store.
5. The replayed agent runs only in that working copy. It stops before the grader runs.
6. After the agent has stopped, the grader reads the grader store and the working copy and grades. The grader does not write the withheld files back into the working copy. The agent does not receive them.

A pass for the pass rate is a work order whose withheld acceptance criteria and withheld tests all pass under that grade. The conductor does not treat a check the agent could read as a substitute for a withheld test.

## 4. Guidance skills

This section is the only statement of the rule. The skill follows it and does not restate a second rule.

Resolve the skill set for the team by the [lookup order](../docs/skill-format.md#lookup-order). Read each resolved `skill.json`.

A skill is named by a gate when its id appears in the platform gate table in [docs/run-modes.md](../docs/run-modes.md#platform-gates), in the column of skills that list that gate. The four gate ids are platform settings, not skill folders.

A guidance skill is a skill in that resolved set when either of these is true:

- `required` is false.
- `required` is true, and the skill is not named by a gate.

The conductor refuses to remove a skill named by a gate. The refusal covers the one-at-a-time variants and the minimal baseline. The conductor also refuses to remove a gate id. Removing a skill does not turn a gate off. Every variant leaves every platform gate on.

The conductor refuses to remove any skill whose `required` is true from the minimal baseline. A required guidance skill may still be removed in its own one-at-a-time variant.

When a trigger asks for a removal the refusal covers, the conductor does not build that variant. When a change request already exists, it writes a draft PR comment that names the skill id and the refusal. The replay continues. That skill's rows use the full-pack runs, and the recommendation is keep.

`relies_on_gates` on `skill.json` is not a second list. A skill is named by a gate only when the platform gate table lists its id. On this tree, `evidence-capture` and `update` list gate ids and are absent from that table. The table is the rule, not that pair. Both are required and are not named by a gate, so each is a guidance skill. Each may be removed in its own one-at-a-time variant. Both stay in the minimal baseline because `required` is true.

## 5. Variants

Three kinds. Only guidance skills are removed, and only when [section 4](#4-guidance-skills) allows it.

| Variant | What is removed |
| --- | --- |
| Full pack | Nothing. The resolved set stays. |
| One guidance skill | That one guidance skill, when the refusal allows it. Every other resolved skill stays. |
| Minimal baseline | Every skill with `required` false, except a skill named by a gate. Every required skill stays. |

The full pack runs first. The one-at-a-time variants run next, one skill at a time. The minimal baseline runs last.

The minimal baseline is a control. It checks that the refusal held: a required skill and a skill named by a gate are still in the set that ran. It does not add a row. The report schema has no per-variant block. A one-at-a-time row is the record for that skill. The minimal baseline changes the report only when it cannot finish: `low_confidence` and, when a ceiling stopped it, `stopped_by_cap`.

## 6. Runs, mean, and spread

For each variant and each model, run at least 3 times. Each run uses a fresh working copy at the starting revision, the same withheld store, and mock data only.

A figure for a row is the arithmetic mean of the per-run figures, unless this section names another rule.

`pass_rate_spread` is the highest per-run pass rate minus the lowest per-run pass rate for the runs that row uses. When every run has the same pass rate, the spread is 0.

A variant that finished fewer than 3 runs does not supply a row. Set `low_confidence` to true. Do not invent the missing runs.

Rows:

- A guidance skill that was removed alone uses that one-at-a-time variant's runs. The comparison baseline is the full pack for the same model. The full pack must also have finished at least 3 runs. When it has not, write no rows, and set `low_confidence` to true.
- A skill the conductor did not remove uses the full-pack runs. The recommendation is keep.

One row per skill id and model. `model` equals one entry in `models`.

## 7. Metrics

Each run records caps and actuals in that work order's `run-report.json` when the run started. The shape is [schemas/v0/run-report.schema.json](../schemas/v0/run-report.schema.json).

| Report field | How it is computed |
| --- | --- |
| `pass_rate_mean` | For one run, the number of work orders the grader passed, divided by `replay_size`. The row stores the mean of those rates. A rate is from 0 to 1. |
| `pass_rate_spread` | Highest per-run pass rate minus the lowest, as [section 6](#6-runs-mean-and-spread) defines. |
| `cost_mean` | Mean of `actuals.cost.amount` for runs whose `actuals.cost.currency` equals the full-pack runs' currency. `currency` is that code. Amounts in another currency are not converted and do not count. When no run shares a currency, that variant does not supply a row, and `low_confidence` is true. |
| `time_mean` | Mean of `actuals.wall_minutes`. |
| `attempts_mean` | For one run, the mean of `attempt` on tasks with `attempt` greater than or equal to 1. A run with no such task contributes 0. The row stores the mean of those run figures. |
| `evidence_level_mean` | An opaque string. Choose the ladder level that occurs most often as `ladder.level` on evidence blocks written in the runs the row uses. Ladder names are in [docs/evidence.md](../docs/evidence.md#ladder). A tie uses the lower level, further from `video`. When no evidence block was written, the string is `none`. The schema does not interpret the string. |
| `later_defects_mean` | For one run, the count of review findings whose `severity` is `blocker` or `major`. The row stores the mean of those counts. |

## 8. Caps

The trigger names three replay ceilings: `max_wall_minutes`, `max_tokens`, and `max_cost`. When any ceiling is missing, the replay does not start and the report is not written.

Each replayed run has its own ceilings. They are that work order's `policies.budget`, copied into `run-report.json` when the run starts. When that budget is missing, the run does not start. A run that does not start does not count toward the 3 runs.

The conductor adds each finished run's actuals toward the replay ceilings. Hitting a run ceiling stops that run. The run report's `outcome` is `stopped_by_cap` and `stopped_by_cap` names the ceiling. Hitting a replay ceiling stops the replay. Either stop ends further runs.

Write the report for the rows that already have 3 runs. Set `low_confidence` to true. Set `stopped_by_cap.scope` to `run` or `replay`, and `stopped_by_cap.ceiling` to the ceiling that stopped the work. When a change request already exists, write a draft PR comment that names that scope and that ceiling.

A cap stop does not merge and does not mark a change request ready.

## 9. Sandbox

Runs use the sandboxed stack and mock data only. Secrets stay in the environment or a secret store. The report, the grader store, and the working copy hold no secrets and no real customer data.

A replay does not start unless the readiness report is a pass: the file `blueprint/readiness-report.json` exists, every check has `result` `pass`, and no evidence type has `blocking_gap`. That is the passing path in [Readiness prerequisite](../docs/run-modes.md#readiness-prerequisite). Otherwise write no report.

## 10. Triggers

Two triggers start a replay. The platform starts the run. No person is at the keyboard.

| Trigger | What the replay covers |
| --- | --- |
| A new model | The trigger names the new opaque model label. `models` includes that label. It includes another label only when the trigger names that label too. |
| A team edit to a skill | A change to a resolved skill folder for that team. `models` is the list the trigger names. At least one label. |

The quarterly refresh is not a third trigger. [Section 1](#1-replay-set) chooses the set again when a replay runs in a new quarter.

## 11. Report

Write `evals/reports/ablation-<date>.json`. `<date>` is the UTC calendar date of `generated_at`, written `YYYY-MM-DD`. A later replay on the same UTC date replaces that file.

`generated_at` is an RFC 3339 date-time with a timezone offset. `models` has at least one label. `skills` has one row for each skill and model [section 6](#6-runs-mean-and-spread) completed, and is empty when none completed.

### Recommendation

Compare a one-at-a-time removal with the full pack for the same model. `F` is the full-pack `pass_rate_mean`. `R` and `S` are the removal row's `pass_rate_mean` and `pass_rate_spread`. `Df` and `Dr` are the full-pack and removal `later_defects_mean`. `Ef` and `Er` are the evidence strings, compared by Unicode code point with no case folding. Cost amounts are compared only when the currencies are equal.

Apply the first matching line:

1. The skill was not removed. Recommendation: keep. Metrics are the full-pack figures.
2. `R + S < F`, or `Dr > Df`. Recommendation: keep. Metrics are the removal figures.
3. `required` is false, `R + S >= F`, `Dr <= Df`, `Er` equals `Ef`, the removal `cost_mean.amount` is less than or equal to the full-pack amount in the same currency, the removal `time_mean` is less than or equal to the full-pack `time_mean`, and the removal `attempts_mean` is less than or equal to the full-pack `attempts_mean`. Recommendation: remove.
4. Every other removal. Recommendation: trim.

A required skill never receives remove. Line 3 requires `required` false. Line 4 is trim when line 3 does not hold, including when the evidence strings differ or the currencies differ.

The minimal baseline does not change this choice. It remains the control in [section 5](#5-variants).

## 12. What this protocol does not do

It does not edit a skill, retire a skill, or trim a skill. It does not open the draft that would do so. It does not turn a platform gate off. It does not place withheld tests or withheld acceptance criteria in the replayed agent's working copy. It does not merge, mark a change request ready, or push to the default branch.
