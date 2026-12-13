# Core and interfaces

Module id: `core-and-interfaces`. Required. The other modules call into what this module stores and what it exposes.

## Purpose

Store the factory's documents, append its event log, and expose one operation catalogue through a CLI binding and an HTTP binding. Enforce human-only merge. Provide the ports other modules call, and the scripted adapters conformance mode uses in their place.

## Responsibilities

This module owns durable state, the error envelope, both bindings, conformance mode, and `merge.request`.

It does not choose which task runs next, classify test results, or record a review verdict. The [scheduler](scheduler.md) drives a run. The [spec gate](spec-gate.md) writes a gate result. The review lane writes reviews. The planner, telemetry, and dashboard use the documents stored here. The module map in [Modules](README.md) assigns every operation.

`seq` is assigned here when any module appends an event. Callers do not choose `seq`.

## Contracts read and written

Contracts version `0.1.0`. Field rules are in [Contracts](../docs/contracts.md). This module stores every document type.

| Document | What this module does with it |
| --- | --- |
| WorkOrder | Creates it on `work_order.submit`. Returns it on `work_order.get`. Holds `state`, `known_failures`, `policies`, and `plan`. |
| Task | Stores nested tasks from submit, replaces each `work_order_id` with the assigned work order id, and keeps caller-supplied task ids. Returns them on `task.list` and `task.get`. |
| Scope | Stored on the task. An empty or schema-invalid scope is rejected at submit. Overlap is not rejected. |
| GateResult | Stored when the spec gate writes one. `task.get` returns it only when one exists for the task. |
| Review | Stored when the review lane writes one. `task.get` always returns `reviews`, empty when there are none. |
| Event | Append-only log per work order. `events.list` reads it. |

`schema_version` on a stored v0 document is `0.1.0`. Ids match the shared id pattern. Times are RFC 3339 date-times with a timezone offset. Team fields sit only under `extensions`.

