# Skill format

A skill is a folder of plain files. An agent follows the folder. The agent maps the intent onto its own tools. This document names no tool.

The metadata sidecar is `skill.json`, validated by [schemas/v0/skill.schema.json](../schemas/v0/skill.schema.json). Contracts version 0.1.0. `schema_version` is semver core, the same pattern as the other v0 documents. The pattern does not pin the constant. Skill documents carry `0.1.0`.

## Folder layout

### One skill

A skill is `skills/<skill_id>/` with two files:

| File | Role |
| --- | --- |
| `SKILL.md` | Intent the agent follows. |
| `skill.json` | Metadata. Validated by the skill schema. |

`<skill_id>` is the `id` in `skill.json`. It is kebab-case.

`skills/_template/` is a blank copy, not a skill in the index. Its `id` is `skill-template` until a copy replaces that id and the folder name.

### Org skills repo

The org skills repo holds the base pack and the team layers:

| Path | Role |
| --- | --- |
| `skills/` | Org base. One folder per base skill. |
| `teams/<team_id>/skills/` | Team overrides and team additions only. |
| `evals/` | Skill evals. The case format is [evals/case-format.md](../evals/case-format.md). The cases are [evals/cases/](../evals/cases/). |
| `change-sets/` | Pack change sets. A later change defines the files inside. |

`<team_id>` is an opaque team label, such as `team-default`.

### Code repo

A code repo keeps skill folders in `blueprint/skills/<skill_id>/`. That tree is for a local override or a local addition. It is not a mirror of the org base.

## SKILL.md

Front matter holds only `name` and `description`. No other front-matter key.

The body states:

- Intent.
- Inputs.
- Outputs.
- Steps as outcomes. A step does not name a tool or a command.
- Stop conditions.
- What to write on a block.

A skill that can block ends the blocked path in repo files: a work-order state, a reason, and a draft PR comment. No step asks a person to act inline. An agent opens a draft PR. A human merges.

## skill.json

`additionalProperties` is false on the skill object and on each read or write binding. Unknown keys are rejected. Team-specific keys belong under `extensions`.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `schema_version` | string, semver core | yes | Contracts version. Same pattern as the other v0 documents. Skill documents carry `0.1.0`. The schema does not pin that constant. |
| `id` | string, kebab-case | yes | Skill id. Pattern `^[a-z0-9]+(-[a-z0-9]+)*$`. The folder name matches this id. |
| `version` | string, semver core | yes | This skill's own version, `major.minor.patch`. Independent of `schema_version`. No pre-release and no build suffix. |
| `required` | boolean | yes | `true` when the resolved set includes this skill. `false` when a team may omit it. |
| `intent` | string, non-empty | yes | One sentence. The schema checks `minLength` 1 and does not parse sentence boundaries. |
| `reads` | array of bindings | yes | Contracts this skill reads. May be empty. |
| `writes` | array of bindings | yes | Contracts this skill writes. May be empty. |
| `relies_on_gates` | array of strings | yes | Platform gate ids. Kebab-case, unique. May be empty. The schema does not fix an enum. |
| `caps_required` | boolean | yes | `true` when a run that follows this skill records per-run caps on time, tokens and cost. |
| `replaces` | string, kebab-case | no | Skill id this skill replaces. Omit when it replaces nothing. |
| `overrides` | string | no | Override marker `<base_id>@<base_version>`. Omit on an org base skill and on an addition. |
| `extensions` | object | no | Free shape. Readers ignore keys they do not know. |

A binding is an object `{contract, path}`:

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `contract` | string, non-empty | yes | Contract name, such as `WorkOrder`, `Task`, `GateResult`, `Review`, `Event`, or `EvidenceBlock`. Not an enum. |
| `path` | string | yes | Repo path or path template, relative to the repo root. Forward slashes. No backslash. Braces mark a path template, for example `blueprint/work-orders/{work_order_id}/work-order.json`. |

