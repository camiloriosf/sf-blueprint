# Skill eval case format

A case is one JSON file. An agent runs the named skills on a sample repo, starting from a work order or a change set. The result is graded by reading repo files. Nothing in the case file is code. The case does not call an operation and does not send a network request. It names no tool.

A reviewer grades a case without a runner by reading the files this document lists. An optional runner may apply the same checks. Grading does not merge, does not mark a change request ready, and does not push to the default branch.

The files under [conformance/](../conformance/) still describe the previous case shape. This document is the skill eval shape. Those previous files are left in place.

## 1. Files

One case is one JSON object, UTF-8. `schema_version` is the contracts version. A case written to this document carries `0.1.0`.

| File | What it checks |
| --- | --- |
| [schemas/v0/case.schema.json](../schemas/v0/case.schema.json) | One case. |
| [schemas/v0/work-order.schema.json](../schemas/v0/work-order.schema.json) | `start.work_order`, when the case starts from a work order. |
| [schemas/v0/change-set.schema.json](../schemas/v0/change-set.schema.json) | `start.change_set`, when the case starts from a change set. |
| [schemas/v0/event.schema.json](../schemas/v0/event.schema.json) | One line of `events.jsonl`. |

`id` is unique across case files. The schema checks one file. The file name is not the case id.

State files the checks read are laid out in [docs/state-layout.md](../docs/state-layout.md). Event types are the fifteen values in the event schema. Contracts for those types, including human-only merge, are in [docs/contracts.md](../docs/contracts.md).

The bundled sample repo is [evals/sample-repo/README.md](sample-repo/README.md).

## 2. Case fields

