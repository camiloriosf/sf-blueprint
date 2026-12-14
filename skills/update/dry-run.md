# Update dry run

Mock data only. Three walks share one starting code repo. Each JSON object is a complete document for [schemas/v0/update-report.schema.json](../../schemas/v0/update-report.schema.json). The Markdown under it uses the headings in the update skill. `Could not update` stays first. These documents are not files in a code repo.

`suite_before` and `suite_after` use the suite shape that schema requires, including its interface array.

## Shared start

- The manifest validates. `schema_version`, top-level `blueprint_version`, and `contracts_version` are `0.1.0`.
- `skills` holds `intake`, `example-skill`, `review-notes`, and `capture-notes`, in that order. Each is `required` true, `layer` `org`, `blueprint_version` `0.1.0`.
- `baseline.recorded_at` is `2026-12-12T18:00:00Z`. Each recorded skill's hash equals the files on disk, except where a scenario says otherwise.
- `blueprint/CHANGES.md` has only the initial install entry, dated `2026-12-12`. That date is not after the baseline date, so it is not in range.
- The target is `0.2.0`, heading `## [0.2.0] - 2026-12-16`. Changed describes an edit to `example-skill` and an edit to `review-notes`. `Contracts changed: none`. `### Migration notes` is `None`.
- Affected skills are `example-skill` and `review-notes`. `intake` and `capture-notes` are `no_update_needed`.
- The repo has evals. The suite before the update counts `passed` 5, `failed` 0, `skipped` 0. The report date is `2026-12-16`. The branch is `blueprint-update-0.2.0`.
- The pointer `pack_version` is `1.0.0`. The owning team is `team-default`. Pinned sync writes only skill folders the scenario keeps, and it does not retrieve folders over the network.

## All skills untouched

Both affected hashes equal the baseline. Neither folder is a team override. No in-range changes-log entry. No unlogged path. Row 3 matches both skills. Step 3 applies both directly. Their evals pass after the edit. Nothing is restored. The top-level version becomes `0.2.0`. Baseline hashes are replaced only for `example-skill` and `review-notes`.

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
      "skill": "example-skill",
      "summary": "The skill folder hash matched the baseline. The 0.2.0 edit was applied directly."
    },
    {
      "skill": "review-notes",
      "summary": "The skill folder hash matched the baseline. The 0.2.0 edit was applied directly."
    }
  ],
  "merged_around": [],
  "not_updated": [],
  "no_update_needed": ["intake", "capture-notes"],
  "manifest_changes": {
    "top_level_blueprint_version": "0.2.0",
    "top_level_set_to_target": true,
    "contracts_version": "0.1.0",
    "contracts_version_changed": false,
    "skills": [
      {
        "skill": "intake",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "skill": "example-skill",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "skill": "review-notes",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "skill": "capture-notes",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      }
    ],
    "history_appended": true,
    "history_report": "blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md",
    "conformance_updated": true
  },
  "next_steps": [
    "Review branch blueprint-update-0.2.0. This skill does not merge the branch, does not mark the change request ready, and does not push to the default branch."
  ]
}
```

```markdown
# Update 0.1.0 to 0.2.0

Branch: blueprint-update-0.2.0

## Could not update

None

## Updated

### Applied

- example-skill: The skill folder hash matched the baseline. The 0.2.0 edit was applied directly.
- review-notes: The skill folder hash matched the baseline. The 0.2.0 edit was applied directly.

### Merged around

None

## No update needed

- intake
- capture-notes

## Drift

### Logged

None

### Unlogged

None

## Suite

- Before: passed 5, failed 0, skipped 0.
- After: passed 5, failed 0, skipped 0.

## Manifest changes

- Top-level blueprint_version is 0.2.0. It was set to the target.
- contracts_version stays 0.1.0.
- example-skill and review-notes are at 0.2.0 and their baseline hashes were replaced.
- intake and capture-notes stay at 0.1.0 and their baseline hashes were not replaced.
- One history entry was appended. Report: blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md.
- conformance was set from the suite after the update.

