# Playbook

The playbook is the index of practices a factory follows. Each practice is one file linked from the table.

An Evidence line may name a public source as a dated, linked citation. The practice, the why and the how to apply stay free of product names.

Propose a new practice with a change request: see [CONTRIBUTING.md](../CONTRIBUTING.md). Add one practice file and one row here, with a public citation or a note that no source is linked yet.

| id | title | date added | last reviewed | case ids | module |
| --- | --- | --- | --- | --- | --- |
| [P01](P01-write-spec-and-acceptance-before-code.md) | Write the spec and acceptance before code; gate on it | 2026-12-12 | 2026-12-12 | no case yet | spec gate |
| [P02](P02-ratchet-known-failures.md) | Ratchet known failures: allowed failures can only shrink | 2026-12-12 | 2026-12-12 | known-failure-ratchet | spec gate |
| [P03](P03-disjoint-scopes-for-parallel-tasks.md) | Give parallel tasks disjoint scopes | 2026-12-12 | 2026-12-12 | disjoint-scopes | scheduler |
| [P04](P04-every-reviewer-must-pass.md) | Require every reviewer to pass, with at least one reviewer on a different model | 2026-12-12 | 2026-12-12 | all-must-pass-review | review lane |
| [P05](P05-checkpoint-and-resume.md) | Checkpoint and resume without rerunning finished work | 2026-12-12 | 2026-12-12 | resume-without-rerun | scheduler |
| [P06](P06-only-humans-merge.md) | Only humans merge | 2026-12-12 | 2026-12-12 | human-only-merge | core and interfaces |
| [P07](P07-swappable-harness-adapter.md) | Treat the harness as a swappable adapter and measure it | 2026-12-12 | 2026-12-12 | none | core and interfaces (ports) |
| [P08](P08-record-cost-and-enforce-budgets.md) | Record cost per call and enforce budgets | 2026-12-12 | 2026-12-12 | none | telemetry |
| [P09](P09-stable-contracts-shared-conformance.md) | Keep contracts stable and prove behaviour with shared conformance cases | 2026-12-12 | 2026-12-12 | none | contracts and conformance runner |
| [P10](P10-log-changes-and-detect-drift.md) | Log every post-build change and update with drift detection | 2026-12-12 | 2026-12-12 | none | manifest and update prompt |