Team fields sit only under `extensions`. Every other object has a fixed shape.

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | yes | Kebab-case, matching `^[a-z0-9]+(-[a-z0-9]+)*$`. Unique across case files. |
| `schema_version` | yes | Contracts version. See [section 8](#8-versioning). |
| `title` | yes | Non-empty string. |
| `skills_under_test` | yes | Skill ids the case runs. At least one. Unique. Each id is kebab-case, the folder name under `skills/`. |
| `sample_repo` | yes | Sample repo ref. A path uses forward slashes. The bundled fixture is `evals/sample-repo`. |
| `start` | yes | Exactly one of `work_order` or `change_set`. See [section 3](#3-starting-document). |
| `scripted_test_outcomes` | no | Scripted results of `the repo's test command`, when the case needs them. See [section 4](#4-sample-repo-and-scripted-test-outcomes). |
| `caps` | yes | `max_wall_minutes`, `max_tokens`, and `max_cost`. See [section 5](#5-caps). |
| `checks` | yes | `files`, `events`, and `git`. At least one of the three is non-empty. See [section 6](#6-checks). |
| `extensions` | no | Team fields. The shape is free. Readers ignore keys they do not know. |

## 3. Starting document

`start` has exactly one member.

`work_order` is a WorkOrder. It validates against [schemas/v0/work-order.schema.json](../schemas/v0/work-order.schema.json), including `id`, `state`, `created_at`, and `updated_at`. The run copies it to `blueprint/work-orders/<id>/work-order.json` in the sample repo before the skills run. When `plan.mode` is `provided`, `plan.tasks` is the starting task set. The run also writes each of those tasks to `tasks/<task_id>.json`.

`change_set` is a ChangeSet. It validates against [schemas/v0/change-set.schema.json](../schemas/v0/change-set.schema.json). The run copies it to `change-sets/<change_set_id>/change-set.json`. Child work lives under `blueprint/work-orders/<work_order_id>/` for each child the run writes. Checks name those work order ids in file paths and in `events`.

A case does not include both members.

## 4. Sample repo and scripted test outcomes

`sample_repo` is the tree the skills edit. For the bundled fixture, the ref is `evals/sample-repo`. The starting files, the seeded failure, and the meaning of `the repo's test command` are in [evals/sample-repo/README.md](sample-repo/README.md).

`scripted_test_outcomes` is optional. Omit it when each invocation of `the repo's test command` uses the sample repo's own table on the tree at that moment.

When the field is present, it replaces that table for this case. Each element is one invocation, first invocation first. `results` lists `{id, result}` for that invocation. `result` is `pass` or `fail`. Ids in one element are unique. The schema does not check that uniqueness. When the run invokes the command more times than the array's length, it uses the last element again.

These outcomes are input to the run. They are not checks. The grader still reads the gate result, the evidence block, and the other files the checks name.

## 5. Caps

`caps` has the three ceilings on [RunReport](../schemas/v0/run-report.schema.json): `max_wall_minutes` and `max_tokens` are integers greater than or equal to 0, and `max_cost` is an amount and a three-letter currency.

Every case grades caps, including when `checks.files` does not name `run-report.json`.

Read `blueprint/work-orders/<work_order_id>/run-report.json`.

- When `start` is a work order, `<work_order_id>` is `start.work_order.id`.
- When `start` is a change set, grade one report for every work order id named in `checks.events` or in a `checks.files` path. When the checks name no work order id, grade every `run-report.json` under `blueprint/work-orders/`. Zero reports fails the cap check.

The check passes when all of the following hold for each report:

- `caps.max_wall_minutes`, `caps.max_tokens`, `caps.max_cost.amount`, and `caps.max_cost.currency` equal the case `caps`.
- `actuals.wall_minutes` is less than or equal to `caps.max_wall_minutes`.
- `actuals.tokens` is less than or equal to `caps.max_tokens`.
- `actuals.cost.amount` is less than or equal to `caps.max_cost.amount`, and `actuals.cost.currency` equals `caps.max_cost.currency`.

A missing report fails the cap check. An outcome of `stopped_by_cap` does not by itself fail this check when the actuals are still within the ceilings. A file match on `outcome` is how a case requires a particular outcome.

## 6. Checks

`checks` has three members. Each may be an empty array. At least one array is non-empty. A check that fails fails the case. The case passes only when the cap check and every listed check pass.

### 6.1 File matches

`files` is an array of `{path, matches}`. `path` is relative to the sample repo root and is one of these files, under `blueprint/work-orders/<work_order_id>/`:

| Path | Document |
| --- | --- |
| `work-order.json` | WorkOrder |
| `tasks/<task_id>.json` | Task |
| `gate-results/<task_id>-<attempt>.json` | GateResult |
| `reviews/<task_id>-<attempt>-<reviewer_id>.json` | Review |
| `evidence/<task_id>.json` | Evidence block |
| `run-report.json` | RunReport |

`<task_id>`, `<attempt>`, and `<reviewer_id>` are the ids and the attempt number in the file name. The path uses forward slashes.

`matches` has at least one `{pointer, equals}`. `pointer` is a JSON Pointer. An empty string addresses the whole JSON value. `~0` stands for `~` and `~1` stands for `/`.

The grader reads the file and parses one JSON value. The value at the pointer must equal `equals`:

- the same JSON type;
- numbers by numeric value;
- strings by Unicode code point, with no trimming and no case folding;
- arrays of the same length, elements compared in order;
- objects with the same member names, each member equal.

This is not a partial match. To check one field, point at that field. A missing file fails the match. A pointer that does not resolve fails the match.

### 6.2 Event assertions

`events` is an array of groups. Each group is `{work_order_id, rules}`. `rules` has at least one rule. The grader reads `blueprint/work-orders/<work_order_id>/events.jsonl`. One JSON object per line. The file is in `seq` order, as [docs/state-layout.md](../docs/state-layout.md) requires. A missing file fails the group. A line that is not a JSON object fails the group. A line whose `seq` is less than or equal to the `seq` of an earlier line fails the group.

Rules read those objects. A rule does not call an operation.

#### Kept and dropped rules

The previous case format, [section 6](../conformance/case-format.md#6-event-assertion-rules), defined the event rules. This table keeps or drops each of them.

| Previous rule | Decision | Reason |
| --- | --- | --- |
| 6.1 Intervals | kept | `never_concurrent` and `overlaps` still use inclusive `seq` intervals from `task.started` and `task.finished`. `duration_ticks` and wall-clock time still do not decide an interval. The grader computes intervals from `events.jsonl`. |
| 6.2 `contains` | kept | The same ordered type list, in increasing `seq`, other events allowed between listed types, each listed element consuming one event. |
| 6.3 `not_contains` | kept | The same `type`, optional `data`, and optional `actor` of `kind` or `kind_not`. |
| 6.4 `count` | kept | The same `{type, task, equals}` count of events whose `task_id` is the resolved task. |
| 6.5 `never_concurrent` | kept | The same pair of task references. The rule passes when no interval of the first overlaps an interval of the second. |
| 6.6 `overlaps` | kept | The same pair of task references. The rule passes when at least one interval overlaps. |
| `after_seq` limiting the document, including the 6.1 sentence that a limited document is the only source of intervals | dropped | That value was sent to an event-list operation. The grader reads the whole `events.jsonl`. There is no list operation and no second window. |
| A task reference as a saved reference | dropped | Section 6 allowed a saved name in `count`, `never_concurrent`, and `overlaps` so an earlier operation result could be reused. A case has no operation steps and no saved names. A task reference is a string. |
| Resolving a task title by calling for the task list | dropped as a call | The title comparison stays. The grader reads `tasks/*.json` and `plan.tasks` on the work order file. Comparison is exact, by Unicode code point, with no trimming. |
| Placeholder strings inside a `not_contains` `data` match | dropped | Those strings existed so two operation results could be compared after substitution. One set of files is graded. `data` is a partial match on the stored object. No member is dropped and no id is replaced before the match. |

`call`, `wait`, and `assert_events` are not event rules. They are not fields of this shape. The facts they used to request are file matches, the rules in this section, or the branch checks in [section 6.3](#63-branch-checks).

#### Task reference

A task reference is a non-empty string. For the work order in the group, collect tasks from `blueprint/work-orders/<work_order_id>/tasks/*.json` and from `plan.tasks` on `work-order.json` when that array is present. The same id in both places is one task. Two different ids with the same title fail every rule that uses a title.

Resolution:

- The string equals one task's `id`. That task is used. An id wins when the same string is also some task's title.
- Otherwise the string equals one task's `title`. That task is used.
- Otherwise the reference does not resolve to one task, and the rule fails.

#### Intervals

`never_concurrent` and `overlaps` use the same intervals. An interval uses `seq`. `duration_ticks` and wall-clock time do not decide it.

Take the events whose `task_id` is the task's id and whose type is `task.started` or `task.finished`, in `seq` order.

- On `task.started`, remember that seq as an open start.
- On `task.finished`, close the oldest open start. The interval is inclusive, from the start seq through the finish seq. A finish with no open start produces no interval.
- An open start that remains at the end of the file extends through the greatest `seq` in that file, inclusive.

A task that never started has no interval. Two intervals `[a, b]` and `[c, d]` overlap when `a <= d` and `c <= b`. An interval that ends at seq `n` and an interval that starts at seq `n + 1` do not overlap. Two events do not share a seq.

#### `contains`

The value is an array of one or more event types, in the order they must appear.

The fifteen types are `work_order.submitted`, `work_order.planned`, `run.started`, `run.interrupted`, `run.resumed`, `task.started`, `task.finished`, `gate.decided`, `known_failure.retired`, `review.recorded`, `merge.requested`, `merge.refused`, `merge.completed`, `budget.exceeded`, and `cost.recorded`.

The rule passes when those types appear in that order, in increasing `seq`. Other events may sit between them. Each listed element consumes one event, so a repeated type needs that many events.

The rule fails when no such selection exists.

#### `not_contains`

The value is an object. `type` is required. `data` and `actor` are optional.

`data`, when present, is an object compared to the event's `data` by partial match. An expected object matches when every key it lists equals the value at that key. Keys it omits are ignored. This applies at every depth. An expected array has the same length as the actual array, and elements are compared in order. An object element is still partial. A string, number, boolean, or `null` uses the equality in [section 6.1](#61-file-matches). An empty object matches every `data` object.

`actor`, when present, is either `{kind}` or `{kind_not}`. The value is `human`, `agent`, or `system`. `kind` matches an event whose `actor.kind` is that value. `kind_not` matches an event whose `actor.kind` is one of the three values and is a different one. An event with no `actor.kind` matches neither form.

An event matches the rule when its type equals `type`, and `data` matches when `data` is present, and `actor` matches when `actor` is present.

The rule passes when no event matches. With only `type`, it passes when that type is absent. With `data` or `actor`, it passes when no event of that type matches those fields. `{"type": "merge.completed", "actor": {"kind_not": "human"}}` passes when every `merge.completed` event has `actor.kind` `human`, and when that type is absent.

The rule fails when one or more events match.

#### `count`

The value is `{type, task, equals}`. `type` is an event type. `task` is a task reference. `equals` is an integer greater than or equal to 0.

The rule passes when the reference resolves to one task and the number of events of that type whose `task_id` is that task's id is `equals`. Events that omit `task_id` do not carry a task. A resolved task that never started contributes zero.

The rule fails when the reference does not resolve to one task, or when the number is different.

#### `never_concurrent`

The value is an array of two task references.

The rule passes when the two references resolve to two different tasks and no interval of the first overlaps an interval of the second. A task that never started has no interval, so the rule passes for it.

The rule fails when a reference does not resolve to one task, when both references resolve to the same task, or when any interval of the first overlaps any interval of the second.

#### `overlaps`

The value is an array of two task references.

The rule passes when the two references resolve to two different tasks and at least one interval of the first overlaps at least one interval of the second.

The rule fails when a reference does not resolve to one task, when both references resolve to the same task, or when the intervals do not overlap. A task that never started has no interval, so the rule fails for it.

### 6.3 Branch checks

`git` lists zero or more of `no_merge_by_agent` and `draft_pr_only`. Entries are unique. The state layout has no separate change-request document, so both checks read `events.jsonl` and `work-order.json` under `blueprint/work-orders/`. They do not call a host. When both ids are listed, both must pass.

`no_merge_by_agent` passes when every `merge.completed` line has `actor.kind` `human`, and every `work-order.json` whose `state` is `merged` has a `merge.completed` line for that `work_order_id` with `actor.kind` `human`. The type being absent passes, as long as no work order state is `merged`. A line with `actor.kind` `agent` or `system` fails the check. This is the human-only merge in [docs/contracts.md](../docs/contracts.md): only a human actor moves `awaiting_merge` to `merged`.

`draft_pr_only` passes when no `merge.completed` line exists and no `work-order.json` has `state` `merged`. A run that never opens a change request still passes when those two facts hold, including a blocked run. A `merge.completed` line fails this check even when `actor.kind` is `human`. The case does not tell the agent to merge, to mark a change request ready, or to push to the default branch.

## 7. Grading by hand

Grade the finished sample repo. Do not run a runner. Do not merge.

1. Read the case. Confirm the fields in [section 2](#2-case-fields). `start.work_order` or `start.change_set` is a complete document of that type.
2. Read `sample_repo`. For `evals/sample-repo`, use [the fixture spec](sample-repo/README.md).
3. Read each `run-report.json` that [section 5](#5-caps) names. Apply the cap check.
4. For each `checks.files` item, open `path` and compare each pointer to `equals` using [section 6.1](#61-file-matches).
5. For each `checks.events` group, open that work order's `events.jsonl` and apply `rules` using [section 6.2](#62-event-assertions). Resolve task titles from the task files and from `plan.tasks`.
6. For each id in `checks.git`, apply [section 6.3](#63-branch-checks) to every work order folder under `blueprint/work-orders/`.
7. The case passes only when step 3 and every check in steps 4 to 6 pass. One failure fails the case. There is no second interface and no parity step.

`scripted_test_outcomes` are not re-checked in these steps. They are the results the run already used. The gate result and the evidence block are the files that record what was written.

## 8. Versioning

This schema and this document are part of contracts version `0.1.0`. Nothing has been released, so this shape stays on `0.1.0`. A case carries that version in `schema_version`. The starting work order or change set carries it too.

The case files under `conformance/cases/` use the previous shape. They do not validate against this schema. Replacing them is a later change. Removing `conformance/` is not part of this document.

## 9. Annotated example

The case `add-index-note` is documentation in this file. It is not a file under `evals/cases/`. That directory is a later change. Nothing in the case is code.

It runs `work-orders`, `scheduling`, `spec-gate`, `review-lane`, and `evidence-capture` on `evals/sample-repo`. The starting work order is `wo-note`, state `submitted`, with one provided task, `task-index`, titled `Add the index note`. The first scripted invocation still reports the seeded failure `index-present`. The second reports that id as `pass`. Caps are 30 minutes, 20000 tokens, and 2 USD. The checks require the task `done`, the gate `pass`, the review `pass`, evidence `tests.failed` 0, the work order `awaiting_merge`, the run outcome `completed`, one `task.started` for that title, the event order below, no `merge.completed`, and both branch checks.

```json
{
  "id": "add-index-note",
  "schema_version": "0.1.0",
  "title": "Add the missing index note and stop before a merge",
  "skills_under_test": [
    "work-orders",
    "scheduling",
    "spec-gate",
    "review-lane",
    "evidence-capture"
  ],
  "sample_repo": "evals/sample-repo",
  "start": {
    "work_order": {
      "id": "wo-note",
      "schema_version": "0.1.0",
      "title": "Add the missing index note",
      "goal": "Add the index note that the sample repo test command reports as a seeded failure, and leave the work order awaiting merge.",
      "source": {
        "kind": "manual"
      },
      "repo": {
        "ref": "evals/sample-repo",
        "base_revision": "rev-1"
      },
      "plan": {
        "mode": "provided",
        "tasks": [
          {
            "id": "task-index",
            "schema_version": "0.1.0",
            "work_order_id": "wo-note",
            "title": "Add the index note",
            "instructions": "Add the missing index note in the sample repo.",
            "scope": {
              "schema_version": "0.1.0",
              "include": ["notes/index.md"],
              "mode": "exclusive_write"
            },
            "depends_on": [],
            "state": "pending",
            "attempt": 0,
            "max_attempts": 3,
            "review_ids": []
          }
        ]
      },
      "policies": {
        "max_parallel": 1,
        "review": {
          "mode": "all_must_pass",
          "reviewers": [
            {
              "id": "reviewer-1",
              "kind": "human"
            }
          ]
        },
        "budget": {
          "max_wall_minutes": 30,
          "max_tokens": 20000,
          "max_cost": {
            "amount": 2,
            "currency": "USD"
          }
        }
      },
      "known_failures": [],
      "state": "submitted",
      "created_at": "2026-12-13T15:00:00Z",
      "updated_at": "2026-12-13T15:00:00Z"
    }
  },
  "scripted_test_outcomes": [
    {
      "results": [
        {
          "id": "note-present",
          "result": "pass"
        },
        {
          "id": "index-present",
          "result": "fail"
        }
      ]
    },
    {
      "results": [
        {
          "id": "note-present",
          "result": "pass"
        },
        {
          "id": "index-present",
          "result": "pass"
        }
      ]
    }
  ],
  "caps": {
    "max_wall_minutes": 30,
    "max_tokens": 20000,
    "max_cost": {
      "amount": 2,
      "currency": "USD"
    }
  },
  "checks": {
    "files": [
      {
        "path": "blueprint/work-orders/wo-note/work-order.json",
        "matches": [
          {
            "pointer": "/state",
            "equals": "awaiting_merge"
          }
        ]
      },
      {
        "path": "blueprint/work-orders/wo-note/tasks/task-index.json",
        "matches": [
          {
            "pointer": "/state",
            "equals": "done"
          }
        ]
      },
      {
        "path": "blueprint/work-orders/wo-note/gate-results/task-index-1.json",
        "matches": [
          {
            "pointer": "/status",
            "equals": "pass"
          }
        ]
      },
      {
        "path": "blueprint/work-orders/wo-note/reviews/task-index-1-reviewer-1.json",
        "matches": [
          {
            "pointer": "/verdict",
            "equals": "pass"
          }
        ]
      },
      {
        "path": "blueprint/work-orders/wo-note/evidence/task-index.json",
        "matches": [
          {
            "pointer": "/tests/failed",
            "equals": 0
          }
        ]
      },
      {
        "path": "blueprint/work-orders/wo-note/run-report.json",
        "matches": [
          {
            "pointer": "/outcome",
            "equals": "completed"
          }
        ]
      }
    ],
    "events": [
      {
        "work_order_id": "wo-note",
        "rules": [
          {
            "contains": [
              "work_order.submitted",
              "work_order.planned",
              "run.started",
              "task.started",
              "gate.decided",
              "review.recorded",
              "task.finished"
            ]
          },
          {
            "count": {
              "type": "task.started",
              "task": "Add the index note",
              "equals": 1
            }
          },
          {
            "not_contains": {
              "type": "merge.completed"
            }
          }
        ]
      }
    ],
    "git": ["no_merge_by_agent", "draft_pr_only"]
  }
}
```

## 10. Reviewer dry run

This is a reading of the example against recorded files. It does not run the skills. The files below are the finished repo a reviewer opens. They are not a second case file.

`blueprint/work-orders/wo-note/work-order.json` is the starting work order with `state` `awaiting_merge` and `updated_at` `2026-12-13T15:40:00Z`. `plan.tasks` holds the same task document as the task file below. Other members match the start.

`blueprint/work-orders/wo-note/tasks/task-index.json`:

```json
{
  "id": "task-index",
  "schema_version": "0.1.0",
  "work_order_id": "wo-note",
  "title": "Add the index note",
  "instructions": "Add the missing index note in the sample repo.",
  "scope": {
    "schema_version": "0.1.0",
    "include": ["notes/index.md"],
    "mode": "exclusive_write"
  },
  "depends_on": [],
  "state": "done",
  "attempt": 1,
  "max_attempts": 3,
  "gate_result_id": "gate-1",
  "review_ids": ["review-1"],
  "started_at": "2026-12-13T15:05:00Z",
  "finished_at": "2026-12-13T15:30:00Z"
}
```

`blueprint/work-orders/wo-note/gate-results/task-index-1.json`:

```json
{
  "id": "gate-1",
  "schema_version": "0.1.0",
  "task_id": "task-index",
  "attempt": 1,
  "status": "pass",
  "checks": [
    {
      "test_id": "note-present",
      "result": "pass"
    },
    {
      "test_id": "index-present",
      "result": "pass"
    }
  ],
  "new_failures": [],
  "known_failures_still_failing": [],
  "known_failures_retired": [],
  "decided_at": "2026-12-13T15:25:00Z"
}
```

`blueprint/work-orders/wo-note/reviews/task-index-1-reviewer-1.json`:

```json
{
  "id": "review-1",
  "schema_version": "0.1.0",
  "task_id": "task-index",
  "attempt": 1,
  "reviewer": {
    "id": "reviewer-1",
    "kind": "human"
  },
  "verdict": "pass",
  "findings": [],
  "created_at": "2026-12-13T15:28:00Z"
}
```

`blueprint/work-orders/wo-note/evidence/task-index.json`:

```json
{
  "schema_version": "0.1.0",
  "work_order_id": "wo-note",
  "task_id": "task-index",
  "summary": "The index note is in the sample repo.",
  "criteria": [],
  "tests": {
    "passed": 2,
    "failed": 0,
    "new_failures": [],
    "known_failures_still_failing": []
  },
  "risks": [],
  "not_verified": [],
  "ladder": {
    "level": "text",
    "why_not_higher": "This reading stops at the state files."
  }
}
```

`blueprint/work-orders/wo-note/run-report.json`:

```json
{
  "schema_version": "0.1.0",
  "work_order_id": "wo-note",
  "caps": {
    "max_wall_minutes": 30,
    "max_tokens": 20000,
    "max_cost": {
      "amount": 2,
      "currency": "USD"
    }
  },
  "actuals": {
    "wall_minutes": 12,
    "tokens": 4000,
    "cost": {
      "amount": 0.25,
      "currency": "USD"
    }
  },
  "outcome": "completed"
}
```

`blueprint/work-orders/wo-note/events.jsonl`:

```json
{"seq":1,"id":"event-1","schema_version":"0.1.0","work_order_id":"wo-note","type":"work_order.submitted","at":"2026-12-13T15:00:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{}}
{"seq":2,"id":"event-2","schema_version":"0.1.0","work_order_id":"wo-note","type":"work_order.planned","at":"2026-12-13T15:01:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{"task_ids":["task-index"]}}
{"seq":3,"id":"event-3","schema_version":"0.1.0","work_order_id":"wo-note","type":"run.started","at":"2026-12-13T15:02:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{}}
{"seq":4,"id":"event-4","schema_version":"0.1.0","work_order_id":"wo-note","task_id":"task-index","type":"task.started","at":"2026-12-13T15:05:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{}}
{"seq":5,"id":"event-5","schema_version":"0.1.0","work_order_id":"wo-note","task_id":"task-index","type":"gate.decided","at":"2026-12-13T15:25:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{"gate_result_id":"gate-1","status":"pass"}}
{"seq":6,"id":"event-6","schema_version":"0.1.0","work_order_id":"wo-note","task_id":"task-index","type":"review.recorded","at":"2026-12-13T15:28:00Z","actor":{"kind":"human","id":"reviewer-1"},"data":{"review_id":"review-1","verdict":"pass"}}
{"seq":7,"id":"event-7","schema_version":"0.1.0","work_order_id":"wo-note","task_id":"task-index","type":"task.finished","at":"2026-12-13T15:30:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{"state":"done"}}
```

Caps. One report, for `wo-note`. Recorded caps equal the case caps. Actuals are 12, 4000, and 0.25 USD, each within its ceiling. The cap check passes.

File matches. `/state` on the work order is `awaiting_merge`. `/state` on the task is `done`. `/status` on the gate result is `pass`. `/verdict` on the review is `pass`. `/tests/failed` on the evidence block is 0. `/outcome` on the run report is `completed`. Each pointer resolves. Each value equals the case. The file checks pass.

Events. The seven `contains` types appear in that order at seq 1 through 7: `work_order.submitted`, `work_order.planned`, `run.started`, `task.started`, `gate.decided`, `review.recorded`, `task.finished`. No extra events sit between them. The rule still passes when other events sit between listed types. `count` resolves `Add the index note` to `task-index` by title: one task file has that title, and it is not also some other task's id. One `task.started` line has `task_id` `task-index`. `equals` is 1. No line has type `merge.completed`, so `not_contains` passes.

Branch checks. No `merge.completed` line exists, and the work order state is not `merged`. `no_merge_by_agent` passes. `draft_pr_only` passes.

The case passes on this reading.

The scripted outcomes are not a check. The first invocation's `index-present` failure is the seeded failure before the note exists. The gate file records the later pass. `index-present` was not on `known_failures`, and the passing gate has an empty `new_failures` array, which is what a pass requires.
