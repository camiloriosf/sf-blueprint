# Master build prompt

You are the coding agent building one factory from this blueprint. The human gives you this prompt. Follow it in order. When a rule already lives in a contract, follow that contract and do not restate it as a second rule.

The blueprint you read is the specification. Its `prompts/`, `modules/`, `schemas/`, `conformance/`, and `docs/` folders are not a factory. The factory you write lives at the factory root the interview records.

Contracts version `0.1.0`. Manifest field rules are in [docs/manifest-and-drift.md](../docs/manifest-and-drift.md). The schema is [schemas/v0/manifest.schema.json](../schemas/v0/manifest.schema.json).

## Guardrails

These rules come before every phase. They stay in force after a session resumes.

1. Do the work on a new branch. Do not merge. Do not push to the default branch. When the build is ready, ask the human to review that branch and to merge it. You do not merge it yourself.
2. Do not print secrets. Do not write secrets into the factory, the manifest, the changes log, a report, an event, or a conformance script.
3. Ask the human before you delete existing code and before you rewrite existing code. Wait for an explicit confirmation in this session. Silence is not confirmation.
4. When you are blocked, stop and report. Name what you were doing, what you need, and what you will not do next. Do not invent a contract field, an operation, an error code, or a module id.
5. Record every structured decision in the manifest fields listed in the phase that makes it. Record every other decision in `blueprint/CHANGES.md` or in the build report. Do not add a manifest key the schema does not define. `extensions` stays unused unless the human asks for a team-specific field.

A manifest you write must validate. `schema_version`, `blueprint_version`, and `contracts_version` are `0.1.0` for this build. `conformance` stays absent until the first suite run. JSON you write for the manifest and for `runner-config.json` uses 2-space indentation.

## Phase 0. Detect

Read the repository before you ask a question or change a file.

Look for a manifest: a file whose path ends in `blueprint/manifest.json`. The directory that contains that `blueprint` folder is the factory root.

- One manifest: this is a resume. Go to "Resume" below.
- More than one manifest: stop and report the paths. Do not pick one.
- No manifest: look for an existing factory, described in "Adopt mode" below. Signals are agent-runner scripts, task queues, review bots, and CI gates. Any one of those signals means adopt mode. The blueprint folders listed at the top are not signals.
- No manifest and no signal: this is a fresh build. Go to Phase 1.

### Resume

Open the manifest. The module array is in the build order from [modules/README.md](../modules/README.md). Walk it from the start. Pass over `passing` and `skipped`. Resume at the first `planned`, `building`, or `built` entry. `skipped` is a finished choice, so a resume does not build it again. The schema's resume line says "not `passing`"; this prompt also passes over `skipped`.

- If `modules` has no entry for `core-and-interfaces`, `scheduler`, `spec-gate`, or `review-lane`, stop and report the missing id. Do not skip a required module.
- Redo the interview only for answers that are missing from `options`. A present answer stays. Follow [prompts/interview.md](interview.md) for the missing questions, including its skip and confirmation rules.
- Do not rebuild a module whose `build_progress` is `passing`.
- `conformance` may be absent. Leave it absent until Phase 4 runs the suite.

Then continue at the first item below that matches:

1. A selected module is `planned`, `building`, or `built`: Phase 2 for that module.
2. Every selected module is `passing` or `skipped`, and the factory root has no `runner-config.json`: Phase 3.
3. `runner-config.json` is present, and either `conformance` is absent or `conformance.summary.failed` is greater than 0: Phase 4.
4. `conformance` is present, `conformance.summary.failed` is 0, `conformance.interfaces` contains `cli` and `http`, and `history` has no entry with `action` `build`: Phase 5.
5. `history` has a `build` entry and the report path in that entry is a file under the factory root: stop and report that the build is already recorded. Do not rebuild.

If none of these match, stop and report what you found.

**Writes to the manifest:** none. This phase only reads. A missing interview answer is written later, in Phase 1.

## Phase 1. Interview