## Next steps

- Review branch blueprint-update-0.2.0. This skill does not merge the branch, does not mark the change request ready, and does not push to the default branch.
```

## One team override preserved

`review-notes` still matches its baseline and is not an override, so it is applied directly. `example-skill` is a team override: `skill.json` has `overrides` `example-skill@1.0.0`, and the skill-folder hash differs. One in-range entry, dated `2026-12-14`, uses the changes-log sample from the manifest document: heading `2026-12-14 - example-skill - Raise the parallel limit`, Files `blueprint/skills/example-skill/limits.txt`, `Compatible with contracts: yes`. That path is the only changed path, so nothing is unlogged. The skill's evals passed before the update. The edit combines cleanly around the override, and those evals pass afterwards. The override folder is not overwritten. Nothing is restored. Both affected skills stay updated, so the top-level version becomes `0.2.0`.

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
        "skill": "example-skill",
        "heading": "2026-12-14 - example-skill - Raise the parallel limit",
        "changed": "Raised how many tasks may run at the same time from one to two.",
        "why": "The team asked for more parallel work after the first install.",
        "files": "blueprint/skills/example-skill/limits.txt",
        "compatible_with_contracts": "yes"
      }
    ],
    "unlogged": []
  },
  "applied": [
    {
      "skill": "review-notes",
      "summary": "The skill folder hash matched the baseline. The 0.2.0 edit was applied directly."
    }
  ],
  "merged_around": [
    {
      "skill": "example-skill",
      "team_change_refs": [
        "2026-12-14 - example-skill - Raise the parallel limit"
      ],
      "summary": "The skill folder is a team override (example-skill@1.0.0) and is preserved. The hash differed, the skill's evals passed before the update, and the edit combined cleanly around that override."
    }
  ],
  "not_updated": [],
  "no_update_needed": ["intake", "capture-notes"],
  "manifest_changes": {
    "top_level_blueprint_version": "0.2.0",
    "top_level_set_to_target": true,
    "contracts_version": "0.1.0",
    "contracts_version_changed": false,
    "skills": [
      {
        "skill": "intake",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "skill": "example-skill",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "skill": "review-notes",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "skill": "capture-notes",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      }
    ],
    "history_appended": true,
    "history_report": "blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md",
    "conformance_updated": true
  },
  "next_steps": [
    "Review branch blueprint-update-0.2.0. This skill does not merge the branch, does not mark the change request ready, and does not push to the default branch."
  ]
}
```

```markdown
# Update 0.1.0 to 0.2.0

Branch: blueprint-update-0.2.0

## Could not update

None

## Updated

### Applied

- review-notes: The skill folder hash matched the baseline. The 0.2.0 edit was applied directly.

### Merged around

- example-skill: The skill folder is a team override (example-skill@1.0.0) and is preserved. The hash differed, the skill's evals passed before the update, and the edit combined cleanly around that override.
- Team change: 2026-12-14 - example-skill - Raise the parallel limit

## No update needed

- intake
- capture-notes

## Drift

### Logged

- 2026-12-14 - example-skill - Raise the parallel limit. Compatible with contracts: yes.

### Unlogged

None

## Suite

- Before: passed 5, failed 0, skipped 0.
- After: passed 5, failed 0, skipped 0.

## Manifest changes

- Top-level blueprint_version is 0.2.0. It was set to the target.
- contracts_version stays 0.1.0.
- example-skill and review-notes are at 0.2.0 and their baseline hashes were replaced.
- intake and capture-notes stay at 0.1.0 and their baseline hashes were not replaced.
- One history entry was appended. Report: blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md.
- conformance was set from the suite after the update.

## Next steps

- Review branch blueprint-update-0.2.0. This skill does not merge the branch, does not mark the change request ready, and does not push to the default branch.
```

## One conflict and one unlogged edit

