# Manifest and drift

The manifest records the pinned skill pack, the options that were chosen, the skills that are installed, and the baseline an update compares against. Drift is classified per skill folder. Practice P10 is to log every post-build change and to detect drift before an update. See [P10](../playbook/P10-log-changes-and-detect-drift.md).

Schema: [schemas/v0/manifest.schema.json](../schemas/v0/manifest.schema.json).

Examples: [schemas/examples/valid/manifest-1.json](../schemas/examples/valid/manifest-1.json) (fresh install: org-layer skills and one repo-layer skill) and [schemas/examples/valid/manifest-2.json](../schemas/examples/valid/manifest-2.json) (team override, worked skill-folder hash, partial update).

## 1. Location

A code repo keeps these paths under `blueprint/` at the factory root:

| Path | Role |
| --- | --- |
| `blueprint/manifest.json` | The manifest document. Validated against the schema above. |
| `blueprint/CHANGES.md` | The changes log. Newest entry first. |
| `blueprint/reports/` | Reports named by history entries, for example `blueprint/reports/build-2026-12-12.md`. |

`pointer` names the pointer file. The documented path is `blueprint/pointer.json`. Installed skill folders that this repo hashes live under `blueprint/skills/`. Paths inside the manifest are relative to the factory root and use forward slashes.

## 2. Field reference

Conventions match the other v0 contracts. The document is one JSON object. `schema_version` is required and is `0.1.0` on v0 documents. Unknown keys are rejected except inside `extensions`. Every object with a fixed shape has `additionalProperties: false`. String values on `options` are opaque labels: the schema does not interpret them. Times are RFC 3339 date-times with a timezone offset, the same `timestamp` definition as the other contracts. Version fields are semver core strings `major.minor.patch` (no pre-release and no build suffix), the same pattern as `schema_version`.

`conformance` is optional. It is absent until the first suite run, including during an install and on resume.

The interview, the install prompt, and the update skill are the writers for the fields they own. Those fields are present on this schema: `options.org_repo`, `options.team`, `options.run_modes`, `options.evidence`, `pack_version`, `pointer`, `skills`, `baseline.skills`, `options.policies.budget`, and `options.paths`. Section 6 says which writer stores which of them.

### 2.1 Manifest

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| schema_version | schema_version | yes | Contracts version of this document. v0 documents carry `0.1.0`. |
| blueprint_version | schema_version | yes | Blueprint version. Independent of `contracts_version`, of `pack_version`, and of each skill's `version`. Moves to an update's target only when every affected skill was updated. |
| contracts_version | schema_version | yes | Contracts version this install was built against. v0 carries `0.1.0`. Independent of `blueprint_version` and of `pack_version`. |
| pack_version | schema_version | yes | Pinned pack release, `major.minor.patch`. Independent of `blueprint_version` and of `contracts_version`. See section 7. |
| pointer | string, non-empty | yes | Path of the pointer file, relative to the factory root. Forward slashes. No backslash. The documented default is `blueprint/pointer.json`. The schema `default` does not fill a missing value, so writers store the path. |
| options | object | yes | Setup-interview answers. Fixed shape. Every property inside it is optional. An empty object is valid. |
| skills | array of skill | yes | Skills this install records. May be empty. |
| conformance | object | no | Last suite result. Omit until the first suite run. Fixed shape when present. |
| baseline | object | yes | Drift baseline. Fixed shape. |
| history | array of history entry | yes | Build and update records, oldest first (each action is appended). May be empty. `from_version` and `to_version` are blueprint versions. |
| extensions | object, free shape | no | Team-specific fields. Readers ignore keys they do not know. |

### 2.2 options

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| harness | string, non-empty | no | Opaque label. |
| models | object | no | Opaque labels for builder and reviewers. Fixed shape. |
| repo_host | string, non-empty | no | Opaque label. |
| tracker | string, non-empty | no | Opaque label. |
| ci | string, non-empty | no | Opaque label. |
| org_repo | string, non-empty | no | Opaque reference to the org skills repo. Not an id. The interview writes it. |
| team | string, non-empty | no | Opaque team label. Not interpreted. The interview writes it. This is a free string. The pointer file's team ids use the shared id pattern. This field does not. |
| run_modes | array of string, unique | no | Each item is `local` or `cloud`. The interview writes it. |
| evidence | object | no | Evidence capture choices. Fixed shape. The interview writes it. |
| policies | object | no | Limits. Fixed shape. Every property inside it is optional. `budget` is the per-run cap. |
| paths | object | no | Install location and the agent instructions file. Fixed shape. The interview writes it. |