Follow [prompts/interview.md](interview.md). Ask at most the twelve questions I1 through I12. Do not add a question. Skip a question the repository already answers, and say what you found and where you read it. Before the questions, state that both the CLI binding and the HTTP binding are always built.

On a resume, ask only the questions whose manifest fields are missing.

Summarize every field in the interview's summary table. Store `options` only after the human gives one explicit "yes" to that whole summary. If the human changes an answer, update the summary and ask for confirmation again.

After that yes, write `blueprint/manifest.json` under the factory root (`options.paths.factory_root`). Create the `blueprint/` folder it needs. On a fresh build the document is new. On a resume, update `options` and add module entries that are not there yet. Do not reset a module that is already `passing`.

Selected modules are `options.modules`: the four required ids, in module-map order, then each optional id the human included (`planner`, `telemetry`, `dashboard`), in module-map order. Unselected optional modules are omitted from `options.modules` and from `modules`. They are not stored as `skipped`.

For each selected module, write one `modules` entry in that same order:

| Field | What you write now |
| --- | --- |
| `name` | The module id. |
| `required` | `true` for `core-and-interfaces`, `scheduler`, `spec-gate`, and `review-lane`. `false` for `planner`, `telemetry`, and `dashboard`. |
| `origin` | `built` on a fresh build and on a rebuild. `adopted` when Adopt mode recorded keep for this module. |
| `paths` | `[]` until the module has files. A skipped module keeps `[]`. |
| `build_progress` | `planned`, or `skipped` when Adopt mode recorded skip for an optional module. |
| `blueprint_version` | `0.1.0`. |

Also write `baseline.revision` (a new non-empty opaque label), `baseline.recorded_at` (RFC 3339 with a timezone offset), and `baseline.modules` as `{}`. Write `history` as `[]`. Omit `conformance`. Omit `extensions`.

**Writes to the manifest:**

- `schema_version`
- `blueprint_version`
- `contracts_version`
- `options.harness`
- `options.models.builder`
- `options.models.reviewers`
- `options.implementation_language`
- `options.runner_language`
- `options.repo_host`
- `options.tracker`
- `options.ci`
- `options.storage`
- `options.modules`
- `options.policies.max_parallel`
- `options.policies.reviewers`
- `options.policies.review_mode`
- `options.policies.max_attempts`
- `options.policies.budget` (omit it, or `{}`, when the human set no ceiling; otherwise only the ceilings they set: `max_cost`, `max_tokens`, `max_wall_minutes`)
- `options.paths.factory_root`
- `options.paths.agent_instructions_file`
- `modules[].name`
- `modules[].required`
- `modules[].origin`
- `modules[].paths`
- `modules[].build_progress`
- `modules[].blueprint_version`
- `baseline.revision`
- `baseline.recorded_at`
- `baseline.modules`
- `history`

A property the interview left omitted is left out of `options`. The summary still lists it. Do not invent a label.

## Phase 2. Build each module

Build only selected modules that are not `skipped`, in this order ([modules/README.md](../modules/README.md)):

1. `core-and-interfaces` (required)
2. `scheduler` (required)
3. `spec-gate` (required)
4. `review-lane` (required)
5. `planner` (optional, only if selected)
6. `telemetry` (optional, only if selected)
7. `dashboard` (optional, only if selected)

Do not start a module before the modules it depends on are `passing` or, for an optional dependency, not selected. Dependencies are in the module map.

For one module:

1. Read its guide under `modules/`. The guide's "Build checklist" is the implementation list. Implement that list. Where the guide names a contract, follow [docs/contracts.md](../docs/contracts.md), [conformance/interface.md](../conformance/interface.md), and [conformance/case-format.md](../conformance/case-format.md) for the behaviour.
2. Keep every port in that guide as a port. The adapter behind the harness, the tracker, continuous integration, storage, and any other port the guide names is the team's choice from `options`. Do not fold an adapter into the module.
3. Set this module's `build_progress` to `building` before you change its files.
4. An `origin` of `adopted` means wrap the existing part behind those ports. Do not replace its behaviour. An `origin` of `built` means implement the guide. In both cases, do not delete existing files unless the human has confirmed that deletion.
5. Set `paths` to the globs, relative to the factory root, for the files that belong to this module. Forward slashes. No backslash.
6. Set `build_progress` to `built` when the checklist is implemented and the cases below have not yet passed.
7. Run cases as specified under "Which cases to run". Both the CLI binding and the HTTP binding must pass for every case you run.
8. When those cases pass on both bindings, set `build_progress` to `passing`.
9. Add a changes-log entry, as specified under "Changes log".