`review-notes` still matches its baseline and is applied directly. `example-skill`'s hash differs because `blueprint/skills/example-skill/limits.txt` differs. There is no in-range changes-log entry, so that path is the unlogged edit. The skill's evals passed before the update. The pack edit changes lines of `blueprint/skills/example-skill/limits.txt` that the team also changed, so the combine is not clean. Row 6 matches: `reason_code` `conflict`. The skill's bytes stay as they were. `review-notes` evals pass after its direct edit. `example-skill` was affected and was not updated, so the top-level `blueprint_version` stays `0.1.0`. The baseline hash is replaced only for `review-notes`.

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
        "skill": "example-skill",
        "summary": "The skill folder hash differs from baseline.skills.example-skill.hash and no in-range changes-log entry names blueprint/skills/example-skill/limits.txt.",
        "paths": ["blueprint/skills/example-skill/limits.txt"]
      }
    ]
  },
  "applied": [
    {
      "skill": "review-notes",
      "summary": "The skill folder hash matched the baseline. The 0.2.0 edit was applied directly."
    }
  ],
  "merged_around": [],
  "not_updated": [
    {
      "skill": "example-skill",
      "reason_code": "conflict",
      "reason": "The 0.2.0 edit and the team's unlogged edit change the same lines of blueprint/skills/example-skill/limits.txt, so the edit does not combine cleanly.",
      "suggested_manual_step": "Keep the team's edit. Apply the 0.2.0 example-skill edit by hand beside it, then run this skill again."
    }
  ],
  "no_update_needed": ["intake", "capture-notes"],
  "manifest_changes": {
    "top_level_blueprint_version": "0.1.0",
    "top_level_set_to_target": false,
    "contracts_version": "0.1.0",
    "contracts_version_changed": false,
    "skills": [
      {
        "skill": "intake",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "skill": "example-skill",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      },
      {
        "skill": "review-notes",
        "blueprint_version": "0.2.0",
        "baseline_hash_updated": true
      },
      {
        "skill": "capture-notes",
        "blueprint_version": "0.1.0",
        "baseline_hash_updated": false
      }
    ],
    "history_appended": true,
    "history_report": "blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md",
    "conformance_updated": true
  },
  "next_steps": [
    "Review branch blueprint-update-0.2.0. This skill does not merge the branch, does not mark the change request ready, and does not push to the default branch.",
    "Keep the team's edit. Apply the 0.2.0 example-skill edit by hand beside it, then run this skill again."
  ]
}
```

```markdown
# Update 0.1.0 to 0.2.0

Branch: blueprint-update-0.2.0

## Could not update

### example-skill

- Reason code: conflict
- Reason: The 0.2.0 edit and the team's unlogged edit change the same lines of blueprint/skills/example-skill/limits.txt, so the edit does not combine cleanly.
- Suggested manual step: Keep the team's edit. Apply the 0.2.0 example-skill edit by hand beside it, then run this skill again.

## Updated

### Applied

- review-notes: The skill folder hash matched the baseline. The 0.2.0 edit was applied directly.

### Merged around

None

## No update needed

- intake
- capture-notes

## Drift

### Logged

None

### Unlogged

- example-skill: The skill folder hash differs from baseline.skills.example-skill.hash and no in-range changes-log entry names blueprint/skills/example-skill/limits.txt.

## Suite

- Before: passed 5, failed 0, skipped 0.
- After: passed 5, failed 0, skipped 0.

## Manifest changes

- Top-level blueprint_version stays 0.1.0. It was not set to 0.2.0.
- contracts_version stays 0.1.0.
- review-notes is at 0.2.0 and its baseline hash was replaced.
- intake, example-skill, and capture-notes stay at 0.1.0 and their baseline hashes were not replaced.
- One history entry was appended. Report: blueprint/reports/update-0.1.0-to-0.2.0-2026-12-16.md.
- conformance was set from the suite after the update.

## Next steps

- Review branch blueprint-update-0.2.0. This skill does not merge the branch, does not mark the change request ready, and does not push to the default branch.
- Keep the team's edit. Apply the 0.2.0 example-skill edit by hand beside it, then run this skill again.
```