### 2.3 options.models

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| builder | string, non-empty | no | Opaque label for the builder. |
| reviewers | array of string, non-empty items | no | Opaque labels for reviewers. Not a list of reviewer records. |

### 2.4 options.policies

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| max_parallel | integer, minimum 1 | no | How many tasks may run at the same time. |
| reviewers | integer, minimum 1 | no | How many reviewers must take part. A count, not a list. |
| review_mode | string enum: `all_must_pass` | no | The only v0 review mode. |
| max_attempts | integer, minimum 1 | no | Ceiling on attempts for one task. |
| budget | object | no | Per-run cap on cost, tokens, and wall time. Fixed shape. An empty object adds no ceilings. |

### 2.5 options.policies.budget

Money uses the shared `money` shape (`amount` plus a three-letter currency code). See [Contracts](contracts.md).

`budget` is the per-run cap. A run that follows a skill with `caps_required` records the cap in the run report. The manifest stores the ceilings here.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| max_cost | money | no | Ceiling on spend for the run. |
| max_tokens | integer, minimum 0 | no | Ceiling on tokens for the run. |
| max_wall_minutes | integer, minimum 0 | no | Ceiling on wall-clock minutes for the run. |

### 2.6 options.paths

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| factory_root | string, non-empty | no | Opaque path label for the factory root. |
| agent_instructions_file | string, non-empty | no | Path of the agent instructions file, relative to the factory root. |

### 2.7 options.evidence

