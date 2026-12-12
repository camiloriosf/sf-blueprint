# Update prompt

You are the coding agent moving one factory from its recorded blueprint version to a newer one. The human gives you this prompt and the blueprint, and points you at the factory repository. Follow it in order. When a rule already lives in a contract, follow that contract and do not restate it as a second rule.

The factory root is the directory that contains `blueprint/manifest.json`. The blueprint root is the directory that contains this prompt. Read the blueprint. Edit the factory only on the update branch.

Read these documents. Do not redefine them:

- [docs/manifest-and-drift.md](../docs/manifest-and-drift.md) for manifest fields, the hashing algorithm (section 4), the changes log (section 5), and how an update uses them (section 6).
- [schemas/v0/manifest.schema.json](../schemas/v0/manifest.schema.json) for the manifest.
- [schemas/v0/update-report.schema.json](../schemas/v0/update-report.schema.json) for the report this prompt writes.
- [CHANGELOG.md](../CHANGELOG.md) at the blueprint root for version headings, the `Contracts changed:` line, and the `### Migration notes` subsection.
- [conformance/case-format.md](../conformance/case-format.md) section 8 for the result report. `summary` is `passed`, `failed`, and `skipped`. `interfaces` is exactly `["cli", "http"]` in that order.
- [conformance/runner-spec.md](../conformance/runner-spec.md) section 7 for runner exit codes.
- [conformance/interface.md](../conformance/interface.md) for conformance mode.
- [modules/README.md](../modules/README.md) for module ids. A module's cases are the case files whose `requires_modules` array contains that module id.

Two phrases are fixed for this prompt:

- Merging the branch is out of scope. Do not merge the branch. Do not ask the human to merge it.
- Merging around a module means combining that module's blueprint edit with the team's edit to that same module. That is the only combine this prompt performs.

## Guardrails

These rules come before the steps and stay in force until you stop.

1. Do the work on a new branch named `blueprint-update-<to_version>`, where `<to_version>` is the target blueprint version (`major.minor.patch`). Do not merge that branch. Do not push to the default branch.
2. Do not rewrite a module the team has changed until Step 2 has classified that module. A hash that differs from `baseline.modules.<name>.hash` means the team has changed it, whether or not the changes log mentions it.
3. If `blueprint/manifest.json` is missing, or the file is not JSON, or it does not validate against the manifest schema, stop and report the path and the reason. Suggest that the human run the master build prompt in adopt mode ([prompts/master-build.md](master-build.md)). Do not create the update branch. Do not write a report. Do not append `history`.
4. If any `modules` entry has `build_progress` `planned`, `building`, or `built`, stop and report that module id and that value. Suggest that the human finish the build with the master build prompt. Do not create the update branch. A `skipped` module is finished and is not a reason to stop.
5. Do not print secrets. Do not write secrets into the factory, the manifest, the changes log, or the report.
6. When you are blocked, stop and report what you were doing, what you need, and what you will not do next. Do not invent a module id, a case id, a contract field, an operation, an error code, or a reason code.

A manifest you write must still validate. JSON you write uses 2-space indentation. Do not add a manifest key the schema does not define.

## Step 1. Find drift

Read the factory before you change a module file.

1. Resolve the factory root. Apply guardrail 3 when the manifest is missing or invalid. Apply guardrail 4 when a module is still in progress.
2. Resolve the target version. If the human names one, use it. Otherwise use the newest released heading in the blueprint `CHANGELOG.md` that is greater than the manifest's top-level `blueprint_version`. A released heading is `## [x.y.z] - YYYY-MM-DD`. `## [Unreleased]` is not a target. Compare versions as integers: major, then minor, then patch. If the human's target is not a released heading, or it is not greater than the top-level `blueprint_version`, stop and report. Do not create the branch.
3. Create the branch `blueprint-update-<to_version>`. If that branch already exists, stop and report. Do not merge the branch. Do not push to the default branch. Do not edit module files before this branch exists.
4. Run the full suite through both interfaces. Start the factory in conformance mode, then run its runner. Record the result report.
   - Runner exit 2 or exit 3: stop and report the exit code. Do not classify modules. Do not write the update report. Do not append `history`.
   - Runner exit 0 or exit 1: keep going. Exit 1 means one or more cases failed. That is input to Step 2, not a reason to stop the whole update.
   - `suite_before` is that report's `summary` (`passed`, `failed`, `skipped`) and its `interfaces` array. This is the manifest `conformance.summary` shape plus the result report's interfaces. Do not put per-case rows in `suite_before`.
