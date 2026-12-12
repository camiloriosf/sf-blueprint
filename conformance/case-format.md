# Conformance case format

How a case file is written, how the runner reads each step, and how the runner writes the result report. The runner specification says how a run is organized. This document defines the files. The two agree: where this document names a field, the runner specification's rule for that behaviour still applies.

Nothing in a case file is code. A case is data. The runner reads it. The runner does not execute the case file.

## 1. Purpose and files

Every runner reads the same cases and writes the same results. One case is one JSON file. The file is UTF-8. It holds one JSON object.

The cases directory is `cases_dir` from the runner configuration. A case file is a file whose path relative to that directory contains no `/` and ends with `.json`. Any other name is ignored. The runner sorts case files by that relative path, ascending by Unicode code point, and runs that sequence.

Schemas:

| File | What it checks |
| --- | --- |
| [schemas/v0/case.schema.json](../schemas/v0/case.schema.json) | One case, including its steps. |
| [schemas/v0/conformance-script.schema.json](../schemas/v0/conformance-script.schema.json) | The script object inside the case. |
| [schemas/v0/conformance-result.schema.json](../schemas/v0/conformance-result.schema.json) | The runner's report. |

`id` is unique across case files. The schema checks one file, so it cannot see the others. A repeated `id`, or a file that does not validate, is a configuration error: the runner exits 2 and does not run cases. The file name is not the case id.

Related documents: [interface.md](interface.md), [runner-spec.md](runner-spec.md), [Contracts](../docs/contracts.md), and the [playbook index](../playbook/README.md).

Before the steps of a case that runs, each interface calls `conformance.reset` with `{}` and then `conformance.load_script` with `{script: <the case's script object>}`. Those two calls are setup. They are not steps. A success body of `{}` is not a recorded step result.

## 2. Case fields

