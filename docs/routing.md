# Routing

The router sends a task to the teams that own the paths the task touches. Ownership comes from the pointer file in the code repo. The router never guesses a team.

The skill is [skills/router/SKILL.md](../skills/router/SKILL.md). Its metadata is [skills/router/skill.json](../skills/router/skill.json).

## Pointer file

A code repo keeps the pointer at `blueprint/pointer.json`. The document is JSON, validated by [schemas/v0/pointer.schema.json](../schemas/v0/pointer.schema.json). Contracts version 0.1.0. `schema_version` is semver core, the same pattern as the other v0 documents. The pattern does not pin the constant. Pointer documents carry `0.1.0`.

Dialect: JSON Schema 2020-12 (`https://json-schema.org/draft/2020-12/schema`). `$id` is `schemas/v0/pointer.schema.json`. `schema_version`, `extensions`, and team ids reuse the shared definitions in [schemas/v0/common.schema.json](../schemas/v0/common.schema.json).

`additionalProperties` is false on the document and on every owner entry. Unknown keys are rejected. Team-specific keys belong under `extensions`.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `schema_version` | string, semver core | yes | Contracts version. Pointer documents carry `0.1.0`. The schema does not pin that constant. |
| `org_repo` | string, non-empty | yes | Opaque reference to the org skills repo. Not an id. The schema does not interpret it. |
| `pack_version` | string, semver core | yes | Pinned pack version, `major.minor.patch`. Independent of `schema_version`. |
| `owners` | array of owner | yes | Teams and the path globs they own. May be empty. |
| `default_team` | id | no | Team used when a touched path matches no owner. Omit when there is no default. |
| `extensions` | object, free shape | no | Team-specific fields. Readers ignore keys they do not know. |

An owner entry:

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `paths` | array of string, non-empty | yes | Path globs this team owns. At least one item. Each item is a non-empty string. Glob syntax is not checked beyond that, the same rule as Scope `include`. |
| `team` | id | yes | Team id. Opaque. Pattern `^[A-Za-z0-9._:-]{1,128}$`. |

A team id is the `<team_id>` used in the lookup order. An example label is `team-default`.

### Examples

| File | What it shows |
| --- | --- |
| [pointer-1.json](../schemas/examples/valid/pointer-1.json) | One team. One owner glob. No `default_team`. No `extensions`. |
| [pointer-2.json](../schemas/examples/valid/pointer-2.json) | Two teams, a `default_team`, and `extensions`. |

Invalid fixtures. Each breaks one rule. The sibling `.reason.txt` names that rule.

| File | Rule it breaks |
| --- | --- |
| [pointer-1.json](../schemas/examples/invalid/pointer-1.json) | Missing `pack_version`. [reason](../schemas/examples/invalid/pointer-1.reason.txt) |
| [pointer-2.json](../schemas/examples/invalid/pointer-2.json) | An owner entry without `paths`. [reason](../schemas/examples/invalid/pointer-2.reason.txt) |

## Matching