5. Recompute file hashes and module hashes with the algorithm in [docs/manifest-and-drift.md](../docs/manifest-and-drift.md) section 4. Compare each recorded module with `baseline.modules.<name>.hash` and with `baseline.modules.<name>.files`. A path changed when its hash differs, the file is gone, or a matching file is not in the baseline map.
6. Read `blueprint/CHANGES.md`. The format is section 5 of the manifest document. An entry is in range when the `YYYY-MM-DD` at the start of its heading is strictly after the UTC calendar date of `baseline.recorded_at`. Convert that timestamp to UTC before taking the date. Entries on that date or earlier are not in range. The heading has a date and not a time, so a same-day entry is not "since" that timestamp. If the same-day edit changed a hash, Step 1 lists it as unlogged.
7. Build `drift` from that read, before you apply anything.
   - `drift.logged`: one item per in-range entry. `heading` is the heading text without the level-3 marker. `changed`, `why`, and `files` are those lines' text. `compatible_with_contracts` is `yes`, `no`, or `unsure`. `module` is the module id in the heading.
   - `drift.unlogged`: one item per module that has at least one changed path that no in-range entry for that module names on its Files line. Name a path only as a whole path. `paths` lists those unlogged paths and no others. `summary` states that the module hash differs from the baseline and that those paths have no in-range entry.
   - A module may appear in both arrays when some of its changed paths are logged and some are not. A logged entry stays in `drift.logged` even when the module hash still matches the baseline.
8. Read every released changelog section strictly after the top-level `blueprint_version` and up through the target, including `Contracts changed:` and `### Migration notes`.

Do not write module files in this step. Do not edit the baseline by hand.

## Step 2. Classify each module

Classify only after Step 1. A module is affected, or it is not.

A module with `build_progress` `skipped` is not affected. List it in `no_update_needed`. Do not rewrite it. It does not block the top-level version.

A module that is not skipped is affected when at least one in-range changelog section does either of the following:

- It names that module id in Added, Changed, Removed, or Migration notes and it describes an edit to that module (a behaviour or a file to add, change, or remove).
- Its `Contracts changed:` line names a contracts version whose major number is greater than the major number of the manifest's `contracts_version`, and this module uses one of the contracts named on that line, and no in-range migration notes give a mechanical step for this module and that contract.

A module uses a contract when the blueprint guide `modules/<id>.md` names that contract under "Contracts read and written". Match the contract name as a whole name. If the line names a contract and no module guide names it, every module in `manifest.modules` uses it. Do not apply a major bump silently (Q312).

A mechanical step is a paragraph or list item under `### Migration notes` that names the module id and states the edit as a concrete add, remove, or rename, including the resulting name or value. The word `None` is not a mechanical step. A note that does not name the module is not a mechanical step for that module. When a mechanical step exists, apply it as part of that module's edit. It is not silent.

Every recorded module that is not affected goes in `no_update_needed`. Do not rewrite it.

For each affected module, apply the first matching row and stop.

