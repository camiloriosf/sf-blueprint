---
name: Update
description: Find drift, preserve a customization including a team override, and pin the resolved skill set into the code repo on a draft PR.
---

# Update

## Intent

Find drift, preserve a customization including a team override, and pin the resolved skill set into the code repo on a draft PR.

## Inputs

- The manifest at `blueprint/manifest.json`. The factory root is the directory that contains that file. The shape is [schemas/v0/manifest.schema.json](../../schemas/v0/manifest.schema.json). Field rules, the hashing algorithm, the changes log, and how an update uses them are in [docs/manifest-and-drift.md](../../docs/manifest-and-drift.md).
- The pointer at `blueprint/pointer.json`. The shape is [schemas/v0/pointer.schema.json](../../schemas/v0/pointer.schema.json). `pack_version` and the owning teams are defined in [docs/routing.md](../../docs/routing.md).
- `blueprint/CHANGES.md`. The format is [section 5](../../docs/manifest-and-drift.md#5-changes-log-format).
- `CHANGELOG.md` at the repository root, for released version headings, the `Contracts changed:` line, and the `### Migration notes` subsection.
- Skill folders already present. In the code repo they live under `blueprint/skills/`. Team overrides and the org base are the layers in [docs/skill-format.md](../../docs/skill-format.md#lookup-order). This skill does not retrieve skill folders from outside the files already present.
- Evals, when the repo has them. The pack's cases are in [evals/cases/](../../evals/cases/README.md). When the repo has no evals, this skill does not invent any.

The report this skill writes is [schemas/v0/update-report.schema.json](../../schemas/v0/update-report.schema.json). Three mock walks are in [dry-run.md](dry-run.md).

A run that follows this skill records per-run caps on time, tokens, and cost in the run report. This skill does not write that report.

## Outputs

- One report pair. Both files carry the same report. The Markdown file is `blueprint/reports/update-<from_version>-to-<to_version>-<date>.md`. The JSON file is the same base name with a `.json` suffix, in the same directory. `<date>` is the UTC calendar date of the history `at` value, `YYYY-MM-DD`. `schema_version` is `0.1.0`. JSON uses 2-space indentation.
- Manifest fields named in step 3, and nothing else. A manifest this skill writes still validates. Do not add a key the manifest schema does not define.
- One `blueprint/CHANGES.md` entry per skill that remains in `applied` or `merged_around`.
- The pinned skill set under `blueprint/skills/`, for skills this step writes. A preserved customization is not overwritten.
- A draft change request on the branch `blueprint-update-<to_version>`.
- On the blocked path only: the work order `state` and `updated_at`, when that file already exists.

## Guardrails

These rules come before the steps and stay in force until this skill stops.

1. Do the work on a new branch named `blueprint-update-<to_version>`, where `<to_version>` is the target blueprint version (`major.minor.patch`). Do not merge that branch. Do not mark the change request ready. Do not push to the default branch.
2. Do not rewrite a skill the team has changed until step 2 has classified that skill. A hash that differs from `baseline.skills.<id>.hash` means the team has changed it, whether or not the changes log mentions it. A team override is a customization to preserve. Do not overwrite that folder.
3. If `blueprint/manifest.json` is missing, or the file is not JSON, or it does not validate against the manifest schema, stop and report the path and the reason. Do not create the update branch. Do not write a report. Do not append `history`.
4. Do not write secrets into the code repo, the manifest, the changes log, or the report.
5. When this skill is blocked, stop and report what it was doing, what it needs, and what it will not do next. Do not invent a skill id, a contract field, or a reason code.
6. Do not retrieve skill folders over the network. Read files already present. Later runs read skill bodies only from `blueprint/skills/`.

The manifest on this base has no build-progress field. This skill does not stop for a missing progress value.

## Step 1. Find drift

Read the code repo before changing a skill folder.

1. Resolve the factory root. Apply guardrail 3 when the manifest is missing or invalid.
2. Resolve the target version. If the run names one, use it. Otherwise use the newest released heading in `CHANGELOG.md` that is greater than the manifest's top-level `blueprint_version`. A released heading is `## [x.y.z] - YYYY-MM-DD`. `## [Unreleased]` is not a target. Compare versions as integers: major, then minor, then patch. If the named target is not a released heading, or it is not greater than the top-level `blueprint_version`, stop and report. Do not create the branch.
3. Create the branch `blueprint-update-<to_version>`. If that branch already exists, stop and report. Do not merge the branch. Do not push to the default branch. Do not edit skill folders before this branch exists.
4. When the repo has evals, run them and record the result. That result is input to step 2. It is not by itself a reason to stop the whole update. `suite_before` is that result's `summary` (`passed`, `failed`, and `skipped`) and the `interfaces` array the update report schema requires. Do not put per-case rows in `suite_before`. When the repo has no evals, those three counts are `0` and the schema's `interfaces` array is still written. Do not invent eval ids.
5. Recompute file hashes and skill-folder hashes with the algorithm in [section 4](../../docs/manifest-and-drift.md#4-hashing-algorithm). Compare each recorded skill with `baseline.skills.<id>.hash` and with `baseline.skills.<id>.files`. A path changed when its hash differs, the file is gone, or a matching file is not in the baseline map.
6. Read `blueprint/CHANGES.md`. An entry is in range when the `YYYY-MM-DD` at the start of its heading is strictly after the UTC calendar date of `baseline.recorded_at`. Convert that timestamp to UTC before taking the date. Entries on that date or earlier are not in range. The heading has a date and not a time, so a same-day entry is not in range. If the same-day edit changed a hash, this step lists it as unlogged.
7. Build `drift` from that read, before applying anything.
   - `drift.logged`: one item per in-range entry. `heading` is the heading text without the level-3 marker. `changed`, `why`, and `files` are those lines' text. `compatible_with_contracts` is `yes`, `no`, or `unsure`. `skill` is the skill id in the heading.
   - `drift.unlogged`: one item per skill that has at least one changed path that no in-range entry for that skill names on its Files line. Name a path only as a whole path. `paths` lists those unlogged paths and no others. `summary` states that the skill-folder hash differs from the baseline and that those paths have no in-range entry.
   - A skill may appear in both arrays when some of its changed paths are logged and some are not. A logged entry stays in `drift.logged` even when the skill-folder hash still matches the baseline.
8. Read every released changelog section strictly after the top-level `blueprint_version` and up through the target, including `Contracts changed:` and `### Migration notes`.

Do not write skill folders in this step. Do not edit the baseline by hand. Do not retrieve skill folders over the network.

## Step 2. Classify each skill

Classify only after step 1. A skill is affected, or it is not.

A recorded skill is affected when at least one in-range changelog section does either of the following:

- It names that skill id in Added, Changed, Removed, or Migration notes and it describes an edit to that skill (a behavior or a file to add, change, or remove).
- Its `Contracts changed:` line names a contracts version whose major number is greater than the major number of the manifest's `contracts_version`, and this skill uses one of the contracts named on that line, and no in-range migration notes give a mechanical step for this skill and that contract.

A skill uses a contract when that skill's `skill.json` names the contract in `reads` or `writes`. Match the contract name as a whole name. If the line names a contract and no recorded skill names it, every skill in `manifest.skills` uses it. Do not apply a major bump silently.

A mechanical step is a paragraph or list item under `### Migration notes` that names the skill id and states the edit as a concrete add, remove, or rename, including the resulting name or value. The word `None` is not a mechanical step. A note that does not name the skill is not a mechanical step for that skill. When a mechanical step exists, apply it as part of that skill's edit. It is not silent.

Every recorded skill that is not affected goes in `no_update_needed`. Do not rewrite it.

A team override is a customization to preserve. It is a skill folder with the same id as the base skill and an `overrides` marker, as defined in [docs/skill-format.md](../../docs/skill-format.md#overrides-and-drift). The folder may be `teams/<team_id>/skills/<id>/` or `blueprint/skills/<id>/`. Do not overwrite that folder. When the org base `version` for that id is no longer the base version in the marker, flag the override for review and still do not overwrite the folder.

For each affected skill, apply the first matching row and stop.

| # | Condition | Result |
| --- | --- | --- |
| 1 | `manifest.skills` has no entry with this `id`, or `baseline.skills` has no key for this `id` | `not_updated`. `reason_code` `manifest_missing_module`. The code string is the one the report schema fixes. |
| 2 | The major-bump condition in the affected rule matches this skill | `not_updated`. `reason_code` `contract_major`. |
| 3 | The recomputed skill-folder hash equals `baseline.skills.<id>.hash`, and the folder is not a team override | Untouched. Step 3 applies the edit directly. |
| 4 | The repo has evals, and an eval for this skill id is counted in `suite_before.summary.failed` | `not_updated`. `reason_code` `cases_failed_before`. A skipped eval is not a failure. A skill with no such eval does not match this row. When the repo has no evals, this row does not match. |
| 5 | An in-range changes-log entry for this skill has `Compatible with contracts: no` or `unsure` | `not_updated`. `reason_code` `incompatible_by_log`. `unsure` is not a clean yes, so it is not applied silently. |
| 6 | The pack edit does not combine cleanly with the team's bytes, or the folder is a team override whose marker base version is not the current org base version | `not_updated`. `reason_code` `conflict`. Restore the skill folder if this skill touched it. Leave a flagged override unchanged. |
| 7 | The hash differs, or the folder is a team override, row 4 did not match, and the edit combines cleanly around the team's bytes | Customized but compatible. Keep the combined files. Do not overwrite a team override. `merged_around` lists the skill unless step 3 restores it. |

Suggested manual step for each `not_updated` row:

| reason_code | suggested_manual_step |
| --- | --- |
| `manifest_missing_module` | Record this skill and its baseline on the manifest, then run this skill again. |
| `contract_major` | Apply the migration for this skill by hand, add a changes-log entry, and run this skill again. Do not claim `Compatible with contracts: yes` until this skill's evals pass when the repo has evals. |
| `cases_failed_before` | Fix the failing eval ids for this skill, add a changes-log entry, and run this skill again. |
| `incompatible_by_log` | Set the changes-log line to `yes` only after this skill's evals pass when the repo has evals and the skill text was followed, or put the skill's files back to the baseline, then run this skill again. |
| `conflict` | Keep the team's edit. Apply the pack edit by hand beside it, then run this skill again. |
| `cases_failed_after` | Keep the team's edit. Apply the pack edit by hand, rerun this skill's evals when the repo has them, then run this skill again. Step 3 uses this code. |

`reason` names the condition that matched, including failing eval ids when the code is `cases_failed_before` or `cases_failed_after`. Every `not_updated` item has `skill`, `reason_code`, `reason`, and `suggested_manual_step`.

A combine is clean only when every line the team changed, relative to the baseline file bytes, can stay as the team left it while the pack edit is applied. It is not clean when one line or file would have to take both the team's text and a different pack text, when the team deleted a file the edit changes, or when the edit changes a file the team deleted. If the edit only touches files the team did not change, it is clean. An unlogged edit can still be customized but compatible. The changes log is not required for row 7. The unlogged paths stay in `drift.unlogged`.

A team override whose marker base version is still the org base version, and whose edit combines cleanly, is row 7 even when its hash matches the baseline. The override folder is not replaced by the org base. The summary says the override was preserved. When the org base version is no longer the base version in the marker, row 6 matches if this row is reached. The folder is left unchanged. The reason says the override was flagged for review and was not overwritten.

While testing row 6, this skill may edit a copy or the skill files. If the combine is not clean, restore that skill's bytes to the start of this run before classifying another skill. At the end of step 2:

- Untouched skills are not yet edited by the update.
- Customized-but-compatible skills hold the combined files, with any team override preserved.
- `not_updated` and `no_update_needed` skills hold their original bytes.

A skill appears in exactly one of `applied`, `merged_around`, `not_updated`, and `no_update_needed`. `applied` is filled in step 3 from the untouched skills whose direct edit stays.

## Step 3. Apply, pin, and report

Apply per skill, on the update branch. Do not merge the branch. Do not mark the change request ready. Do not push to the default branch.

### Pinned sync

Resolve the skill set for the code repo from the org pack at the `pack_version` in `blueprint/pointer.json`, using the owning teams on that pointer.

1. Read `pack_version`, `org_repo`, `owners`, and `default_team` when that field is present. The owning teams are the `team` values on `owners`, plus `default_team` when it is present.
2. Resolve each skill id with the lookup order in [docs/skill-format.md](../../docs/skill-format.md#lookup-order), once per owning team: `blueprint/skills/<id>/`, then `teams/<team_id>/skills/<id>/`, then the org base `skills/<id>/`. Use only files already present. Do not retrieve another pack version. If the org pack files are not present, stop blocked. Do not write `blueprint/skills/` from a guess.
3. The resolved set is the union of those lookups. When two teams resolve the same id to different folders, do not pick one and do not write that id. If that id is affected and is not already in `not_updated`, remove it from the other result list and append `not_updated` with `reason_code` `conflict`. If it is not affected, leave it in `no_update_needed`. A skill stays in exactly one result list.
4. Write `blueprint/skills/<id>/` from the single resolved folder when that id is `applied` or `merged_around`, or when the id is not recorded yet and exactly one folder resolved. Do not overwrite a team override, a `not_updated` skill, or a `no_update_needed` skill. A preserved customization already under `blueprint/skills/<id>/` is the pin for that id. Do not replace `baseline.skills` for a skill that does not stay in `applied` or `merged_around`.
5. Open a draft change request for this branch. Later runs read skill bodies only from `blueprint/skills/`. They do not retrieve skill folders.

### Apply

1. For each untouched affected skill, apply the in-range edit and any mechanical step directly. Those skills start as `applied`. The bytes written into `blueprint/skills/<id>/` are that direct edit.
2. Leave customized-but-compatible skills as the combined files from step 2. They start as `merged_around`. `team_change_refs` lists the heading text of each in-range changes-log entry for that skill. If there is no in-range entry, use one ref whose text is `unlogged team change` plus the skill id. Prefer the real headings when they exist. A preserved team override stays in this list. Its summary says the override was preserved.
3. Leave every `not_updated` and `no_update_needed` skill as it was at the start of this run.
4. When the repo has evals, run them again.
   - If that run cannot be completed, stop and report. Restore every skill folder this run changed. Do not write the update report. Do not append `history`. Do not bump a version.
   - If the run completes, keep going. A failure is input to the next item, not a reason to drop the whole update.
5. If a `merged_around` skill's evals failed in that run, restore that skill's bytes to the start of this run, remove it from `merged_around`, and append `not_updated` with `reason_code` `cases_failed_after`. Do the same for an `applied` skill whose evals failed in that run. A direct edit that fails its evals is not kept. `reason` names the failing eval ids. When the repo has no evals, this item restores nothing.
6. If item 5 restored any skill and the repo has evals, run the evals once more. Do not restore further skills from that run. `suite_after` is the last eval run that completed. When the repo has no evals, `suite_after` uses the same zero counts as `suite_before`. Copy `summary` and `interfaces` the same way as `suite_before`.
7. Update the manifest, and nothing in it that this list does not name. Follow [section 6](../../docs/manifest-and-drift.md#6-how-the-pieces-are-used).
   - For each skill that remains in `applied` or `merged_around`: set that entry's `blueprint_version` to the target. Replace `baseline.skills.<id>.hash` and `baseline.skills.<id>.files` using section 4. Leave every other skill's `blueprint_version` and baseline entry as they were.
   - Do not change `baseline.revision` or `baseline.recorded_at`. The recorded time stays the start of the drift window.
   - Set the top-level `blueprint_version` to the target only when every affected skill remains in `applied` or `merged_around`. Otherwise leave the top-level `blueprint_version` unchanged. A partial update does not move it. Affected skills that this run did not update, including those step 3 moved to `not_updated`, block it. Skills in `no_update_needed` do not block it. If no skill is affected, the condition is met and the top-level version becomes the target.
   - Set `contracts_version` to the contracts version named on the newest in-range `Contracts changed:` line only when that line names one and the top-level `blueprint_version` was set to the target. A line of `none` does not change it. Otherwise leave `contracts_version` as it was.
   - Set `conformance` from `suite_after` using the manifest's conformance fields: `ran_at`, `summary`, and `failing_cases`. `failing_cases` is the eval ids that add to `failed` (each id once). The manifest conformance object has no interface list. The report's `suite_before` and `suite_after` still follow the update report schema, including the interface array that schema fixes.
   - Append one `history` entry, oldest first. `at` is the time `conformance.ran_at` uses, an RFC 3339 date-time with a timezone offset. `action` is `update`. `from_version` is the top-level blueprint version from before this run. `to_version` is the target, the version this action moved toward, even when the top-level version stays. `report` is the Markdown path below.
8. Add one `blueprint/CHANGES.md` entry per skill that remains in `applied` or `merged_around`, newest first, in the section 5 format. `Compatible with contracts` is `yes` when that skill's evals passed or the repo has no evals and the edit was kept. Do not write an entry for a skill this run did not keep. Do not write `no` and continue.
9. Write the report pair. Both files carry the same report. If they would disagree, stop and write neither.
   - The JSON object validates against [schemas/v0/update-report.schema.json](../../schemas/v0/update-report.schema.json). `schema_version` is `0.1.0`. Indent with 2 spaces.
   - `manifest_changes.top_level_set_to_target` is true only when the top-level `blueprint_version` equals `to_version`. `manifest_changes.skills` has one entry per `manifest.skills` entry after the write. `history_appended` is true. `history_report` is the Markdown path. `conformance_updated` is true.
   - `next_steps` tells a reader to review the branch `blueprint-update-<to_version>`. State that this skill does not merge the branch, does not mark the change request ready, and does not push to the default branch. Repeat each `suggested_manual_step`. When `suite_after.summary.failed` is not 0, name the failing eval ids.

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

Under `Updated`, list `applied`, then `merged_around`, each with its `skill` and `summary`. For a merged-around skill, include `team_change_refs`.

Under `Drift`, list `logged`, then `unlogged`.

`Suite` states `suite_before` and `suite_after` as `passed`, `failed`, and `skipped`.

Do not merge the branch after the report. Do not mark the change request ready. Do not push to the default branch. Stop.

## Stop conditions

- Stop after the report pair is written, the pinned folders that this run keeps are under `blueprint/skills/`, and the draft change request is open.
- Stop blocked when the manifest is missing or invalid, before creating the branch. Do not write a report.
- Stop blocked when the target version is missing or not greater than the manifest `blueprint_version`. Do not create the branch.
- Stop blocked when the update branch already exists.
- Stop blocked when the org pack files for the pointer `pack_version` are not already present. Do not retrieve them.
- Stop blocked when an eval run that the repo requires, because evals are present, cannot be completed. Restore skill folders this run changed. Do not write the report.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- When the work order file exists, set its `state` to `blocked` and set `updated_at` to an RFC 3339 date-time with a timezone offset.
- When the work order file does not exist, do not invent a document.
- Write no update report on a path that says not to write one.
- When a draft change request exists, write a comment that states the reason. When no draft exists, record a blocked status with that reason.
- Do not ask a person to act inline.
- Put no secrets or file contents in the comment or the status.
