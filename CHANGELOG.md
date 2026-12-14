# Changelog

Newest first. A version heading is `## [x.y.z] - YYYY-MM-DD`. The top heading is `## [Unreleased]`.

Each version lists Added, Changed and Removed. It then has a line `Contracts changed:` followed by the contract names and the contracts version, or `none`. A Migration notes subsection follows: the mechanical steps a team or an update agent must take, or `None`.

The blueprint version and the contracts version are separate numbers. The contracts version starts at 0.1.0.

Semver:

- Major: a breaking contract or case change.
- Minor: an additive change.
- Patch: fixes and wording.

## [Unreleased]

### Added

- Repository skeleton: license, README, CONTRIBUTING, CHANGELOG and folder layout.
- Optional planner skill (`skills/planner/`). It turns a work order goal into task files with disjoint scopes where possible and stores them for review in a draft PR.
- Optional telemetry skill (`skills/telemetry/`). It appends one record per agent call or run step to `blueprint/work-orders/<work_order_id>/telemetry.jsonl` and totals tokens and cost into an existing run report. It stores no prompt or reply text.
- `schemas/v0/telemetry-record.schema.json`, with one valid example and one invalid example.
- Skill eval case format in `evals/case-format.md`, and the sample repo fixture spec in `evals/sample-repo/README.md`.
- Update skill at `skills/update/`: three-step drift flow, classification that preserves a team override, pinned sync of the resolved skill set into `blueprint/skills/` through a draft change request, and a dry run of three scenarios.
- `prompts/install.md`, the install-and-tailor prompt: guardrails first, then phases 0 to 4 (detect, interview, install, verify, finish), including adopt mode, resume from the manifest, and three dry runs.

### Changed

- Runner configuration requires `agent.command` (a command prefix array), `sample_repo`, `cases_dir`, and `caps`. `caps.per_case` and `caps.run` each require `max_wall_minutes`, `max_tokens`, and `max_cost` (shared money shape).
- The conformance result records `cost` and `wall_minutes` for the whole run, and `cost` and `wall_minutes` on each case that ran. A skip omits the per-case pair and requires `reason`.
- `skills/README.md` marks planner and telemetry available, and states that there is no dashboard skill and that a later static page skill is planned for viewing state.
- The case schema is a skill eval: skills under test, a starting work order or change set, a sample repo, caps, and checks over repo files.
- Update report schema: fields that held module ids now hold skill ids.
- `skills/README.md`: the update skill is available.
- `prompts/README.md` points at the install prompt.
- `prompts/agent-instructions-snippet.md` points agents at `blueprint/skills/` and `blueprint/CHANGES.md`.

### Removed

- The runner specification no longer describes an HTTP binding, a two-interface comparison, or polling of factory operations. The runner is an optional CLI-only eval runner and is not a factory runtime, so those pieces do not apply.
- `http` is removed from the runner configuration schema. `timeouts` and `manifest_path` are removed with it; they bounded operation calls, polls, and module skips.
- `parity` and `interfaces` are removed from the conformance result schema. A case is one row.
- Runner exit code 3 is removed. The codes are 0 when every case that ran passed, 1 on failure, and 2 on a configuration error.
- `modules/`. The planner and telemetry guides are skills under `skills/`. There is no dashboard skill. A later static page skill is planned for viewing state.
- `prompts/update.md` is removed. The update flow is the skill at `skills/update/`.
- The build-runtime phases for modules, adapters, the runner, and the suite loop are no longer the master prompt. `prompts/master-build.md` is removed.
- `conformance/interface.md` and `schemas/v0/conformance-script.schema.json` are removed.
- `conformance/` is removed. The case format is `evals/case-format.md`. The cases are under `evals/cases/`. The runner specification is `evals/runner-spec.md`.

Contracts changed: TelemetryRecord, the runner configuration, and the conformance result, contracts version 0.1.0. No version bump. The update report schema and the case schema stay on 0.1.0.

### Migration notes

- A `runner-config.json` that still has `http`, `cli`, `timeouts`, or `manifest_path` does not match the schema. Use `agent`, `sample_repo`, `cases_dir`, and `caps`.
- A conformance result that still has `interfaces` or `parity`, or a case row with `interface`, does not match. Write one row per case. A row that ran includes `cost` and `wall_minutes`.
- `conformance/interface.md` and `schemas/v0/conformance-script.schema.json` are removed.
- Planner and telemetry are optional. No required skill reads their outputs. Caps stay on the run report when telemetry is absent. The scheduling skill still writes those caps.
- A report that used `module` uses `skill`. `manifest_changes.modules` is `manifest_changes.skills`. `no_update_needed` items are skill ids. The reason code `manifest_missing_module` is unchanged.
- Nothing has been released, so the contracts version stays 0.1.0. The previous files under `conformance/cases/` are removed. The cases under `evals/cases/` replace them. `conformance/` is removed. The runner specification is `evals/runner-spec.md`.
- Follow `prompts/install.md`. The questions are in `prompts/interview.md`. `prompts/master-build.md` is removed.