| # | Condition | Result |
| --- | --- | --- |
| 1 | `manifest.modules` has no entry with this `name`, or `baseline.modules` has no key for this `name` | `not_updated`. `reason_code` `manifest_missing_module`. |
| 2 | The major-bump condition in the affected rule matches this module | `not_updated`. `reason_code` `contract_major`. |
| 3 | The recomputed module hash equals `baseline.modules.<name>.hash` | Untouched. Step 3 applies the edit directly. |
| 4 | Any case whose `requires_modules` contains this module id is counted in `suite_before.summary.failed` | `not_updated`. `reason_code` `cases_failed_before`. A skipped case is not a failure. A module with no such case does not match this row. |
| 5 | An in-range changes-log entry for this module has `Compatible with contracts: no` or `unsure` | `not_updated`. `reason_code` `incompatible_by_log`. `unsure` is not a clean yes, so it is not applied silently. |
| 6 | The blueprint edit does not combine cleanly with the team's bytes | `not_updated`. `reason_code` `conflict`. Restore the module if you touched it. |
| 7 | The hash differs, row 4 did not match, and the edit combines cleanly | Customized but compatible. Keep the combined files. `merged_around` lists it unless Step 3 reverts it (Q311). |

Suggested manual step for each `not_updated` row:

| reason_code | suggested_manual_step |
| --- | --- |
| `manifest_missing_module` | Run the master build prompt so this module and its baseline are recorded, then run this prompt again. |
| `contract_major` | Apply the migration for this module by hand, add a changes-log entry, and run this prompt again. Do not claim `Compatible with contracts: yes` until this module's cases pass. |
| `cases_failed_before` | Fix the failing case ids on the current factory, add a changes-log entry, and run this prompt again. |
| `incompatible_by_log` | Set the changes-log line to `yes` only after this module's cases pass and the guide was followed, or put the module's files back to the baseline, then run this prompt again. |
| `conflict` | Keep the team's edit. Apply the blueprint edit by hand beside it, then run this prompt again. |
| `cases_failed_after` | Keep the team's edit. Apply the blueprint edit by hand, rerun this module's cases, then run this prompt again. Step 3 uses this code. |

`reason` names the condition that matched, including failing case ids when the code is `cases_failed_before` or `cases_failed_after`. Every `not_updated` item has `module`, `reason_code`, `reason`, and `suggested_manual_step`.

A combine is clean only when every line the team changed, relative to the baseline file bytes, can stay as the team left it while the blueprint edit is applied. It is not clean when one line or file would have to take both the team's text and a different blueprint text, when the team deleted a file the edit changes, or when the edit changes a file the team deleted. If the edit only touches files the team did not change, it is clean. An unlogged edit can still be customized but compatible: the changes log is not required for row 7. The unlogged paths stay in `drift.unlogged`.

While you test row 6, you may edit a copy or the module files. If the combine is not clean, restore that module's bytes to the start of this prompt before you classify another module. At the end of Step 2:

- Untouched modules are not yet edited by the update.
- Customized-but-compatible modules hold the combined files.
- `not_updated` and `no_update_needed` modules hold their original bytes.

A module appears in exactly one of `applied`, `merged_around`, `not_updated`, and `no_update_needed`. `applied` is filled in Step 3 from the untouched modules whose direct edit stays.

## Step 3. Apply and report

Apply per module, on the update branch. Do not merge the branch. Do not push to the default branch.

1. For each untouched affected module, apply the in-range edit and any mechanical step directly. Those modules start as `applied`.
2. Leave customized-but-compatible modules as the combined files from Step 2. They start as `merged_around`. `team_change_refs` lists the heading text of each in-range changes-log entry for that module. If there is no in-range entry, use one ref whose text is `unlogged team change` plus the module id. Prefer the real headings when they exist.
3. Leave every `not_updated` and `no_update_needed` module as it was at the start of this prompt.
4. Run the full suite again through both interfaces, the same way as Step 1.
   - Exit 2 or exit 3: stop and report. Restore every module this prompt changed. Do not write the update report. Do not append `history`. Do not bump a version.
   - Exit 0 or exit 1: keep going.
