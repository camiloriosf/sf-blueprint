# Conformance runner specification

How a conformance runner drives a factory through the CLI binding and the HTTP binding and decides pass, fail, or skip. This document is the specification. The blueprint does not ship a runner. The team writes the runner in a language it chooses. Selection criteria are in [section 10](#10-choosing-the-runner-language).

The operation catalogue, the error envelope, and the factory exit and status mapping are in [interface.md](interface.md). This document does not redefine them.

The case format, the conformance script format, and the result report are defined in a later task. This document says how the runner uses them. It does not define their fields beyond the rules below.

## 1. Purpose and scope

A runner reads `runner-config.json`, starts the factory HTTP service when the configuration says to, and runs each case once on the CLI and once on HTTP. Both must pass. After normalization, the two results of a case must be equal. A difference fails the case on both interfaces, including when each result matches the case's expectations on its own.

Cases run one at a time. v0 does not run cases in parallel.

Factory CLI exit codes are the codes in the interface error table. Runner exit codes are the four codes in [section 7](#7-verdicts-and-runner-exit-codes). The runner does not exit with a factory exit code.

The runner calls only the operations in the catalogue. It uses `POST {base_url}/v0/ops/{operation}` for HTTP and the configured command prefix for the CLI.

## 2. Configuration

The runner reads `runner-config.json` from the factory root. The factory root is the runner's working directory. The schema is [schemas/v0/runner-config.schema.json](../schemas/v0/runner-config.schema.json).

| Field | Required | Meaning |
| --- | --- | --- |
| `cli.command` | yes | Array of one or more non-empty strings. The first string is the program. The rest are fixed arguments. The runner appends the operation name as the last argument. |
| `http.base_url` | yes | Non-empty base URL. The runner joins it to `/v0/ops/{operation}` by the rule in the interface contract. |
| `http.start_command` | no | Array of one or more non-empty strings, same shape as `cli.command`. When set, the runner starts the HTTP service. When omitted, the runner assumes the service is already up. |
| `http.ready_timeout_s` | yes | Seconds, greater than zero, to wait until `info` succeeds. |
| `cases_dir` | yes | Directory of case files. Relative to the factory root, or absolute. Forward slashes. No backslash. |
| `manifest_path` | yes | Factory manifest. Relative to the factory root, or absolute. Forward slashes. No backslash. |
| `timeouts.operation_s` | yes | Seconds, greater than zero, for one operation call, including each poll. |
| `timeouts.case_s` | yes | Seconds, greater than zero, for one interface's run of one case. |
| `timeouts.poll_interval_ms` | yes | Integer milliseconds, at least 1, between polls and between readiness probes. |

Relative paths resolve from the factory root. Absolute paths are used as written. The runner does not interpret a shell string. Argument arrays are passed as the program and its arguments.

A file that fails the schema, a path the runner cannot resolve, a missing `runner-config.json`, or a manifest the runner cannot read as JSON with a `modules` array, is a configuration error. The runner exits 2. It does not run cases.

Example configuration. It validates against the schema:

```json
{
  "cli": {
    "command": ["bin/factory", "ops"]
  },
  "http": {
    "base_url": "http://127.0.0.1:8080",
    "start_command": ["bin/factory", "serve"],
    "ready_timeout_s": 30
  },
  "cases_dir": "conformance/cases",
  "manifest_path": "blueprint/manifest.json",
  "timeouts": {
    "operation_s": 10,
    "case_s": 120,
    "poll_interval_ms": 100
  }
}
```

With that prefix, the CLI form of `info` is the program `bin/factory` with arguments `ops` and `info`. The HTTP form is `POST http://127.0.0.1:8080/v0/ops/info`.

## 3. Lifecycle

1. Load `runner-config.json` and validate it against the schema. Failure here exits 2.
2. Load the manifest from `manifest_path`. Failure here exits 2.
3. If `http.start_command` is set, start that process with the factory root as its working directory. The runner starts it directly, with the argument array, and does not use a shell.
4. Wait until HTTP `info` returns HTTP 200 and a JSON object, or until `ready_timeout_s` has elapsed since this wait started. The first probe is immediate. Later probes are `poll_interval_ms` apart. The probe body is `{}`. Each probe is limited by `operation_s` as well as by the remaining readiness time.
5. If `start_command` is omitted, do the same wait against the service that is already up.
6. If the started process exits during the wait, or `info` has not succeeded when `ready_timeout_s` elapses, the runner exits 2. If the runner started a process that is still running, it terminates that process before exiting.
7. Run cases one at a time, in path order. The case format may later define an order. Until it does, the runner sorts case files by their path relative to `cases_dir`, ascending by Unicode code point, and runs that sequence. A name that does not denote a case file is ignored. Which names are case files is defined with the case format. The runner does not invent a suffix in this document.
8. For each case that is not skipped, run the CLI interface, then the HTTP interface. Each interface does the following, in order:
   1. `conformance.reset` with `{}`.
   2. `conformance.load_script` with `{script: <the case's script object>}`.
   3. Run the case steps.
   4. Normalize, compare with expectations, and keep the normalized result for the parity check.
9. After both interfaces of a case, apply parity ([section 6](#6-parity)).
10. After the last case, or when the runner has already chosen exit 2 or exit 3, stop the HTTP service if this runner started it. Terminate that process. A service the runner did not start is left running. The runner does not call a factory operation to stop the service. Failure to terminate the process does not change the exit code already chosen. The runner still makes the attempt before it exits.

Readiness uses HTTP `info` only. The runner does not require a particular `blueprint_version`.

If `conformance.reset` or `conformance.load_script` returns `not_supported` on either interface, the factory is not in conformance mode. The runner runs no further cases and exits 3. Exit 2 still wins when configuration or startup already failed. The priority is in [section 7](#7-verdicts-and-runner-exit-codes).

A skip is decided from the manifest before either interface of that case runs. A case skipped on one interface is skipped on both. The runner does not call the factory for a skipped case.

Module rule, from the manifest `modules` array. A module is built when some entry has that `name` and `build_progress` `passing`. Any other `build_progress`, or a missing name, means the module is not built. Optional module ids are `planner`, `telemetry`, and `dashboard`. Required module ids are `core-and-interfaces`, `scheduler`, `spec-gate`, and `review-lane`.

The case format supplies `requires_modules`, a list of module ids. When the case format omits it, the runner runs the case.

- When at least one required module id in `requires_modules` is not built, the case fails on both interfaces. It is not a skip.
- When every unmet id in `requires_modules` is an optional module id, the case is skipped on both interfaces and listed.
- When every id in `requires_modules` is built, the case runs.

Skips do not fail the run.

The case's script object is defined with the conformance script format. The runner passes it through as the `script` member. It does not rewrite it.

## 4. Steps and polling

A case is a sequence of steps. The case format defines how a step is written. The runner implements three step kinds: `call`, `wait`, and `assert_events`.

Each interface's execution of a case has its own `case_s` budget, measured from the start of that interface's `conformance.reset`. If the budget elapses, that interface's result becomes a failure at the step that was in progress. The other interface still has its own budget.

Every factory call, including `conformance.reset`, `conformance.load_script`, a `call` step, a poll, and `assert_events`, must produce one conforming JSON document within `operation_s`. The runner measures `operation_s` from the moment it invokes the call.

### 4.1 Recorded results

`conformance.reset` and `conformance.load_script` are setup. They are not case steps, and a success body of `{}` is not an element of the recorded array. Any other code from those two calls, other than `not_supported`, fails that interface before the steps run. The recorded array is then a one-element array containing that envelope, and the runner still runs the other interface. `not_supported` is exit 3, as in the lifecycle.

The recorded result of one interface is an array with one element per case step, in step order. Parity compares those arrays after normalization. Expectations compare one element at a time after normalization.

- `call` records the JSON document the factory returned: the output object or the error envelope.
- `wait` records `{"satisfied": true}` when its `until` holds in time. It records an error envelope with code `timeout` when the wait budget elapses.
- `assert_events` records the `events.list` document.

`error.message` is not significant. Normalization removes it before comparison, so two envelopes with the same `code` and the same `details` compare equal.

### 4.2 `call`

The step names one operation and one input object. The runner invokes that operation on the current interface and records the document.

The input may contain values taken from earlier documents of the same interface. The case format defines the reference syntax. The runner substitutes those references before the call, using the raw documents, before normalization. Placeholders are a comparison device. They are not sent to the factory.

### 4.3 `wait`

The step names:

- a poll operation, which is `work_order.get` or `events.list`;
- the input for that poll, after reference substitution;
- `until`, a predicate over the polled success document;
- `timeout_s`, a number of seconds greater than zero.

v0 requires this form of `until`: a list of checks. Each check is a path of object-member names and a JSON value. The predicate holds when every check matches the value at that path. Matching uses the comparison rules in [section 5.4](#54-comparison): numbers by value, strings by exact code points. A missing path does not match. Array indexes are not part of v0 `until`. The case format may add forms later; a runner still accepts this list of field checks, which is enough for a wait on `state`.

The runner polls immediately, then, while `until` does not hold, waits `poll_interval_ms` and polls again. It stops when `until` holds or when `timeout_s` has elapsed since the wait started.

A poll is an operation call and is limited by `operation_s`. A poll that returns an error envelope fails the wait at once. The runner does not poll again after an error. The recorded result of that wait is that envelope. A poll that produces no conforming document within `operation_s` is recorded as `timeout` and fails the wait.

If `timeout_s` elapses before `until` holds, the wait fails. The recorded result is:

```json
{"error": {"code": "timeout", "message": "wait exceeded timeout_s"}}
```

The message text is not significant. A wait that exceeds `timeout_s` fails the case even when `case_s` still remains. A case that exceeds `case_s` fails even when a wait's own `timeout_s` still remains.

`until` sees the raw success document, with factory ids and timestamps still present.

### 4.4 `assert_events`

The step names the `events.list` input (`work_order_id` and optional `after_seq`) and the events the case expects. The runner calls `events.list` and records that document. Expectation comparison uses the normalized document.

### 4.5 Binding breaks

The runner records `{"error": {"code": "internal", "message": "binding"}}` for a step, and that interface fails the step, when any of the following happens:

- the CLI produces stdout that is not one JSON document terminated by a single LF, as the interface contract requires;
- the CLI document and the process exit code disagree with the error table;
- the HTTP response is not `application/json`, or the status disagrees with the error table for the document;
- the HTTP body is not one JSON value;
- the envelope is broken (unknown `code`, missing `message`, or `details` present and not an object);
- the connection fails during a case after readiness succeeded.

The message text is not significant. A connection failure during readiness is exit 2, not a case failure. If the CLI program cannot be started at all, the runner exits 2 and does not continue.

A factory `timeout` envelope is the factory's result. The runner records it as the step result. It is not the same event as the runner's own `operation_s` expiry, but both use the code `timeout`, and both are compared the same way.

## 5. Normalization

Normalization is identical in every runner. Each interface is normalized on its own. The CLI result and the HTTP result do not share a placeholder map.

The input to normalization is the recorded result array of one interface, after the steps finish.

### 5.1 Order of operations

1. Drop timestamp members and `error.message`, at every depth.
2. Assign placeholders for generated ids, walking the original remaining values.
3. Substitute those placeholders.
4. Sort arrays the case marks unordered, using the canonical text of each element after substitution.

### 5.2 Drop list

Remove every object member whose name is `at`, `created_at`, `updated_at`, `decided_at`, `started_at`, or `finished_at`, at any depth. Remove the member. Do not remove a string value that happens to equal one of those words.

Remove the member `message` from an object that is the value of a member named `error`. Other `message` members, including a review finding's `message`, stay.

### 5.3 Generated ids and placeholders

A generated id is an id the factory assigned: a work order id, a task id, a run id, an event id, a gate result id, or a review id. Ids the caller or the script supplied stay as they are. Actor ids, reviewer ids, and test ids are not generated ids.

Supplied set, collected before the result walk, from this interface only:

- every JSON string at an id position in any operation input the runner sent, including `conformance.load_script` and the inputs of polls;
- every JSON string value anywhere in the loaded script. The script format is defined later, so every string in the script counts as supplied.

Id positions in inputs are: a string member named `id`, `work_order_id`, `task_id`, `run_id`, `gate_result_id`, `review_id`, or `test_id`; and string items of arrays named `depends_on`, `review_ids`, `known_failures`, `task_ids`, `new_failures`, `known_failures_still_failing`, or `known_failures_retired`.

Generated-id positions in the recorded results are:

- a string member named `run_id`, `work_order_id`, `task_id`, `gate_result_id`, or `review_id`;
- a string member named `id` on an object that also contains `schema_version` (a WorkOrder, Task, Event, GateResult, or Review);
- string items of arrays named `task_ids` or `review_ids`;
- string items of arrays named `depends_on`.

The walk does not treat strings inside `extensions` as generated ids. Skip every value of a member named `extensions`. Inside `data`, the generated-id positions are only `gate_result_id`, `review_id`, and the items of `task_ids`. `test_id` is not a generated-id position. Actor `id` and reviewer `id` sit on objects that have `kind` and do not have `schema_version`, so they are not generated-id positions.

Traversal for first appearance: walk the recorded array in step order. Inside a JSON value, walk object members in the order they appear in the document, and walk array elements in index order. The runner preserves object member order from the document bytes. Skip members already dropped.

The first time a distinct generated-id string is visited at a generated-id position, and that string is not in the supplied set, assign the next placeholder. Placeholders are `<id1>`, `<id2>`, `<id3>`, and so on, in decimal, with no leading zeros. The same original string always receives the same placeholder on that interface. A string in the supplied set is left unchanged. Replacement is of the whole string value. Substrings inside a larger string are not rewritten.

Placeholders use `<` and `>`, which the id pattern excludes, so a placeholder cannot collide with a factory id.

Substitution happens after the map is complete, so the walk always sees original strings.

### 5.4 Comparison

Two JSON values are equal when:

- both are `null`;
- both are booleans and are the same boolean;
- both are numbers and their numeric values are equal (`1` and `1.0` are equal);
- both are strings and they are the same sequence of Unicode code points, case-sensitive, with no trimming;
- both are arrays of the same length and the elements are equal in order;
- both are objects with the same member names and equal values. Member order does not matter.

A string and a number are not equal. No other coercion applies.

### 5.5 Unordered arrays

The case marks specific arrays as unordered. The case format defines how the mark is written. The runner sorts only those arrays. It does not sort any other array, including `tasks` from `task.list` and `events` from `events.list`, which already have a contract order.

Sort after placeholder substitution. The sort key of an element is its canonical JSON text, defined below. Sort ascending by Unicode code point order of that text. The sort is stable when two keys are equal.

Canonical JSON text, used only as this sort key:

- `null`, `true`, and `false` are those literals.
- A string is a JSON string. Escape quotation mark, reverse solidus, and control characters U+0000 through U+001F. Use `\"`, `\\`, `\b`, `\f`, `\n`, `\r`, and `\t` where those escapes apply, and `\u00` plus two lowercase hex digits for the other controls. Do not escape other characters. Do not escape the solidus.
- A number whose value is an integer renders as a base-10 integer with no exponent and no fraction. `1`, `1.0`, and `1.00` all render as `1`. A minus sign is a leading `-`. Zero renders as `0`. No leading zeros on a non-zero integer.
- Any other number renders in base-10 with a decimal point and no exponent. No trailing zeros in the fraction. One `0` before the point when the absolute value is less than 1.
- An array is `[`, then the canonical text of each element separated by `,`, then `]`.
- An object is `{`, then members sorted by Unicode code point order of the raw key, each as a canonical string key, `:`, and the canonical value, separated by `,`, then `}`.

No whitespace anywhere in the canonical text.

### 5.6 Expectations

Expectations are applied to the normalized step result.

The case gives an expected JSON value per step. The same rules apply at every depth.

- An expected object is partial. Every member of the expected object must be present in the actual object with a value that matches by these rules. Extra members on the actual object are allowed.
- An expected array has the same length as the actual array. Elements are compared in order, after any unordered sort, by these rules. An object element is still a partial object.
- A string, number, boolean, or `null` expectation uses [section 5.4](#54-comparison).

A placeholder in an expectation, such as `<id1>`, matches that placeholder in the normalized actual. The case author numbers placeholders in first-appearance order for a single interface. Because each interface builds its own map by the same rules, the same case text is used for both interfaces.

A step whose normalized result does not match its expectation fails that interface. The runner still runs the other interface, except when it has already taken exit 2 or exit 3.

## 6. Parity

After both interfaces have a normalized recorded array, those two arrays must be equal by [section 5.4](#54-comparison).

A difference fails the case on both interfaces. That includes the case where each array matches its expectations. Expectations are partial. Parity is a full comparison of the normalized recorded arrays, extra members included.

If one interface has no recorded array because a conformance operation returned `not_supported`, the runner takes exit 3 and does not treat the case as an ordinary parity failure.

If one interface failed before producing a full array, the runner still runs the other interface, then parity fails because the arrays differ or one side recorded a failure the other did not. The case fails on both interfaces.

The verdict does not depend on which interface ran first. The pair either matches or it does not. The lifecycle still runs CLI before HTTP so the transcript is fixed.

## 7. Verdicts and runner exit codes

For each case the runner records, per interface, one of `pass`, `fail`, or `skip`, and a parity result of `pass` or `fail` when the case ran. A skipped case has `skip` on both interfaces and has no parity result.

An interface `pass` means every step matched its expectation and the case was not failed by parity. Parity failure sets both interfaces to `fail` and parity to `fail`.

| Runner exit | When |
| --- | --- |
| 0 | Every case that ran passed on both interfaces, and parity passed for each of those cases. Skips may be listed. Zero cases is exit 0. |
| 1 | At least one case failed, and neither configuration, startup, nor conformance mode failed. |
| 2 | Configuration or startup failed. This includes a configuration file or manifest the runner cannot use, a readiness wait that does not see `info` succeed, and a CLI program or HTTP service the runner cannot start. |
| 3 | The factory under test is not in conformance mode. |

When more than one row applies, the runner uses the first matching row in this order: 2 if configuration or startup failed, else 3 if the factory is not in conformance mode, else 1 if any case failed, else 0.

Skips are listed in the result the runner writes. They do not by themselves make the exit 1.

## 8. Result report

The result report format is defined in a later task. This document fixes what the runner records, not the file schema.

For every case the runner records:

- the case identity the case format defines;
- for the CLI interface, `pass`, `fail`, or `skip`;
- for the HTTP interface, the same three values;
- when the case ran, parity `pass` or `fail`.

A skip is the same on both interfaces. A parity failure is a fail on both interfaces. The report lists every skipped case. Counts of passed, failed, and skipped cases follow from those rows. A case is one row, not one row per interface: the case fails if either interface fails or parity fails, the case is skipped if both interfaces are skipped, and the case passes only when both interfaces pass and parity passes.

## 9. Worked example

One case. Both interfaces. One parity failure. The factory is in conformance mode. Configuration and startup succeeded. No other case is in the run. The case does not mark any array unordered. `requires_modules` is omitted, so the case runs.

The script is an object that contains no JSON strings. For this walk its only effect is that the run reaches `awaiting_merge`. Script fields are defined with the conformance script format. The supplied set therefore gains nothing from the script.

Both interfaces receive the same `work_order.submit` input:

```json
{
  "schema_version": "0.1.0",
  "title": "Parity example",
  "goal": "Reach awaiting_merge",
  "source": {"kind": "manual"},
  "repo": {"ref": "repo-1", "base_revision": "rev-1"},
  "plan": {
    "mode": "provided",
    "tasks": [
      {
        "id": "task-1",
        "schema_version": "0.1.0",
        "work_order_id": "unset",
        "title": "Only task",
        "instructions": "Finish the task",
        "scope": {
          "schema_version": "0.1.0",
          "include": ["docs/**"],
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
}
```

Supplied ids from that input: `task-1`, `unset`, and `reviewer-1`.

Steps:

1. `call` `work_order.submit` with the object above.
2. `call` `work_order.run` with `{work_order_id}` taken from step 1's raw `work_order_id`.
3. `wait` on `work_order.get` for that id, `until` the member `state` equals `awaiting_merge`, `timeout_s` 30. The wait meets `until` on both interfaces.
4. `call` `work_order.get` for that id.

Expectations, applied after normalization. Objects are partial.

| Step | Expected |
| --- | --- |
| 1 | `{"work_order_id": "<id1>"}` |
| 2 | `{"run_id": "<id2>"}` |
| 3 | `{"satisfied": true}` |
| 4 | `{"state": "awaiting_merge", "plan": {"tasks": [{"id": "task-1"}]}}` |

Step 4 does not constrain the task `state`. Extra members are allowed.

### 9.1 Raw results

CLI step 1: `{"work_order_id": "wo-1"}`.

CLI step 2: `{"run_id": "run-1"}`.

CLI step 3: `{"satisfied": true}`.

CLI step 4:

```json
{
  "id": "wo-1",
  "schema_version": "0.1.0",
  "title": "Parity example",
  "goal": "Reach awaiting_merge",
  "source": {"kind": "manual"},
  "repo": {"ref": "repo-1", "base_revision": "rev-1"},
  "plan": {
    "mode": "provided",
    "tasks": [
      {
        "id": "task-1",
        "schema_version": "0.1.0",
        "work_order_id": "wo-1",
        "title": "Only task",
        "instructions": "Finish the task",
        "scope": {
          "schema_version": "0.1.0",
          "include": ["docs/**"],
          "mode": "exclusive_write"
        },
        "depends_on": [],
        "state": "done",
        "attempt": 1,
        "max_attempts": 3,
        "review_ids": [],
        "started_at": "2026-12-12T15:00:00Z",
        "finished_at": "2026-12-12T15:04:00Z"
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
  "known_failures": [],
  "state": "awaiting_merge",
  "created_at": "2026-12-12T15:00:00Z",
  "updated_at": "2026-12-12T15:05:00Z"
}
```

HTTP step 1: `{"work_order_id": "wo-9"}`.

HTTP step 2: `{"run_id": "run-9"}`.

HTTP step 3: `{"satisfied": true}`.

HTTP step 4 is the CLI document with these differences: `id` and each `work_order_id` are `wo-9`, task `state` is `running`, `created_at` is `2026-12-12T16:00:00Z`, `updated_at` is `2026-12-12T16:05:00Z`, task `started_at` is `2026-12-12T16:00:01Z`, and task `finished_at` is absent.

### 9.2 Placeholder assignment

CLI, first appearance:

| Order | Where | Original | Placeholder |
| --- | --- | --- | --- |
| 1 | Step 1 `work_order_id` | `wo-1` | `<id1>` |
| 2 | Step 2 `run_id` | `run-1` | `<id2>` |
| 3 | Step 4 `id` | `wo-1` | `<id1>` already |
| 4 | Step 4 task `id` | `task-1` | supplied, kept |
| 5 | Step 4 task `work_order_id` | `wo-1` | `<id1>` already |
| 6 | Step 4 reviewer `id` | `reviewer-1` | not a generated-id position, kept |

HTTP uses the same positions. `wo-9` is `<id1>`. `run-9` is `<id2>`. `task-1` and `reviewer-1` stay.

Timestamps dropped on the CLI get: work order `created_at` and `updated_at`, task `started_at` and `finished_at`. Timestamps dropped on the HTTP get: work order `created_at` and `updated_at`, task `started_at`. The HTTP task has no `finished_at`, so after the drop both sides lack `started_at` and `finished_at`. The differing clock values do not remain in the compared documents.

### 9.3 Normalized get

CLI step 4 after normalization:

```json
{
  "id": "<id1>",
  "schema_version": "0.1.0",
  "title": "Parity example",
  "goal": "Reach awaiting_merge",
  "source": {"kind": "manual"},
  "repo": {"ref": "repo-1", "base_revision": "rev-1"},
  "plan": {
    "mode": "provided",
    "tasks": [
      {
        "id": "task-1",
        "schema_version": "0.1.0",
        "work_order_id": "<id1>",
        "title": "Only task",
        "instructions": "Finish the task",
        "scope": {
          "schema_version": "0.1.0",
          "include": ["docs/**"],
          "mode": "exclusive_write"
        },
        "depends_on": [],
        "state": "done",
        "attempt": 1,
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
  "known_failures": [],
  "state": "awaiting_merge"
}
```

HTTP step 4 is that document with task `state` equal to `running`.

### 9.4 Transcript

| Step | CLI result | HTTP result | Normalized CLI | Normalized HTTP | Comparison |
| --- | --- | --- | --- | --- | --- |
| 1 `call` submit | `{"work_order_id":"wo-1"}` | `{"work_order_id":"wo-9"}` | `{"work_order_id":"<id1>"}` | `{"work_order_id":"<id1>"}` | Equal. Both match the expectation. |
| 2 `call` run | `{"run_id":"run-1"}` | `{"run_id":"run-9"}` | `{"run_id":"<id2>"}` | `{"run_id":"<id2>"}` | Equal. Both match the expectation. |
| 3 `wait` | `{"satisfied":true}` | `{"satisfied":true}` | `{"satisfied":true}` | `{"satisfied":true}` | Equal. Both match the expectation. |
| 4 `call` get | CLI get body in section 9.1 | HTTP get body described in section 9.1 | Normalized CLI get in section 9.3 | Normalized CLI get with task `state` `running` | Each side matches the partial expectation (`state` is `awaiting_merge`, the one task id is `task-1`). The normalized documents differ at `plan.tasks[0].state`: `done` on the CLI, `running` on HTTP. |

Parity fails. The case fails on both interfaces. The recorded row is CLI `fail`, HTTP `fail`, parity `fail`.

The same verdict follows if the normalized documents are compared starting from the HTTP side. The pair differs in that one field, so both interfaces fail.

No configuration error occurred, and the factory answered the conformance operations, so the runner does not exit 2 or 3. One case failed. The runner exit code is 1.

## 10. Choosing the runner language

The team chooses the language. This specification names none. Using the factory's own implementation language is a reasonable default. It is not required.

The language meets all five of the following:

- It can spawn a process and attach to that process's standard input, standard output, and standard error, and it can read the process exit code.
- It has an HTTP client that can send `POST` with a JSON body and read the status and the body.
- It has a JSON Schema 2020-12 validator, used at least to validate `runner-config.json`.
- It runs on every developer operating system the team uses, and in the team's continuous integration.
- The team can maintain it.

A language that misses any item is not a fit. The team records the choice in its own factory options. The blueprint does not record a default language.