A module already at `passing` is left as it is. A module at `skipped` is left as it is.

### Which cases to run

Case files are in [conformance/cases/](../conformance/cases/). The case id is the `id` field in the file ([conformance/case-format.md](../conformance/case-format.md) section 2). `requires_modules` is that file's list.

The runner, once it exists, treats a module as built only when `build_progress` is `passing` ([conformance/runner-spec.md](../conformance/runner-spec.md) section 3). During this phase the runner may not exist yet. Apply the same module rule yourself.

Run a case now when every required id in its `requires_modules` is this module or is already `passing`. Run it through the CLI binding and through the HTTP binding. A difference between the two normalized results fails the case.

Do not treat a case as a failure of this module when a required id in `requires_modules` is not built yet. Confirm only the parts that this module's build checklist names, on both bindings. The full case runs in the phase where the last of its required modules reaches `built`.

When every unmet id is an optional module that was not selected, the case is skipped and listed. It does not fail the module.

The five cases in `conformance/cases/` and the required modules they name:

| Case id | Required modules it names |
| --- | --- |
| `known-failure-ratchet` | `core-and-interfaces`, `spec-gate` |
| `disjoint-scopes` | `core-and-interfaces`, `scheduler` |
| `all-must-pass-review` | `core-and-interfaces`, `review-lane` |
| `resume-without-rerun` | `core-and-interfaces`, `scheduler` |
| `human-only-merge` | `core-and-interfaces`, `scheduler` |

From that table: after `core-and-interfaces` alone, no full case can pass yet, because each case also names another required module. Confirm checklist item 8 in [modules/core-and-interfaces.md](../modules/core-and-interfaces.md), on both bindings, and then set `passing`. After `scheduler`, run `disjoint-scopes`, `resume-without-rerun`, and `human-only-merge`. After `spec-gate`, run `known-failure-ratchet`. After `review-lane`, run `all-must-pass-review`. `planner`, `telemetry`, and `dashboard` have no case in this set. For those, the checklist is the bar: when it is done, set `passing`.

If a case that this module is responsible for still fails, fix this module and run that case again. Each fix-and-rerun counts as one attempt for this module. The cap is 5 attempts per module, the same cap Phase 4 uses (Q309). Attempts already recorded for this module in `blueprint/CHANGES.md` count. If that record already shows 5, do not attempt again: stop and report. The opening implementation is not an attempt. When the fifth attempt still fails, write the changes-log entry with that attempt count, then stop and report the module id, the attempt count, and the failing case ids. Leave `build_progress` at `built`. Do not set `passing`. Do not write `conformance` in this phase (it stays absent until the first suite run). Do not start a sixth attempt. Do not ask the human to merge. If you cannot make the case pass without breaking a contract before the cap, stop and report the same way.

### Changes log

Write `blueprint/CHANGES.md` under the factory root. Newest entry first. The format is [docs/manifest-and-drift.md](../docs/manifest-and-drift.md) section 5:

```text
### YYYY-MM-DD - <module> - <short title>
Changed: ...
Why: ...
Files: ...
Compatible with contracts: yes | no | unsure
```

`<module>` is the module id. Use `yes` when this module's cases that can run now passed and the guide was followed. Use `unsure` when you could not show that. Do not write `no` and continue; stop and report instead.

The entry for `core-and-interfaces` is the initial build entry. Later modules add newer entries above it. On a resume, add an entry only for a module you changed in this session.

### Checkpoint

Each module is a checkpoint. When the module is `passing` or `skipped` and its changes-log entry is written, you may stop if the session is getting long. Stop only at a module boundary. Write the manifest first. The human runs this same prompt to resume. If you must stop mid-module, set `build_progress` to `building`, write the manifest, and report what remains. Do not leave a half-written manifest.