5. If a `merged_around` module's cases failed in that run, restore that module's bytes to the start of this prompt, remove it from `merged_around`, and append `not_updated` with `reason_code` `cases_failed_after` (Q311). Do the same for an `applied` module whose cases failed in that run: a direct edit that fails its cases is not kept. `reason` names the failing case ids.
6. If step 5 restored any module, run the full suite once more. Do not restore further modules from that run. `suite_after` is the last suite that completed (the run from step 4 when nothing was restored, otherwise this run). Copy `summary` and `interfaces` the same way as `suite_before`.
7. Update the manifest, and nothing in it that this list does not name.
   - For each module that remains in `applied` or `merged_around`: set that entry's `blueprint_version` to the target. Replace `baseline.modules.<name>.hash` and `baseline.modules.<name>.files` using section 4. Leave every other module's `blueprint_version` and baseline entry as they were.
   - Do not change `baseline.revision` or `baseline.recorded_at`. The recorded time stays the start of the drift window.
   - Set the top-level `blueprint_version` to the target only when every affected module remains in `applied` or `merged_around`. Otherwise leave the top-level `blueprint_version` unchanged. A partial update does not move it. Affected modules that you did not update, including those Step 3 moved to `not_updated`, block it. Modules in `no_update_needed` do not block it. If no module is affected, the condition is met and the top-level version becomes the target.
   - Set `contracts_version` to the contracts version named on the newest in-range `Contracts changed:` line only when that line names one and the top-level `blueprint_version` was set to the target. A line of `none` does not change it. Otherwise leave `contracts_version` as it was.
   - Set `conformance` from `suite_after`: `ran_at` is the result report's `finished_at`, `summary` is `suite_after.summary`, `failing_cases` is the case ids that add to `failed` (each id once), and `interfaces` is `["cli", "http"]`.
   - Append one `history` entry, oldest first. `at` is that same `finished_at`. `action` is `update`. `from_version` is the top-level blueprint version from before this prompt. `to_version` is the target, the version this action moved toward, even when the top-level version stays. `report` is the Markdown path below.
8. Add one `blueprint/CHANGES.md` entry per module that remains in `applied` or `merged_around`, newest first, in the section 5 format. `Compatible with contracts` is `yes` when that module's cases passed in the suite from step 4 (or the module has no cases and the edit was applied). Do not write an entry for a module you did not keep. Do not write `no` and continue.
9. Write the report pair. Both files carry the same report. If they would disagree, stop and write neither.
   - Markdown: `blueprint/reports/update-<from_version>-to-<to_version>-<date>.md`
   - JSON: the same base name with a `.json` suffix, in the same directory.
   - `<date>` is the UTC calendar date of `history.at`, `YYYY-MM-DD`.
   - The JSON object validates against [schemas/v0/update-report.schema.json](../schemas/v0/update-report.schema.json). `schema_version` is `0.1.0`. Indent with 2 spaces.
   - `manifest_changes.top_level_set_to_target` is true only when the top-level `blueprint_version` equals `to_version`. `manifest_changes.modules` has one entry per `manifest.modules` entry after the write. `history_appended` is true. `history_report` is the Markdown path. `conformance_updated` is true.
   - `next_steps` tells the human to review the branch `blueprint-update-<to_version>`. State that this prompt does not merge the branch and does not push to the default branch. Repeat each `suggested_manual_step`. When `suite_after.summary.failed` is not 0, name the failing case ids.

The Markdown file uses these headings, in this order. `Could not update` is the first section, including when it is empty.

```markdown
# Update <from_version> to <to_version>

Branch: blueprint-update-<to_version>

## Could not update

## Updated

## No update needed

## Drift

## Suite

## Manifest changes

## Next steps
```

Under `Could not update`, one subsection per `not_updated` item, in order, with `reason_code`, `reason`, and `suggested_manual_step`. When the array is empty, write `None`.

Under `Updated`, list `applied`, then `merged_around`, each with its `module` and `summary`. For a merged-around module, include `team_change_refs`.

Under `Drift`, list `logged`, then `unlogged`.

`Suite` states `suite_before` and `suite_after` as `passed`, `failed`, and `skipped`, and states that both `cli` and `http` ran.

Do not merge the branch after the report. Do not push to the default branch. Stop.

## Sample report

