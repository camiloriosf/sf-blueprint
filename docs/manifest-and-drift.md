# Manifest and drift

The manifest is the factory's record of what was built, which options were chosen, how far each module got, and the baseline an update compares against. Practice P10 is to log every post-build change and to detect drift before an update. See [P10](../playbook/P10-log-changes-and-detect-drift.md).

Schema: [schemas/v0/manifest.schema.json](../schemas/v0/manifest.schema.json).

Examples: [schemas/examples/valid/manifest-1.json](../schemas/examples/valid/manifest-1.json) (finished build) and [schemas/examples/valid/manifest-2.json](../schemas/examples/valid/manifest-2.json) (adopted module, partial update).

## 1. Location

A built factory keeps three paths in a `blueprint/` folder at the factory root:

| Path | Role |
| --- | --- |
| `blueprint/manifest.json` | The manifest document. Validated against the schema above. |
| `blueprint/CHANGES.md` | The changes log. Newest entry first. |
| `blueprint/reports/` | Reports named by history entries, for example `blueprint/reports/build-2026-12-12.md`. |

Paths inside the manifest are relative to the factory root and use forward slashes.

## 2. Field reference

Conventions match the other v0 contracts. The document is one JSON object. `schema_version` is required. Unknown keys are rejected except inside `extensions`. Every object with a fixed shape has `additionalProperties: false`. String values on `options` are opaque team labels: the schema does not interpret them. Times are RFC 3339 date-times with a timezone offset, the same `timestamp` definition as the other contracts. Version fields are semver core strings `major.minor.patch` (no pre-release and no build suffix), the same pattern as `schema_version`.

`conformance` is optional. It is absent until the first suite run, including during a build and on resume.

### 2.1 Manifest

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| schema_version | schema_version | yes | Contracts version of this document. v0 documents carry `0.1.0`. |
| blueprint_version | schema_version | yes | Factory blueprint version. Independent of `contracts_version` and of each module's `blueprint_version`. Moves to an update's target only when every affected module was updated. |
| contracts_version | schema_version | yes | Contracts version the factory was built against. v0 carries `0.1.0`. Not tied to `blueprint_version`. |
| options | object | yes | Setup-interview answers. Fixed shape. Every property inside it is optional. An empty object is valid. |
| modules | array of module | yes | Modules this factory records. May be empty. Each item has its own `blueprint_version`. |
| conformance | object | no | Last suite result. Omit until the first suite run. Fixed shape when present. |
| baseline | object | yes | Drift baseline. Fixed shape. |
| history | array of history entry | yes | Build and update records, oldest first (each action is appended). May be empty. |
| extensions | object, free shape | no | Team-specific fields. Readers ignore keys they do not know. |

### 2.2 options

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| harness | string, non-empty | no | Opaque team label. |
| models | object | no | Opaque labels for builder and reviewers. Fixed shape. |
| implementation_language | string, non-empty | no | Opaque team label. |
| runner_language | string, non-empty | no | Opaque team label. |
| repo_host | string, non-empty | no | Opaque team label. |
| tracker | string, non-empty | no | Opaque team label. |
| ci | string, non-empty | no | Opaque team label. |
| storage | string, non-empty | no | Opaque team label. |
| modules | array of module name | no | Module names selected for this factory. Each item is one of the seven ids in the module table. |
| policies | object | no | Limits. Fixed shape. Every property inside it is optional. |
| paths | object | no | Factory location and the agent instructions file. Fixed shape. |

### 2.3 options.models

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| builder | string, non-empty | no | Opaque team label for the builder. |
| reviewers | array of string, non-empty items | no | Opaque team labels for reviewers. Not a list of reviewer records. |

### 2.4 options.policies

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| max_parallel | integer, minimum 1 | no | How many tasks may run at the same time. |
| reviewers | integer, minimum 1 | no | How many reviewers must take part. A count, not a list. |
| review_mode | string enum: `all_must_pass` | no | The only v0 review mode. |
| max_attempts | integer, minimum 1 | no | Ceiling on attempts for one task. |
| budget | object | no | Optional ceilings. Fixed shape. An empty object adds no ceilings. |

### 2.5 options.policies.budget

Money uses the shared `money` shape (`amount` plus a three-letter currency code). See [Contracts](contracts.md).

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| max_cost | money | no | Ceiling on spend. |
| max_tokens | integer, minimum 0 | no | Ceiling on tokens. |
| max_wall_minutes | integer, minimum 0 | no | Ceiling on wall-clock minutes. |