`schema_version` is the contracts version. A case written to this document carries `0.1.0`.

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | yes | Kebab-case, matching `^[a-z0-9]+(-[a-z0-9]+)*$`. Unique across case files. |
| `schema_version` | yes | Contracts version. See [section 12](#12-versioning). |
| `title` | yes | Non-empty string. |
| `practice` | yes | One playbook practice, `P01` through `P10`. A case that proves no listed practice is not allowed. |
| `requires_modules` | yes | Module ids. May be empty. Entries are unique. |
| `script` | yes | Inline conformance script. See [section 7](#7-conformance-script). |
| `steps` | yes | Ordered steps. At least one. See [section 3](#3-steps). |
| `unordered_paths` | no | JSON Pointers of arrays compared without regard to order. See [section 5](#5-partial-match-and-unordered-arrays). |
| `extensions` | no | Team fields. The shape is free. Readers ignore keys they do not know. |

`requires_modules` uses the seven module ids. Required modules are `core-and-interfaces`, `scheduler`, `spec-gate`, and `review-lane`. Optional modules are `planner`, `telemetry`, and `dashboard`.

A module is built when the manifest `modules` array has an entry with that `name` and `build_progress` `passing`. Any other `build_progress`, or a missing name, means the module is not built. The runner decides before either interface runs. A case skipped on one interface is skipped on both. The runner does not call the factory for a skipped case.

- When `requires_modules` is empty, or every listed id is built, the case runs.
- When at least one required module id in the list is not built, the case fails on both interfaces. `reason` on those entries names the unmet required module ids.
- When every unmet id is an optional module id, the case is skipped on both interfaces and listed. `reason` names the unmet optional module ids.

`unordered_paths` entries are unique. Each entry is a JSON Pointer: an empty string, or a string that matches `^(/([^~/]|~0|~1)*)*$`. `~0` stands for `~` and `~1` stands for `/`.

Team fields sit only under `extensions`. Every other object in the case has a fixed shape.

## 3. Steps

`steps` is an array of at least one step, run in order. Each step is an object with exactly one member: `call`, `wait`, or `assert_events`. The value of that member is the step body.

Step numbers are 1-based. The first element of `steps` is step 1. Setup calls are not steps.

A step passes or fails on its own. The recorded result of the interface is one element per step, in order, including a step that failed. Parity compares those arrays after normalization. [Section 5](#5-partial-match-and-unordered-arrays) says what normalization does.

### 3.1 `call`

The runner substitutes saved references in `input`, invokes `op` on the current interface, and records the document the factory returned.

| Field | Required | Meaning |
| --- | --- | --- |
| `op` | yes | One of the twelve operations: `info`, `work_order.submit`, `work_order.get`, `work_order.run`, `work_order.stop`, `work_order.resume`, `task.list`, `task.get`, `events.list`, `merge.request`, `conformance.load_script`, `conformance.reset`. |
| `input` | yes | JSON object. The operation's input, after substitution. |
| `expect` | yes | Exactly one of `output` or `error_code`. |
| `save` | no | Object mapping a name to a JSON Pointer. See [section 4](#4-saved-values-and-references). |

`expect.output` is any JSON value. It is compared after normalization, by the partial match in [section 5](#5-partial-match-and-unordered-arrays).

`expect.error_code` is one of `invalid_input`, `not_found`, `conflict`, `policy_denied`, `not_supported`, `timeout`, and `internal`. The runner compares it to `error.code` of an error envelope. `error.message` is not compared. `details`, when present, is not compared by this expectation. Parity still sees `details`.

The step passes when the factory returns one conforming document and the expectation matches: `output` matches the normalized document, or `error_code` equals `error.code`.

The step fails when:

- the normalized document does not match `output`;
- `expect` is `error_code` and the document is not an envelope, or `error.code` is a different code;
- a saved reference or a `save` pointer does not resolve, and [section 4](#4-saved-values-and-references) says what is recorded;
- the binding breaks, as the runner specification records with code `internal`.

A success document does not match an `error_code` expectation. An envelope matches an `output` expectation only when that value partially matches the envelope. Use `error_code` for an error.

### 3.2 `wait`

The runner polls until every field check matches, or until `timeout_s` elapses.

| Field | Required | Meaning |
| --- | --- | --- |
| `until.op` | yes | `work_order.get` or `events.list`. |
| `until.input` | yes | Input for that poll, after substitution. |
| `until.match` | yes | At least one field check. This array is the `until` predicate in the runner specification. |
| `timeout_s` | yes | Seconds, greater than zero, from the start of the wait. |

Each check is `{path, value}`. `path` is an array of one or more non-empty object-member names, read from the root of the raw success document. The first name is a member of the document. Each following name is a member of the object reached so far. A missing member does not match. A path does not enter arrays: a name such as `0` is a member name, and it is not an index.

`value` is any JSON value. Comparison is equality from the runner specification, section 5.4: the same booleans, numeric values, strings, array lengths and elements, and object members. It is not a partial match. An expected object must have the same member names as the value at that path.

The runner polls immediately. While the predicate does not hold, it waits `poll_interval_ms` and polls again. It stops when every check matches or when `timeout_s` has elapsed. A poll is limited by `operation_s`. The predicate sees the raw success document.

The step passes when a poll returns a success document on which every check matches, and `timeout_s` has not elapsed. The recorded result is `{"satisfied": true}`. That object is the step's expected value.

The step fails when:

- `timeout_s` elapses first. The recorded result is an envelope with code `timeout`. The message text is not significant. The step fails even when `case_s` still remains.
- a poll returns an error envelope. The recorded result is that envelope. The runner does not poll again.
- a poll produces no conforming document within `operation_s`. The recorded result is an envelope with code `timeout`.
- a saved reference in `until.input` does not resolve.

### 3.3 `assert_events`

The runner calls `events.list` and applies `rules` to the raw document. The recorded result is that document. Parity uses it after normalization. The rules themselves read the raw document, so a task id and a title compare to the factory's values. A rule does not contain a placeholder.

| Field | Required | Meaning |
| --- | --- | --- |
| `work_order` | yes | Work order id string, or a saved reference that resolves to one. |
| `after_seq` | no | Integer greater than or equal to 0. When present, the runner sends it as `events.list` `after_seq`. When omitted, the runner sends `{work_order_id}` and the document contains every event. |
| `rules` | yes | At least one event rule. See [section 6](#6-event-assertion-rules). |

The call input is `{work_order_id}` or `{work_order_id, after_seq}`. `work_order_id` is the resolved `work_order` value.

The step passes when `events.list` returns a success document and every rule passes against that document.

The step fails when `work_order` does not resolve, when `events.list` returns an error envelope, or when any rule fails. An error envelope from `events.list` is the recorded result. A rule failure leaves the success document as the recorded result. An unresolved `work_order` is recorded as [section 4](#4-saved-values-and-references) describes.

## 4. Saved values and references

A saved reference is an object whose only member is `$ref_saved`. The value is a name:

```json
{"$ref_saved": "work_order_id"}
```

The name matches `^[A-Za-z_][A-Za-z0-9_]*$`.

`call.save` maps such a name to a JSON Pointer into that step's recorded result. The pointer is resolved on the raw document, before normalization. The saved value is the JSON value at that pointer, of whatever type the pointer yields. Names in one `save` object are unique because they are object keys. A pointer that does not resolve fails the step. The factory document remains the recorded result, and the name is not saved.

A name saved by a step is available to later steps. Substitution of that step's own `input` runs before its `save`, so the names it saves serve later steps. Saving the same name on a later step replaces the value for steps after that later step.

A saved reference may appear as a value inside `call.input` and inside `wait.until.input`, including inside nested objects and arrays. It may appear as `assert_events.work_order`. It may appear as a task reference in a `count`, `never_concurrent`, or `overlaps` rule. The `input` object itself is not a saved reference. Substitution replaces the reference object with the saved value, then the runner sends the input.

When a step's input, `work_order`, or task reference uses a name that is not saved, the step fails before the factory call. The recorded result is an envelope with code `internal`. The message text is not significant. The runner still runs the other interface.

Placeholders such as `<id1>` are a comparison device. They are written in expectations. The runner sends substituted saved values to the factory. It does not send these placeholders.

## 5. Partial match and unordered arrays

Expectations and parity use the runner specification, [section 5](runner-spec.md#5-normalization). This section is the part a case author uses. The algorithm, the drop list, generated ids, and canonical sort text are defined there.

Normalization, on each interface separately, drops timestamp members and `error.message`, replaces generated ids with placeholders `<id1>`, `<id2>`, `<id3>`, and so on, in first-appearance order, and then sorts arrays marked by `unordered_paths`. The same case text is used for both interfaces. Each interface builds its own placeholder map by the same rules.

An expected object matches when every key it lists is equal, after normalization, to the value at that key in the actual object. Keys the expected object omits are ignored. This applies at every depth. An expected array has the same length as the actual array, and elements are compared in order, after any unordered sort. An object element is still partial. A string, number, boolean, or `null` uses exact comparison: numbers by value, strings by Unicode code point, with no trimming and no case folding.

A placeholder in an expectation matches that placeholder in the normalized actual. The author numbers them in first-appearance order for a single interface.

`unordered_paths` lists JSON Pointers. The runner resolves each pointer against each step's recorded document after placeholder substitution. A pointer that does not resolve in a step leaves that step unchanged. A pointer that resolves to an array is sorted by the canonical text in the runner specification, section 5.5, ascending by Unicode code point, and is then compared in that order. Two arrays then match when they contain the same elements, including duplicates, in either original order. The sort does not drop duplicates. A pointer that resolves to a value that is not an array fails that interface.

The empty pointer addresses the whole step result. A step result is an object, so that pointer fails the interface. Point at the array.

`tasks` from `task.list` and `events` from `events.list` already have a contract order. Leave them off `unordered_paths`.

## 6. Event assertion rules

Each rule is an object with exactly one member: `contains`, `not_contains`, `count`, `never_concurrent`, or `overlaps`. Rules run against the raw `events` array of the `events.list` document, and that array is in `seq` order. `overlaps` is an extension of `contains`, `not_contains`, `count`, and `never_concurrent`. Those four cannot require that two tasks run at the same time, and later cases need that check.

A task reference is a saved reference or a string. A saved reference must resolve to a string, and that string is a task id. A string is a task title. Title comparison is exact, by Unicode code point, with no trimming. The runner looks up titles on the tasks of the same work order.

Resolution:

- One task matches. The rule uses that task.
- No task matches, or more than one task matches. The rule fails.
- A saved reference does not resolve to a string. The step fails, as in [section 4](#4-saved-values-and-references).

### 6.1 Intervals

`never_concurrent` and `overlaps` use the same intervals. An interval uses `seq`. `duration_ticks` and wall-clock time do not decide it.

Take the events whose `task_id` is the task's id and whose type is `task.started` or `task.finished`, in `seq` order.

- On `task.started`, remember that seq as an open start.
- On `task.finished`, close the oldest open start. The interval is inclusive, from the start seq through the finish seq. A finish with no open start produces no interval.
- An open start that remains at the end of the document extends through the greatest `seq` in that document, inclusive. The end is that last seq.

A task that never started has no interval. Two intervals `[a, b]` and `[c, d]` overlap when `a <= d` and `c <= b`. An interval that ends at seq `n` and an interval that starts at seq `n + 1` do not overlap. Two events do not share a seq.

If `after_seq` limited the document, only events in that document form intervals.

### 6.2 `contains`

The value is an array of one or more event types, in the order they must appear.

The fifteen types are `work_order.submitted`, `work_order.planned`, `run.started`, `run.interrupted`, `run.resumed`, `task.started`, `task.finished`, `gate.decided`, `known_failure.retired`, `review.recorded`, `merge.requested`, `merge.refused`, `merge.completed`, `budget.exceeded`, and `cost.recorded`.

The rule passes when those types appear in that order, in increasing `seq`. Other events may sit between them. Each listed element consumes one event, so a repeated type needs that many events.

The rule fails when no such selection exists.

### 6.3 `not_contains`

The value is an object. `type` is required. `data` and `actor` are optional.

`data`, when present, is an object compared to the event's `data` by partial match ([section 5](#5-partial-match-and-unordered-arrays)). An empty object matches every `data` object.

`actor`, when present, is either `{kind}` or `{kind_not}`. The value is `human`, `agent`, or `system`. `kind` matches an event whose `actor.kind` is that value. `kind_not` matches an event whose `actor.kind` is one of the three values and is a different one. An event with no `actor.kind` matches neither form.

An event matches the rule when its type equals `type`, and `data` matches when `data` is present, and `actor` matches when `actor` is present.

The rule passes when no event matches. With only `type`, it passes when that type is absent. With `data` or `actor`, it passes when no event of that type matches those fields. `{"type": "merge.completed", "actor": {"kind_not": "human"}}` passes when every `merge.completed` event has `actor.kind` `human`, and when that type is absent.

The rule fails when one or more events match.

### 6.4 `count`

The value is `{type, task, equals}`. `type` is an event type. `task` is a task reference. `equals` is an integer greater than or equal to 0.

The rule passes when the reference resolves to one task and the number of events of that type whose `task_id` is that task's id is `equals`. Events that omit `task_id` do not carry a task. A resolved task that never started contributes zero.

The rule fails when the reference does not resolve to one task, or when the number is different.

### 6.5 `never_concurrent`

The value is an array of two task references.

The rule passes when the two references resolve to two different tasks and no interval of the first overlaps an interval of the second. A task that never started has no interval, so the rule passes for it.

The rule fails when a reference does not resolve to one task, when both references resolve to the same task, or when any interval of the first overlaps any interval of the second.

### 6.6 `overlaps`

The value is an array of two task references. This is the extension rule.

The rule passes when the two references resolve to two different tasks and at least one interval of the first overlaps at least one interval of the second.

The rule fails when a reference does not resolve to one task, when both references resolve to the same task, or when the intervals do not overlap. A task that never started has no interval, so the rule fails for it.

## 7. Conformance script

`script` is the object `conformance.load_script` receives as its `script` member. The runner passes it through and does not rewrite it. The script has a fixed shape. It has no `extensions` member and no `schema_version`. The case carries `schema_version`.

The script supplies the three scripted adapters:

| Adapter | Script field |
| --- | --- |
| Harness | `changed_paths` on the attempt |
| Test command | `tests` on the attempt |
| Reviewers | `reviews` on the attempt |

Stops are case steps. The script has no stop field. A stop is a `work_order.stop` call.

The only required member is `tasks`, an array. Each element is `{title, attempts}`.

`title` is a non-empty string. Titles are unique within the script. The schema cannot check across elements. A repeated title fails the case on both interfaces, and the runner does not run the steps. The runner matches a factory task to a script entry by title, with the same exact string comparison as a task reference. A script entry whose title matches no task is unused. A task the run executes should have one entry. This format assigns no outcome to a title that is absent.

`attempts` has at least one element. The first element is attempt 1, the second is attempt 2, and so on. When the factory runs an attempt number greater than the length of the array, it uses the last element again.

Each attempt requires `changed_paths`, `tests`, and `duration_ticks`. `reviews` is optional.

| Field | Meaning |
| --- | --- |
| `changed_paths` | Array of non-empty strings. Paths the harness adapter reports as changed. May be empty. |
| `tests` | Object. Names are test ids. Each value is `pass` or `fail`. May be empty. |
| `duration_ticks` | Integer greater than or equal to 0. Logical time for this attempt. It is not a wall-clock reading. The factory uses it so two tasks can be in progress together without a clock. Cases judge that overlap by `seq`, through `never_concurrent` and `overlaps`. |
| `reviews` | Array of verdicts for this attempt. Omit it, or use an empty array, when the attempt has no scripted verdicts. Those two writings mean the same. |

Each review is `{reviewer_id, verdict, findings}`. `reviewer_id` is an id. `verdict` is `pass` or `fail`. One entry is one reviewer for this attempt. `findings` is an array of finding objects, possibly empty. A finding has `severity` (`blocker`, `major`, `minor`, or `info`) and a non-empty `message`. `location` is an optional non-empty string. That is the Review finding shape.

The script does not contain a gate-result document. The factory builds the gate result from `tests` and from the work order's `known_failures`. A case checks that result with `task.get` and with the events `gate.decided` and `known_failure.retired`.

## 8. Result report

The runner writes one report for the suite. `schema_version` is the contracts version of the report. `blueprint_version` is the blueprint version of the factory under test. Both are semver core strings. A report written to this document carries `schema_version` `0.1.0`.

| Field | Required | Meaning |
| --- | --- | --- |
| `schema_version` | yes | Contracts version. |
| `blueprint_version` | yes | Blueprint version of the factory under test. |
| `runner` | yes | `{name, version}`. Both are non-empty strings. `name` is the runner's own label. `version` is the runner's own version label. |
| `started_at` | yes | RFC 3339 timestamp with a timezone offset. When the run started. |
| `finished_at` | yes | RFC 3339 timestamp with a timezone offset. When the runner writes the report. |
| `interfaces` | yes | Exactly `["cli", "http"]`, in that order. |
| `cases` | yes | One entry per case per interface. May be empty when the suite has no cases. |
| `parity` | yes | One entry per case that ran. A skipped case has no entry. |
| `summary` | yes | `{passed, failed, skipped}`, each an integer greater than or equal to 0. |
| `extensions` | no | Team fields. Readers ignore keys they do not know. |

Each `cases` entry is one interface of one case:

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | yes | Case id. |
| `interface` | yes | `cli` or `http`. |
| `status` | yes | `pass`, `fail`, or `skip`. |
| `reason` | when `skip` | Non-empty string. On a skip, it records why. The two skip entries of a case use the same reason. |
| `failed_step` | no | Integer greater than or equal to 1. The step whose expectation failed. Omitted when the interface did not fail on a step, including a skip and a failure that comes only from parity. |
| `expected` | no | Expected JSON for `failed_step`, after normalization. |
| `actual` | no | Actual JSON for `failed_step`, after normalization. |

A `parity` entry is `{case_id, status, diff?}`. `status` is `pass` or `fail`. `diff` is any JSON value. The runner includes `diff` when `status` is `fail`. This schema does not fix the shape of `diff`.

Verdicts, per case, matching the runner specification, section 8:

- The case passes only when both interfaces pass and parity passes. `summary.passed` counts it.
- The case is skipped when both interfaces are skipped. There is no parity entry. `summary.skipped` counts it. Skips do not fail the run.
- Otherwise the case fails. `summary.failed` counts it. A parity failure is a fail on both interfaces. An expectation failure on either interface fails the case.

`summary` counts cases, not interface entries. A passing case contributes two `cases` entries and one passing parity entry, and it adds 1 to `passed`.

The ids of failed cases are the case ids that add to `failed`, each id once. The build record and the update record copy `summary` and those ids into the manifest.

## 9. Annotated example case

The case `submit-and-read` proves practice `P09`. It is documentation in this file. It is not a file in the cases directory. Nothing in it is code.

The script covers two tasks, `Write the note` and `Write the index`. Each attempt reports one changed path, one passing test, a logical duration of 2, and a passing review from `reviewer-1` with no findings. Those titles are the titles on the submitted tasks.

The steps, in order:

1. `call` `work_order.submit`. `save` stores the raw member `work_order_id` under the name `work_order_id`, using the pointer `/work_order_id`. `expect.output` is a partial object whose `work_order_id` is the placeholder `<id1>`, the first generated id.
2. `call` `work_order.run`. The input's `work_order_id` is `{"$ref_saved": "work_order_id"}`, the name saved in step 1. `expect.output` expects `run_id` `<id2>`.
3. `wait` polls `work_order.get` for that same saved id until `state` equals `awaiting_merge`, with `timeout_s` 30. The check's path is the member name `state`.
4. `call` `work_order.get` with the literal id `missing-order` and `expect.error_code` `not_found`.
5. `assert_events` lists events for the saved work order id. `contains` requires `work_order.submitted`, then `work_order.planned`, then `run.started`, then `task.started`, in that order, not necessarily adjacent. `count` requires exactly one `task.started` for the task titled `Write the note`.

`requires_modules` lists the four required modules this wait depends on. `unordered_paths` is omitted. No array in these expectations is unordered.

```json
{
  "id": "submit-and-read",
  "schema_version": "0.1.0",
  "title": "Submit two tasks and read them back",
  "practice": "P09",
  "requires_modules": [
    "core-and-interfaces",
    "scheduler",
    "spec-gate",
    "review-lane"
  ],
  "script": {
    "tasks": [
      {
        "title": "Write the note",
        "attempts": [
          {
            "changed_paths": ["notes/overview.md"],
            "tests": {"note-present": "pass"},
            "duration_ticks": 2,
            "reviews": [
              {
                "reviewer_id": "reviewer-1",
                "verdict": "pass",
                "findings": []
              }
            ]
          }
        ]
      },
      {
        "title": "Write the index",
        "attempts": [
          {
            "changed_paths": ["notes/index.md"],
            "tests": {"index-present": "pass"},
            "duration_ticks": 2,
            "reviews": [
              {
                "reviewer_id": "reviewer-1",
                "verdict": "pass",
                "findings": []
              }
            ]
          }
        ]
      }
    ]
  },
  "steps": [
    {
      "call": {
        "op": "work_order.submit",
        "input": {
          "schema_version": "0.1.0",
          "title": "Two notes",
          "goal": "Add a note and an index",
          "source": {"kind": "manual"},
          "repo": {"ref": "repo-1", "base_revision": "rev-1"},
          "plan": {
            "mode": "provided",
            "tasks": [
              {
                "id": "task-note",
                "schema_version": "0.1.0",
                "work_order_id": "unset",
                "title": "Write the note",
                "instructions": "Write the note.",
                "scope": {
                  "schema_version": "0.1.0",
                  "include": ["notes/overview.md"],
                  "mode": "exclusive_write"
                },
                "depends_on": [],
                "state": "pending",
                "attempt": 0,
                "max_attempts": 3,
                "review_ids": []
              },
              {
                "id": "task-index",
                "schema_version": "0.1.0",
                "work_order_id": "unset",
                "title": "Write the index",
                "instructions": "Write the index.",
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
              "reviewers": [{"id": "reviewer-1", "kind": "human"}]
            }
          },
          "known_failures": []
        },
        "expect": {
          "output": {"work_order_id": "<id1>"}
        },
        "save": {
          "work_order_id": "/work_order_id"
        }
      }
    },
    {
      "call": {
        "op": "work_order.run",
        "input": {
          "work_order_id": {"$ref_saved": "work_order_id"}
        },
        "expect": {
          "output": {"run_id": "<id2>"}
        }
      }
    },
    {
      "wait": {
        "until": {
          "op": "work_order.get",
          "input": {
            "work_order_id": {"$ref_saved": "work_order_id"}
          },
          "match": [
            {"path": ["state"], "value": "awaiting_merge"}
          ]
        },
        "timeout_s": 30
      }
    },
    {
      "call": {
        "op": "work_order.get",
        "input": {
          "work_order_id": "missing-order"
        },
        "expect": {
          "error_code": "not_found"
        }
      }
    },
    {
      "assert_events": {
        "work_order": {"$ref_saved": "work_order_id"},
        "rules": [
          {
            "contains": [
              "work_order.submitted",
              "work_order.planned",
              "run.started",
              "task.started"
            ]
          },
          {
            "count": {
              "type": "task.started",
              "task": "Write the note",
              "equals": 1
            }
          }
        ]
      }
    }
  ]
}
```

Dry run against the interface contract. This is a reading of the case. It does not run a factory.

Setup, before step 1, calls `conformance.reset` and `conformance.load_script`. Both are operations in the catalogue. The script object above is the `script` member. It is an object, which is what `conformance.load_script` requires.

Step 1 calls `work_order.submit`. That operation exists. The input is a work order without `id`, `state`, `created_at`, or `updated_at`, and it includes `schema_version`. Each nested task includes `schema_version`, and each scope includes `schema_version`, `include`, and `mode`. On success the output is `{work_order_id}`. The pointer `/work_order_id` reads that member from the raw result. The expectation uses `<id1>` because that id is the first generated id. The operation appends `work_order.submitted`.

Step 2 calls `work_order.run`. That operation exists. Its input is `{work_order_id}`. The reference uses the name saved in step 1, an earlier step. On success the output is `{run_id}`. From `submitted`, the operation appends `work_order.planned` and then `run.started`. The expectation uses `<id2>` because the run id is the next generated id. The caller-supplied ids are `task-note`, `task-index`, `unset`, and `reviewer-1`. They stay as written. Generated-id placeholders are the `<idN>` strings in expectations.

Step 3 polls `work_order.get`, which exists and takes `{work_order_id}`. The reference is the same saved name. The check waits until the member `state` equals `awaiting_merge`. The script's tests pass and the reviewer verdict is `pass`, so a factory that follows the contracts can move the work order from `running` to `awaiting_merge` after both tasks finish. The recorded success value is `{"satisfied": true}`.

Step 4 calls `work_order.get` with `missing-order`. That string matches the id pattern, and the case never submitted it, so the catalogue's code is `not_found`. `not_found` is one of the seven codes. The step expects that code.

Step 5 calls `events.list` with the saved work order id and no `after_seq`, so the document is every event of that work order. `work_order.submitted`, `work_order.planned`, `run.started`, and `task.started` are event types in the catalogue. Submit appends the first. Run from `submitted` appends the next two, in that order. The run then appends `task.started` for a task. `contains` allows other events between those four. The task title `Write the note` is the title of `task-note`. The script lists one passing attempt for that title, so one `task.started` for that task satisfies `equals` 1.

Every saved reference points at `work_order_id`, saved in step 1. No step refers to a name it has not already saved.

## 10. Example result report

The report below is one suite. It has four cases and eight `cases` entries, because each case has one entry per interface.

- `submit-and-read` passes on `cli` and on `http`, and parity passes. That is the one pass. A passing case has two entries.
- `gate-status` fails step 3 on both interfaces. Each of those entries has `failed_step`, `expected`, and `actual`. The normalized recorded arrays are equal, so parity passes. That is the one expectation failure.
- `record-cost` is skipped on both interfaces because the optional module `telemetry` is not built. Each entry has the same `reason`. There is no parity entry. That is the one skip.
- `state-match` matches its own expectations on each interface, and the normalized arrays differ, so both interface entries are `fail` and parity is `fail`. `diff` shows step 4, where the task state is `done` on `cli` and `running` on `http`. That is the one parity failure. The shape of `diff` in this example is illustration. The schema accepts any JSON value there.

`summary` counts cases: `passed` 1, `failed` 2, `skipped` 1. The failed case ids are `gate-status` and `state-match`.

```json
{
  "schema_version": "0.1.0",
  "blueprint_version": "0.1.0",
  "runner": {
    "name": "suite-runner",
    "version": "0.1.0"
  },
  "started_at": "2026-12-12T18:00:00Z",
  "finished_at": "2026-12-12T18:03:00Z",
  "interfaces": ["cli", "http"],
  "cases": [
    {
      "id": "submit-and-read",
      "interface": "cli",
      "status": "pass"
    },
    {
      "id": "submit-and-read",
      "interface": "http",
      "status": "pass"
    },
    {
      "id": "gate-status",
      "interface": "cli",
      "status": "fail",
      "failed_step": 3,
      "expected": {"gate_result": {"status": "fail"}},
      "actual": {"gate_result": {"status": "pass"}}
    },
    {
      "id": "gate-status",
      "interface": "http",
      "status": "fail",
      "failed_step": 3,
      "expected": {"gate_result": {"status": "fail"}},
      "actual": {"gate_result": {"status": "pass"}}
    },
    {
      "id": "record-cost",
      "interface": "cli",
      "status": "skip",
      "reason": "optional module telemetry is not built"
    },
    {
      "id": "record-cost",
      "interface": "http",
      "status": "skip",
      "reason": "optional module telemetry is not built"
    },
    {
      "id": "state-match",
      "interface": "cli",
      "status": "fail"
    },
    {
      "id": "state-match",
      "interface": "http",
      "status": "fail"
    }
  ],
  "parity": [
    {
      "case_id": "submit-and-read",
      "status": "pass"
    },
    {
      "case_id": "gate-status",
      "status": "pass"
    },
    {
      "case_id": "state-match",
      "status": "fail",
      "diff": {
        "step": 4,
        "path": "/plan/tasks/0/state",
        "cli": "done",
        "http": "running"
      }
    }
  ],
  "summary": {
    "passed": 1,
    "failed": 2,
    "skipped": 1
  }
}
```

## 11. How later cases express their checks

The cases themselves are a later task. The constructs they need are these.

| Check | Construct |
| --- | --- |
| Gate results and known-failure lists | `known_failures` on the submitted work order. `tests` on each script attempt, values `pass` or `fail`, names are test ids. `call` `task.get` with `expect.output` partially matching `gate_result` (`status`, `new_failures`, `known_failures_still_failing`, `known_failures_retired`). `contains` includes `gate.decided` and `known_failure.retired` when the case needs those events. |
| Two tasks are never in progress together | `never_concurrent` with two task titles, or two saved task ids. Disjoint scopes are written on the tasks' `scope` objects in `work_order.submit`. The event rule observes the run. |
| Two tasks are in progress together | `overlaps` with two task references. `duration_ticks` gives the factory logical time so the intervals can overlap. The rule reads `seq`. |
| `task.started` for one task happens once | `count` with `type` `task.started`, `task` set to that task's title, and `equals` 1. |
| Stop and resume | `call` `work_order.stop`, then a later `call` `work_order.resume`. |
| `run.interrupted` before `run.resumed` | `contains` with `["run.interrupted", "run.resumed"]`. |
| `merge.request` from an agent is refused | `call` `merge.request` with `actor.kind` `agent` and `expect.error_code` `policy_denied`. `contains` includes `merge.refused`. The catalogue appends `merge.refused` for that code and does not change `state`. |
| Merge before `awaiting_merge` conflicts | `call` `merge.request` with `actor.kind` `human` while `state` is not `awaiting_merge`, and `expect.error_code` `conflict`. The human kind is required to reach that code. An agent is `policy_denied` first. |
| A human merge completes | `wait` until `state` is `awaiting_merge`. `call` `merge.request` with `actor.kind` `human` and `expect.output` `{"state": "merged"}`. `contains` includes `merge.completed`. |
| `merge.completed` is absent | `not_contains` with `type` `merge.completed`. |
| `merge.completed` has no non-human actor | `not_contains` with `type` `merge.completed` and `actor` `{"kind_not": "human"}`. |

Review verdicts for a case that needs every reviewer to pass are `reviews` on the attempt. A `task.get` expectation can partially match `reviews`.

## 12. Versioning

These schemas and this document are part of contracts version `0.1.0`. There is one contracts version. A case carries it in `schema_version`. A result report carries it in `schema_version`. The script does not carry a separate version. It is the `script` member of a case.

The levels in [Contracts, section 6](../docs/contracts.md#6-versioning) apply.

| Change | Level |
| --- | --- |
| Remove or rename a field, a step kind, a rule kind, an operation, an event type, or an error code | major |
| Narrow a type or a match so an existing case file or report no longer validates | major |
| Add an optional field, a step kind, or a rule kind | minor |
| Change wording or examples only | patch |

A new step kind or a new rule kind does not validate against the previous schema. A file that does not use it still validates. Team fields belong under `extensions` on the case and on the result report. Unknown keys elsewhere fail the schema.