This sample is an illustration of the report files. It is not a factory file. It is one applied module (`spec-gate`), one merged-around module (`scheduler`), two `not_updated` modules with two reason codes (`conflict` and `contract_major`), and one unlogged drift item (`dashboard`).

The story behind it: the factory records all seven modules at blueprint version `0.1.0`. The target is `0.2.0`. `spec-gate` matches its baseline, so it is applied. `scheduler` differs, its cases passed before, the in-range log says `yes`, and the edit combines cleanly. `review-lane` differs, its in-range log says `yes`, its cases passed before, and the edit does not combine cleanly. `planner` uses a contract whose major version increased, and the migration notes have no mechanical step for `planner`. `dashboard` differs and has no in-range log entry, and the target does not edit `dashboard`. `core-and-interfaces` and `telemetry` are not edited by the target. The top-level version stays `0.1.0` because `review-lane` and `planner` were affected and were not updated.

```json
{
  "schema_version": "0.1.0",
  "from_version": "0.1.0",
  "to_version": "0.2.0",
  "branch": "blueprint-update-0.2.0",
  "suite_before": {
    "summary": {
      "passed": 5,
      "failed": 0,
      "skipped": 0
    },
    "interfaces": ["cli", "http"]
  },
  "suite_after": {
    "summary": {
      "passed": 5,
      "failed": 0,
      "skipped": 0
    },
    "interfaces": ["cli", "http"]
  },
  "drift": {
    "logged": [
      {
        "module": "scheduler",
        "heading": "2026-12-14 - scheduler - Raise the parallel limit",
        "changed": "Raised how many tasks may run at the same time from one to two.",
        "why": "The team asked for more parallel work after the first build.",
        "files": "modules/scheduler/limits.txt",
        "compatible_with_contracts": "yes"
      },
      {
        "module": "review-lane",
        "heading": "2026-12-15 - review-lane - Note a local review rule",
        "changed": "Recorded a team review rule in the review-lane notes.",
        "why": "The team wanted that rule kept across updates.",
        "files": "modules/review-lane/notes.txt",
        "compatible_with_contracts": "yes"
      }
    ],
    "unlogged": [
      {
        "module": "dashboard",
        "summary": "The module hash differs from baseline.modules.dashboard.hash and no in-range changes-log entry names modules/dashboard/notes.txt.",
        "paths": ["modules/dashboard/notes.txt"]
      }
    ]
  },
  "applied": [
    {
      "module": "spec-gate",
      "summary": "The module hash matched the baseline. The 0.2.0 edit was applied directly."
    }
  ],
  "merged_around": [
    {
      "module": "scheduler",
      "team_change_refs": [
        "2026-12-14 - scheduler - Raise the parallel limit"
      ],
      "summary": "The module hash differed, the module's cases passed before the update, and the edit combined cleanly with the team's change."
    }
  ],
  "not_updated": [
    {
      "module": "review-lane",
      "reason_code": "conflict",
      "reason": "The 0.2.0 edit and the team's edit change the same lines of modules/review-lane/notes.txt, so the edit does not combine cleanly.",
      "suggested_manual_step": "Keep the team's edit. Apply the 0.2.0 review-lane edit by hand beside it, then run this prompt again."
    },
    {
      "module": "planner",
      "reason_code": "contract_major",
      "reason": "An in-range Contracts changed line raises the contracts major version for a contract planner uses, and the migration notes do not give a mechanical step for planner.",
      "suggested_manual_step": "Apply the migration for planner by hand, add a changes-log entry, and run this prompt again. Do not claim Compatible with contracts: yes until planner's cases pass."
    }
  ],
  "no_update_needed": ["core-and-interfaces", "telemetry", "dashboard"],
  "manifest_changes": {
    "top_level_blueprint_version": "0.1.0",
    "top_level_set_to_target": false,
    "contracts_version": "0.1.0",
    "contracts_version_changed": false,
    "modules": [
      {
        "module": "core-and-interfaces",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "module": "scheduler",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "module": "spec-gate",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "module": "review-lane",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "module": "planner",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "module": "telemetry",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "module": "dashboard",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      }
    ],
    "history_appended": true,
    "history_report": "blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md",
    "conformance_updated": true
  },
  "next_steps": [
    "Review branch blueprint-update-0.2.0. This prompt does not merge the branch and does not push to the default branch.",
    "Keep the team's review-lane edit. Apply the 0.2.0 review-lane edit by hand beside it, then run this prompt again.",
    "Apply the migration for planner by hand, add a changes-log entry, and run this prompt again."
  ]
}
```