Required only when the object is present. Ladder levels are the same five as an evidence block, highest first. See [Evidence](evidence.md#ladder).

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| minimum_level | string enum: `video`, `screenshots`, `traces_logs`, `test_output`, `text` | yes | Lowest ladder level this install accepts. |
| video_for_end_to_end | boolean | yes | True when an end-to-end flow is expected to reach `video`. |

### 2.8 skills

Each array item is a fixed object. `id`, `version`, `layer`, `required`, and `paths` are required on the item. `overrides` is optional.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| id | string, kebab-case | yes | Skill id. Pattern `^[a-z0-9]+(-[a-z0-9]+)*$`. The same pattern as [skill.json](skill-format.md#skilljson). |
| version | schema_version | yes | This skill's own version, `major.minor.patch`. Independent of `blueprint_version` and of `pack_version`. |
| layer | string enum: `org`, `team`, `repo` | yes | Layer this skill was taken from. `org` is the org base. `team` is the team layer. `repo` is the code repo. |
| overrides | string | no | Override marker `<base_id>@<base_version>`. Same pattern as [skill.json overrides](skill-format.md#overrides-and-drift). Omit when this entry is not an override. |
| required | boolean | yes | Whether the resolved set includes this skill. The schema stores the boolean and does not cross-check it against `id` or `layer`. |
| paths | array of string | yes | Globs for files that belong to this skill folder. Each item is non-empty. The array may be empty. Glob syntax is not validated. Hashing uses these globs. |

The schema does not require skill ids to be unique. It does not require a `baseline.skills` key for every `skills` item.

### 2.9 conformance

Required only when the object is present. The object records the last suite result. It has no binding list.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| ran_at | timestamp | yes | When the suite ran. |
| summary | object | yes | Counts. Fixed shape. |
| failing_cases | array of string | yes | Case ids that failed. May be empty. Each id is kebab-case (`known-failure-ratchet`). Uniqueness is not required. |

### 2.10 conformance.summary

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| passed | integer, minimum 0 | yes | Cases that passed. |
| failed | integer, minimum 0 | yes | Cases that failed. |
| skipped | integer, minimum 0 | yes | Cases that were skipped. |

### 2.11 baseline

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| revision | string, non-empty | yes | Opaque label for this baseline. Not interpreted. |
| recorded_at | timestamp | yes | When this baseline was written. The update skill reads this time. |
| skills | object | yes | Map of skill id to `{hash, files}`. May be empty. Keys are kebab-case skill ids. |

### 2.12 baseline.skills entry

The key is the skill id. The value is a fixed object.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| hash | string, pattern `^[0-9a-f]{64}$` | yes | Skill folder hash. Lowercase SHA-256 hex of the skill-folder input defined in section 4. |
| files | object | yes | Map of relative path to that file's hash, same hex pattern. Keys are non-empty, use no backslash, and do not start with a slash. An empty object means no file matched. |

### 2.13 history entry

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| at | timestamp | yes | When the action was recorded. |
| action | string enum: `build`, `update` | yes | Which action this entry records. |
| from_version | schema_version | no | Blueprint version before this action. Omitted on the first build. |
| to_version | schema_version | yes | Blueprint version this action moved toward. |
| report | string, non-empty | yes | Report path relative to the factory root, for example `blueprint/reports/build-2026-12-12.md`. |

## 3. Drift grain

The skill folder is the unit an update classifies. The update compares one skill folder at a time with that skill's baseline entry.

Per-file hashes explain what changed inside the skill folder. They are not a second classification unit. A skill folder is unchanged when its skill folder hash matches the baseline. The file map shows which paths differ when the skill folder hash does not match.

Contracts are checked two ways. `contracts_version` records the contracts version the install was built against. The suite is what shows whether the install still meets that version. The changes log does not replace either check. P10 keeps an update only when it applies cleanly and that skill folder's cases pass afterwards.

## 4. Hashing algorithm

File hashes and skill folder hashes are SHA-256, written as 64 lowercase hex characters.

1. Consider only files that match this skill's `paths` globs. A directory is not a file. The schema does not fix a glob dialect; a file counts when the install treats it as a match for one of those globs.
2. Exclude `blueprint/manifest.json` and `blueprint/CHANGES.md`, even when a glob matches them. Other paths, including files under `blueprint/reports/`, count when a glob matches them.
3. When two skills' globs match the same file, that file is included in each of those skill folders. Each skill folder hashes its own set.
4. Read the file bytes. Convert every CRLF pair (the two bytes CR then LF) to a single LF. A lone CR is left as it is. No other bytes change.
5. The file hash is SHA-256 of those normalized bytes.
6. Build one line per file: the path relative to the factory root, using forward slashes, then one space, then the file hash. There is one space and no other separator.
7. Sort those lines by Unicode code point order of the whole line.
8. Join the sorted lines with LF. Do not add an LF after the last line.
9. The skill folder hash is SHA-256 of that joined text.
10. When no file matches, the skill folder input is empty (zero bytes, not a line that is only LF). SHA-256 of that empty input is `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`.

Rules fixed here, where the contract does not spell them out:

- Only the two-byte sequence CRLF is converted. A lone CR stays.
- The separator between path and hash is one space.
- Lines are sorted by Unicode code point order of the whole line.
- The joined text has no trailing LF.
- Hashes are lowercase hex.
- A skill folder with no matching files hashes the empty input.
- The manifest and `blueprint/CHANGES.md` are excluded.
- Only files matching that skill's `paths` globs are included.
- A file that matches more than one skill is counted in each matching skill folder.

### Worked example

Two files, paths relative to the factory root. The skill id is `example-skill`.

`blueprint/skills/example-skill/a.txt` as stored is the characters `alpha`, then CR LF, then `beta`, then CR LF:

```text
alpha<CR><LF>beta<CR><LF>
```

SHA-256 of those stored bytes, including the CR bytes, is shown only so the normalization is visible. It is not the file hash:

`98ab4d3aeab1e120560e942e2df6a0db1147bf94bafcf1590000ffb3c2b6fc80`

After CRLF is converted to LF, the bytes are `alpha`, LF, `beta`, LF:

```text
alpha<LF>beta<LF>
```

File hash of `blueprint/skills/example-skill/a.txt`:

`e49c81e2d2f84e259d40e2fb8192f3bcd198b355184845d76d8f58807d0d78ee`

`blueprint/skills/example-skill/b.txt` as stored is the characters `gamma`, then LF. There is no CRLF to convert, so the normalized bytes are the same:

```text
gamma<LF>
```

File hash of `blueprint/skills/example-skill/b.txt`:

`ae9a6306a205417afddd14316cc1d0d5e04a98f1be10865dce643925ee070ce2`

The two lines, sorted, with a single space between each path and its hash:

```text
blueprint/skills/example-skill/a.txt e49c81e2d2f84e259d40e2fb8192f3bcd198b355184845d76d8f58807d0d78ee
blueprint/skills/example-skill/b.txt ae9a6306a205417afddd14316cc1d0d5e04a98f1be10865dce643925ee070ce2
```

The hashed skill-folder input is those two lines joined by one LF and no LF after the second hash. In marker form, `<LF>` is the only line feed:

```text
blueprint/skills/example-skill/a.txt e49c81e2d2f84e259d40e2fb8192f3bcd198b355184845d76d8f58807d0d78ee<LF>blueprint/skills/example-skill/b.txt ae9a6306a205417afddd14316cc1d0d5e04a98f1be10865dce643925ee070ce2
```

Skill folder hash:

`44a6e46e0c3770773cb7bf6f4734c863744a3f4de3996f7d99c04c9ea3f8ca28`

A skill folder with no matching files hashes the empty input. That hash is `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`. [manifest-2.json](../schemas/examples/valid/manifest-2.json) records the worked example on `example-skill` and the empty-input hash on the other skills.

## 5. Changes log format

`blueprint/CHANGES.md` is the team's stated intent. The update skill reads it that way. Newest entry first. Each entry is a level-3 heading, then four fixed lines in this order:

```text
### YYYY-MM-DD - <skill id> - <short title>
Changed: ...
Why: ...
Files: ...
Compatible with contracts: yes | no | unsure
```

The date is a calendar date. `<skill id>` is a skill id from the manifest. The four labels stay in that order. `Compatible with contracts` is one of `yes`, `no`, or `unsure`.

Sample, two entries, newest first:

```markdown
### 2026-12-14 - example-skill - Raise the parallel limit
Changed: Raised how many tasks may run at the same time from one to two.
Why: The team asked for more parallel work after the first install.
Files: blueprint/skills/example-skill/limits.txt
Compatible with contracts: yes

### 2026-12-12 - intake - Record the first install
Changed: Wrote the notes for the intake skill.
Why: The first install recorded the org-layer skill.
Files: blueprint/skills/intake/notes.txt
Compatible with contracts: yes
```

## 6. How the pieces are used

The interview writes `options`, including `org_repo`, `team`, `run_modes`, `evidence`, `policies.budget` (the per-run cap), and `paths`. It also writes the other optional `options` fields in section 2.2 when the team answers them.

The install prompt writes `pack_version`, `pointer`, the `skills` array, and the first `baseline`. Each skill entry records `id`, `version`, `layer`, `required`, `paths`, and `overrides` when the folder is an override. `baseline.skills` maps each recorded skill id to `{hash, files}`. A skill folder with no matching files uses the empty-input hash from section 4.

The update skill reads `baseline.recorded_at` and each skill's `version`, compares skill-folder hashes with `baseline.skills`, and reads the changes log as the team's stated intent. It replaces `baseline.skills.<id>.hash` and `baseline.skills.<id>.files` only for skill folders it actually updates. It sets the top-level `blueprint_version` to the target only when every affected skill was updated. A partial update leaves `blueprint_version` as it was and still appends one `history` entry. `history.from_version` and `history.to_version` are blueprint versions. The update skill does not edit the baseline by hand.

## 7. Versioning

The manifest is a v0 contract. `schema_version` and `contracts_version` are `0.1.0` on v0 documents. Nothing has been released, so this rework stays on contracts version `0.1.0`.

`blueprint_version` is the blueprint version. It is a separate semver core string. It is independent of `contracts_version`.

`pack_version` is the pinned pack release, also semver core. It is independent of `blueprint_version` and of `contracts_version`. The pointer file named by `pointer` carries the same kind of pin for routing. The schema does not require the manifest `pack_version` and the pointer `pack_version` to be equal. A pack pin can move while `blueprint_version` stays, and `blueprint_version` can move while the pack pin stays. Each skill's `version` is that skill's own version and is independent of all three.

## Examples that fail

Each invalid fixture breaks one rule. The sibling `.reason.txt` names that rule.

| File | Rule it breaks |
| --- | --- |
| [manifest-1.json](../schemas/examples/invalid/manifest-1.json) | Missing `baseline`. [reason](../schemas/examples/invalid/manifest-1.reason.txt) |
| [manifest-2.json](../schemas/examples/invalid/manifest-2.json) | `skills[].layer` is not `org`, `team`, or `repo`. [reason](../schemas/examples/invalid/manifest-2.reason.txt) |
| [manifest-3.json](../schemas/examples/invalid/manifest-3.json) | `baseline.skills` hash is not 64 lowercase hex characters. [reason](../schemas/examples/invalid/manifest-3.reason.txt) |
