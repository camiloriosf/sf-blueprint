# Contracts

Reference for the v0 contracts: WorkOrder, Task, Scope, GateResult, Review, and Event. They share one contracts version, 0.1.0.

| Contract | Schema |
| --- | --- |
| Shared definitions | [schemas/v0/common.schema.json](../schemas/v0/common.schema.json) |
| WorkOrder | [schemas/v0/work-order.schema.json](../schemas/v0/work-order.schema.json) |
| Task | [schemas/v0/task.schema.json](../schemas/v0/task.schema.json) |
| Scope | [schemas/v0/scope.schema.json](../schemas/v0/scope.schema.json) |
| GateResult | [schemas/v0/gate-result.schema.json](../schemas/v0/gate-result.schema.json) |
| Review | [schemas/v0/review.schema.json](../schemas/v0/review.schema.json) |
| Event | [schemas/v0/event.schema.json](../schemas/v0/event.schema.json) |
| EvidenceBlock | [schemas/v0/evidence-block.schema.json](../schemas/v0/evidence-block.schema.json) |
| ChangeSet | [schemas/v0/change-set.schema.json](../schemas/v0/change-set.schema.json) |
| ChildWorkOrder | [schemas/v0/child-work-order.schema.json](../schemas/v0/child-work-order.schema.json) |

`common.schema.json` is not a document. Do not validate a WorkOrder, Task, Scope, GateResult, Review, or Event against it.

## 1. Conventions