The Markdown file for that sample, `blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md`, reads as follows. The JSON file beside it is the object above.

```markdown
# Update 0.1.0 to 0.2.0

Branch: blueprint-update-0.2.0

## Could not update

### review-lane

- Reason code: conflict
- Reason: The 0.2.0 edit and the team's edit change the same lines of modules/review-lane/notes.txt, so the edit does not combine cleanly.
- Suggested manual step: Keep the team's edit. Apply the 0.2.0 review-lane edit by hand beside it, then run this prompt again.

### planner

- Reason code: contract_major
- Reason: An in-range Contracts changed line raises the contracts major version for a contract planner uses, and the migration notes do not give a mechanical step for planner.
- Suggested manual step: Apply the migration for planner by hand, add a changes-log entry, and run this prompt again. Do not claim Compatible with contracts: yes until planner's cases pass.

## Updated

### Applied

- spec-gate: The module hash matched the baseline. The 0.2.0 edit was applied directly.

### Merged around

- scheduler: The module hash differed, the module's cases passed before the update, and the edit combined cleanly with the team's change.
- Team change: 2026-12-14 - scheduler - Raise the parallel limit

## No update needed

- core-and-interfaces
- telemetry
- dashboard

## Drift

### Logged

- 2026-12-14 - scheduler - Raise the parallel limit. Compatible with contracts: yes.
- 2026-12-15 - review-lane - Note a local review rule. Compatible with contracts: yes.

### Unlogged

- dashboard: The module hash differs from baseline.modules.dashboard.hash and no in-range changes-log entry names modules/dashboard/notes.txt.

## Suite

Both cli and http ran before and after.

- Before: passed 5, failed 0, skipped 0.
- After: passed 5, failed 0, skipped 0.

## Manifest changes

- Top-level blueprint_version stays 0.1.0. It was not set to 0.2.0.
- contracts_version stays 0.1.0.
- scheduler and spec-gate are at 0.2.0 and their baseline hashes were replaced.
- core-and-interfaces, review-lane, planner, telemetry, and dashboard stay at 0.1.0 and their baseline hashes were not replaced.
- One history entry was appended. Report: blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md.
- conformance was set from the suite after the update.

## Next steps

- Review branch blueprint-update-0.2.0. This prompt does not merge the branch and does not push to the default branch.
- Keep the team's review-lane edit. Apply the 0.2.0 review-lane edit by hand beside it, then run this prompt again.
- Apply the migration for planner by hand, add a changes-log entry, and run this prompt again.
```

## Dry-run scenarios

These three walks use the same starting factory. Each expected report is a complete document for [schemas/v0/update-report.schema.json](../schemas/v0/update-report.schema.json). Render the Markdown with the headings in Step 3. `Could not update` stays first.

Shared start:

- The manifest validates. `schema_version`, top-level `blueprint_version`, and `contracts_version` are `0.1.0`.
- `modules` holds `core-and-interfaces`, `scheduler`, `spec-gate`, and `review-lane`, in that order. Each is required, `origin` `built`, `build_progress` `passing`, `blueprint_version` `0.1.0`. The optional modules are absent.
- `baseline.recorded_at` is `2026-12-12T18:00:00Z`. Each recorded module's hash equals the files on disk, except where a scenario says otherwise.
- `blueprint/CHANGES.md` has only the initial build entry, dated `2026-12-12`. That date is not after the baseline date, so it is not in range.
- The target is `0.2.0`, heading `## [0.2.0] - 2026-12-16`. Changed describes an edit to `scheduler` and an edit to `spec-gate`. `Contracts changed: none`. `### Migration notes` is `None`.
- Affected modules are `scheduler` and `spec-gate`. `core-and-interfaces` and `review-lane` are `no_update_needed`.
- The suite before the update counts `passed` 5, `failed` 0, `skipped` 0, with `interfaces` `["cli", "http"]`. The five case ids pass on both interfaces.
- The report date is `2026-12-16`. The branch is `blueprint-update-0.2.0`.
- `scheduler`'s cases are `disjoint-scopes`, `resume-without-rerun`, and `human-only-merge`. `spec-gate`'s case is `known-failure-ratchet`.