### 2.6 options.paths

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| factory_root | string, non-empty | no | Opaque path label for the factory root. |
| agent_instructions_file | string, non-empty | no | Path of the agent instructions file, relative to the factory root. |

### 2.7 modules

Each array item is a fixed object. All six fields are required on the item.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| name | string enum | yes | One of `core-and-interfaces`, `scheduler`, `spec-gate`, `review-lane`, `planner`, `telemetry`, `dashboard`. The first four are the required modules. The last three are optional. |
| required | boolean | yes | Whether this module is required. The schema stores the boolean and does not cross-check it against `name`. |
| origin | string enum: `built`, `adopted` | yes | `built`: written by the build. `adopted`: taken from an existing factory. |
| paths | array of string | yes | Globs for files that belong to this module. Each item is non-empty. The array may be empty when the module is skipped. Glob syntax is not validated. |
| build_progress | string enum: `planned`, `building`, `built`, `passing`, `skipped` | yes | How far this module is. A resume continues at the first module whose value is not `passing`. |
| blueprint_version | schema_version | yes | Blueprint version this module actually reached. May differ across modules after a partial update. |

### 2.8 conformance

Required only when the object is present.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| ran_at | timestamp | yes | When the suite ran. |
| summary | object | yes | Counts. Fixed shape. |
| failing_cases | array of string | yes | Case ids that failed. May be empty. Each id is kebab-case (`known-failure-ratchet`). Uniqueness is not required. |
| interfaces | array of string, minimum 1, unique | yes | Each item is `cli` or `http`. |

### 2.9 conformance.summary

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| passed | integer, minimum 0 | yes | Cases that passed. |
| failed | integer, minimum 0 | yes | Cases that failed. |
| skipped | integer, minimum 0 | yes | Cases that were skipped. |

### 2.10 baseline

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| revision | string, non-empty | yes | Opaque label for this baseline. Not interpreted. |
| recorded_at | timestamp | yes | When this baseline was written. The update prompt reads this time. |
| modules | object | yes | Map of module name to `{hash, files}`. May be empty. Keys may be names outside the v0 list. Keys must be non-empty. |

### 2.11 baseline.modules entry

The key is the module name. The value is a fixed object.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| hash | string, pattern `^[0-9a-f]{64}$` | yes | Module hash. Lowercase SHA-256 hex of the module input defined in section 4. |
| files | object | yes | Map of relative path to that file's hash, same hex pattern. Keys are non-empty, use no backslash, and do not start with a slash. An empty object means no file matched. |

### 2.12 history entry

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| at | timestamp | yes | When the action was recorded. |
| action | string enum: `build`, `update` | yes | Which action this entry records. |
| from_version | schema_version | no | Blueprint version before this action. Omitted on the first build. |
| to_version | schema_version | yes | Blueprint version this action moved toward. |
| report | string, non-empty | yes | Report path relative to the factory root, for example `blueprint/reports/build-2026-12-12.md`. |

## 3. Drift grain

The module is the unit an update classifies. The update compares one module at a time with that module's baseline entry.

Per-file hashes explain what changed inside the module. They are not a second classification unit. A module is unchanged when its module hash matches the baseline. The file map shows which paths differ when the module hash does not match.

Contracts are checked two ways. `contracts_version` records the contracts version the factory was built against. The suite is what shows whether the factory still meets that version. The changes log does not replace either check. P10 keeps an update only when it applies cleanly and that module's cases pass afterwards.

## 4. Hashing algorithm

File hashes and module hashes are SHA-256, written as 64 lowercase hex characters.

1. Consider only files that match this module's `paths` globs. A directory is not a file. The schema does not fix a glob dialect; a file counts when the factory treats it as a match for one of those globs.
2. Exclude `blueprint/manifest.json` and `blueprint/CHANGES.md`, even when a glob matches them. Other paths, including files under `blueprint/reports/`, count when a glob matches them.
3. When two modules' globs match the same file, that file is included in each of those modules. Each module hashes its own set.
4. Read the file bytes. Convert every CRLF pair (the two bytes CR then LF) to a single LF. A lone CR is left as it is. No other bytes change.
5. The file hash is SHA-256 of those normalized bytes.
6. Build one line per file: the path relative to the factory root, using forward slashes, then one space, then the file hash. There is one space and no other separator.
7. Sort those lines by Unicode code point order of the whole line.
8. Join the sorted lines with LF. Do not add an LF after the last line.
9. The module hash is SHA-256 of that joined text.
10. When no file matches, the module input is empty (zero bytes, not a line that is only LF). SHA-256 of that empty input is `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`.

Rules fixed here, where the contract does not spell them out:

- Only the two-byte sequence CRLF is converted. A lone CR stays.
- The separator between path and hash is one space.
- Lines are sorted by Unicode code point order of the whole line.
- The joined text has no trailing LF.
- Hashes are lowercase hex.
- A module with no matching files hashes the empty input.
- The manifest and `blueprint/CHANGES.md` are excluded.
- Only files matching that module's `paths` globs are included.
- A file that matches more than one module is counted in each matching module.

### Worked example

Two files, paths relative to the factory root.

`modules/scheduler/a.txt` as stored is the characters `alpha`, then CR LF, then `beta`, then CR LF:

```text
alpha<CR><LF>beta<CR><LF>
```

SHA-256 of those stored bytes, including the CR bytes, is shown only so the normalization is visible. It is not the file hash:

`98ab4d3aeab1e120560e942e2df6a0db1147bf94bafcf1590000ffb3c2b6fc80`

After CRLF is converted to LF, the bytes are `alpha`, LF, `beta`, LF:

```text
alpha<LF>beta<LF>
```

File hash of `modules/scheduler/a.txt`:

`e49c81e2d2f84e259d40e2fb8192f3bcd198b355184845d76d8f58807d0d78ee`

`modules/scheduler/b.txt` as stored is the characters `gamma`, then LF. There is no CRLF to convert, so the normalized bytes are the same:

```text
gamma<LF>
```

File hash of `modules/scheduler/b.txt`:

`ae9a6306a205417afddd14316cc1d0d5e04a98f1be10865dce643925ee070ce2`

The two lines, sorted, with a single space between each path and its hash:

```text
modules/scheduler/a.txt e49c81e2d2f84e259d40e2fb8192f3bcd198b355184845d76d8f58807d0d78ee
modules/scheduler/b.txt ae9a6306a205417afddd14316cc1d0d5e04a98f1be10865dce643925ee070ce2
```

The hashed module input is those two lines joined by one LF and no LF after the second hash. In marker form, `<LF>` is the only line feed:

```text
modules/scheduler/a.txt e49c81e2d2f84e259d40e2fb8192f3bcd198b355184845d76d8f58807d0d78ee<LF>modules/scheduler/b.txt ae9a6306a205417afddd14316cc1d0d5e04a98f1be10865dce643925ee070ce2
```

Module hash:

`0be9ba4df9f80d1f870f1828fb899c555ecdd214ea4264ca7f5c4d8207fc347b`

## 5. Changes log format

`blueprint/CHANGES.md` is the team's stated intent. The update prompt reads it that way. Newest entry first. Each entry is a level-3 heading, then four fixed lines in this order:

```text
### YYYY-MM-DD - <module> - <short title>
Changed: ...
Why: ...
Files: ...
Compatible with contracts: yes | no | unsure
```

The date is a calendar date. `<module>` is a module id from the manifest. The four labels stay in that order. `Compatible with contracts` is one of `yes`, `no`, or `unsure`.

Sample, two entries, newest first:

```markdown
### 2026-12-14 - scheduler - Raise the parallel limit
Changed: Raised how many tasks may run at the same time from one to two.
Why: The team asked for more parallel work after the first build.
Files: modules/scheduler/limits.txt
Compatible with contracts: yes

### 2026-12-12 - core-and-interfaces - Record the first build
Changed: Wrote the notes that describe the two interfaces.
Why: The first build created the core module.
Files: modules/core-and-interfaces/notes.txt
Compatible with contracts: yes
```

## 6. How the pieces are used

The master build prompt writes `blueprint/manifest.json`, writes the first `blueprint/CHANGES.md` entry, and adds the paragraph in [prompts/agent-instructions-snippet.md](../prompts/agent-instructions-snippet.md) to the factory's agent instructions file. It sets `build_progress` on each selected module as the build moves through `planned`, `building`, `built`, and `passing`. At the end it writes `blueprint_version`, `options`, the modules with origin `built` or `adopted`, the last conformance result, the baseline revision and hashes, and a `history` entry whose action is `build`. A resume continues at the first module whose `build_progress` is not `passing`.

The update prompt reads `baseline.recorded_at` and each module's `blueprint_version`, compares module hashes, and reads the changes log as the team's stated intent. It bumps `blueprint_version` and the baseline hashes only for modules it actually updates. It sets the top-level `blueprint_version` to the target only when every affected module was updated. It appends one `history` entry. It never edits the baseline by hand.

## 7. Versioning

The manifest is a v0 contract. `schema_version` and `contracts_version` are `0.1.0` on v0 documents. `blueprint_version` is a separate semver core string and is not tied to the contracts version.