Touched paths are the `include` entries on the task [Scope](contracts.md#24-scope). The router reads that scope from the task file `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`, or from `plan.tasks` when the task is embedded in the work order.

Matching reuses the static-prefix rule in [Scope overlap](contracts.md#5-scope-overlap). Apply steps 2, 3, 4, and 5 of that algorithm. Do not apply the resource-name rule and do not apply `exclude`. The pointer has no resources and no exclude list.

For one touched path and one owner glob:

1. Compute the static prefix of the touched path and the static prefix of the owner glob, as in that section.
2. The owner matches when the two prefixes meet: either prefix is empty, or the two strings are equal, or one string starts with the other followed by `/`. Comparison is case-sensitive. A character prefix is not enough.

Among the owners that match, the most specific static prefix wins. Specificity is the number of segments in the static prefix. A longer prefix wins. An empty prefix matches every path and loses to any longer prefix.

Equally specific means the static prefixes are the same string. Two prefixes of equal length meet only when they are equal, because a proper segment prefix would be shorter.

The requester team breaks a tie only in that case. Read it from `extensions.requester_team` on the work order when the key is present. If that id is one of the tied owners, it wins. If the key is absent, or the id is not one of the tied owners, the path is unresolved. The router does not pick by list order.

If no owner matches, `default_team` owns the path when the pointer has that field. `default_team` is not a match and does not compete with a matching owner.

If no owner matches and `default_team` is absent, the path is unmapped.

## Several teams

When one team owns every touched path, load that team's resolved skills.

When several teams own paths, each team's skills apply only to the paths that team owns. Resolve each skill id with the [lookup order](skill-format.md#lookup-order), using that team's id: code repo `blueprint/skills/<id>/`, then `teams/<team_id>/skills/<id>/`, then org base `skills/<id>/`. The `org_repo` value is the opaque name of the repo that holds the team layer and the org base. The router does not copy skill folders into the code repo.

Hard gates are platform settings. They are documented, not built. When teams that apply to the same task disagree on a hard gate, the strictest setting wins. A gate that any applying team requires is required. The gate ids are the ones listed in [docs/skill-format.md](skill-format.md). Any setting past required or not is defined by the run modes document, which is a later change.

## routing.json

The router writes its decision to `blueprint/work-orders/<work_order_id>/routing.json`. This file is described here. It has no schema of its own.

| Field | Type | Meaning |
| --- | --- | --- |
| `paths` | array of object | One entry per touched path, in scope `include` order. Each object has `path` (the include string). `team` is the owning team id. Omit `team` when the path is unmapped or the tie is unresolved. |
| `teams` | array of id | Team ids whose skills were loaded, in pointer `owners` order, then `default_team` if it was used. Empty when the task is blocked. No duplicates. |
| `pack_version` | string | Copied from the pointer `pack_version`. Written on a block as well. |
| `reason` | string, non-empty | Why this routing was chosen, or why the task is blocked. |

The record has those four fields. It does not carry `schema_version`.

## Worked cases

Mock ids only. The same path prefixes as the scope overlap examples.

### Case 1, single-team repo

Pointer, the same document as [pointer-1.json](../schemas/examples/valid/pointer-1.json):

```json
{
  "schema_version": "0.1.0",
  "org_repo": "org-skills-1",
  "pack_version": "1.0.0",
  "owners": [
    {
      "paths": ["**"],
      "team": "team-default"
    }
  ]
}
```

Work order `wo-1`. Task scope include: `src/billing/invoice.json`.

| Side | Glob or path | Segments | Static prefix |
| --- | --- | --- | --- |
| touched | `src/billing/invoice.json` | `src`, `billing`, `invoice.json` | `src/billing/invoice.json` |
| `team-default` | `**` | `**` | (empty) |

The empty prefix meets every prefix. One owner matches. Load `team-default`.

`blueprint/work-orders/wo-1/routing.json`:

```json
{
  "paths": [
    {
      "path": "src/billing/invoice.json",
      "team": "team-default"
    }
  ],
  "teams": ["team-default"],
  "pack_version": "1.0.0",
  "reason": "One team owns every touched path. Load team-default."
}
```

### Case 2, shared repo with two teams

Pointer, the same owners and pin as [pointer-2.json](../schemas/examples/valid/pointer-2.json). `default_team` is `team-default`. `pack_version` is `1.2.0`.

Work order `wo-2`. Task scope include: `src/billing/invoice.json`.

| Side | Glob or path | Segments | Static prefix |
| --- | --- | --- | --- |
| touched | `src/billing/invoice.json` | `src`, `billing`, `invoice.json` | `src/billing/invoice.json` |
| `team-billing` | `src/billing/**` | `src`, `billing`, `**` | `src/billing` |
| `team-shipping` | `src/shipping/**` | `src`, `shipping`, `**` | `src/shipping` |

`src/billing/invoice.json` starts with `src/billing/`. It does not start with `src/shipping/`, and `src/shipping` does not start with `src/billing/invoice.json/`. Only `team-billing` matches. `default_team` is not used, because an owner matched. The other team is not loaded.

`blueprint/work-orders/wo-2/routing.json`:

```json
{
  "paths": [
    {
      "path": "src/billing/invoice.json",
      "team": "team-billing"
    }
  ],
  "teams": ["team-billing"],
  "pack_version": "1.2.0",
  "reason": "The path meets team-billing and does not meet team-shipping. Load team-billing only."
}
```

### Case 3, one task touching both teams' paths

Same pointer as case 2. Work order `wo-3`. Task scope include, in order: `src/billing/invoice.json`, `src/shipping/label.json`.

| Touched path | Static prefix | Owners that meet | Winner |
| --- | --- | --- | --- |
| `src/billing/invoice.json` | `src/billing/invoice.json` | `team-billing` (`src/billing`) | `team-billing` |
| `src/shipping/label.json` | `src/shipping/label.json` | `team-shipping` (`src/shipping`) | `team-shipping` |

`src/shipping/label.json` starts with `src/shipping/`. It does not meet `src/billing`. Each team is loaded for its own paths. Hard gates take the strictest setting across `team-billing` and `team-shipping`.

`blueprint/work-orders/wo-3/routing.json`:

```json
{
  "paths": [
    {
      "path": "src/billing/invoice.json",
      "team": "team-billing"
    },
    {
      "path": "src/shipping/label.json",
      "team": "team-shipping"
    }
  ],
  "teams": ["team-billing", "team-shipping"],
  "pack_version": "1.2.0",
  "reason": "Each team's skills apply to its own paths. Hard gates take the strictest setting."
}
```

### Case 4, unmapped path

Pointer as in case 2, with `default_team` omitted. `pack_version` remains `1.2.0`. Owners remain `team-billing` on `src/billing/**` and `team-shipping` on `src/shipping/**`.

Work order `wo-4`. Task scope include: `docs/notes.md`.

| Side | Glob or path | Static prefix |
| --- | --- | --- |
| touched | `docs/notes.md` | `docs/notes.md` |
| `team-billing` | `src/billing/**` | `src/billing` |
| `team-shipping` | `src/shipping/**` | `src/shipping` |

`docs/notes.md` does not start with `src/billing/` or `src/shipping/`. Neither owner prefix starts with `docs/notes.md/`. No prefix is empty. No owner matches. There is no `default_team`. The path is unmapped.

The router sets work order `wo-4` `state` to `blocked`. It writes a draft PR comment that names `docs/notes.md`. It does not assign a team.

`blueprint/work-orders/wo-4/routing.json`:

```json
{
  "paths": [
    {
      "path": "docs/notes.md"
    }
  ],
  "teams": [],
  "pack_version": "1.2.0",
  "reason": "Path docs/notes.md has no owner and the pointer has no default_team. Work order state is blocked."
}
```