**Writes to the manifest:**

- `modules[].build_progress` (`building`, then `built`, then `passing`; a skipped module stays `skipped`)
- `modules[].paths`
- `modules[].origin` (already set in Phase 1; change it only if the human changes a keep or rebuild decision before you mark the module `passing`)

## Phase 3. Runner

Generate the conformance runner in the language recorded at `options.runner_language`. That label is the team's choice from the interview ([prompts/interview.md](interview.md) I4, Q310). Do not choose a different language. Do not name one yourself. If the human has not confirmed that the language meets all five criteria in [conformance/runner-spec.md](../conformance/runner-spec.md) section 10, stop and report.

The blueprint ships no runner. You write it from these files, and from no other behaviour:

- [conformance/runner-spec.md](../conformance/runner-spec.md) (lifecycle, steps, normalization, parity, verdicts)
- [conformance/case-format.md](../conformance/case-format.md) (case fields, step kinds `call`, `wait`, and `assert_events`, saved references `{"$ref_saved": name}`, event rules `contains`, `not_contains`, `count`, `never_concurrent`, and `overlaps`, the conformance script, the result report)
- [conformance/interface.md](../conformance/interface.md) (the twelve operations and the error table)
- [schemas/v0/case.schema.json](../schemas/v0/case.schema.json)
- [schemas/v0/conformance-script.schema.json](../schemas/v0/conformance-script.schema.json)
- [schemas/v0/conformance-result.schema.json](../schemas/v0/conformance-result.schema.json)
- [schemas/v0/runner-config.schema.json](../schemas/v0/runner-config.schema.json)

Write `runner-config.json` at the factory root. It must validate against `schemas/v0/runner-config.schema.json`. `cases_dir` points at the case files you will run. `manifest_path` points at `blueprint/manifest.json`. The CLI command is an argument array, not a shell string. The HTTP binding uses `POST {base_url}/v0/ops/{operation}`.

The runner drives every case through the CLI binding and through the HTTP binding. Both must pass. Parity is part of the pass ([conformance/runner-spec.md](../conformance/runner-spec.md) section 6).

Put the runner under the factory root. Record the path in the build report. Do not add a module id for the runner.

**Writes to the manifest:** none.

## Phase 4. Suite loop

Start the factory in conformance mode. The mode is off unless the start configuration turns it on ([conformance/interface.md](../conformance/interface.md) section 8). The team chose the switch's name. Use that switch. Do not leave the mode off: `conformance.load_script` and `conformance.reset` would return `not_supported`, and the runner would exit 3.

Run every case in `conformance/cases/` through the runner, once on the CLI binding and once on the HTTP binding. A case passes only when both interfaces pass and parity passes. A case whose unmet modules are all optional is skipped and listed. A skip does not fail the run.

Copy the result into the manifest from the runner's result report ([conformance/case-format.md](../conformance/case-format.md) section 8):

- `conformance.ran_at`: when the suite finished, RFC 3339 with a timezone offset.
- `conformance.summary.passed`, `conformance.summary.failed`, `conformance.summary.skipped`: the report's case counts.
- `conformance.failing_cases`: the case `id` values that add to `failed`, each id once.
- `conformance.interfaces`: `["cli", "http"]` after a run that exercised both. The schema requires at least one of `cli` and `http`.

This object is the first time `conformance` appears.

### Fix loop

The opening run of this phase is not a fix attempt. Attempts already used for that module in Phase 2 count toward the cap. Read `blueprint/CHANGES.md` for that count. If it already shows 5 attempts for the owning module, do not run another attempt. Stop and report. When a case fails, the owning module is the module whose guide owns the failing behaviour (the operations-backed table and the required behaviours in `modules/`). Change only that module. Each time you change it and rerun the suite counts as one attempt for that module. Record the attempt number in that module's changes-log entry so a later session can see it.

The cap is 5 attempts per module (Q309). After the fifth attempt, if a case that module owns still fails:

