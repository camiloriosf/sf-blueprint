# Dashboard

Module id: `dashboard`. Optional. Depends on `core-and-interfaces`.

## Purpose

Show work orders, tasks, gate results, reviews, events, and costs. The view is read-only (Q317): no merge button and no retry button. It reads the same operations the CLI binding and the HTTP binding already expose. It performs no action. A merge stays a human call to `merge.request` on the CLI or over HTTP.

This module is optional. When it is not built, a case whose unmet `requires_modules` ids are all optional, including a case that requires `dashboard`, is skipped on both bindings and listed. Not built means the manifest has no entry with that name and `build_progress` `passing`. Any other `build_progress`, or a missing name, means the same. The runner decides the skip from the manifest before either binding runs, and it does not call the factory for that case. The rule is in the [runner specification](../conformance/runner-spec.md#3-lifecycle) and the [case format](../conformance/case-format.md#2-case-fields). No case under [conformance/cases/](../conformance/cases/) names this module.

## Responsibilities

This module owns a read-only view of documents core already stores.

It does not submit, run, stop, resume, review, record cost, or merge. It does not append events. [Core and interfaces](core-and-interfaces.md) backs the read operations. The [scheduler](scheduler.md) backs run, stop, and resume. [Telemetry](telemetry.md) appends `cost.recorded` when that module is built. This view still works when telemetry is not built: the cost figures are then whatever `cost` is already on the log, which may be nothing.

The catalogue has no operation that lists every work order. The view shows a work order whose id the reader supplies.

## Contracts read and written

Contracts version `0.1.0`. This module writes nothing. It shows documents the read operations return.

| What the view shows | Where it comes from |
| --- | --- |
| Work order, including `state`, `known_failures`, `policies`, and `plan` | `work_order.get` |
| Tasks in creation order | `task.list` |
| One task, its gate result when one exists, and its reviews | `task.get` |
| Events in `seq` order, and `cost` when an event has it | `events.list` |
| Catalogue names | `info` |

`task.get` returns `gate_result` only when a gate result exists, and always returns `reviews`. This view does not turn a missing gate result into a document.

Cost totals use the same sums as [telemetry](telemetry.md). For one task, sum `cost` on events whose `task_id` is that task. For the work order, sum `cost` on that work order's events. Sum `tokens_in` and `tokens_out` separately. Sum `amount.amount` separately for each `currency`. A missing property is omitted, not counted as 0. Amounts in different currencies are not converted. This view does not write those sums back.

## Ports

| Port | Role |
| --- | --- |
| Catalogue | The only path to factory state. Calls go through the CLI binding or the HTTP binding, using the operation names below. The view does not read storage by a side path. |

There is no write port. Replacing the presentation does not add an operation.

## Required behaviours

No shipped case requires `dashboard`. Each rule ends with `not yet covered`.

1. MUST show factory state only by calling operations in the catalogue. The CLI binding and the HTTP binding use the same names, the same input, and the same output. The route is `POST {base_url}/v0/ops/{operation}`. Case: not yet covered.

2. MUST limit those calls to reads: `info`, `work_order.get`, `task.list`, `task.get`, and `events.list`. `info` shows `blueprint_version`, `contracts_version`, `modules`, and `interfaces`. `work_order.get` shows one work order. `task.list` shows its tasks. `task.get` shows one task, `gate_result` when present, and `reviews`. `events.list` shows the log the cost view sums. Case: not yet covered.

3. MUST NOT call `work_order.submit`, `work_order.run`, `work_order.stop`, `work_order.resume`, `merge.request`, `conformance.load_script`, or `conformance.reset`. MUST NOT offer a merge action or a retry action. A merge is a human `merge.request` on the CLI or over HTTP, outside this view. Case: not yet covered.

4. MUST NOT append an event, store a document, or send a second input. Get and list already append nothing. This view adds no write beside them. Case: not yet covered.

5. MUST show cost only from `cost` on the events `events.list` returned, using the sums in the contracts section above. When no event carries `cost`, the totals are empty. This view does not invent figures and does not require the telemetry module to be built. Case: not yet covered.

6. MUST surface an error from a read as that operation's envelope, unchanged. An unknown work order id or task id is `not_found`. A bad input is `invalid_input`. This view does not map those codes onto a new code. Case: not yet covered.

## Operations backed

This module backs none of the twelve operations. The assignment is in [Modules](README.md#operations-backed). It calls the five reads above. It backs none of them.

The operations it reads, and the ones it does not call:

| Operation | This view |
| --- | --- |
| `info` | reads |
| `work_order.submit` | does not call |
| `work_order.get` | reads |
| `work_order.run` | does not call |
| `work_order.stop` | does not call |
| `work_order.resume` | does not call |
| `task.list` | reads |
| `task.get` | reads |
| `events.list` | reads |
| `merge.request` | does not call |
| `conformance.load_script` | does not call |
| `conformance.reset` | does not call |

## Events emitted

This module appends no event.

It reads the log core returns. `cost.recorded` appears there only when telemetry appended it. This module does not append it.

## Failure modes

| Situation | How it surfaces |
| --- | --- |
| Reader supplies a work order id that exists | `work_order.get` returns the document. Tasks, reviews, gate results, events, and costs are the other reads. |
| Unknown work order id or task id | `not_found` from the operation that was called. |
| Input is not that operation's object | `invalid_input` from the operation that was called. |
| No gate result stored for the task | `task.get` omits `gate_result`. The view shows none. |
| No reviews stored | `reviews` is an empty array. |
| No `cost` on the log | Cost totals are empty. |
| Reader wants every work order | No catalogue operation lists them. The view does not invent one. |
| Reader wants to merge, retry, run, stop, or resume | No action in this view. The human call sits on the CLI or the HTTP binding. |

## Build checklist

1. Call only `info`, `work_order.get`, `task.list`, `task.get`, and `events.list`, through the CLI binding or the HTTP binding.
2. Show the work order, its tasks, gate results, reviews, and events from those outputs without rewriting them.
3. Sum cost from `cost` on the returned events, by task and by work order, split by currency. Show an empty total when nothing is stored.
4. Present the operation's error envelope when a read fails. Do not add a code.
5. Add no merge action, no retry action, and no other write. Leave `merge.request` to a human on the CLI or over HTTP.
6. Add no operation and append no event.

## Extension points

- How the view is presented. The operations stay the catalogue.
- Which binding the factory uses for the reads. Both bindings return the same documents.
- `extensions` on the documents. Show every member the operation returned. Do not interpret unknown keys.
- A work order id the reader already has. Choosing ids is outside the catalogue.

## Related practices

No playbook practice is assigned to this module.

- [P06](../playbook/P06-only-humans-merge.md). Only humans merge. That call is `merge.request` on core, proved by `human-only-merge`. This view does not make the call. Case: not yet covered.
- [P08](../playbook/P08-record-cost-and-enforce-budgets.md). Cost is recorded by telemetry. This view only reads it. The playbook has no case yet. Case: not yet covered.
