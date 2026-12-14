# Install and tailor

You are the agent installing and tailoring this skill pack. The human gives you this prompt. Follow it in order. When a rule already lives in a contract, follow that contract and do not restate it as a second rule.

The blueprint you read is the skill pack. Its `prompts/`, `skills/`, `schemas/`, `evals/`, and `docs/` folders are the pack. They are not an installed org skills repo and they are not an installed code repo. The blueprint root is the directory that contains this prompt and `schemas/v0/manifest.schema.json`. Do not write the install into the blueprint root. If the only repository you were pointed at is the blueprint root, stop and report that. Do not open a branch there.

The install you write lives in the org skills repo, in a team folder, and in each code repo this run was pointed at. Contracts version `0.1.0`. Manifest field rules are in [docs/manifest-and-drift.md](../docs/manifest-and-drift.md). The schema is [schemas/v0/manifest.schema.json](../schemas/v0/manifest.schema.json).

Read these documents. Do not redefine them:

- [docs/skill-format.md](../docs/skill-format.md) for the org skills repo layout, the team folder, and the lookup order.
- [docs/routing.md](../docs/routing.md) for the pointer file.
- [docs/manifest-and-drift.md](../docs/manifest-and-drift.md) for manifest fields, hashing (section 4), the changes log (section 5), and which writer stores which fields (section 6).
- [docs/run-modes.md](../docs/run-modes.md) for local and cloud runs, caps, and platform gates.
- [prompts/interview.md](interview.md) for the only questions this prompt asks.
- [skills/README.md](../skills/README.md) for skill ids. `skills/_template/` is not a skill. `ui-static-page` is planned and has no folder, so it is not installed.
- [skills/evidence-readiness-audit/SKILL.md](../skills/evidence-readiness-audit/SKILL.md) for the readiness audit.
- [evals/case-format.md](../evals/case-format.md) and [evals/cases/README.md](../evals/cases/README.md) for the evals.

## Guardrails

These rules come before every phase. They stay in force after a session resumes.

1. Do the work on a new branch in each repository you change. Do not merge. Do not mark a change request ready. Do not push to the default branch. Open a draft PR. A human merges.
2. Secrets come from the environment or a secret store. Do not print secrets. Do not write secrets into a skill, the manifest, the pointer, the changes log, a report, evidence, or a comment. Mock data only.
3. A run has caps on time, tokens, and cost. When `options.run_modes` includes `cloud`, all three ceilings in `options.policies.budget` are required. Do not start that run when any ceiling is missing. When a ceiling is present and the run reaches it, stop, record which ceiling stopped the run, and do not continue. A later work-order run copies the three ceilings into its run report. This prompt does not invent a work order to hold that report.
4. Hard gates are platform settings. The ids are `required-checks`, `evidence-block-present`, `human-only-merge`, and `egress-allowlist`. They are documented, never built. `human-only-merge` is checked through `actor.kind`. You do not merge.
5. The interview in Phase 1 is the only place a person may be asked. Every other phase reads files, uses a documented default, or ends blocked. Do not ask a person to act inline. When you are blocked, stop. Name what you were doing, what you need, and what you will not do next. When a change request already exists, write a draft PR comment with the reason. Do not invent a contract field, a skill id, or a manifest key the schema does not define.
6. In headless mode no person answers. An unanswered interview question takes the default stated on that question in [prompts/interview.md](interview.md), or that question ends blocked when it says it has no safe default. Do not wait. Do not invent a value.
7. Do not delete existing files. Do not rewrite a kept customization. Silence is not permission to delete.
8. A manifest you write must validate. `schema_version`, `blueprint_version`, and `contracts_version` are `0.1.0`. `pack_version` is independent of those three. JSON you write uses 2-space indentation. Omit `extensions`. Omit `conformance` until Phase 3 has graded the evals.

`blueprint_version` stays `0.1.0` because no released version heading exists yet. `pack_version` is the `version` in the selected skills' `skill.json` files. Those pack skills share one version. If the selected folders do not share one version, stop and report the ids and versions. Do not pick a version the files do not carry. Do not treat `## [Unreleased]` as a version.

## Phase 0. Detect

Read the target repository before you ask a question or change a file. The blueprint folders listed at the top are not signals about the target.

Classify the target with the first match:

1. **Code repo.** The target contains `blueprint/pointer.json`. The factory root is the directory that contains that `blueprint` folder. A path inside the manifest is relative to the factory root.
2. **Team folder.** The target has no pointer file, and it contains `teams/<team_id>/skills/`.
3. **Org skills repo.** The target has no pointer file and no team folder, and it contains `skills/<skill_id>/SKILL.md` together with `skill.json` in that same folder. The skill-format layout is [Org skills repo](../docs/skill-format.md#org-skills-repo).
4. **None.** The target has none of those three.

A repository you were not pointed at is out of scope. Do not search for one.

Also look for a manifest: a file whose path ends in `blueprint/manifest.json`.

- More than one manifest: stop and report the paths. Do not pick one.
- One manifest that is not JSON, or that does not validate: stop and report the path and the reason. Do not write a replacement.
- One valid manifest: this is a resume. Go to [Resume](#resume).
- No manifest, and the target has an existing workflow part listed in [Adopt mode](#adopt-mode): enter adopt mode, then go to Phase 1. Layout class and adopt mode can both apply. Class `none` with one existing part is adopt mode, not a fresh org repo.
- No manifest and no such part: go to Phase 1. Class `none` with no existing part is a fresh org repo.

### Resume

Open the manifest. Follow [prompts/interview.md](interview.md) only for answers that are missing from `options`, from the pointer file, or from the skill ids the stored summary names. A present answer stays. Do not ask a question the files already answer.

Resume uses the fields in [section 2](../docs/manifest-and-drift.md#2-field-reference). Do not look for a build-progress field. The manifest schema has none.

Then continue at the first item below that matches:

1. A required skill id is missing from `skills`, or an optional id named by the stored summary is missing: Phase 2 for the missing ids only. Required ids, in index order, are `router`, `spec-writing`, `spec-gate`, `work-orders`, `scheduling`, `review-lane`, `fix-loop`, `evidence-readiness-audit`, `evidence-capture`, and `update`.
2. The pointer file named by `pointer` is not a file under the factory root: Phase 2 for that file.
3. `conformance` is absent, or `conformance.summary.failed` is greater than 0: Phase 3.
4. `conformance` is present, `conformance.summary.failed` is 0, and `history` has no entry with `action` `build`: Phase 4.
5. `history` has a `build` entry and the report path in that entry is a file under the factory root: stop and report that the install is already recorded. Do not install it again.

If none of these match, stop and report what you found.

**Writes to the manifest:** none. This phase only reads.

## Phase 1. Interview

Follow [prompts/interview.md](interview.md). This is the only phase that asks a person.

Ask at most the thirteen questions, in the interview's order: I1, I2, I5, I6, I7, I9, I10, I11, I12, I13, I14, I15, I16. Do not add a question. Do not reuse I3, I4, or I8.

On a resume, ask only the questions whose stored fields are missing.

When a person answers, use that answer. When a person leaves a question unanswered, use the default stated on that question. When no person answers at all, do not wait. Use those same defaults, or end blocked when the question says it has no safe default. I13 ends blocked when the repository did not already hold `options.org_repo`. I11 ends blocked when the resolved run modes include `cloud` and any of the three ceilings is unset. While the interview is blocked, do not store `options` and do not write the pointer file.

When a person has supplied or changed an answer and nothing is blocked, store `options` only after one explicit confirmation of the whole summary. When no person answered and nothing is blocked, store that summary without waiting.

The interview stores `options`. It does not write `skills`, `pack_version`, `pointer`, or `baseline`. Those are Phase 2 and Phase 4. The interview writes the pointer file only when it already has an `org_repo` value and a `pack_version`, as I14 states. If `pack_version` is not known yet, leave the pointer for Phase 2.

An adopt-mode mapping is a detected value in that summary, not an extra question. A person may change it before confirmation, using the interview's existing rule for a changed answer. Headless mode keeps the mapping in [Adopt mode](#adopt-mode) and does not wait.

Do not write `blueprint/manifest.json` in this phase. A partial manifest would not validate.

**Writes to the manifest:** none yet. The stored `options` are written with the rest of the document in Phase 4, or on the capped-failure path in Phase 3. The fields are the ones [section 6](../docs/manifest-and-drift.md#6-how-the-pieces-are-used) assigns to the interview:

- `options.harness`
- `options.models.builder`
- `options.models.reviewers`
- `options.repo_host`
- `options.tracker`
- `options.ci`
- `options.org_repo`
- `options.team`
- `options.run_modes`
- `options.evidence.minimum_level`
- `options.evidence.video_for_end_to_end`
- `options.policies.max_parallel`
- `options.policies.reviewers`
- `options.policies.review_mode`
- `options.policies.max_attempts`
- `options.policies.budget` (omit it when the interview omitted it)
- `options.paths.factory_root`
- `options.paths.agent_instructions_file`

A property the interview left omitted is left out of `options`. Do not invent a label.

## Phase 2. Install

Run this phase only after Phase 1 has stored `options`, or after a resume that already has them. Do not merge. Do not mark a change request ready. Do not push to the default branch.

Do the layout work that matches Phase 0, then the pointer, then the pinned skill set.

### Org skills repo layout

Do this when Phase 0 classified `none` and adopt mode did not apply, or when the target is an org skills repo (class org skills repo or class team folder) and `skills/<skill_id>/` is missing for a selected skill. Do not write this layout into a code repo.

On a new branch in that repository, write the org base `skills/<skill_id>/` for each selected skill by copying that folder from the blueprint pack. Copy the whole folder. Do not copy `skills/_template/`. Do not copy a skill that was not selected.

Selected skills are the ten required ids, in index order, then each optional id the stored summary includes (`planner`, `telemetry`, `ablation-replay`), in index order. An optional id the summary left out is omitted. It is not stored as skipped.

The layout also names `teams/<team_id>/skills/`, `evals/`, and `change-sets/`. Write a team folder only under [Add a team folder](#add-a-team-folder). Do not create an empty directory. Do not copy the blueprint `evals/` tree into the org repo in this phase. Phase 3 grades the blueprint's cases. Do not invent a change set.

Open one draft PR for this branch.

### Add a team folder

Do this when the org skills repo is in scope and `teams/<team_id>/skills/` is absent for the team this install records.

`<team_id>` is `options.team` when that label matches the team id pattern in [the pointer file](../docs/routing.md#pointer-file) (letters, digits, period, underscore, colon, or hyphen, 1 to 128 characters). `team-default` matches. If `options.team` does not match, stop and report. Do not invent a folder name. The manifest field is a free string. The folder name is an id.

A team folder holds overrides and additions only. Write `teams/<team_id>/skills/<skill_id>/` only when adopt mode kept a team override or the summary names a team-only addition. Do not copy an unchanged base skill into the team folder. A byte-identical copy is a lint failure. When there is no override and no addition, do not write the team directory. The team id is still stored on `options.team` and, when a code repo is in scope, on the pointer.

Open the draft PR on the org repo branch. If the org layout step already opened one draft on that branch, use that same draft. Do not open a second draft for the same branch. Do not merge it.

### Pointer file

Write the pointer in each code repo this run was pointed at. A code repo is a target Phase 0 classified as a code repo, or a target that contains `blueprint/pointer.json`. If no code repo was pointed at, skip this step and say that the pointer is not written until a code repo is pointed at. That skip is not a block. Do not look for other repositories.

The path is `blueprint/pointer.json` under the factory root (`options.paths.factory_root`). Create the `blueprint/` folder it needs.

Write the file only when `options.org_repo` is stored and `pack_version` is known. If the interview already wrote a pointer that validates, do not write a second one. If the file exists and does not validate, stop and report. Do not overwrite it with a guess.

The document must validate against [schemas/v0/pointer.schema.json](../schemas/v0/pointer.schema.json):

- `schema_version`: `0.1.0`
- `org_repo`: the stored `options.org_repo`
- `pack_version`: the shared skill version from the guardrails
- `owners`: the stored pointer owners from I14
- `default_team`: only when I14 set it; otherwise omit it

Do not put `owners` on the manifest. JSON uses 2-space indentation.

### Pinned skill set

Sync the pinned set into each in-scope code repo on a draft PR. Follow the lookup order in [docs/skill-format.md](../docs/skill-format.md#lookup-order) and the pin outcome in [Pinned sync](../skills/update/SKILL.md#pinned-sync). Do not run the update skill's drift steps. A first install has no baseline yet.

1. Work on the code repo's new branch. Do not edit skill folders before that branch exists. If the branch cannot be created, stop blocked. Do not push to the default branch.
2. Resolve each selected skill id once for the owning team: an existing `blueprint/skills/<id>/` that adopt mode said to keep, then `teams/<team_id>/skills/<id>/` when that folder is already present, then the blueprint pack `skills/<id>/`. The blueprint pack is the org base you were given. Do not retrieve skill folders from anywhere else. If the blueprint folder for a selected id is missing, stop blocked. Do not write that id from a guess.
3. Write `blueprint/skills/<id>/` from the single resolved folder. Copy the whole folder. Do not overwrite a customization adopt mode said to keep. Do not copy `_template`.
4. Open one draft PR for this branch. If this phase already opened one draft on this branch for the pointer, use that same draft. Later runs read skill bodies from `blueprint/skills/`.

**Writes to the manifest:** none in this phase. The skill folders and the pointer are on disk. Phase 4 records them.

## Phase 3. Verify

Run this phase after Phase 2 has finished the steps that were in scope, or on a resume that landed here. Do not merge. Do not push to the default branch.

### Readiness audit

Follow [skills/evidence-readiness-audit/SKILL.md](../skills/evidence-readiness-audit/SKILL.md) on each in-scope code repo. When no code repo is in scope, follow it on the target repository.

The skill writes `blueprint/readiness-report.json` under the factory root when the target is a code repo, and at that same relative path on the target otherwise. The manifest schema has no field for this report. Do not add one. The report stays that file.

The skill opens one draft PR when a gap remains and a draft can be opened. That draft is the audit draft. It is not the install draft. Do not merge it. When a gap remains and a draft cannot be opened, the skill sets `blocked.reason`. A readiness gap does not by itself skip the evals and does not by itself skip Phase 4.

### Evals

Grade the cases under [evals/cases/](../evals/cases/). The procedure is [case format section 7](../evals/case-format.md#7-grading-by-hand) and [evals/cases/README.md](../evals/cases/README.md). Grade by reading the listed repo files. Do not invent a case id. Do not invent a count.

The case files are:

| Case id | Skill id it names |
| --- | --- |
| `known-failure-ratchet` | `spec-gate` |
| `disjoint-scopes` | `scheduling` |
| `all-must-pass-review` | `review-lane` |
| `resume-without-rerun` | `scheduling` |
| `human-only-merge` | `scheduling` |
| `evidence-block-required` | `review-lane` |

Grade a case when every id in its `skills_under_test` is selected. All six name required skills, so a stored summary that includes the ten required ids grades all six. If a case file is missing, stop blocked. Do not write a passing count. Do not treat a missing case as a skip.

Hold the result for the manifest. `conformance` is absent until this grading finishes.

- `conformance.ran_at`: when grading finished, RFC 3339 with a timezone offset.
- `conformance.summary.passed`, `conformance.summary.failed`, `conformance.summary.skipped`: the case counts.
- `conformance.failing_cases`: the case `id` values that add to `failed`, each id once.

This object is the first time `conformance` appears. It has no interface list.

### Fix loop

The first grading is not an attempt. When a case fails, change only the installed skill whose id that case names, then grade that case again. Each change and grade counts as one attempt for that skill. The cap is the lower of `options.policies.max_attempts` and 5. Attempts already recorded for that skill in `blueprint/CHANGES.md` count. If that record already shows the cap, do not attempt again.

When the cap is reached and a case that skill owns still fails:

- Stop. Do not start Phase 4. Do not merge. Do not mark a change request ready. Do not push to the default branch.
- Write a validating manifest with the fields Phase 4 lists, except `history` is `[]` and there is no `build` entry. `conformance` is this last grading.
- Do not write `Compatible with contracts: yes`. Do not write `no` and continue.
- Open the install draft if it is not already open. The draft PR comment names the skill id, the attempt count, and the failing case ids.

If you cannot tell which skill owns the failure, stop and report. Do not spend an attempt on a guess.

When `conformance.summary.failed` is 0, go to Phase 4.

**Writes to the manifest:** on the capped-failure stop only, the whole validating document described above. On the path that goes to Phase 4, hold `conformance` and write it there.

## Phase 4. Finish

Run this phase only when Phase 3 graded the evals and `conformance.summary.failed` is 0.

The manifest, the changes log, and the install report belong to a code repo. When no code repo is in scope, stop after the org draft is open and report that the manifest is not written until a code repo is pointed at. Do not invent a factory root inside the org skills repo. When a code repo is in scope, write `blueprint/manifest.json` under its factory root. Create the folders it needs. On a fresh install the document is new. On a resume, keep stored answers and update the fields this phase owns. The document must validate. JSON uses 2-space indentation.

- `schema_version`, `blueprint_version`, and `contracts_version` are `0.1.0`.
- `pack_version` is the shared skill version from the guardrails.
- `pointer` is `blueprint/pointer.json`.
- `options` stays as Phase 1 stored it.
- `skills` has one entry per selected skill, in the same order as Phase 2. Each entry has `id`, `version` (from that folder's `skill.json`), `layer` (`org`, `team`, or `repo` for the layer the lookup used), `required` (`true` for a required id, `false` for a chosen optional id), and `paths` (globs, relative to the factory root, forward slashes, for the pinned folder). Include `overrides` only when the folder is an override (`<base_id>@<base_version>`). Omit it otherwise.
- `conformance` is the Phase 3 result. `failing_cases` is empty.
- `baseline.revision` is a new non-empty opaque label. `baseline.recorded_at` is RFC 3339 with a timezone offset. `baseline.skills` maps each recorded skill id to `{hash, files}` using [section 4](../docs/manifest-and-drift.md#4-hashing-algorithm). A skill folder with no matching files uses the empty-input hash that section defines.
- Append one `history` entry, oldest first. The first install omits `from_version`. Set `at`, `action` to `build`, `to_version` to `0.1.0`, and `report` to the report path below.
- Omit `extensions`.

Write `blueprint/CHANGES.md` under the factory root when it has no entry. Newest entry first. The format is [section 5](../docs/manifest-and-drift.md#5-changes-log-format). The first entry uses the skill id `router`, the first required id:

```text
### YYYY-MM-DD - router - Record the first install
Changed: Installed the pinned skill set and wrote the manifest, the pointer, and the changes log.
Why: The first install of the skill pack.
Files: blueprint/manifest.json, blueprint/pointer.json, blueprint/skills/
Compatible with contracts: yes
```

The date is the calendar date of `history.at`. Use `yes` only because the graded cases passed and the skill text was followed. If the file already has this entry, do not write a second one.

Add the paragraph in [prompts/agent-instructions-snippet.md](agent-instructions-snippet.md) to the file at `options.paths.agent_instructions_file`, relative to the factory root. If that file is missing, create it with that paragraph only. If the paragraph is already there, do not add it again.

Write `blueprint/reports/build-<YYYY-MM-DD>.md`. Use the calendar date of `history.at`. Include:

- each skill's `id`, `version`, `layer`, and `required`
- the readiness report path, and whether the audit passed or left a gap (name `fix_pr` when the report has one)
- the eval counts (`passed`, `failed`, `skipped`) and the failing case ids
- the next step: a human reviews the draft and merges it

Open the install draft PR if it is not already open. The report states that this prompt does not merge, does not mark the change request ready, and does not push to the default branch. You do not merge. You do not push to the default branch. Stop.

**Writes to the manifest:**

- `schema_version`
- `blueprint_version`
- `contracts_version`
- `pack_version`
- `pointer`
- `options` (as stored in Phase 1)
- `skills[].id`
- `skills[].version`
- `skills[].layer`
- `skills[].overrides` (only when the folder is an override)
- `skills[].required`
- `skills[].paths`
- `conformance.ran_at`
- `conformance.summary.passed`
- `conformance.summary.failed`
- `conformance.summary.skipped`
- `conformance.failing_cases`
- `baseline.revision`
- `baseline.recorded_at`
- `baseline.skills.<id>.hash`
- `baseline.skills.<id>.files`
- `history[].at`
- `history[].action`
- `history[].to_version`
- `history[].report`

`history[].from_version` stays omitted on this first install.

## Adopt mode

Enter this section from Phase 0 when there is no valid manifest and the repository already has part of a workflow (Q318). Map the part to a skill id from the table below.

These signals count. The blueprint folders do not.

| Existing part | Skill id |
| --- | --- |
| A step that chooses which guidance applies | `router` |
| A spec or acceptance check written before implementation | `spec-writing` |
| A gate that blocks work on that spec, or that stops a known failure from growing | `spec-gate` |
| Work tracked as orders in repo files | `work-orders` |
| An ordering of overlapping work | `scheduling` |
| A review step that records reviews | `review-lane` |
| A retry of failed work within an attempt cap | `fix-loop` |
| A check that evidence can be produced | `evidence-readiness-audit` |
| A record of evidence for a change | `evidence-capture` |
| A refresh of pinned guidance | `update` |
| A proposed task plan | `planner` |
| A record of usage for a run | `telemetry` |
| A replay of past work with guidance removed | `ablation-replay` |

1. Inventory the existing parts. List each part and the path where you found it. Do not change files in this inventory.
2. Map each part to one skill id from the table, using that skill's folder. A review step maps to `review-lane`, because that skill owns recorded reviews. If more than one id could fit, or none could, stop blocked. Name the part and the ids that could fit, or say that none could. Do not invent an id. Do not ask a new question.
3. When the mapping is unambiguous, the default is keep. Do not delete the existing part. Do not replace its behavior. Record the skill as a customization: `overrides` is `<id>@<base_version>`, where `<base_version>` is the `version` in the blueprint pack's `skill.json` for that id. `layer` is `repo` when the target is a code repo, and `team` when the kept folder belongs on the team layer. Phase 1 puts this mapping in the summary as a detected value.
4. A required skill cannot be left out. If a person changes the summary to drop a required id, stop and report that the skill is required. Do not delete it. Do not copy the pack folder over the existing part unless that person changes the answer to rebuild.
5. Rebuild, when a person sets it on the summary before confirmation, means Phase 2 writes the pack folder for that id. The existing part stays on disk. This prompt does not delete it.
6. An optional skill with no existing part stays omitted, which is the interview default. Skip is that omission. There is no skipped value on the manifest.

Hold the mapping for Phase 1. This section writes nothing by itself.

**Writes to the manifest:** none.

## Dry-run scenarios

These three walks stop at a defined next step. They do not invent a manifest field. They do not merge and do not push to the default branch.

### Fresh org repo

The repository has no `blueprint/pointer.json`, no `teams/<team_id>/skills/`, and no org-base `skills/<skill_id>/`. It has no existing workflow part. It is not the blueprint root.

Phase 0 classifies `none` and writes nothing. The next step is Phase 1: follow [prompts/interview.md](interview.md), starting at the first question the repository does not already answer. Do not create `skills/`, `teams/`, or `blueprint/` until the interview has stored `options` or ended blocked. After a stored summary, the following step is Phase 2 for the org skills repo layout: copy each selected skill folder from the blueprint pack into `skills/<skill_id>/` on a new branch, and open one draft PR. Do not copy `skills/_template/`. Do not write a team directory unless a team override or addition is being kept. Do not merge.

### Add a team

The repository is an org skills repo: `skills/` holds the org base skill folders. It has no `blueprint/pointer.json`. It has no `teams/<team_id>/skills/` for the team the interview will record. When no person answers and the repository did not already name a team, that id is `team-default`.

Phase 0 classifies an org skills repo and writes nothing. The next step is Phase 1. After `options.team` is stored, the following step is Phase 2 under [Add a team folder](#add-a-team-folder). Write `teams/<team_id>/skills/<skill_id>/` only for an override or a team-only addition. Do not copy an unchanged base skill into the team folder. When there is no override and no addition, write no team directory, and say that the team id is stored on `options.team` only. Open one draft PR. Do not merge.

### Adopt an existing review step

There is no manifest and no `blueprint/pointer.json`. The only existing workflow part is one review step.

Phase 0 enters adopt mode. The inventory has one part, the review step, mapped to `review-lane`. No other skill id has an existing part. The mapping is unambiguous, so the default is keep. The next step is Phase 1. The summary states that `review-lane` is kept: the review step is not deleted and is not replaced. Do not ask a question beyond the interview. In headless mode that keep default is used and is not a new question. Do not delete the review step.

After the interview stores answers, the following step is Phase 2 for that skill. Record `review-lane` with `layer` `repo` when the target is a code repo, or `team` when the kept folder belongs on the team layer. Set `overrides` to `review-lane@` plus the `version` in the blueprint pack's `skills/review-lane/skill.json`. Leave the existing review step in place. Do not copy the pack folder over it. A required skill is not dropped. If a person changes the summary to drop `review-lane`, stop and report that the skill is required. Nothing is deleted.