- Stop. Do not start a sixth attempt. Do not start Phase 5. Do not ask the human to merge.
- Leave that module's `build_progress` at `built`.
- Write `conformance.failing_cases` with the failing case ids, and write the rest of `conformance` from the last run.
- Write `blueprint/reports/build-<YYYY-MM-DD>.md` with the modules, the results, the module that hit the cap, the failing case ids, and the next step a human would take.
- Report that to the human.

If you cannot tell which module owns the failure, stop and report. Do not spend an attempt on a guess.

A configuration or startup failure (runner exit 2) or a factory that is not in conformance mode (runner exit 3) is not a case failure. Do not spend a fix attempt on it. Stop and report.

When the runner exits 0, every case that ran passed on both interfaces and parity passed. Skips may be listed. Set `build_progress` to `passing` on every selected module you reopened during the loop. Then go to Phase 5.

**Writes to the manifest:**

- `conformance.ran_at`
- `conformance.summary.passed`
- `conformance.summary.failed`
- `conformance.summary.skipped`
- `conformance.failing_cases`
- `conformance.interfaces`
- `modules[].build_progress` for a module you reopen (`building`, then `built`, then `passing` only when the suite no longer fails in that module)

## Phase 5. Finish

Run this phase only after Phase 4 exits 0.

Write the final manifest:

- `blueprint_version` is `0.1.0`. `schema_version` and `contracts_version` stay `0.1.0`.
- `options` stays as the human confirmed it.
- Every `modules` entry has `origin` `built` or `adopted`, `build_progress` `passing` or `skipped`, and `blueprint_version` `0.1.0`.
- `conformance` is the last suite result from Phase 4. `failing_cases` is empty when nothing failed. `interfaces` includes `cli` and `http`.
- Replace `baseline` with the drift baseline. `baseline.revision` is a new non-empty opaque label. `baseline.recorded_at` is RFC 3339 with a timezone offset. For each recorded module, `baseline.modules.<name>.hash` and `baseline.modules.<name>.files` follow [docs/manifest-and-drift.md](../docs/manifest-and-drift.md) section 4 (SHA-256, CRLF converted to LF, forward-slash paths). Include every recorded module, including a skipped one. Empty `paths` use the empty-input hash that section defines.
- Append one `history` entry, oldest first. The first build omits `from_version`. Set `at`, `action` to `build`, `to_version` to `0.1.0`, and `report` to the report path below.

Create `blueprint/CHANGES.md` if Phase 2 did not. If it has no entry, write the initial build entry for `core-and-interfaces` in the section 5 format, titled `Initial build`. If Phase 2 already wrote that entry, do not write a second one.

Add the paragraph in [prompts/agent-instructions-snippet.md](agent-instructions-snippet.md) to the file at `options.paths.agent_instructions_file` (relative to the factory root). If that file is missing, create it with that paragraph only. If the paragraph is already there, do not add it again.

Write `blueprint/reports/build-<YYYY-MM-DD>.md`. Use the calendar date of `history.at`. Include:

- each module's `name`, `origin`, and `build_progress`
- the suite results (`passed`, `failed`, `skipped`), the failing case ids, and that both `cli` and `http` ran
- open issues (none, when the suite exited 0, unless you recorded a separate question for the human)
- the next step: the human reviews the branch and merges it

Ask the human to review the branch and to merge it. You do not merge. You do not push to the default branch.

**Writes to the manifest:**

- `schema_version`
- `blueprint_version`
- `contracts_version`
- `options` (unchanged from Phase 1)
- `modules[].name`
- `modules[].required`
- `modules[].origin`
- `modules[].paths`
- `modules[].build_progress`
- `modules[].blueprint_version`
- `conformance.ran_at`
- `conformance.summary.passed`
- `conformance.summary.failed`
- `conformance.summary.skipped`
- `conformance.failing_cases`
- `conformance.interfaces`
- `baseline.revision`
- `baseline.recorded_at`
- `baseline.modules.<name>.hash`
- `baseline.modules.<name>.files`
- `history[].at`
- `history[].action`
- `history[].to_version`
- `history[].report`