`relies_on_gates` uses the gate ids from the platform gate table of the run modes document. That document is a later change, so this list is provisional:

- `required-checks`
- `evidence-block-present`
- `human-only-merge`
- `egress-allowlist`

`overrides` matches `<base_id>@<base_version>`. `<base_id>` is kebab-case and is the same skill id. `<base_version>` is semver core, the org base version this override was written against. The schema checks the shape. It does not compare `base_id` to `id`.

## Lookup order

Resolve one skill id in this order. Stop at the first folder that exists.

1. Code repo: `blueprint/skills/<id>/`.
2. Team: `teams/<team_id>/skills/<id>/`.
3. Org base: `skills/<id>/`.

The folder that wins is the resolved skill. Its `version` is the resolved version.

A team folder is an override or an addition. An addition exists only on the team layer and has no `overrides` field. A team folder never holds an unchanged copy of a base skill. A byte-identical copy of the base skill folder is a lint failure.

## Overrides and drift

An override is a whole skill folder with the same `id` as the base skill and a `skill.json` field:

```json
"overrides": "<base_id>@<base_version>"
```

Write the override as a full `SKILL.md` and a full `skill.json`, not as a patch file. The update skill treats that folder as a customization to preserve.

Drift is a version mismatch. When the org base `version` for that id is no longer the `<base_version>` in the marker, the override is flagged for review. The update skill does not overwrite the override folder.

The same marker is how a code-repo folder declares that it overrides the base. A code-repo folder without `overrides` is a local addition.

## Promotion

When eval reports show that a team skill beats the org base, the team opens a draft PR that moves that skill into `skills/`. A human merges. The team folder must not keep a byte-identical copy after the move.

No step in this process merges, marks a change request ready, or pushes to the default branch.

## Conflicts

For the paths a team owns, guidance in the team layer wins over guidance in the org base.

Hard gates are platform settings. They are documented, not built. When the team layer and the org base disagree on a hard gate, the strictest setting wins. The run modes document defines each gate. The provisional ids are listed under `relies_on_gates` above.

## Worked example

Mock team id: `team-default`. Three skills. None of these ids is a pack skill yet.

Org base:

| Path | id | version | overrides |
| --- | --- | --- | --- |
| `skills/intake/` | `intake` | `1.0.0` | absent |
| `skills/review-notes/` | `review-notes` | `1.2.0` | absent |
| `skills/capture-notes/` | `capture-notes` | `1.0.0` | absent |

Team layer, overrides and additions only:

| Path | id | version | overrides |
| --- | --- | --- | --- |
| `teams/team-default/skills/review-notes/` | `review-notes` | `1.4.0` | `review-notes@1.2.0` |

The team layer has no `intake` folder and no `capture-notes` folder. A byte-identical copy of `skills/intake/` under the team folder would be a lint failure.

Code repo, local override only:

| Path | id | version | overrides |
| --- | --- | --- | --- |
| `blueprint/skills/capture-notes/` | `capture-notes` | `1.1.0` | `capture-notes@1.0.0` |

Lookup:

- `intake` has no code-repo folder and no team folder, so the org base wins.
- `review-notes` has no code-repo folder. The team folder exists, so the team override wins.
- `capture-notes` has a code-repo folder, so the local override wins over the org base.

Resolved set:

| Skill id | Layer used | Version |
| --- | --- | --- |
| `intake` | org base `skills/intake/` | `1.0.0` |
| `review-notes` | team `teams/team-default/skills/review-notes/` | `1.4.0` |
| `capture-notes` | repo `blueprint/skills/capture-notes/` | `1.1.0` |

If the org base `review-notes` version moves from `1.2.0` to `1.3.0`, the team marker `review-notes@1.2.0` no longer matches. The update skill flags that override for review and leaves the team folder as it is.

If eval reports later show that team `review-notes` `1.4.0` beats the base, promotion is a draft PR that moves it to `skills/review-notes/`. A human merges.
