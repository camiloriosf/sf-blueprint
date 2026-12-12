# Interface contract

The v0 operation catalogue for a built factory. One table defines every operation. The CLI binding and the HTTP binding carry those operations; they do not define them again. Contracts version `0.1.0`.

Related documents:

- [Contracts](../docs/contracts.md) for WorkOrder, Task, Scope, GateResult, Review, and Event.
- [Manifest and drift](../docs/manifest-and-drift.md) for module ids and `conformance.interfaces`.
- [Runner specification](runner-spec.md) for how a runner drives this contract.
- Schemas under [schemas/v0/](../schemas/v0/).

## 1. Overview

Every operation takes one JSON object and returns one JSON object.

A success response is that output object. An error response is the error envelope in [section 4](#4-error-envelope-and-codes). A response is one or the other. The output object does not contain an `error` member. The envelope does not contain output fields.

Both bindings use the same operation names, the same input, the same output, the same error codes, and the same events. The error table is the only place that maps a code to a process exit code and an HTTP status.

Input objects have a fixed shape. A member the input does not define makes the input `invalid_input`. The same rule applies to a nested object the input defines as a fixed shape. `script` on `conformance.load_script` is the exception: the object under `script` is open until the conformance script format defines it.

`schema_version` on a document is the contracts version, a semver core string `major.minor.patch`. Callers send `0.1.0` on v0 documents.

Ids match the shared id definition in [schemas/v0/common.schema.json](../schemas/v0/common.schema.json): one to 128 characters from ASCII letters, digits, `.`, `_`, `:`, and `-`.

Times on documents are RFC 3339 date-times with a timezone offset, as in the contracts.

The factory preserves no conversational state between operations except the work orders, tasks, events, and loaded conformance script it stores. Operations do not prompt. They do not wait for a second input.

Factory CLI exit codes and runner process exit codes are different scales. This document defines the factory's codes. The runner's codes are in the runner specification.

## 2. Operations

These twelve operations are the whole v0 catalogue. Each name appears once.

Events in the last column are the events the operation itself appends before it returns. Payloads for those types are in [Contracts, section 4.3](../docs/contracts.md#43-events). `task.started`, `task.finished`, `gate.decided`, `known_failure.retired`, `review.recorded`, `budget.exceeded`, and `cost.recorded` are produced by the run as work proceeds. They are not direct events of a call. A `get` or `list` operation appends nothing.

| Operation | Input | Output | Error codes | Events emitted |
| --- | --- | --- | --- | --- |
| `info` | `{}` | `{blueprint_version, contracts_version, modules, interfaces}` | `invalid_input`, `timeout`, `internal` | none |
| `work_order.submit` | WorkOrder without `id`, `state`, `created_at`, `updated_at` | `{work_order_id}` | `invalid_input`, `timeout`, `internal` | `work_order.submitted` |
| `work_order.get` | `{work_order_id}` | WorkOrder | `invalid_input`, `not_found`, `timeout`, `internal` | none |
| `work_order.run` | `{work_order_id}` | `{run_id}` | `invalid_input`, `not_found`, `conflict`, `timeout`, `internal` | `work_order.planned` when the state was `submitted`; `run.started` |
| `work_order.stop` | `{work_order_id}` | `{state}` | `invalid_input`, `not_found`, `conflict`, `timeout`, `internal` | `run.interrupted` |
| `work_order.resume` | `{work_order_id}` | `{run_id}` | `invalid_input`, `not_found`, `conflict`, `timeout`, `internal` | `run.resumed` |
| `task.list` | `{work_order_id}` | `{tasks}` | `invalid_input`, `not_found`, `timeout`, `internal` | none |
| `task.get` | `{task_id}` | `{task, gate_result?, reviews}` | `invalid_input`, `not_found`, `timeout`, `internal` | none |
| `events.list` | `{work_order_id, after_seq?}` | `{events}` | `invalid_input`, `not_found`, `timeout`, `internal` | none |
| `merge.request` | `{work_order_id, actor}` | `{state}` | `invalid_input`, `not_found`, `conflict`, `policy_denied`, `timeout`, `internal` | `merge.requested` then `merge.completed` on success; `merge.refused` on `policy_denied` |
| `conformance.load_script` | `{script}` | `{}` | `invalid_input`, `not_supported`, `timeout`, `internal` | none |
| `conformance.reset` | `{}` | `{}` | `invalid_input`, `not_supported`, `timeout`, `internal` | none |

An unknown operation name is `not_found`. That rule sits in the bindings, because the name never selects a row of this table.

## 3. Operation details

### 3.1 `info`

Input is `{}`.

Output members:

| Member | Type | Meaning |
| --- | --- | --- |
| `blueprint_version` | semver core string | Blueprint version the factory was built from. |
| `contracts_version` | semver core string | Contracts version the factory implements. A factory that implements this document reports `0.1.0`. |
| `modules` | array of string | Module name strings, the kebab-case ids from the manifest: `core-and-interfaces`, `scheduler`, `spec-gate`, `review-lane`, `planner`, `telemetry`, `dashboard`. The array lists each module the manifest lists, in that same order, and it does not repeat a name. It does not carry `build_progress`. Build progress stays on the manifest. |
| `interfaces` | array of string | For a factory that implements this document, the array is `["cli", "http"]` in that order. Each item is `cli` or `http`, and the array has no duplicates. |

`modules` is an array of names so `info` stays a catalogue of what the factory exposes. The runner reads build progress from the manifest when it decides skips.

`invalid_input` applies when the input is not `{}`. `timeout` applies when the operation exceeds the time allowed. `internal` applies on an unexpected failure.

`info` reads no work order and changes nothing.

### 3.2 `work_order.submit`

Input is a WorkOrder object, as in [schemas/v0/work-order.schema.json](../schemas/v0/work-order.schema.json), without `id`, `state`, `created_at`, and `updated_at`. The caller includes `schema_version`. Nested Task documents and nested Scope documents are full documents and include their own `schema_version`.

The factory assigns `id`, sets `state` to `submitted`, and sets `created_at` and `updated_at`. It returns `{work_order_id}` with that id.

A nested task's `work_order_id` in the input is a placeholder the caller can form before the id exists. It must match the id pattern. The factory replaces each nested task's `work_order_id` with the assigned work order id. Caller-supplied task ids are kept.

The factory appends `work_order.submitted` before it returns. `data` is `{}`. `task_id` is omitted. The factory does not append `work_order.planned` from this operation. The work order remains `submitted` until a later `work_order.run`.

`invalid_input` applies when:

- the input is not valid against that shape, including a missing `schema_version`, an unknown member, or a document that still contains `id`, `state`, `created_at`, or `updated_at`;
- a scope is missing, empty, or otherwise invalid, including an `include` array with no entries (the same rejection [Contracts, section 5](../docs/contracts.md#5-scope-overlap) names `invalid_input`);
- `plan.mode` is `provided` and `plan.tasks` is missing or empty;
- an id in the input fails the id pattern.

Scope overlap is not `invalid_input`. Overlapping tasks are accepted and run one after another, as in the contracts.

### 3.3 `work_order.get`

Input is `{work_order_id}`. `work_order_id` matches the id pattern.

Output is the WorkOrder document, including `id`, `state`, `created_at`, `updated_at`, and any `extensions` the factory stored.

`not_found` applies when no work order has that id. `invalid_input` applies when `work_order_id` is missing, fails the id pattern, or the input has another member.

The operation changes nothing.

### 3.4 `work_order.run`

Input is `{work_order_id}`.

Allowed when `state` is `submitted` or `planned`. From any other state, including `running`, `interrupted`, `awaiting_merge`, `merged`, `blocked`, `failed`, and `cancelled`, the code is `conflict` and the factory appends no event.

On success the factory returns `{run_id}` at once. `run_id` is a new id for this run. Work continues after the response. The caller does not wait in this operation for tasks, the gate, or review.

Before returning:

- when the state was `submitted`, the factory moves `submitted` to `planned`, appends `work_order.planned` with `data.task_ids` set to the task ids, then moves `planned` to `running` and appends `run.started`;
- when the state was `planned`, the factory moves `planned` to `running` and appends `run.started`.

`run.started` has no `task_id` and `data` is `{}`. There is no specified transition from `submitted` straight to `running`, so the `planned` step is part of this operation when the call starts from `submitted`.

`not_found` applies for an unknown work order. `invalid_input` applies for a bad input, as on `work_order.get`.

Events that happen after the response, including `task.started` and `gate.decided`, belong to the run. They show up through `events.list`.

### 3.5 `work_order.stop`

Input is `{work_order_id}`.

Allowed only while `state` is `running`. Otherwise `conflict`, and the factory appends no event.

On success the factory stops the run cleanly, the way an ended session stops: it does not leave the run active. It sets `state` to `interrupted`, appends `run.interrupted`, and returns `{state: "interrupted"}`. `run.interrupted` has no `task_id` and `data` is `{}`.

A later continue is `work_order.resume`, which starts a new run id. `work_order.run` on an `interrupted` work order is `conflict`.

`not_found` and `invalid_input` apply as on `work_order.get`.

### 3.6 `work_order.resume`

Input is `{work_order_id}`.

Allowed only when `state` is `interrupted`. Otherwise `conflict`, and the factory appends no event.

On success the factory sets `state` to `running`, appends `run.resumed`, and returns `{run_id}` with a new run id. It returns at once. `run.resumed` has no `task_id` and `data` is `{}`.

`not_found` and `invalid_input` apply as on `work_order.get`.

### 3.7 `task.list`

Input is `{work_order_id}`.

Output is `{tasks}`, an array of Task documents for that work order. The array may be empty.

Order, so both bindings agree: creation sequence, earliest first. Tasks the factory stored from one `plan.tasks` array keep that array's order. When creation sequence does not separate two tasks, `id` decides, ascending by Unicode code point. The sort is stable.

`not_found` applies when the work order id is unknown. `invalid_input` applies for a bad input. The operation changes nothing.

### 3.8 `task.get`

Input is `{task_id}`.

Output members:

| Member | Present | Meaning |
| --- | --- | --- |
| `task` | always | The Task document. |
| `gate_result` | only when a gate result exists for the task | The GateResult document. Omitted when the task has no gate result. The member is not present with a null value. |
| `reviews` | always | Array of Review documents for the task. Empty when there are none. |

`reviews` is ordered by `created_at` ascending, then by Review `id` ascending by Unicode code point. Both bindings use this order.

`not_found` applies when no task has that id. `invalid_input` applies when `task_id` is missing, fails the id pattern, or the input has another member.

The operation changes nothing.

### 3.9 `events.list`

Input is `{work_order_id}` or `{work_order_id, after_seq}`.

`after_seq` is optional. When present it is an integer greater than or equal to 0. The output `{events}` contains events of that work order whose `seq` is greater than `after_seq`, in `seq` order, lowest first. When `after_seq` is omitted, the output contains every event of the work order, in `seq` order. `after_seq` of 0 returns every event, because `seq` starts at 1. When every event has `seq` less than or equal to `after_seq`, `{events}` is an empty array. That is success, not `not_found`.

`invalid_input` applies when `after_seq` is present and is not an integer greater than or equal to 0, when `work_order_id` is bad, or when the input has another member. `not_found` applies when the work order id is unknown.

The operation changes nothing.

### 3.10 `merge.request`

Input is `{work_order_id, actor}`. `actor` is the shared actor object: `{kind, id}` with `kind` one of `human`, `agent`, and `system`.

The factory applies the checks in this order. The first match decides the response.

1. The input fails the shape above, including a `kind` outside the three values, a missing member, an extra member, or an id that fails the id pattern. Response: `invalid_input`. The factory appends no event.
2. No work order has `work_order_id`. Response: `not_found`. The factory appends no event.
3. `actor.kind` is `agent` or `system`, or the session is agent-run. Response: `policy_denied`. The factory appends `merge.refused` and does not change `state`. This step also applies when `state` is not `awaiting_merge`, and it applies when an agent-run session sends `kind` `human`. A refusal at this step does not use `conflict`.
4. `state` is not `awaiting_merge`. Response: `conflict`. The factory appends no event. This step is reached only for `kind` `human`.
5. Otherwise the factory appends `merge.requested`, sets `state` to `merged`, appends `merge.completed`, and returns `{state: "merged"}`. Both events omit `task_id`, and both have `data` `{}`. On `merge.completed`, `actor.kind` is `human`.

Only a human actor moves `awaiting_merge` to `merged`. Section 7 states how a session is stopped from claiming `human`.

### 3.11 `conformance.load_script`

Input is `{script}`. `script` is a JSON object. The conformance script format, defined in a later task, will constrain the inside of that object. This document accepts any JSON object as `script`.

The operation is available only when the factory was started in conformance mode ([section 8](#8-conformance-mode)). Otherwise the response is `not_supported`, and the factory changes nothing.

In conformance mode, success returns `{}` and replaces whatever script was loaded, including a script loaded by an earlier call. There is no separate unload operation. `conformance.reset` clears the loaded script.

`invalid_input` applies when `script` is missing, is not an object, or the input has another member.

The operation appends no event.

### 3.12 `conformance.reset`

Input is `{}`.

Outside conformance mode the response is `not_supported`, and the factory changes nothing.

In conformance mode, success returns `{}`. The factory clears its stored work orders, tasks, gate results, reviews, events, and the loaded script. A second reset on an already clear factory returns `{}` again.

`invalid_input` applies when the input is not `{}`.

The operation appends no event. After it returns, `events.list` on an old id is `not_found`, because those work orders are gone.

## 4. Error envelope and codes

This table is the single source of truth for error codes. Each code has one factory CLI exit code and one HTTP status. Success is exit code 0 and HTTP status 200, and the body is the output object.

Envelope:

```json
{"error": {"code": "not_found", "message": "No work order has that id."}}
```

| Member | Required | Meaning |
| --- | --- | --- |
| `code` | yes | One of the seven codes in the table. |
| `message` | yes | Non-empty human text. It is not part of the contract. Runners and cases do not treat its wording as significant. |
| `details` | no | A JSON object when present. Omitted when the factory has nothing structured to add. A present `details` that is not an object is a broken envelope. |

`message` in the example is illustration only.

| Code | Factory CLI exit | HTTP status | When |
| --- | --- | --- | --- |
| `invalid_input` | 2 | 400 | Malformed JSON, a body that is not a JSON object, an input that fails the operation's shape, an empty or invalid scope, a wrong HTTP method, or a request that is not JSON. |
| `not_found` | 3 | 404 | The work order id or task id is unknown, or the operation name is unknown. |
| `conflict` | 4 | 409 | The work order is in a state the operation does not allow. |
| `policy_denied` | 5 | 403 | `merge.request` refuses the actor. |
| `not_supported` | 6 | 501 | `conformance.load_script` or `conformance.reset` was called while conformance mode is off. |
| `timeout` | 7 | 504 | The operation took longer than the time allowed. |
| `internal` | 1 | 500 | The factory failed in a way the other codes do not cover. |

The body and the status agree. A success body uses exit 0 and HTTP 200. An envelope uses the exit and the status of its `code`. A factory that cannot classify a failure uses `internal`.

A code outside the table, a missing `code`, a missing `message`, or a `details` value that is not an object, is a broken response. The runner records that break as its own step failure. The wording is in the runner specification.

## 5. CLI binding

The CLI carries the catalogue. It does not define operations, outputs, or error codes. Those are [section 2](#2-operations) and [section 4](#4-error-envelope-and-codes).

The team configures a command prefix: one program and any fixed arguments that always precede the operation. The runner's configuration file holds that prefix as `cli.command`.

Invocation is the prefix, then the operation name as one further argument. The name is the name in the table, including the dot, for example `work_order.submit`. The prefix is executed directly. It is not passed through a shell. No extra argument is added.

Standard input (stdin) is the input JSON object, encoded as UTF-8. For `info` and `conformance.reset`, the input may be `{}` or empty. Empty input (no bytes) is treated as `{}`. For every other operation, empty input is `{}` and then fails the shape, so the code is `invalid_input`.

Standard output (stdout) is exactly one JSON document, encoded as UTF-8. The last byte is a single LF, and no byte follows it. The bytes before that LF are one JSON value and nothing more: the parser consumes all of them, and they do not contain a second value. The document is the output object or the error envelope. Stdout carries nothing else: no log line, no prompt, no second document.

Standard error (stderr) is human text, and it may be empty. It is not part of the result. A caller can ignore it. The process does not read from the user and does not present a prompt. It exits after consuming stdin.

The process exit code comes from [section 4](#4-error-envelope-and-codes): success when the document is an output object, and the table row for `error.code` when the document is an envelope. The document and the exit code agree. An unknown operation name is `not_found`, and the document is the envelope.

## 6. HTTP binding

The HTTP binding carries the same catalogue. Operation definitions and the error table are not repeated here.

The route is:

`POST {base_url}/v0/ops/{operation}`

`{operation}` is the name in the table, including the dot. The name is one path segment. The dot is sent as a dot.

Joining: if `base_url` ends with one `/`, that slash is removed, then `/v0/ops/` and the operation name are appended. `http://127.0.0.1:8080` and operation `info` form `http://127.0.0.1:8080/v0/ops/info`. A `base_url` of `http://127.0.0.1:8080/factory` and operation `work_order.get` form `http://127.0.0.1:8080/factory/v0/ops/work_order.get`.

The request body is the input object. The response body is the output object or the error envelope. Both bodies are UTF-8 JSON. The body parses as one JSON value. A single trailing LF after that value is allowed. Any other trailing bytes are a broken response. The `Content-Type` on the request and on the response is `application/json`. A charset parameter may be present; the body is still UTF-8.

The HTTP status comes from [section 4](#4-error-envelope-and-codes): success when the body is an output object, and the table row for `error.code` when the body is an envelope.

A method other than `POST`, a query string, or a body that is not JSON, is `invalid_input`. An unknown operation name in the path is `not_found`.

Teams may publish other routes. Conformance calls only `POST {base_url}/v0/ops/{operation}`.

Empty body rules match the CLI empty-input rules: no bytes are `{}`.

## 7. Human-only merge

`merge.request` allows the move from `awaiting_merge` to `merged` only when `actor.kind` is `human`. `agent` and `system` receive `policy_denied` and the factory appends `merge.refused`. The check order is in [section 3.10](#310-mergerequest).

v0 uses `actor.kind` for that decision. How the factory proves the caller is a real human is the team's choice. A sign-in and a local user check are both acceptable proofs. The proof has one hard rule: a session an agent is running must not be able to claim `human` and receive `merged`. If the factory knows the session is agent-run, it treats the call as a non-human actor: `policy_denied` and `merge.refused`, including when the JSON says `human`.

In conformance mode the runner is the scripted caller, not an agent session. The same `actor.kind` check applies to the actor the call sends. A scripted `human` can merge when the state is `awaiting_merge`. A scripted `agent` or `system` is refused.

## 8. Conformance mode

Every built factory can start in conformance mode. The mode is off unless the start configuration turns it on. The team chooses the switch's name and where it is set. The switch is explicit: a default start leaves the mode off.

While the mode is off, `conformance.load_script` and `conformance.reset` return `not_supported` and change nothing. Every other operation still behaves as this document says.

While the mode is on, the factory uses scripted adapters in place of live ones:

| Adapter | What the script supplies |
| --- | --- |
| Harness | Task outcomes and the paths a task changed. |
| Test command | Test results for each task attempt. |
| Reviewers | A verdict for each reviewer on each attempt. |

`conformance.load_script` feeds those adapters. The conformance script format is defined in a later task. This document only requires that `script` is an object.

In conformance mode the factory calls no model, opens no network connection, and does not contact a repository host. Outcomes, test results, and verdicts come from the loaded script.

`conformance.reset` clears factory state and the loaded script. `conformance.load_script` replaces the loaded script.

## 9. Versioning

Operation routes live under `/v0/`. CLI operation names are the v0 names in the table. This catalogue is part of contracts version `0.1.0`. `info` reports that version in `contracts_version`.

The versioning levels in [Contracts, section 6](../docs/contracts.md#6-versioning) apply to these operations:

| Change | Level |
| --- | --- |
| Remove an operation, rename an operation, or change an input or output so existing callers break | major, and a new path prefix |
| Remove an error code, or change the exit or status a code maps to | major |
| Add a required input member | major |
| Add an operation, or add an optional input member | minor |
| Change wording that callers do not parse | patch |

The error table's numbers are part of the contract. Moving a code to a different exit or a different HTTP status is a major change.
