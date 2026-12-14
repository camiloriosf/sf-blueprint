# Evidence block

An evidence block is the record of what changed, why, and how that was checked. It is a contract. The review lane can fail an incomplete block before a human reviews.

The document is JSON, validated by [schemas/v0/evidence-block.schema.json](../schemas/v0/evidence-block.schema.json). Contracts version 0.1.0. `schema_version` is semver core, the same pattern as the other v0 documents. The pattern does not pin the constant. Evidence blocks carry `0.1.0`.

Dialect: JSON Schema 2020-12 (`https://json-schema.org/draft/2020-12/schema`). `$id` is `schemas/v0/evidence-block.schema.json`. Shared definitions are referenced from `common.schema.json` in the same directory. `tests.new_failures` and `tests.known_failures_still_failing` use the same id item type as [GateResult](contracts.md#25-gateresult).

`additionalProperties` is false on the document and on every fixed object. Unknown keys are rejected. Team-specific keys belong under `extensions`.

The rendered Markdown in a PR body is derived from the JSON. It is not edited by hand. The rendered section is part of the draft PR body. A human merges.

Later skills fill this block and audit it.

## Field reference

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `schema_version` | string, semver core | yes | Contracts version. Evidence blocks carry `0.1.0`. The schema does not pin that constant. |
| `work_order_id` | id | yes | Work order this block belongs to. The schema does not check that the work order exists. |
| `task_id` | id | yes | Task this block covers. The schema does not check that the task exists. |
| `summary` | string, non-empty | yes | What changed and why, in plain words. |
| `criteria` | array of criterion | yes | Acceptance criteria. May be empty. The schema does not check that the list matches the task. |
| `visual` | object | no | Present when the change is visible. See the visual table. |
| `tests` | object | yes | Check counts and id lists. See the tests table. |
| `evals` | array of ref | no | Refs to eval summaries. May be empty when present. |
| `risks` | array of string, non-empty | yes | Risks, in plain words. May be empty. |
| `not_verified` | array of string, non-empty | yes | What was not verified, in plain words. May be empty. |
| `ladder` | object | yes | How far capture climbed. See the ladder table. |
| `extensions` | object, free shape | no | Team-specific fields. Readers ignore keys they do not know. |

An id matches `^[A-Za-z0-9._:-]{1,128}$`, the shared definition in [schemas/v0/common.schema.json](../schemas/v0/common.schema.json).

A ref is a non-empty string: a repo path or a URL. A path uses forward slashes and contains no backslash. The schema does not check that the path names a file in the repo, and it does not fetch a URL.

### Criterion

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `id` | id | yes | Criterion id. Uniqueness is not required. |
| `text` | string, non-empty | yes | The criterion in plain words. |
| `result` | string enum: `pass`, `fail`, `not_verified` | yes | Outcome. `not_verified` is not a GateResult check result. |
| `proof` | array of ref | yes | Repo paths or URLs. May be empty unless `result` is `pass`. |

When `result` is `pass`, `proof` has at least one item. The schema enforces that with `if`/`then`. `fail` and `not_verified` may use an empty `proof` array.

### Visual

Omit `visual` when the change has no visible surface. A present `visual` object is how this document records a visible change.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `before` | array of ref | yes | Refs from before the change. May be empty. |
| `after` | array of ref | yes | Refs from after the change. May be empty. |
| `clip` | ref | no | One ref to a moving record. Omit when there is none. |

### Tests

`passed` and `failed` are counts (integer, minimum 0). `new_failures` and `known_failures_still_failing` reuse the GateResult field names. Each item is an id, the same item type as on GateResult. The schema does not compare the counts with the lengths of those lists, and it does not require the ids to appear on a GateResult document.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `passed` | integer, minimum 0 | yes | How many checks passed. |
| `failed` | integer, minimum 0 | yes | How many checks failed, including known failures that still fail. |
| `new_failures` | array of id | yes | Test ids that failed and were not known failures. May be empty. |
| `known_failures_still_failing` | array of id | yes | Known failures that failed again. May be empty. |

GateResult also has `known_failures_retired`. This object does not.

### Ladder

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `level` | string enum | yes | One of `video`, `screenshots`, `traces_logs`, `test_output`, `text`. Highest first. |
| `why_not_higher` | string, non-empty | yes | Why capture stopped at this level. Required at every level, including `video`. |
| `readiness_fix` | ref | no | A note on what would raise the level. Omit when there is none. |

At `video`, `why_not_higher` states that the ladder has no higher level.

## Ladder

Highest first. Capture climbs this order and stops at the highest level it reached.

| Order | Level | Meaning |
| --- | --- | --- |
| 1 | `video` | A moving record of an end-to-end flow. Highest level. |
| 2 | `screenshots` | Still pictures of a visible surface. The minimum level for a visible change. |
| 3 | `traces_logs` | Traces or logs of the run. |
| 4 | `test_output` | Output of the checks. |
| 5 | `text` | Words only. Lowest level. |

`why_not_higher` is required at every level. Below `video`, it states why capture stopped. A visible change does not stop at `text`, `test_output`, or `traces_logs`.

## Completeness

Q326, Q328. A visible change needs at least `screenshots`. Video is the level for an end-to-end flow. For a change that is not visible, visuals are optional, but capture still climbs the ladder and states why it stopped.

A block is complete when all of the following hold:

1. Every required field is present.
2. Every acceptance criterion of the task is listed in `criteria`.
3. Every criterion whose `result` is `pass` has at least one proof.
4. A visible change reaches at least `screenshots`.

The schema enforces what a document shape can enforce:

- `ladder` is required, along with the other required fields.
- A criterion whose `result` is `pass` has `proof` with at least one item.
- When `visual` is present, `ladder.level` is `video` or `screenshots`.

Two completeness checks need more than the schema. The review lane and a platform required check perform them:

- Every acceptance criterion of the task is listed. The schema cannot see the task's criteria. An empty `criteria` array still matches the schema.
- No proof shows a secret or real user data. The schema does not read the referenced material.

The schema also does not check that ids point at other documents, that `passed` and `failed` match the id lists, or that a change was visible in the work itself. Omitting `visual` means the document is not claiming a visible change.

## Rendering

The PR body carries one fixed section. The heading is `## Evidence`. The section is derived from the JSON. Do not edit it by hand. Change the JSON, then render again.

A newline inside a string value is rendered as a space, so each field stays on one line. Array items are joined with `; ` in stored order. An empty array renders as `none`. An omitted optional value renders as `absent`. A present object renders as `present` on its own line; its fields follow on their own lines. `extensions`, when present, is one JSON object on one line, keys in stored order, with a single space after each colon and each comma. An empty `extensions` object renders as `{}`.

| Schema field | Markdown line |
| --- | --- |
| `schema_version` | `- schema_version: {schema_version}` |
| `work_order_id` | `- work_order_id: {work_order_id}` |
| `task_id` | `- task_id: {task_id}` |
| `summary` | `- summary: {summary}` |
| `criteria` | `- criteria: present` or `- criteria: none` |
| `criteria.id`, `criteria.text`, `criteria.result`, `criteria.proof` | `  - {id}: {text} ({result}) proof: {proof}` |
| `visual` | `- visual: present` or `- visual: absent` |
| `visual.before` | `- visual.before: {before}` |
| `visual.after` | `- visual.after: {after}` |
| `visual.clip` | `- visual.clip: {clip}` |
| `tests` | `- tests: present` |
| `tests.passed` | `- tests.passed: {passed}` |
| `tests.failed` | `- tests.failed: {failed}` |
| `tests.new_failures` | `- tests.new_failures: {new_failures}` |
| `tests.known_failures_still_failing` | `- tests.known_failures_still_failing: {known_failures_still_failing}` |
| `evals` | `- evals: {evals}` |
| `risks` | `- risks: {risks}` |
| `not_verified` | `- not_verified: {not_verified}` |
| `ladder` | `- ladder: present` |
| `ladder.level` | `- ladder.level: {level}` |
| `ladder.why_not_higher` | `- ladder.why_not_higher: {why_not_higher}` |
| `ladder.readiness_fix` | `- ladder.readiness_fix: {readiness_fix}` |
| `extensions` | `- extensions: {extensions}` |

Template, in that order. One criterion line is repeated for each item. Zero criteria produce no criterion line.

```markdown
## Evidence

- schema_version: {schema_version}
- work_order_id: {work_order_id}
- task_id: {task_id}
- summary: {summary}
- criteria: present
  - {id}: {text} ({result}) proof: {proof}
- visual: present
- visual.before: {before}
- visual.after: {after}
- visual.clip: {clip}
- tests: present
- tests.passed: {passed}
- tests.failed: {failed}
- tests.new_failures: {new_failures}
- tests.known_failures_still_failing: {known_failures_still_failing}
- evals: {evals}
- risks: {risks}
- not_verified: {not_verified}
- ladder: present
- ladder.level: {level}
- ladder.why_not_higher: {why_not_higher}
- ladder.readiness_fix: {readiness_fix}
- extensions: {extensions}
```

Derived from [evidence-block-1.json](../schemas/examples/valid/evidence-block-1.json). This rendering is not a second source. The JSON is the source.

```markdown
## Evidence

- schema_version: 0.1.0
- work_order_id: wo-1
- task_id: task-1
- summary: The list shows a status label so a reader can see which items are done.
- criteria: present
  - ac-label: The status label is visible on the list. (pass) proof: blueprint/work-orders/wo-1/evidence/task-1/after-list.md
- visual: present
- visual.before: blueprint/work-orders/wo-1/evidence/task-1/before-list.md
- visual.after: blueprint/work-orders/wo-1/evidence/task-1/after-list.md
- visual.clip: absent
- tests: present
- tests.passed: 4
- tests.failed: 0
- tests.new_failures: none
- tests.known_failures_still_failing: none
- evals: absent
- risks: The label is easy to miss on a narrow layout.
- not_verified: Keyboard order of the list was not checked.
- ladder: present
- ladder.level: screenshots
- ladder.why_not_higher: The change is a static list label, not an end-to-end flow, so the ladder stops at screenshots.
- ladder.readiness_fix: absent
- extensions: absent
```

## Where the JSON lives

The JSON file is `blueprint/work-orders/<work_order_id>/evidence/<task_id>.json`.

One file per task. Proof refs may point at other paths. Those paths are not this document. The files under `schemas/examples/` are fixtures. They are not a work order.

## Mock data and secrets

Evidence uses mock data only. A proof, a visual ref, a clip, an eval ref, or a readiness fix ref that shows a secret or real user data makes the block invalid. Remove that ref. Do not leave the secret in the block.

The schema cannot see file contents. The review lane and a platform required check decide this rule.

## Required check

A platform required check can confirm that the PR body has the `## Evidence` section and that the JSON validates against the schema. The gate id is `evidence-block-present`. The check is a platform setting. It is documented here. It is not built in this repository.

That check, with the review lane, also covers the two completeness rules the schema cannot decide: every acceptance criterion of the task is listed, and no proof shows a secret or real user data.

## Examples

Fixtures use mock ids. `team-default` is a mock team label. Paths in the fixtures are refs only.

| File | What it shows |
| --- | --- |
| [evidence-block-1.json](../schemas/examples/valid/evidence-block-1.json) | Visible change at `screenshots`, with `before` and `after`. No clip, no evals, no extensions. |
| [evidence-block-2.json](../schemas/examples/valid/evidence-block-2.json) | No visual. Ladder level `test_output`, with `why_not_higher` and a `readiness_fix` ref. A `pass` criterion, a `not_verified` criterion with an empty proof list, evals, and extensions. |

Invalid fixtures. Each breaks one rule. The sibling `.reason.txt` names that rule.

| File | Rule it breaks |
| --- | --- |
| [evidence-block-1.json](../schemas/examples/invalid/evidence-block-1.json) | Missing `ladder`. [reason](../schemas/examples/invalid/evidence-block-1.reason.txt) |
| [evidence-block-2.json](../schemas/examples/invalid/evidence-block-2.json) | A `pass` criterion with an empty proof list. [reason](../schemas/examples/invalid/evidence-block-2.reason.txt) |
| [evidence-block-3.json](../schemas/examples/invalid/evidence-block-3.json) | `visual` present and `ladder.level` `text`. [reason](../schemas/examples/invalid/evidence-block-3.reason.txt) |

## Readiness audit

The evidence readiness audit checks whether an agent can produce real evidence for a repo on its own. The skill is [skills/evidence-readiness-audit/SKILL.md](../skills/evidence-readiness-audit/SKILL.md).

The report is `blueprint/readiness-report.json`, validated by [schemas/v0/readiness-report.schema.json](../schemas/v0/readiness-report.schema.json). It records each check, the highest ladder level reachable for each evidence type, and the draft fix when one was opened.
