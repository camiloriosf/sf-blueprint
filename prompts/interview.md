# Setup interview

Questions asked before the skill pack is installed and tailored. Answers that belong on the manifest are stored on the `options` object defined in [schemas/v0/manifest.schema.json](../schemas/v0/manifest.schema.json) and described in [Manifest and drift, section 2.2](../docs/manifest-and-drift.md#22-options). Path owners are the exception: they are stored on `owners` in the pointer file, not on the manifest. Contracts version `0.1.0`.

`options` has a fixed shape. Every property inside it is optional, so a partial set of answers still validates. An empty object is valid. String values are opaque team labels. The schema does not interpret them.

Ask the thirteen questions below, in the order in [Rules](#rules). Then follow [Summary and confirmation](#summary-and-confirmation).

## Rules

1. Ask at most these thirteen questions, in this order: I1, I2, I5, I6, I7, I9, I10, I11, I12, I13, I14, I15, I16. Do not add a question. Do not reuse I3, I4, or I8.
2. Skip a question when the repository already answers it. Say what was detected: the value, and where it was read. Keep that value in the summary. A skipped question is not replaced by a new one. If the detected value is not an allowed answer for that field, ask the question. A detected value is an answer. It is not the headless default.
3. When a person answers, use that answer. When a person leaves a question unanswered, use the default stated on that question. When no person answers at all, do not wait, and use those same defaults.
4. A question that says it ends blocked has no safe default for that case. Do not invent a value. End the interview blocked. Write a blocked status with the reason that question names. When a change request already exists, write a draft PR comment with that reason. Do not ask a person to act inline. Do not merge. Do not mark a change request ready. Do not push to the default branch.
5. While the interview is blocked, do not store `options` and do not write the pointer file. Detected values stay where they were read.
6. When no question is blocked and no person has supplied or changed an answer, store the defaults. Do not wait for a confirmation no person can give.
7. When a person has supplied or changed an answer and no question is blocked, summarize every field. Store the answers only after one explicit confirmation of that whole summary. If the person changes an answer, update the summary and ask for confirmation again.

When no person answers, resolve the defaults together. I11 uses the run modes from I15, including the I15 default, even though I15 is later in the ask order.

## Questions

Each question is one block. The manifest field is the exact path on the manifest, except I14, which names the pointer field.

### I1

| | |
| --- | --- |
| Id | I1 |
| Question | Which harness label should this install record? |
| Why it matters | The label is stored and is not interpreted. Practice [P07](../playbook/P07-swappable-harness-adapter.md) keeps the harness port stable so an adapter can be swapped. |
| Allowed answers | One non-empty string. Any opaque team label. |
| Default when no person answers | `team-default` |
| Manifest field | `options.harness` |

### I2

| | |
| --- | --- |
| Id | I2 |
| Question | Which model labels should the builder and the reviewers use? |
| Why it matters | The labels are opaque and are not interpreted. [P04](../playbook/P04-every-reviewer-must-pass.md) asks for at least one reviewer on a different model from the others. The review lane reads `model_ref` on each work-order reviewer and does not reject a missing label. This question records the team's labels. The reviewer count is I10 (`options.policies.reviewers`), which is an integer. This question does not set that count. |
| Allowed answers | `options.models.builder`: one non-empty string, or omit it. `options.models.reviewers`: a list of non-empty strings, or omit it. Labels may match. When the list has two or more entries, encourage at least one label to differ from the others. Encourage at least one reviewer label to differ from the builder label. The schema does not require the list length to equal `options.policies.reviewers`. |
| Default when no person answers | `options.models.builder`: `team-default`. `options.models.reviewers`: [`team-default`]. The list has one label. The I10 default reviewer count stays 2. The schema does not require the list length to equal that count. |
| Manifest field | `options.models.builder`, `options.models.reviewers` |

### I5

| | |
| --- | --- |
| Id | I5 |
| Question | Which repository host should this install record? |
| Why it matters | The label tells the install where review and merge traffic goes. It is an opaque string. The schema does not treat any particular word as a special value. |
| Allowed answers | One non-empty string. A host label, or `local only` when the install does not use a repository host. |
| Default when no person answers | `local only` |
| Manifest field | `options.repo_host` |

### I6

| | |
| --- | --- |
| Id | I6 |
| Question | Which tracker should this install record? |
| Why it matters | Work orders can name a tracker as their source. The label is opaque. The schema does not treat any particular word as a special value. |
| Allowed answers | One non-empty string. A tracker label, or `none`. |
| Default when no person answers | `none` |
| Manifest field | `options.tracker` |

### I7

| | |
| --- | --- |
| Id | I7 |
| Question | Which continuous integration should this install record? |
| Why it matters | The label records where the team's checks run. It is opaque. The schema does not treat any particular word as a special value. |
| Allowed answers | One non-empty string. A continuous-integration label, or `local only`. |
| Default when no person answers | `local only` |
| Manifest field | `options.ci` |

### I9

| | |
| --- | --- |
| Id | I9 |
| Question | Which optional skills should this install include? |
| Why it matters | Required skills are fixed. They are always part of the resolved set. Optional skills are included only when chosen here. The index is [skills/README.md](../skills/README.md). This question does not write `version`, `layer`, `paths`, or `overrides`. The install writes each `skills` entry, as [section 6](../docs/manifest-and-drift.md#6-how-the-pieces-are-used) describes. There is no `options` property for the chosen ids. The confirmed summary is the list the install copies into `skills`. |
| Allowed answers | Required, always included, not a choice, in index order: `router`, `spec-writing`, `spec-gate`, `work-orders`, `scheduling`, `review-lane`, `fix-loop`, `evidence-readiness-audit`, `evidence-capture`, `update`. Optional, each included or left out, in index order: `planner`, `telemetry`, `ablation-replay`. `ui-static-page` is planned and has no skill folder, so it is not an allowed answer. Store each chosen id once. No other id is an allowed answer. |
| Default when no person answers | The ten required ids only. Every optional skill is left out. |
| Manifest field | `skills` |

The manifest field is `skills` on the document, not under `options`. Each stored entry still needs `id`, `version`, `layer`, `required`, and `paths`. The interview does not invent those. Required ids are recorded with `required` true. Each chosen optional id is recorded with `required` false. Until the install writes the array, do not write a partial entry.

### I10

| | |
| --- | --- |
| Id | I10 |
| Question | What limits should this install record for parallel work, reviewers, review mode, and attempts? |
| Why it matters | Scheduling runs at most `policies.max_parallel` tasks at the same time on a work order, and it does not start an attempt past the task's `max_attempts`. The fix-loop skill also caps attempts at 5. A later attempt has to clear both ceilings, so the lower one wins. The only v0 review mode is `all_must_pass`: every configured reviewer must pass. On the manifest, `options.policies.reviewers` is that count. It is an integer. Reviewer labels are I2. Work-order reviewer records live on the work order, not in this field. |
| Allowed answers | `options.policies.max_parallel`: integer, minimum 1. `options.policies.reviewers`: integer, minimum 1. `options.policies.review_mode`: `all_must_pass` only. State the mode; do not offer another mode. `options.policies.max_attempts`: integer, minimum 1. |
| Default when no person answers | `options.policies.max_parallel` 2. `options.policies.reviewers` 2. `options.policies.review_mode` `all_must_pass`. `options.policies.max_attempts` 3. |
| Manifest field | `options.policies.max_parallel`, `options.policies.reviewers`, `options.policies.review_mode`, `options.policies.max_attempts` |

### I11

| | |
| --- | --- |
| Id | I11 |
| Question | What per-run ceilings should apply for cost, tokens, and wall time? |
| Why it matters | `options.policies.budget` is the per-run cap. A cloud run copies `max_cost`, `max_tokens`, and `max_wall_minutes` into the run report. When any of the three is missing, a cloud run does not start. Field rules are in [manifest budget](../docs/manifest-and-drift.md#25-optionspoliciesbudget) and [Caps](../docs/run-modes.md#caps). The manifest has no warn-only switch. |
| Allowed answers | When `cloud` is not among the run modes: omit `options.policies.budget`, or set any subset of the properties below. When `cloud` is among the run modes: all three properties are required. `max_cost` is a money object: `amount` as a number, and `currency` as a three-letter code. `max_tokens` is an integer, minimum 0. `max_wall_minutes` is an integer, minimum 0. |
| Default when no person answers | When the resolved run modes do not include `cloud`, omit `options.policies.budget`. When the resolved run modes include `cloud`, this question ends blocked. There is no safe numeric default. Reason: a headless run requires ceilings on cost, tokens, and wall time, and this interview does not invent them. |
| Manifest field | `options.policies.budget`, `options.policies.budget.max_cost`, `options.policies.budget.max_tokens`, `options.policies.budget.max_wall_minutes` |

A person who includes `cloud` in I15 and leaves any of the three ceilings unset hits the same block. Do not store a partial budget for that case.

### I12

| | |
| --- | --- |
| Id | I12 |
| Question | Where should this install live in the repository, and which file should receive the agent instructions? |
| Why it matters | The install writes `blueprint/manifest.json`, `blueprint/CHANGES.md`, and `blueprint/reports/` under the factory root. `blueprint/` at that root is the layout in [Manifest and drift, section 1](../docs/manifest-and-drift.md#1-location). The install adds the paragraph in [prompts/agent-instructions-snippet.md](agent-instructions-snippet.md) to the agent instructions file. That file's path is relative to the factory root. Both values are opaque strings. |
| Allowed answers | `options.paths.factory_root`: one non-empty string. `options.paths.agent_instructions_file`: one non-empty string, a path relative to the factory root. |
| Default when no person answers | `options.paths.factory_root`: `factory/`. `options.paths.agent_instructions_file`: `agent-instructions.md`. |
| Manifest field | `options.paths.factory_root`, `options.paths.agent_instructions_file` |

### I13

| | |
| --- | --- |
| Id | I13 |
| Question | Which org skills repo and which team should this install record? |
| Why it matters | `options.org_repo` is an opaque reference to the org skills repo. It is not an id. `options.team` is an opaque team label. It is a free string. Pointer team ids use the shared id pattern. This manifest field does not. The same reference is what the pointer file stores as `org_repo` when that file is written. Lookup uses the team id in [the lookup order](../docs/skill-format.md#lookup-order). |
| Allowed answers | `options.org_repo`: one non-empty string. `options.team`: one non-empty string. |
| Default when no person answers | `options.team`: `team-default`. `options.org_repo` ends blocked when the repository did not already answer it. There is no safe default. Reason: a placeholder would name a repo the team does not have, and the value is not interpreted into a real repo. The team default is not stored while this question is blocked. |
| Manifest field | `options.org_repo`, `options.team` |

### I14

| | |
| --- | --- |
| Id | I14 |
| Question | Which team owns which paths in the pointer file? |
| Why it matters | Routing reads `owners` on the pointer file. It does not read a manifest field. The shape is in [schemas/v0/pointer.schema.json](../schemas/v0/pointer.schema.json) and [Routing](../docs/routing.md#pointer-file). An owner has `paths` (one or more non-empty globs) and `team` (an id, pattern of letters, digits, period, underscore, colon, or hyphen, 1 to 128 characters). `default_team` is optional. It is used only when no owner matches. The pointer file also requires `org_repo` and `pack_version`. This question does not set `pack_version`. The install writes that pin. `org_repo` comes from I13. |
| Allowed answers | `owners`: a list of owner objects. The list may be empty. `default_team`: one id, or omit it. Each `team` value matches the id pattern. `options.team` does not have to match that pattern; a pointer `team` does. |
| Default when no person answers | One owner. `paths` is [`**`]. `team` is `team-default`. Omit `default_team`. That owner matches every path, so an unmapped path does not need a default team. |
| Pointer field | `owners` in the pointer file (manifest `pointer`, default path `blueprint/pointer.json`). Not a manifest field. Optional companion: `default_team` on that same file. |

Write the pointer file only when I13 has an `org_repo` value and the install has a `pack_version`. Copy `options.org_repo` to the pointer's `org_repo`. Do not write an invalid pointer. Do not put `owners` on the manifest.

### I15

| | |
| --- | --- |
| Id | I15 |
| Question | Which run modes should this install record? |
| Why it matters | The pack runs locally and headless in the cloud. Both modes follow the same resolved skills. A cloud run has no person at the keyboard and requires the I11 ceilings. The modes are defined in [Run modes](../docs/run-modes.md#local-and-cloud). |
| Allowed answers | A list of unique values. Each value is `local` or `cloud`. One or both. Order does not matter. |
| Default when no person answers | [`local`]. `cloud` is left out. A cloud run is not selected when no person set the I11 ceilings. |
| Manifest field | `options.run_modes` |

### I16

| | |
| --- | --- |
| Id | I16 |
| Question | What evidence should this install expect? |
| Why it matters | `options.evidence` records the floor and whether an end-to-end flow is expected to reach `video`. The ladder, highest first, is `video`, `screenshots`, `traces_logs`, `test_output`, `text`. See [Evidence](../docs/evidence.md#ladder) and [options.evidence](../docs/manifest-and-drift.md#27-optionsevidence). The capture skill still climbs per change type. This question does not replace that table. A visible change still does not stop below `screenshots`. |
| Allowed answers | `options.evidence.minimum_level`: one of `video`, `screenshots`, `traces_logs`, `test_output`, `text`. `options.evidence.video_for_end_to_end`: true or false. When the object is present, both properties are required. |
| Default when no person answers | `options.evidence.minimum_level`: `text`. `options.evidence.video_for_end_to_end`: true. The floor stays at the lowest ladder level so a non-visible change may stop at `text`. End-to-end flows are expected to reach `video`. |
| Manifest field | `options.evidence.minimum_level`, `options.evidence.video_for_end_to_end` |

## Summary and confirmation

After the thirteen questions, show one summary. Use a detected value where a question was skipped, and say that it was detected. Use the default where no person answered. When a question ended blocked, name that question and its reason, and do not store.

| Field | Where it is stored | Value |
| --- | --- | --- |
| `options.harness` | manifest | |
| `options.models.builder` | manifest | |
| `options.models.reviewers` | manifest | |
| `options.repo_host` | manifest | |
| `options.tracker` | manifest | |
| `options.ci` | manifest | |
| `options.org_repo` | manifest | |
| `options.team` | manifest | |
| `options.run_modes` | manifest | |
| `options.evidence.minimum_level` | manifest | |
| `options.evidence.video_for_end_to_end` | manifest | |
| `options.policies.max_parallel` | manifest | |
| `options.policies.reviewers` | manifest | |
| `options.policies.review_mode` | manifest | |
| `options.policies.max_attempts` | manifest | |
| `options.policies.budget` | manifest | |
| `options.paths.factory_root` | manifest | |
| `options.paths.agent_instructions_file` | manifest | |
| `skills` ids | manifest, written by the install | |
| `owners` | pointer file | |
| `default_team` | pointer file | |

When a person supplied or changed an answer, ask for one explicit confirmation of the whole summary. On confirmation, store the manifest values as `options`, and write the pointer file when [I14](#i14) allows it. Do not store them before that confirmation. A change updates the summary and needs a new confirmation.

When no person answered and no question is blocked, store that summary without waiting.

The shape below is the `options` object for the headless defaults after `options.org_repo` is known and `cloud` is not selected. `policies.budget` is omitted on purpose. It is not a default for a run whose `run_modes` include `cloud`. That case is blocked until a person sets all three ceilings. The placeholder for `org_repo` is not a default. It stands for a value a person supplied or the repository already held.

```json
{
  "harness": "team-default",
  "models": {
    "builder": "team-default",
    "reviewers": ["team-default"]
  },
  "repo_host": "local only",
  "tracker": "none",
  "ci": "local only",
  "org_repo": "<opaque reference>",
  "team": "team-default",
  "run_modes": ["local"],
  "evidence": {
    "minimum_level": "text",
    "video_for_end_to_end": true
  },
  "policies": {
    "max_parallel": 2,
    "reviewers": 2,
    "review_mode": "all_must_pass",
    "max_attempts": 3
  },
  "paths": {
    "factory_root": "factory/",
    "agent_instructions_file": "agent-instructions.md"
  }
}
```

The headless default for pointer `owners`, written only when the pointer file is allowed:

```json
[
  {
    "paths": ["**"],
    "team": "team-default"
  }
]
```

The install writes `skills` for the ten required ids only, unless a confirmed summary names optional ids from I9.

## Removed

### I3

Dropped. The question asked for the implementation language, including conventions, and stored it at `options.implementation_language`. Reason: the manifest schema has no such field. The skill pack does not record an implementation language. The id I3 is not reused.

### I4

Dropped. The question asked which language the conformance runner should use, stored it at `options.runner_language`, listed five selection criteria, and defaulted to the I3 answer. Reason: the manifest schema has no such field. An optional runner's language is not chosen in this interview. The id I4 is not reused.

### I8

Dropped. The question asked where factory state should be stored, stored the answer at `options.storage`, and defaulted to `local files`. Reason: the manifest schema has no such field. State lives in repo files. The id I8 is not reused.

### I9

Changed. Removed the module choice. The removed allowed answers were the required ids `core-and-interfaces`, `scheduler`, `spec-gate`, and `review-lane`, and the optional ids `planner`, `telemetry`, and `dashboard`. The removed field was `options.modules`. The removed statement said the top-level `modules` array is written by the build, not by this question. Reason: the manifest schema has no `modules` field and no `options.modules`. The question now chooses optional skills. Required skills are fixed. The install writes `skills`.

### I11

Changed. Removed the default "none, warn only" and the statement that an absent `options.policies.budget` is the interview default for every run. Reason: a run mode of `cloud` requires ceilings on cost, tokens, and wall time. There is no safe numeric default, so that case ends blocked. An absent budget remains the default only when `cloud` is not selected.

### I12

Changed. Removed the statement that `options.paths.agent_instructions_file` has no preset name. Reason: a headless run needs a path. The default is `agent-instructions.md`, relative to the factory root. The `factory/` default for `options.paths.factory_root` stays.

### I7

Changed. Removed the sentence that the runner-language criteria in I4 include running in the team's continuous integration. Reason: I4 was dropped. I7 still records an opaque continuous-integration label.

### Statements removed

- Removed the section that said both bindings are always built, that there is no question for that, and that there is no manifest field that turns either binding off. The removed wording named a command-line binding and an HTTP binding. Reason: the skill pack does not ship that service, and the manifest has no field for it.
- Removed the rule that said to ask at most twelve questions, I1 through I12, and not to add a question. Reason: the interview asks thirteen questions. I3, I4, and I8 are not among them.
- Removed the rule that said to state that both bindings are always built and not to ask which bindings to build. Reason: same as the removed section above.
- Removed the rule that the only way to store `options` is after one explicit confirmation, with no path for an absent person. Reason: when no person answers, the interview stores the stated defaults, or ends blocked when a question has no safe default. It does not wait.