- Dialect: JSON Schema 2020-12 (`https://json-schema.org/draft/2020-12/schema`).
- `$id` is the schema path relative to the repository root, for example `schemas/v0/task.schema.json`.
- A `$ref` between these schemas is a same-directory relative URI, for example `common.schema.json#/$defs/id`. The Task schema references `scope.schema.json`. WorkOrder `plan.tasks` items reference `task.schema.json`.
- Every object with a fixed shape has `additionalProperties: false`, at every level. This includes each document root, `source`, `repo`, `plan`, `policies`, the review policy, `budget`, `artifacts`, each checks item, each findings item, `actor`, `reviewer`, `money`, `cost`, and `error`.
- Two objects are open. `extensions` is a free-shape object (no `additionalProperties` keyword). `Event.data` is a free-shape object; the expected keys per event type are in [section 4.3](#43-events).
- Unknown top-level keys are rejected. Unknown keys inside any other fixed object are rejected. Readers ignore keys inside `extensions` that they do not know. Readers ignore keys inside `Event.data` that they do not know.
- `schema_version` is required on every document type. It is a semver core string `major.minor.patch` (no pre-release and no build suffix). v0 documents carry `0.1.0`. The schema does not pin that constant, so a later version still matches the pattern. All v0 contracts, including the shared definitions, use this one version.
- Document types are WorkOrder, Task, Scope, GateResult, Review, and Event. Each has optional `extensions`. Scope has no `id`. A Scope nested in a Task, and a Task nested in `plan.tasks`, is a full document of that type and carries its own `schema_version`.
- Ids are opaque strings matching `^[A-Za-z0-9._:-]{1,128}$`. The same pattern is used for actor ids, reviewer ids, work-order ids, task ids, test ids, and every other property defined as an id. `source.ref`, `repo.ref`, `repo.base_revision`, `artifacts.branch`, and `artifacts.change_ref` are opaque strings, not ids.
- Times are RFC 3339 date-times with a timezone offset, recorded as `format: date-time`. `Z` is the UTC offset. A numeric offset such as `-03:00` is an offset. Fractional seconds are allowed. In the 2020-12 default vocabulary, `format` is an annotation unless the validator asserts formats.
- Money is `{amount, currency}`. `amount` is a number with no sign bound. `currency` is an ISO 4217 alphabetic code; the schema checks the shape `^[A-Z]{3}$` and does not consult a code registry.
- `actor` is `{kind, id}`. `kind` is `human`, `agent`, or `system`.
- `model_ref`, where present, is an opaque team label. Readers do not interpret it. It appears only on `reviewer`, and it is optional. It is a non-empty string with no pattern.
- Reviewer `kind` uses the same three values as `actor.kind`.
- Required arrays may be empty unless the field table states a minimum size.
- Text strings are non-empty (`minLength: 1`) when present. That includes titles, `goal`, `instructions`, source and repo strings, artifact strings, path globs, resource names, `model_ref`, finding `message`, and finding `location`. Ids use the id pattern instead of `minLength`. `goal` is also at most 4000 characters. The schema does not trim whitespace.
- Each schema validates one document. It does not check that ids point at other documents, that state transitions are legal, that event `seq` values form a gap-free series, that `created_at` is earlier than `updated_at`, or that a gate's `checks` agree with its failure lists.

## 2. Field reference

### 2.1 Shared definitions

#### id

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| id | string, pattern `^[A-Za-z0-9._:-]{1,128}$` | yes | Opaque identifier. Letters, digits, `.`, `_`, `:`, and `-` only. Length 1 to 128. |

#### timestamp

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| timestamp | string, format date-time | yes | RFC 3339 date-time with a timezone offset. |

#### schema_version

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| schema_version | string, `major.minor.patch` | yes | Contracts version of this document. v0 documents carry `0.1.0`. |

#### actor

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| kind | string enum: `human`, `agent`, `system` | yes | Which sort of actor this is. |
| id | id | yes | Opaque actor id. |

#### reviewer

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| id | id | yes | Opaque reviewer id. |
| kind | string enum: `human`, `agent`, `system` | yes | Same three values as `actor.kind`. |
| model_ref | string, non-empty | no | Opaque team label. Not interpreted. |

#### money

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| amount | number | yes | Quantity. No minimum or maximum. |
| currency | string, pattern `^[A-Z]{3}$` | yes | ISO 4217 alphabetic code, shape only. |

#### cost

Every property is optional. An empty object is valid.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| tokens_in | integer, minimum 0 | no | Input tokens. |
| tokens_out | integer, minimum 0 | no | Output tokens. |
| amount | money | no | Money spent. |

#### error

The six document types do not carry this object. It is a shared shape: a fixed object with `additionalProperties: false`.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| code | string, non-empty | yes | Stable error code. Any non-empty string, not necessarily an id. |
| message | string, non-empty | yes | Human-readable description. |

#### extensions

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| extensions | object, free shape | no | Team-specific fields. Any keys are allowed. Readers ignore keys they do not know. |

### 2.2 WorkOrder

Schema: [schemas/v0/work-order.schema.json](../schemas/v0/work-order.schema.json).

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| id | id | yes | Work order id. |
| schema_version | schema_version | yes | Contracts version. v0 documents carry `0.1.0`. |
| title | string, non-empty | yes | Short name. No maximum length. |
| goal | string, 1 to 4000 characters | yes | What the work order is for. |
| source | object | yes | Where the order came from. Fixed shape. |
| source.kind | string enum: `manual`, `tracker` | yes | `manual` is entered directly. `tracker` comes from a tracker. |
| source.ref | string, non-empty | no | Opaque source reference. Not an id. Optional for both kinds, including `tracker`. |
| repo | object | yes | Repository the work applies to. Fixed shape. |
| repo.ref | string, non-empty | yes | Opaque repository reference. Not an id. |
| repo.base_revision | string, non-empty | yes | Opaque starting revision. Not an id. |
| plan | object | yes | How tasks are obtained. Fixed shape. |
| plan.mode | string enum: `provided`, `planner` | yes | `provided`: tasks are on this document. `planner`: a planner produces them. |
| plan.tasks | array of Task | when mode is `provided` | Each item is a full Task document (see the Task table), including that task's `schema_version`. When mode is `provided`, the array is required and has at least one item. When mode is `planner`, the array may be omitted; if present, it may be empty. |
| policies | object | yes | Limits and review policy. Fixed shape. |
| policies.max_parallel | integer, minimum 1 | yes | How many tasks may run at the same time. `0` is rejected. No maximum. |
| policies.review | object | yes | Review policy. Fixed shape. |
| policies.review.mode | string enum: `all_must_pass` | yes | The only v0 review mode. See [section 4.2](#42-review). |
| policies.review.reviewers | array of reviewer, minimum 1 | yes | Reviewers who must pass. See the reviewer table. Uniqueness is not required. |
| policies.review.reviewers[].id | id | yes | Reviewer id. |
| policies.review.reviewers[].kind | string enum: `human`, `agent`, `system` | yes | Same values as `actor.kind`. |
| policies.review.reviewers[].model_ref | string, non-empty | no | Opaque team label. |
| policies.budget | object | no | Optional ceilings. Fixed shape. An empty budget object is valid and adds no ceilings. |
| policies.budget.max_cost | money | no | Ceiling on spend. |
| policies.budget.max_tokens | integer, minimum 0 | no | Ceiling on tokens. |
| policies.budget.max_wall_minutes | integer, minimum 0 | no | Ceiling on wall-clock minutes. |
| known_failures | array of id, unique | yes | Test ids allowed to fail. May be empty. Duplicate entries are rejected. |
| state | string enum | yes | One of `submitted`, `planned`, `running`, `interrupted`, `awaiting_merge`, `merged`, `blocked`, `failed`, `cancelled`. See [section 3.1](#31-workorder). |
| created_at | timestamp | yes | When the work order was created. |
| updated_at | timestamp | yes | When the work order was last updated. The schema does not compare the two times. |
| extensions | extensions | no | Team-specific fields. |

### 2.3 Task

Schema: [schemas/v0/task.schema.json](../schemas/v0/task.schema.json).

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| id | id | yes | Task id. |
| schema_version | schema_version | yes | Contracts version. v0 documents carry `0.1.0`. |
| work_order_id | id | yes | Work order this task belongs to. The schema does not check that the work order exists. |
| title | string, non-empty | yes | Short name. No maximum length. |
| instructions | string, non-empty | yes | What the task does. No maximum length. |
| scope | Scope | yes | Full Scope document, including its own `schema_version`. See the Scope table. |
| depends_on | array of id | yes | Task ids this task waits for. May be empty. The schema does not check that the ids exist, that they differ from this task's id, or that they are unique. |
| state | string enum | yes | One of `pending`, `running`, `gate_failed`, `in_review`, `changes_requested`, `done`, `failed`, `skipped`. See [section 3.2](#32-task). |
| attempt | integer, minimum 0 | yes | Attempt count. No maximum. |
| max_attempts | integer, minimum 1, default 3 | yes | Ceiling on attempts. The documented default is 3. The field is required on the document; the schema `default` does not fill in a missing value. |
| gate_result_id | id | no | Latest gate result. Not checked against a GateResult document. |
| review_ids | array of id | yes | Review ids for this task. May be empty. Uniqueness is not required. |
| artifacts | object | no | Labels for the change produced. Fixed shape. An empty object is valid. |
| artifacts.branch | string, non-empty | no | Opaque branch label. |
| artifacts.change_ref | string, non-empty | no | Opaque reference to the change. |
| started_at | timestamp | no | When work started. |
| finished_at | timestamp | no | When work finished. Not ordered against `started_at` by the schema. |
| extensions | extensions | no | Team-specific fields. |

### 2.4 Scope

Schema: [schemas/v0/scope.schema.json](../schemas/v0/scope.schema.json). A scope has no `id`.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| schema_version | schema_version | yes | Contracts version. v0 documents carry `0.1.0`. |
| include | array of string, minimum 1 | yes | Path globs the task may write. Each item is a non-empty string. Glob syntax is not validated. Duplicate globs are allowed. |
| exclude | array of string | no | Path globs left out of the write set. Each item is a non-empty string. In v0, exclude does not reduce overlap. See [section 5](#5-scope-overlap). |
| resources | array of string | no | Named shared resources, for example `schema-migrations`. Each item is a non-empty string, not an id. Uniqueness is not required. |
| mode | string enum: `exclusive_write` | yes | The only v0 value. |
| extensions | extensions | no | Team-specific fields. |

### 2.5 GateResult

Schema: [schemas/v0/gate-result.schema.json](../schemas/v0/gate-result.schema.json).

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| id | id | yes | Gate result id. |
| schema_version | schema_version | yes | Contracts version. v0 documents carry `0.1.0`. |
| task_id | id | yes | Task this gate belongs to. |
| attempt | integer, minimum 0 | yes | Attempt this decision covers. Same bound as Task `attempt`. |
| status | string enum: `pass`, `fail` | yes | `pass` if and only if `new_failures` is empty. Enforced with `if`/`then`. See [section 4.1](#41-gateresult-and-known-failures). |
| checks | array of check | yes | Individual test results. May be empty. |
| checks[].test_id | id | yes | Test id. |
| checks[].result | string enum: `pass`, `fail`, `skip` | yes | `skip` means the check did not run. |
| new_failures | array of id | yes | Test ids that failed and were not known failures. May be empty. Emptiness decides `status`. Uniqueness is not required. |
| known_failures_still_failing | array of id | yes | Known failures that failed again. May be empty. Uniqueness is not required. |
| known_failures_retired | array of id | yes | Known failures that passed and are retired. May be empty. Uniqueness is not required. |
| decided_at | timestamp | yes | When the gate decided. |
| extensions | extensions | no | Team-specific fields. |

### 2.6 Review

Schema: [schemas/v0/review.schema.json](../schemas/v0/review.schema.json).

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| id | id | yes | Review id. |
| schema_version | schema_version | yes | Contracts version. v0 documents carry `0.1.0`. |
| task_id | id | yes | Task reviewed. |
| attempt | integer, minimum 0 | yes | Attempt reviewed. Same bound as Task `attempt`. |
| reviewer | reviewer | yes | Who reviewed. See the reviewer table. |
| reviewer.id | id | yes | Reviewer id. |
| reviewer.kind | string enum: `human`, `agent`, `system` | yes | Same values as `actor.kind`. |
| reviewer.model_ref | string, non-empty | no | Opaque team label. |
| verdict | string enum: `pass`, `fail` | yes | This reviewer's verdict. No other value is valid. |
| findings | array of finding | yes | Findings from this reviewer. May be empty for either verdict. |
| findings[].severity | string enum: `blocker`, `major`, `minor`, `info` | yes | How serious the finding is. |
| findings[].message | string, non-empty | yes | What was found. No maximum length. |
| findings[].location | string, non-empty | no | Opaque location of the finding. |
| created_at | timestamp | yes | When the review was recorded. |
| extensions | extensions | no | Team-specific fields. |

### 2.7 Event

Schema: [schemas/v0/event.schema.json](../schemas/v0/event.schema.json).

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| seq | integer, minimum 1 | yes | Position in that work order's log. See [section 4.3](#43-events). No maximum. |
| id | id | yes | Event id. |
| schema_version | schema_version | yes | Contracts version. v0 documents carry `0.1.0`. |
| work_order_id | id | yes | Work order this event belongs to. |
| task_id | id | no | Task this event is about, when it has one. Optional on every type. |
| type | string enum, 15 values | yes | One of the types in [section 4.3](#43-events). |
| at | timestamp | yes | When the event happened. |
| actor | actor | yes | Who caused the event. See the actor table. |
| actor.kind | string enum: `human`, `agent`, `system` | yes | Which sort of actor. |
| actor.id | id | yes | Actor id. |
| data | object, free shape | yes | Payload for `type`. May be empty. Expected keys are in [section 4.3](#43-events). |
| cost | cost | no | Usage for this event. See the cost table. |
| extensions | extensions | no | Team-specific fields. |

## 3. State machines

The schema accepts any listed state on a single document. It does not store the previous state, so it does not enforce transitions. A factory enforces the transitions below when it changes state.

### 3.1 WorkOrder

Specified transitions:

| From | To | Condition |
| --- | --- | --- |
| submitted | planned | |
| planned | running | |
| running | interrupted | |
| interrupted | running | |
| running | awaiting_merge | |
| awaiting_merge | merged | Only a human actor can make this move. |

`interrupted` returns only to `running` in the specified chain. `interrupted` to `awaiting_merge` is not specified.

`blocked` means a task failed its gate or its review past its attempts. Which state leads to `blocked` is not specified.

`failed` and `cancelled` are states of a work order. Which state they are entered from is not specified.

No other transitions are specified.

Only a human actor can move `awaiting_merge` to `merged`. The check is `actor.kind` on that move. `agent` and `system` are refused. A session run by an agent must not be recorded with `kind` `human`. The schema does not encode this check. The event for the completed move is `merge.completed`. A refused move is `merge.refused`.

### 3.2 Task

The eight task states have no specified transitions. Meanings, from the names:

| State | Meaning |
| --- | --- |
| pending | Not started. |
| running | Work is in progress. |
| gate_failed | The gate on the latest attempt did not pass. |
| in_review | Waiting for the configured reviewers. |
| changes_requested | Review asked for changes. |
| done | The task is complete. |
| failed | The task stopped without completing. |
| skipped | The task will not be run. |

Intended flow, read from those names. This is not a required transition table: a task starts `pending` and moves to `running`. A gate that does not pass yields `gate_failed`; a gate that does not fail yields `in_review`. Review that does not pass yields `changes_requested`. `gate_failed` and `changes_requested` lead back to `running` for another attempt. Review that passes yields `done`. `failed` and `skipped` are stops. The schema does not enforce this flow.

## 4. Rules

### 4.1 GateResult and known failures

`status` is `pass` if and only if `new_failures` is empty. The schema enforces that with four `if`/`then` clauses:

| If | Then |
| --- | --- |
| `status` is `pass` | `new_failures` has `maxItems` 0 |
| `new_failures` has `minItems` 1 | `status` is `fail` |
| `new_failures` has `maxItems` 0 | `status` is `pass` |
| `status` is `fail` | `new_failures` has `minItems` 1 |

Behaviour beyond a single document, which the schema does not check:

- A failing test that is not in the work order's `known_failures` is listed in `new_failures`.
- A failing test that is in `known_failures` is listed in `known_failures_still_failing`.
- A known failure that passes is retired. The factory removes it from the work order's `known_failures`, lists it in `known_failures_retired`, and emits `known_failure.retired`.
- If a retired test fails later, it is a new failure.
- After the work order is submitted, `known_failures` only shrinks.
- A check result of `skip` does not by itself put that test id on `new_failures`, `known_failures_still_failing`, or `known_failures_retired`.

A pass can retire known failures. Retirement does not by itself set `status`. `status` follows only whether `new_failures` is empty, so a gate can retire one test, record a different new failure, and have `status` `fail`.

### 4.2 Review

The only v0 review mode is `all_must_pass`.

A task's review passes only when every reviewer configured on the work order has a Review with `verdict` `pass` for the task's latest attempt. One Review is one reviewer. The schema checks that one document. It does not check the set, and it does not require `findings` to be non-empty when `verdict` is `fail`.

### 4.3 Events

`seq` is an integer ≥ 1. Inside one work order the series starts at 1, increases by 1, and has no gaps and no repeats. The schema sees one event, so it enforces only the minimum.

Events never contain prompts, agent replies, secrets, or file contents. That covers `data`, `extensions`, and every other field.

`data` is required and may be `{}`. "No data" below means a producer sends `{}`. The schema does not require the keys in this table; they are the expected payload. Extra `data` keys are allowed by the schema and ignored by a reader that does not know them.

`task_id` is optional in the schema for every type. "Set" means a producer is expected to include it. "Omit" means a producer is expected to leave it out.

| type | task_id | data |
| --- | --- | --- |
| work_order.submitted | omit | No data. |
| work_order.planned | omit | `task_ids`: array of task ids. |
| run.started | omit | No data. |
| run.interrupted | omit | No data. |
| run.resumed | omit | No data. |
| task.started | set | No data. |
| task.finished | set | `state`: the task state just reached (one of the eight task states). |
| gate.decided | set | `gate_result_id` (id) and `status` (`pass` or `fail`). |
| known_failure.retired | either | `test_id` (id). |
| review.recorded | set | `review_id` (id) and `verdict` (`pass` or `fail`). |
| merge.requested | omit | No data. |
| merge.refused | omit | No data. The move to `merged` was refused. |
| merge.completed | omit | No data. `actor.kind` is `human`. |
| budget.exceeded | omit | No data. |
| cost.recorded | either | No data. Put the figures on `cost`. |

The 15 type strings are exactly the list above.

## 5. Scope overlap

Overlap decides whether two tasks in one work order may run at the same time. It is a static test. The schema does not compute it.

A factory rejects an empty or schema-invalid scope. The rejection code is `invalid_input`. Overlap itself is not rejected. Glob characters are not validated beyond a non-empty string, so a non-empty string is a valid glob as far as this contract is concerned.

When two tasks in the same work order have overlapping scopes, they run one after the other. That still holds when `policies.max_parallel` is greater than 1. `max_parallel` limits how many non-overlapping tasks run together.

Algorithm, so every implementation agrees:

1. Use `include` only. `exclude` does not change the result.
2. For each include glob, split on `/` and keep empty segments. Do not rewrite the text. A leading `./`, a doubled slash, and letter case all stay as written. Comparison is case-sensitive.
3. A segment holds a wildcard when it contains `*`, `?`, or `[`. `**` holds a wildcard because it contains `*`. `{` is not a wildcard.
4. The static prefix is the segments before the first wildcard segment, joined with `/`. If no segment was kept, the prefix is empty.
5. Two prefixes meet when either prefix is empty, or the two strings are equal, or one string starts with the other followed by `/`.
6. Two scopes overlap when any include prefix of one meets any include prefix of the other, or they share a resource name. Resource names match as exact, case-sensitive strings.
7. An empty prefix meets every prefix, so an include of `*` or `**` overlaps every scope.

### Example 1, overlapping (segment-prefix)

| Scope | include | Segments | Static prefix |
| --- | --- | --- | --- |
| A | `src/billing/**` | `src`, `billing`, `**` | `src/billing` |
| B | `src/billing/records/**` | `src`, `billing`, `records`, `**` | `src/billing/records` |

`src/billing/records` starts with `src/billing/`. The prefixes meet. The scopes overlap.

### Example 2, overlapping (equal prefixes)

| Scope | include | Segments | Static prefix |
| --- | --- | --- | --- |
| A | `docs/**` | `docs`, `**` | `docs` |
| B | `docs/**` | `docs`, `**` | `docs` |

The prefixes are equal. The scopes overlap.

### Example 3, disjoint

| Scope | include | Segments | Static prefix |
| --- | --- | --- | --- |
| A | `src/billing/**` | `src`, `billing`, `**` | `src/billing` |
| B | `src/shipping/**` | `src`, `shipping`, `**` | `src/shipping` |

The strings are not equal. `src/shipping` does not start with `src/billing/`. `src/billing` does not start with `src/shipping/`. Neither prefix is empty. No shared resource. The scopes are disjoint.

### Example 4, disjoint (a character prefix is not enough)

| Scope | include | Segments | Static prefix |
| --- | --- | --- | --- |
| A | `src/**` | `src`, `**` | `src` |
| B | `src2/**` | `src2`, `**` | `src2` |

`src2` does not start with `src/`. The scopes are disjoint.

### Example 5, overlapping by resource

| Scope | include | Static prefix | resources |
| --- | --- | --- | --- |
| A | `src/billing/**` | `src/billing` | `schema-migrations` |
| B | `docs/**` | `docs` | `schema-migrations` |

The prefixes do not meet: `docs` does not start with `src/billing/`, and `src/billing` does not start with `docs/`. Both scopes name the resource `schema-migrations`. The scopes overlap.

### Example 6, exclude does not remove overlap

| Scope | include | exclude | Static prefix of include |
| --- | --- | --- | --- |
| A | `src/**` | `src/billing/**` | `src` |
| B | `src/billing/**` | (none) | `src/billing` |

`src/billing` starts with `src/`. The prefixes meet. The scopes overlap. A's exclude does not remove the overlap.

### Empty prefix

| include | Segments | Static prefix |
| --- | --- | --- |
| `**` | `**` | (empty) |

The only segment holds a wildcard, so no segment is kept. The empty prefix meets every include prefix. A scope that includes `**` overlaps every scope.

## 6. Versioning

All v0 contracts, including the shared definitions, share one contracts version. It starts at `0.1.0`. Every document carries that version in `schema_version`. Release notes name which contracts changed, and they name the shared definitions when those change.

| Change | Level |
| --- | --- |
| Remove a field, or rename a field | major |
| Narrow a type, including removing an enum value | major |
| Add a required field, including making an optional field required | major |
| Add an optional field | minor |
| Add an enum value that readers may ignore | minor |
| Change descriptions or examples only | patch |

Readers ignore unknown `extensions` keys. Readers reject unknown top-level keys, and they reject unknown keys on every other fixed object.

A minor addition is safe for old documents because producers may omit a new optional field, and old enum values still validate. A document that contains a new top-level field, or a new enum value, does not validate against the previous schema: unknown top-level keys are rejected, and values outside the previous enum are rejected. Readers that accept the new field or value are on the new contracts version. "Readers may ignore" an enum value means a reader that does not act on the new value still behaves correctly for the values it already knows.

`0.1.0` is the first contracts version. These schemas describe it.

## 7. Examples

Each file is one document. Identifiers are reused so the shapes are easy to compare. The files are not one snapshot.

Valid examples, two per contract. The first is minimal. The second adds optional fields, and `extensions` where that contract's second example carries them. WorkOrder's second example uses `plan.mode` `provided` and embeds two Task documents.

| File | What it shows |
| --- | --- |
| [work-order-1.json](../schemas/examples/valid/work-order-1.json) | Minimal WorkOrder. `plan.mode` `planner`, no tasks, no budget, no extensions. |
| [work-order-2.json](../schemas/examples/valid/work-order-2.json) | Provided tasks, tracker source, budget, two reviewers, `model_ref`, known failures, extensions. The embedded tasks overlap on `src/billing` (example 1 in [section 5](#5-scope-overlap)) and would run one after the other. |
| [task-1.json](../schemas/examples/valid/task-1.json) | Minimal Task. Empty `depends_on` and `review_ids`, attempt 0. |
| [task-2.json](../schemas/examples/valid/task-2.json) | Optional ids, artifacts, times, a fuller scope, extensions. |
| [scope-1.json](../schemas/examples/valid/scope-1.json) | Minimal Scope. One include, no id. |
| [scope-2.json](../schemas/examples/valid/scope-2.json) | Exclude, resources, extensions. |
| [gate-result-1.json](../schemas/examples/valid/gate-result-1.json) | `status` `pass` with empty `new_failures`. |
| [gate-result-2.json](../schemas/examples/valid/gate-result-2.json) | `status` `fail`, a new failure, a known failure still failing, a retirement, a skip, extensions. |
| [review-1.json](../schemas/examples/valid/review-1.json) | `verdict` `pass`, no findings, human reviewer. |
| [review-2.json](../schemas/examples/valid/review-2.json) | `verdict` `fail`, findings, `model_ref`, extensions. |
| [event-1.json](../schemas/examples/valid/event-1.json) | `work_order.submitted`, `seq` 1, empty `data`. |
| [event-2.json](../schemas/examples/valid/event-2.json) | `gate.decided` with `task_id`, `data`, `cost`, and extensions. |

Invalid examples, two per contract. Each file breaks one rule. The sibling `.reason.txt` names that rule.

| File | Rule it breaks |
| --- | --- |
| [work-order-1.json](../schemas/examples/invalid/work-order-1.json) | Unknown top-level key `note`. [reason](../schemas/examples/invalid/work-order-1.reason.txt) |
| [work-order-2.json](../schemas/examples/invalid/work-order-2.json) | `policies.max_parallel` is 0. [reason](../schemas/examples/invalid/work-order-2.reason.txt) |
| [task-1.json](../schemas/examples/invalid/task-1.json) | Missing required `instructions`. [reason](../schemas/examples/invalid/task-1.reason.txt) |
| [task-2.json](../schemas/examples/invalid/task-2.json) | `id` `task 2` fails the id pattern. [reason](../schemas/examples/invalid/task-2.reason.txt) |
| [scope-1.json](../schemas/examples/invalid/scope-1.json) | Missing required `include`. [reason](../schemas/examples/invalid/scope-1.reason.txt) |
| [scope-2.json](../schemas/examples/invalid/scope-2.json) | `mode` `shared` is outside the enum. [reason](../schemas/examples/invalid/scope-2.reason.txt) |
| [gate-result-1.json](../schemas/examples/invalid/gate-result-1.json) | `status` `pass` with a non-empty `new_failures`. [reason](../schemas/examples/invalid/gate-result-1.reason.txt) |
| [gate-result-2.json](../schemas/examples/invalid/gate-result-2.json) | `status` `fail` with an empty `new_failures`. [reason](../schemas/examples/invalid/gate-result-2.reason.txt) |
| [review-1.json](../schemas/examples/invalid/review-1.json) | `verdict` `approve` is outside the enum. [reason](../schemas/examples/invalid/review-1.reason.txt) |
| [review-2.json](../schemas/examples/invalid/review-2.json) | Missing required `findings`. [reason](../schemas/examples/invalid/review-2.reason.txt) |
| [event-1.json](../schemas/examples/invalid/event-1.json) | `seq` is 0. [reason](../schemas/examples/invalid/event-1.reason.txt) |
| [event-2.json](../schemas/examples/invalid/event-2.json) | `type` `run.stopped` is outside the enum. [reason](../schemas/examples/invalid/event-2.reason.txt) |