Work-order transitions this module performs are in [Contracts, section 3.1](../docs/contracts.md#31-workorder): submit sets `submitted`; a human `merge.request` moves `awaiting_merge` to `merged`. Other work-order moves during a run belong to the scheduler. Task states and their meanings are in [Contracts, section 3.2](../docs/contracts.md#32-task). The schema does not require a task transition table.

## Ports

Ports are interfaces. The adapter behind a port is a team choice. This module does not name an adapter.

| Port | Role |
| --- | --- |
| Storage | The only path that creates, updates, and reads work orders, tasks, scopes, gate results, reviews, events, and the loaded conformance script. |
| Harness | The only path from the factory to the component that carries out a task. The scheduler calls it. In conformance mode the scripted adapter replaces it. |
| Tracker | Optional source of a work order when `source.kind` is `tracker`. `source.ref` is an opaque string. |
| CI | Optional signal that a change was checked outside the spec gate's test command. The spec gate's test command is a separate port. |
| Repository host | The only path that applies a completed human merge to the repository outside conformance mode. The observable contract of the merge is the state change and the events, not a host-specific call. |

The test-command port and the reviewer port are used by the spec gate and the review lane. In conformance mode this module installs the scripted stand-ins for the harness, the test command, and the reviewers. It does not decide the gate or the verdict.

## Required behaviours

1. MUST implement the twelve operations in [Interface, section 2](../conformance/interface.md#2-operations) as one catalogue. The CLI binding and the HTTP binding use the same operation names, the same input, the same output, the same error codes, and the same events. Neither binding defines an operation again. The route is `POST {base_url}/v0/ops/{operation}`. The CLI invocation is the configured command prefix, then the operation name as one argument. The prefix is executed directly and is not passed through a shell. The input object is on standard input and one JSON document is on standard output. Case: not yet covered.

2. MUST answer a success with the output object and an error with the envelope in [Interface, section 4](../conformance/interface.md#4-error-envelope-and-codes). The output object does not contain `error`. The envelope does not contain output fields. `code` is one of `invalid_input`, `not_found`, `conflict`, `policy_denied`, `not_supported`, `timeout`, and `internal`. `message` is non-empty human text and is not part of the contract. `details`, when present, is an object. Exit codes and HTTP statuses are that table and no other. Case: not yet covered.

3. MUST, on `work_order.submit`, accept a WorkOrder without `id`, `state`, `created_at`, and `updated_at`, assign `id`, set `state` to `submitted`, set both times, replace each nested task's `work_order_id` with that id, keep caller-supplied task ids, and append `work_order.submitted` with `task_id` omitted and `data` `{}`. A scope that is missing, empty, or otherwise invalid, including an `include` array with no entries, is `invalid_input`. Case: not yet covered.

4. MUST accept a submit whose tasks have overlapping scopes, store those tasks, and leave the overlap for the scheduler. `disjoint-scopes` submits five tasks, including prefix overlap and a shared resource, and the submit succeeds. Case: `disjoint-scopes`.

5. MUST, on `work_order.get`, return the stored WorkOrder, including `state` and `known_failures`. `known-failure-ratchet` reads order A after the gate as `blocked` with `known_failures` `t-legacy-1`, and order B as `blocked` with `known_failures` `t-legacy-1`. Case: `known-failure-ratchet`.

6. MUST, on `task.list`, return that work order's tasks in creation sequence, earliest first. Tasks stored from one `plan.tasks` array keep that array's order. `disjoint-scopes` expects `task-a` through `task-e` in that order, each `done`. Case: `disjoint-scopes`.

7. MUST, on `task.get`, return `task`, return `gate_result` only when a gate result exists (omit the member rather than sending null), and always return `reviews`. `known-failure-ratchet` reads `status`, `new_failures`, `known_failures_still_failing`, and `known_failures_retired` from `gate_result`. Case: `known-failure-ratchet`.

8. MUST, on `task.get`, return the stored reviews for the task. `all-must-pass-review` expects four review documents and task state `done`. Order is `created_at` ascending, then review `id` ascending by Unicode code point. Case: `all-must-pass-review`.

9. MUST, on `events.list`, return that work order's events in `seq` order, lowest first. `human-only-merge` requires `merge.refused` to precede `merge.completed` in that log. Case: `human-only-merge`.

10. MUST, when `after_seq` is omitted or is 0, return every event of the work order, and when `after_seq` is present, return only events whose `seq` is greater than that value. Case: not yet covered.

11. MUST assign `seq` inside one work order so the series starts at 1, increases by 1, and has no gaps and no repeats. Get and list operations append nothing. Case: not yet covered.

12. MUST keep prompts, agent replies, secrets, and file contents out of events and out of logs. That covers `data`, `extensions`, and every other event field, and it covers standard error. Case: not yet covered.

13. MUST apply the `merge.request` checks in [Interface, section 3.10](../conformance/interface.md#310-mergerequest), in that order, and stop at the first match. `actor.kind` `agent` is `policy_denied`: append `merge.refused`, omit `task_id`, send `data` `{}`, and do not change `state`. `human-only-merge` does this while the work order is `awaiting_merge`, then reads the state and still sees `awaiting_merge`. Case: `human-only-merge`.

14. MUST treat `actor.kind` `system` the same way as `agent`: `policy_denied`, `merge.refused`, state unchanged. An agent-run session that sends `kind` `human` is the same refusal. The proof that a caller is human is a team choice, and an agent-run session must not be able to claim `human`. Case: not yet covered.

15. MUST, for `actor.kind` `human` when `state` is not `awaiting_merge`, return `conflict` and append no merge event. `human-only-merge` does this for a work order that was submitted and not run. Case: `human-only-merge`.

16. MUST, for `actor.kind` `human` when `state` is `awaiting_merge`, append `merge.requested`, set `state` to `merged`, append `merge.completed`, and return `{state: "merged"}`. Both events omit `task_id` and send `data` `{}`. On `merge.completed`, `actor.kind` is `human`. No `merge.completed` carries `actor.kind` `agent` or `system`. Case: `human-only-merge`.

17. MUST leave conformance mode off unless the start configuration turns it on. While it is off, `conformance.load_script` and `conformance.reset` return `not_supported` and change nothing. Every other operation still behaves as the catalogue says. Case: not yet covered.

18. MUST, while conformance mode is on, serve `conformance.load_script` and `conformance.reset`. Load replaces the stored script. Reset clears stored work orders, tasks, gate results, reviews, events, and the loaded script, and a second reset on an already clear factory succeeds again. Scripted adapters supply harness outcomes, test results, and review verdicts. The factory calls no model, opens no network connection, and does not contact a repository host. Case: not yet covered.

19. MUST reach the harness, the tracker, the CI port, and the repository host only through their ports. Replacing an adapter does not change the callers. Case: not yet covered.

## Operations backed

Assigned in [Modules](README.md#operations-backed). No other module backs these.

| Operation | Direct events |
| --- | --- |
| `info` | none |
| `work_order.submit` | `work_order.submitted` |
| `work_order.get` | none |
| `task.list` | none |
| `task.get` | none |
| `events.list` | none |
| `merge.request` | `merge.requested` then `merge.completed` on success; `merge.refused` on `policy_denied` |
| `conformance.load_script` | none |
| `conformance.reset` | none |

`work_order.run`, `work_order.stop`, and `work_order.resume` are backed by the scheduler.

`info` returns `blueprint_version`, `contracts_version`, `modules`, and `interfaces`. For a factory that implements this catalogue, `interfaces` is `["cli", "http"]` in that order. `modules` lists the manifest's module names in that same order, without `build_progress`.

## Events emitted

Direct events of this module's operations are listed above. Payloads are in [Contracts, section 4.3](../docs/contracts.md#43-events).

This module also assigns `seq`, `id`, `schema_version`, `work_order_id`, `at`, and `actor` on events other modules append. It does not invent their `type` or their `data`.

It does not append `work_order.planned`, `run.started`, `run.interrupted`, `run.resumed`, `task.started`, `task.finished`, `gate.decided`, `known_failure.retired`, `review.recorded`, `budget.exceeded`, or `cost.recorded`.

## Failure modes

The code is the factory's response. The process exit and the HTTP status come from the error table. A failure of the spec gate or of a budget is not an error of `work_order.submit`; those surface later as state and events.

| Situation | Code | Events |
| --- | --- | --- |
| Input is not the operation's object, a scope is empty or invalid, or a member is unknown | `invalid_input` | none |
| Work order id, task id, or operation name is unknown | `not_found` | none |
| Human `merge.request` when `state` is not `awaiting_merge` | `conflict` | none |
| `merge.request` for `agent`, `system`, or an agent-run session | `policy_denied` | `merge.refused` only |
| `conformance.load_script` or `conformance.reset` while conformance mode is off | `not_supported` | none |
| The operation exceeds the time allowed | `timeout` | none |
| The failure matches none of the above | `internal` | none |

A refusal at the actor check does not become `conflict`, including when `state` is not `awaiting_merge`.

## Build checklist

1. Store the six document types and the loaded script through the storage port. Reject unknown fields outside `extensions` and outside `Event.data`.
2. Implement the catalogue once. Bind it to the CLI and to HTTP. Share the error table.
3. Implement `work_order.submit`, `work_order.get`, `task.list`, `task.get`, `events.list`, and `info` as reads and writes that match the catalogue. Get and list append no event.
4. Assign gap-free `seq` on append. Keep the log free of prompts, agent replies, secrets, and file contents.
5. Implement `merge.request` in the check order in the interface. Only a human actor moves `awaiting_merge` to `merged`.
6. Add the harness, tracker, CI, and repository-host ports. Call no adapter except through its port.
7. Add an explicit conformance-mode switch that defaults to off. In the mode, install scripted adapters and implement `conformance.load_script` and `conformance.reset`.
8. Confirm `human-only-merge`, the submit and list steps of `disjoint-scopes`, the get steps of `known-failure-ratchet`, and the `task.get` review list of `all-must-pass-review`.

## Extension points

- Each document's `extensions` object. Readers ignore keys they do not know.
- The adapter behind each port.
- The CLI command prefix, and the HTTP `base_url`. Teams may publish other HTTP routes. Conformance calls only `POST {base_url}/v0/ops/{operation}`.
- The conformance-mode switch: its name and where it is set. The default start leaves the mode off.
- How the factory proves a human actor. A sign-in and a local user check both satisfy the contract. The hard rule is that an agent-run session cannot claim `human`.
- `source.ref`, `repo.ref`, and `repo.base_revision` stay opaque. This module does not parse them.

## Related practices

- [P06](../playbook/P06-only-humans-merge.md). Only humans merge. Case: `human-only-merge`.
- [P07](../playbook/P07-swappable-harness-adapter.md). The harness is a port. Case: not yet covered. The playbook records that practice's case id as none.
- [P09](../playbook/P09-stable-contracts-shared-conformance.md). One catalogue for both bindings, and one contracts version. The playbook places this practice on the contracts and the conformance runner. This module is the factory side of that catalogue. Case: not yet covered.