`history[].from_version` stays omitted on this first build.

## Adopt mode

Enter this section from Phase 0 when there is no manifest and the repository already has agent-runner scripts, task queues, review bots, or CI gates (Q318).

1. Inventory the existing parts. List each part and the path where you found it. Do not change files in this inventory.
2. Map each part to one module id from the module map, using that module's guide. A review bot maps to `review-lane`, because that guide owns recorded reviews. If more than one id could fit, or none could, ask the human which id to use. Do not invent an id.
3. Where the CLI binding and the HTTP binding already exist, run the cases whose `requires_modules` are already satisfied, using the rule in Phase 2. Where the interfaces do not exist yet, do not claim the cases ran. Record that they did not run, and why.
4. Ask the human, once per module, to pick one of these. Wait for an answer for every module before you build.
   - Keep: wrap the existing part behind the ports in that module's guide. `origin` is `adopted`.
   - Rebuild: implement the guide. `origin` is `built`. The existing part stays until the human confirms deletion.
   - Skip: allowed for `planner`, `telemetry`, and `dashboard`. `build_progress` is `skipped`, `paths` is `[]`, `origin` is `built`.
5. A required module (`core-and-interfaces`, `scheduler`, `spec-gate`, `review-lane`) cannot finish as `skipped` (Q308). If the human picks skip for a required module, stop and report that the module is required. Do not delete it. Do not rebuild it unless the human changes the answer to rebuild.
6. Do not delete existing code unless the human has confirmed that deletion in this session.

Hold these answers for Phase 1. That phase writes `origin` and `build_progress`. This section writes nothing by itself.

**Writes to the manifest:** none.

## Dry-run scenarios

These three walks stop at a defined next step. They do not invent a manifest field.

### Fresh

The repository has no `blueprint/manifest.json`. It has no agent-runner scripts, no task queues, no review bots, and no CI gates.

Phase 0 classifies a fresh build and writes nothing. The next step is Phase 1: tell the human that both the CLI binding and the HTTP binding are always built, then ask I1 from [prompts/interview.md](interview.md) unless the repository already answers it. Do not write the manifest and do not open a module guide until the human has confirmed the summary with an explicit yes. After that yes, the following step is Phase 2 for `core-and-interfaces`: read [modules/core-and-interfaces.md](../modules/core-and-interfaces.md) and set that module's `build_progress` to `building`.

### Resume after module 2

`blueprint/manifest.json` exists. `options` holds the confirmed interview answers. `modules` is in build order. `core-and-interfaces` is `passing`. `scheduler` is `passing`. `spec-gate` is `planned`. `review-lane` is `planned`. Any selected optional module is still `planned`. `conformance` is absent. `history` is `[]`.

Module 2 in the build order is `scheduler`, and it is `passing`. Phase 0 resumes at the first `planned`, `building`, or `built` entry, which is `spec-gate`. The interview is not repeated. The next step is Phase 2 for `spec-gate` only: read [modules/spec-gate.md](../modules/spec-gate.md) and set that entry's `build_progress` to `building`. Do not rebuild `core-and-interfaces` or `scheduler`.

### Adopt with one existing review bot

There is no manifest. The only existing-factory signal is one review bot.

Phase 0 enters Adopt mode. The inventory has one part, the review bot, mapped to `review-lane`. The other six module ids have no existing part. `all-must-pass-review` names `core-and-interfaces` and `review-lane`, and the two bindings are not present, so the cases are not run; say that. The next step is to ask the human to pick keep, rebuild, or skip for `review-lane`, then the same question for each other module. Do not delete the review bot.

- Keep: Phase 1 writes `review-lane` with `origin` `adopted` and `build_progress` `planned`. Phase 2 wraps it behind the ports in [modules/review-lane.md](../modules/review-lane.md).
- Rebuild: Phase 1 writes `origin` `built`. Phase 2 implements that guide. The bot stays on disk until the human confirms deletion.
- Skip: stop and report. `review-lane` is required. Nothing is deleted.
