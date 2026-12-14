---
name: Evidence readiness audit
description: Check whether an agent can produce real evidence alone, and propose the fixes as one draft PR.
---

# Evidence readiness audit

## Intent

Check whether an agent can produce real evidence alone, report each evidence type, and propose the fixes as one draft PR.

## Inputs

- The repo under audit. Use its build files, its dependency files, and its service-definition files to decide whether to run again. Do not name a file format.
- The readiness report at `blueprint/readiness-report.json`, when that file already exists. The shape is [schemas/v0/readiness-report.schema.json](../../schemas/v0/readiness-report.schema.json).

This audit is once per repo. It is not a work-order file. The ladder names are in [docs/evidence.md](../../docs/evidence.md#ladder).

## Outputs

- `blueprint/readiness-report.json`. `schema_version` is `0.1.0`. `repo` is an opaque ref. `audited_at` is an RFC 3339 date-time with a timezone offset.
- `checks`: one item for each of the six check ids. Each item has `result` of `pass`, `partial`, or `fail`, and a `reason`.
- `evidence_types`: one item for each ladder level used as an evidence type (`video`, `screenshots`, `traces_logs`, `test_output`, `text`). Each item has `highest_level_reachable` on that same ladder. `blocking_gap` is present only when a higher level is blocked.
- `fix_pr`, when this run opened one draft PR. Omit it otherwise.
- `blocked`, when this run needed a draft PR and could not open one. `blocked.reason` is why. Omit `blocked` otherwise.

A later audit replaces this file. It does not append a second report.

A run that follows this skill records per-run caps on time, tokens, and cost in the run report. This skill does not write that report.

## Checks

Each check is `pass`, `partial`, or `fail`, and each result has a reason.

### app-starts-headless

The app starts headless in an isolated container run.

- pass: The app reaches a ready state in one headless run inside an isolated container, with no person at the keyboard.
- partial: The app reaches a ready state headless, and the run is not isolated in a container, or a person must act before it is ready.
- fail: The app does not reach a ready state headless, or it starts only with a person at the keyboard.

### mock-data-and-accounts

Seed or mock data and test accounts exist, with no real secrets or real customer data.

- pass: Seed or mock data is present, test accounts are present, and neither holds a real secret or real customer data.
- partial: Seed or mock data is present, or test accounts are present, but not both. Or both are present and a start path still asks for a real secret or real customer data.
- fail: Seed or mock data is absent and test accounts are absent, or the only accounts or data are real secrets or real customer data.

### services-stubbable

Key services can be stubbed.

- pass: Every key service the app calls can be replaced by a stub that returns mock data, and the app still reaches a ready state. Or the app calls no key service.
- partial: At least one key service can be replaced by a stub, and at least one key service still has to be the real service.
- fail: No key service can be replaced by a stub, or replacing a key service stops the app from reaching a ready state.

### ui-drivable-and-recordable

The UI can be driven and recorded headless.

- pass: A visible surface can be driven through its main flow and recorded, both headless, with no person at the keyboard.
- partial: A visible surface can be driven headless and cannot be recorded, or it can be recorded and cannot be driven, or only part of the main flow can be driven. Or the repo has no visible surface, and the reason says so.
- fail: The repo has a visible surface, and that surface cannot be driven headless and cannot be recorded headless.

### end-to-end-trace

Requests and logs trace end to end.

- pass: One request can be followed from entry to the response, and the logs for that same request can be read, with no gap.
- partial: The request can be followed and the logs for that request cannot be read, or the logs can be read and the request cannot be followed, or the path has a gap.
- fail: A request cannot be followed and the logs for a request cannot be read.

### cross-repo-run

The repo can run against another repo's branch.

- pass: This repo reaches a ready state against another repo's branch, inside the isolated container run.
- partial: This repo can be pointed at another repo's branch, and the run does not reach a ready state against that branch. Or it reaches a ready state only against its own default branch.
- fail: This repo cannot be pointed at another repo's branch.

## Steps

1. Read the repo. Note the build files, the dependency files, and the service-definition files. When `blueprint/readiness-report.json` exists and is a readiness report, read it.
2. When a report exists and none of those files differ from the tree at `audited_at`, stop. Do not write a new report. Do not open a draft PR.
3. When no report exists, or one of those files differs, run all six checks. Record `pass`, `partial`, or `fail`, each with a reason. A check that cannot be run is `fail`, and the reason says why.
4. For each evidence type, record the highest ladder level reachable now. When a higher level is blocked, record `blocking_gap`. When nothing blocks a higher level, omit `blocking_gap`.
5. Write `blueprint/readiness-report.json` with `schema_version` `0.1.0`, an opaque `repo` ref, and `audited_at`. The six check ids are each present once. The five evidence types are each present once.
6. When every check is `pass` and no evidence type has `blocking_gap`, omit `fix_pr` and omit `blocked`. Open no draft PR.
7. When any check is `partial` or `fail`, or any evidence type has `blocking_gap`, and this run can open a draft PR, open one draft PR for this audit run. Set `fix_pr` to a ref for that draft. Omit `blocked`. Do not open a second draft for the same run.
8. That draft describes outcomes for the gaps only: a containerized dev stack that starts on mock data, a seed step that loads that mock data and the test accounts, stubs for key services the checks could not stub, and an evidence step for the evidence types the report could not reach. It does not name a tool.
9. When a gap remains and this run cannot open a draft PR, write the report, omit `fix_pr`, and set `blocked.reason`. This is the headless path that lacks permission to open a PR.
10. Put no secrets, real customer data, prompts, or agent replies in the report, the draft, or a comment.
11. Do not merge. Do not mark a change request ready. Do not push to the default branch. A human merges.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline.

## Stop conditions

- Stop after the report is written and, when a gap remains and a draft can be opened, after that one draft exists.
- Stop when a stored report is still current for the build, dependency, and service-definition files. Write nothing on that path.
- Stop when the repo cannot be read. Write no report and do not invent check results.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- When the checks ran and a draft PR cannot be opened, the blocked status is `blocked` on `blueprint/readiness-report.json`, with a reason. Omit `fix_pr`.
- When the repo cannot be read, write no report and do not invent a work order. When a draft PR comment can be written on an existing change request, the comment states the reason.
- Do not ask a person to act inline.
- Put no prompts, agent replies, secrets, or file contents in the report or the comment.
