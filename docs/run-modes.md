# Run modes

One pack runs locally and headless in the cloud. Both modes follow the same resolved skill files. A cloud run does not carry a second copy of the pack.

Hard gates are platform settings. This document says what the platform is set to do.

## Local and cloud

### Local

A developer's agent reads the skill folders and works interactively. The agent maps each skill's intent onto its own tools.

Resolution follows the [lookup order](skill-format.md#lookup-order):

1. `blueprint/skills/<skill_id>/` in the code repo. That folder is a local override or a local addition.
2. `teams/<team_id>/skills/<skill_id>/`.
3. `skills/<skill_id>/` in the org base.

The folder that wins is the skill the agent follows.

### Cloud

An agent runs that same resolved set headless, in a container. There is no person at the keyboard. The run reads and writes the same repo paths a local run uses.

Work committed on the work branch is how a run moves between local and cloud. The next run, in either mode, resumes from those files.

## Rules

Four rules. They hold in both modes.

### No person assumed

No step assumes a person is present. A step that would need a person becomes a draft PR, a PR comment, or a blocked status with a reason.

An agent opens a draft PR. A human merges. No step merges, marks a change request ready, or pushes to the default branch.

### State in repo files

All work-order state lives in repo files under `blueprint/work-orders/<work_order_id>/`, committed on the work branch. The file set is [docs/state-layout.md](state-layout.md).

A readiness audit is once per repo. Its report is `blueprint/readiness-report.json`. It is not a work-order file. The skill is [skills/evidence-readiness-audit/SKILL.md](../skills/evidence-readiness-audit/SKILL.md).

### Secrets

Secrets come from the environment or a secret store. Skills, state files, and evidence hold mock data only. See [Mock data and secrets](evidence.md#mock-data-and-secrets).

### Caps

Every cloud run has a cap on time, a cap on tokens, and a cap on cost.

A work-order run that starts reports those caps in `blueprint/work-orders/<work_order_id>/run-report.json`. The shape is [schemas/v0/run-report.schema.json](../schemas/v0/run-report.schema.json). `schema_version` is `0.1.0`.

| Field | Meaning |
| --- | --- |
| `caps.max_wall_minutes` | Ceiling on elapsed minutes. |
| `caps.max_tokens` | Ceiling on tokens. |
| `caps.max_cost` | Ceiling on spend. `amount` and `currency`. |

The three values are copied from `options.policies.budget` on `blueprint/manifest.json`. Field rules are in [manifest budget](manifest-and-drift.md#25-optionspoliciesbudget) and in [skills/scheduling/SKILL.md](../skills/scheduling/SKILL.md). The same file records `actuals` and `outcome`. When a ceiling ends the run, `outcome` is `stopped_by_cap` and `stopped_by_cap` names which ceiling.

When any of the three caps is missing, the scheduling skill does not start the run and does not write `run-report.json`.

The readiness audit skill requires caps and does not write `run-report.json`. A work-order cloud run that starts does.

## Triggers

Three triggers. Each one is generic. The platform starts the run.

A trigger run follows the rules above. It opens a draft PR when the skill calls for one. When it cannot open a draft, it writes a blocked status with a reason, and a PR comment when a change request already exists.

### Issue or label

A run starts when an issue is opened or a label is applied.

It reads:

- The issue text and its labels.
- The resolved skill folders, by the [lookup order](skill-format.md#lookup-order).
- `blueprint/manifest.json`, when the run schedules work.
- `blueprint/work-orders/<work_order_id>/`, when a work order for that issue is already stored.
- `blueprint/readiness-report.json`, when the run will produce evidence in the cloud.

It writes:

- The work-order files on the work branch. The set is [docs/state-layout.md](state-layout.md).
- One draft PR for that work.
- A blocked status with a reason, when a draft cannot be opened.

### PR event

A run starts when a change request is opened or updated.

It reads:

- The change request and the files on its branch.
- The work-order folder on that branch, including tasks, gate results, reviews, evidence, the event log, and `run-report.json` when that file is already there.
- The resolved skill folders.

It writes:

- Updates to those state files for the skill that ran.
- A PR comment when the run records a reason.
- A blocked status with a reason, when the run cannot continue.

The change request stays a draft. A human merges.

### Schedule

A run starts at a set time. No person starts it.

It reads:

- The repo files the schedule names.
- For a readiness run, the repo and `blueprint/readiness-report.json` when that file exists.
- For a work-order run, the work-order folder and the budget on `blueprint/manifest.json`.

It writes:

- The outputs of the skill that ran. A readiness run writes `blueprint/readiness-report.json` and at most one draft PR. A work-order run that starts writes the state folder, including `run-report.json`.
- A blocked status with a reason, when a draft cannot be opened.

## Platform gates

`skill.json` lists platform gate ids in `relies_on_gates`. The ids are kebab-case and unique. The skill schema does not fix an enum. The ids are defined here.

The table has these four ids. For each: what the platform is set to do, and which skills list that id. Skills that list no gates are omitted. [skills/_template/skill.json](../skills/_template/skill.json) is a blank copy, not a pack skill, and its list is empty.

| Gate id | What the platform is set to do | Skills that list this id |
| --- | --- | --- |
| `required-checks` | Keep the change a draft until every check the repository marks required has passed. An agent cannot turn a required check off. In a shared repo, a check that any applying layer marks required stays required. | None. |
| `evidence-block-present` | Keep the change a draft until the PR body has the Evidence section and the task evidence JSON validates against the evidence-block schema. See [Required check](evidence.md#required-check). The review lane still checks the block. | [`evidence-capture`](../skills/evidence-capture/skill.json), [`review-lane`](../skills/review-lane/skill.json) |
| `human-only-merge` | Allow a merge only from a human actor. The recorded merge sets `actor.kind` to `human`. An agent may open a draft PR and may write a PR comment. The setting stops an agent merge, a ready mark, and a push to the default branch. | [`evidence-capture`](../skills/evidence-capture/skill.json), [`evidence-readiness-audit`](../skills/evidence-readiness-audit/skill.json), [`fix-loop`](../skills/fix-loop/skill.json), [`review-lane`](../skills/review-lane/skill.json), [`scheduling`](../skills/scheduling/skill.json), [`update`](../skills/update/skill.json), [`work-orders`](../skills/work-orders/skill.json) |
| `egress-allowlist` | Allow a run to reach only destinations on an allowlist, and refuse every other destination. In a shared repo a destination stays allowed only when every layer that sets a list allows it. | None. |

In a shared repo the strictest setting wins. A gate that any applying team requires is required. The same rule covers a disagreement between the team layer and the org base. See [Several teams](routing.md#several-teams) and [Conflicts](skill-format.md#conflicts).

For `egress-allowlist`, the strictest setting is the smallest list: the intersection of the lists that apply. For `required-checks`, the strictest setting is the union of the checks any applying layer marks required.

## Readiness prerequisite

A cloud run that produces evidence requires a passing readiness audit first.

The skill is [skills/evidence-readiness-audit/SKILL.md](../skills/evidence-readiness-audit/SKILL.md). The report is `blueprint/readiness-report.json`, validated by [schemas/v0/readiness-report.schema.json](../schemas/v0/readiness-report.schema.json). The ladder names match [docs/evidence.md](evidence.md#ladder).

The audit passes when every check has `result` `pass` and no evidence type has `blocking_gap`. That is the path in the skill where the run opens no draft.

When the report is missing, any check is `partial` or `fail`, or any evidence type has `blocking_gap`, a cloud evidence run does not treat evidence as reachable. The audit skill writes the report. When a gap remains and a draft can be opened, it opens one draft PR. When a draft cannot be opened, it sets `blocked.reason`.

A later audit replaces the report. It does not append a second file.