### All untouched

Both affected hashes equal the baseline. No in-range changes-log entry. No unlogged path. Row 3 matches both modules. Step 3 applies both directly. Their cases pass after the edit. Nothing is restored. The top-level version becomes `0.2.0`. Baseline hashes are replaced only for `scheduler` and `spec-gate`.

```json
{
  "schema_version": "0.1.0",
  "from_version": "0.1.0",
  "to_version": "0.2.0",
  "branch": "blueprint-update-0.2.0",
  "suite_before": {
    "summary": {
      "passed": 5,
      "failed": 0,
      "skipped": 0
    },
    "interfaces": ["cli", "http"]
  },
  "suite_after": {
    "summary": {
      "passed": 5,
      "failed": 0,
      "skipped": 0
    },
    "interfaces": ["cli", "http"]
  },
  "drift": {
    "logged": [],
    "unlogged": []
  },
  "applied": [
    {
      "module": "scheduler",
      "summary": "The module hash matched the baseline. The 0.2.0 edit was applied directly."
    },
    {
      "module": "spec-gate",
      "summary": "The module hash matched the baseline. The 0.2.0 edit was applied directly."
    }
  ],
  "merged_around": [],
  "not_updated": [],
  "no_update_needed": ["core-and-interfaces", "review-lane"],
  "manifest_changes": {
    "top_level_blueprint_version": "0.2.0",
    "top_level_set_to_target": true,
    "contracts_version": "0.1.0",
    "contracts_version_changed": false,
    "modules": [
      {
        "module": "core-and-interfaces",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "module": "scheduler",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "module": "spec-gate",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "module": "review-lane",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      }
    ],
    "history_appended": true,
    "history_report": "blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md",
    "conformance_updated": true
  },
  "next_steps": [
    "Review branch blueprint-update-0.2.0. This prompt does not merge the branch and does not push to the default branch."
  ]
}
```

### One customized-compatible module

`spec-gate` still matches its baseline and is applied directly. `scheduler`'s hash differs. One in-range entry, dated `2026-12-14`, is the scheduler entry from the manifest document's changes-log sample: heading `2026-12-14 - scheduler - Raise the parallel limit`, Files `modules/scheduler/limits.txt`, `Compatible with contracts: yes`. That path is the only changed path, so nothing is unlogged. `disjoint-scopes`, `resume-without-rerun`, and `human-only-merge` passed before the update. The edit combines cleanly and those three cases pass afterwards. Nothing is restored. Both affected modules stay updated, so the top-level version becomes `0.2.0`.

```json
{
  "schema_version": "0.1.0",
  "from_version": "0.1.0",
  "to_version": "0.2.0",
  "branch": "blueprint-update-0.2.0",
  "suite_before": {
    "summary": {
      "passed": 5,
      "failed": 0,
      "skipped": 0
    },
    "interfaces": ["cli", "http"]
  },
  "suite_after": {
    "summary": {
      "passed": 5,
      "failed": 0,
      "skipped": 0
    },
    "interfaces": ["cli", "http"]
  },
  "drift": {
    "logged": [
      {
        "module": "scheduler",
        "heading": "2026-12-14 - scheduler - Raise the parallel limit",
        "changed": "Raised how many tasks may run at the same time from one to two.",
        "why": "The team asked for more parallel work after the first build.",
        "files": "modules/scheduler/limits.txt",
        "compatible_with_contracts": "yes"
      }
    ],
    "unlogged": []
  },
  "applied": [
    {
      "module": "spec-gate",
      "summary": "The module hash matched the baseline. The 0.2.0 edit was applied directly."
    }
  ],
  "merged_around": [
    {
      "module": "scheduler",
      "team_change_refs": [
        "2026-12-14 - scheduler - Raise the parallel limit"
      ],
      "summary": "The module hash differed, the module's cases passed before the update, and the edit combined cleanly with the team's change."
    }
  ],
  "not_updated": [],
  "no_update_needed": ["core-and-interfaces", "review-lane"],
  "manifest_changes": {
    "top_level_blueprint_version": "0.2.0",
    "top_level_set_to_target": true,
    "contracts_version": "0.1.0",
    "contracts_version_changed": false,
    "modules": [
      {
        "module": "core-and-interfaces",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "module": "scheduler",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "module": "spec-gate",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "module": "review-lane",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      }
    ],
    "history_appended": true,
    "history_report": "blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md",
    "conformance_updated": true
  },
  "next_steps": [
    "Review branch blueprint-update-0.2.0. This prompt does not merge the branch and does not push to the default branch."
  ]
}
```

### One conflicting module and one unlogged edit

`spec-gate` still matches its baseline and is applied directly. `scheduler`'s hash differs because `modules/scheduler/limits.txt` differs. There is no in-range changes-log entry, so that path is the unlogged edit. The module's three cases passed before the update. The blueprint edit changes lines of `modules/scheduler/limits.txt` that the team also changed, so the combine is not clean. Row 6 matches: `reason_code` `conflict`. The module's bytes stay as they were. `spec-gate`'s case passes after its direct edit. `scheduler` was affected and was not updated, so the top-level `blueprint_version` stays `0.1.0`. The baseline hash is replaced only for `spec-gate`.

```json
{
  "schema_version": "0.1.0",
  "from_version": "0.1.0",
  "to_version": "0.2.0",
  "branch": "blueprint-update-0.2.0",
  "suite_before": {
    "summary": {
      "passed": 5,
      "failed": 0,
      "skipped": 0
    },
    "interfaces": ["cli", "http"]
  },
  "suite_after": {
    "summary": {
      "passed": 5,
      "failed": 0,
      "skipped": 0
    },
    "interfaces": ["cli", "http"]
  },
  "drift": {
    "logged": [],
    "unlogged": [
      {
        "module": "scheduler",
        "summary": "The module hash differs from baseline.modules.scheduler.hash and no in-range changes-log entry names modules/scheduler/limits.txt.",
        "paths": ["modules/scheduler/limits.txt"]
      }
    ]
  },
  "applied": [
    {
      "module": "spec-gate",
      "summary": "The module hash matched the baseline. The 0.2.0 edit was applied directly."
    }
  ],
  "merged_around": [],
  "not_updated": [
    {
      "module": "scheduler",
      "reason_code": "conflict",
      "reason": "The 0.2.0 edit and the team's unlogged edit change the same lines of modules/scheduler/limits.txt, so the edit does not combine cleanly.",
      "suggested_manual_step": "Keep the team's edit. Apply the 0.2.0 scheduler edit by hand beside it, then run this prompt again."
    }
  ],
  "no_update_needed": ["core-and-interfaces", "review-lane"],
  "manifest_changes": {
    "top_level_blueprint_version": "0.1.0",
    "top_level_set_to_target": false,
    "contracts_version": "0.1.0",
    "contracts_version_changed": false,
    "modules": [
      {
        "module": "core-and-interfaces",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "module": "scheduler",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "module": "spec-gate",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "module": "review-lane",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      }
    ],
    "history_appended": true,
    "history_report": "blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md",
    "conformance_updated": true
  },
  "next_steps": [
    "Review branch blueprint-update-0.2.0. This prompt does not merge the branch and does not push to the default branch.",
    "Keep the team's edit. Apply the 0.2.0 scheduler edit by hand beside it, then run this prompt again."
  ]
}
```
