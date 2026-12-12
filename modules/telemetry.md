# Telemetry

Module id: `telemetry`. Optional. Depends on `core-and-interfaces`.

## Purpose

Record the cost of each agent call on a `cost.recorded` event, and keep totals for each task and for the work order. The scheduler reads those stored figures when it checks a budget ceiling. This module does not store prompt text or reply text.

This module is optional. When it is not built, a case whose unmet `requires_modules` ids are all optional, including a case that requires `telemetry`, is skipped on both bindings and listed. Not built means the manifest has no entry with that name and `build_progress` `passing`. Any other `build_progress`, or a missing name, means the same. The runner decides the skip from the manifest before either binding runs, and it does not call the factory for that case. The rule is in the [runner specification](../conformance/runner-spec.md#3-lifecycle) and the [case format](../conformance/case-format.md#2-case-fields). No case under [conformance/cases/](../conformance/cases/) names this module. The result-report example in the case format uses a skip reason for this module id. That example is not a shipped case.

## Responsibilities

This module owns `cost.recorded` and the figures on that event's `cost`.

The [scheduler](scheduler.md) owns the ceiling. It reads `cost` already stored on the work order's events, stops starting new tasks when a set ceiling is reached, and appends `budget.exceeded`. This module does not append `budget.exceeded` and does not stop a task. It records each call so the next start decision sees the new figures. [Core and interfaces](core-and-interfaces.md) stores the log and assigns `seq`.

Totals are sums over stored events. This module does not write a second totals document.

A human review records nothing here. A scripted conformance run calls no model. Where no agent call was made, this module appends no `cost.recorded`.

## Contracts read and written

Contracts version `0.1.0`. The event shape is [Event](../docs/contracts.md#27-event). `cost.recorded` is in [Contracts, section 4.3](../docs/contracts.md#43-events): `task_id` may be set or omitted, `data` is `{}`, and the figures sit on `cost`.

`cost` may be empty. This module sends the figures the call reported and omits a figure the call did not report. It does not fill a missing figure with 0.

| Field | Rule |
| --- | --- |
| `tokens_in` | Integer, minimum 0, when the call reported input tokens. |
| `tokens_out` | Integer, minimum 0, when the call reported output tokens. |
| `amount` | The money object, when the call reported money: `amount` as a number, and `currency` as three uppercase letters. |
| `data` | `{}`. No prompt and no reply. |
| `task_id` | Set when the call belongs to a task. Omitted when it does not. |
| `policies.budget` | Read by the scheduler. `max_cost` and `max_tokens` are the ceilings this module's figures feed. `max_wall_minutes` is the scheduler's own clock. This module does not read the wall clock. |

An absent `policies.budget`, or an empty budget object, adds no ceiling. Recording still happens.

## Ports

| Port | Role |
| --- | --- |
| Storage | Append `cost.recorded` through it so core assigns `seq`. Read the log when a total is needed. |
| Usage | The figures for one agent call: tokens in, tokens out, and money, each only when the call reported it. The adapter behind the port is a team choice. |

The usage port returns figures, not the prompt and not the reply. This module does not call a repository host.

## Required behaviours

No shipped case requires `telemetry`. Each rule ends with `not yet covered`.

1. MUST append one `cost.recorded` for each agent call the factory makes. A reviewer whose `kind` is `agent` is one of those calls. A reviewer whose `kind` is `human` is not. In conformance mode the factory calls no model, and this module appends nothing for a call that was not made. Case: not yet covered.

2. MUST put the call's tokens and money on the event's `cost`, using `tokens_in`, `tokens_out`, and `amount` for the figures the call reported. MUST send `data` as `{}`. `task_id` is set when the call belongs to a task, and omitted otherwise. A reviewer call for a task sets that task's id. Case: not yet covered.

3. MUST NOT store prompt text or reply text on the event, in `data`, in `cost`, in `extensions`, or in any other field. The same exclusion covers secrets and file contents. Case: not yet covered.

4. MUST treat the task total as the sum of `cost` on events for that work order whose `task_id` is that task. Events with `task_id` omitted are not in any task total. MUST treat the work order total as the sum of `cost` on that work order's events, including events with `task_id` omitted. Sum `tokens_in` and `tokens_out` separately. Sum `amount.amount` separately for each `currency`. A missing property is omitted from that sum, not counted as 0. Case: not yet covered.

5. MUST make those stored events the figures the scheduler compares with `policies.budget.max_cost` and `policies.budget.max_tokens`. The token figure for that comparison is the work order's summed `tokens_in` plus its summed `tokens_out`. The money figure is the summed `amount.amount` whose `currency` equals the ceiling's `currency`. Amounts in another currency are not converted and do not count toward that ceiling. This module does not append `budget.exceeded` and does not decide to stop. Case: not yet covered.

6. MUST record the call after it returns and before the scheduler starts another task, so the new figures are on the log for that decision. A task already running is the scheduler's concern. Case: not yet covered.

## Operations backed

This module backs none of the twelve operations. The assignment is in [Modules](README.md#operations-backed). `events.list` is backed by core and is how a caller reads the recorded cost.

## Events emitted

| Type | When | `task_id` | `data` | `cost` |
| --- | --- | --- | --- | --- |
| `cost.recorded` | An agent call returned figures | set, or omit when the call has no task | `{}` | The figures the call reported |

`actor.kind` on that event is `agent`. `actor.id` is the id of the actor that made the call.

This module does not append `budget.exceeded`, `task.started`, `task.finished`, `gate.decided`, `review.recorded`, or the merge and run events.

## Failure modes

A missing figure is an omitted property, not a failed call. This module does not add an error code.

| Situation | How it surfaces |
| --- | --- |
| Agent call reports tokens and money | One `cost.recorded` with those properties set. |
| Agent call reports only some figures | Those properties set. The others omitted. |
| No agent call, including a conformance run that calls no model | No `cost.recorded` from this module. |
| Human reviewer | No `cost.recorded` for that review. |
| Budget ceiling reached | The scheduler appends `budget.exceeded` and stops starting tasks. This module does not. |
| Money in a currency other than the ceiling | Stored on the event. Not added into the ceiling's currency. |
| `events.list` | Core returns the log. Totals are sums over that log. There is no totals document to fail validation. |

## Build checklist

1. Add the usage port. Accept tokens and money only. Reject prompt text and reply text at that boundary by not taking them.
2. After each agent call, append one `cost.recorded` with `data` `{}` and the reported `cost` properties. Set `task_id` when the call has a task.
3. Sum task totals and work order totals from the log as above. Do not store a second document.
4. Leave `max_cost` and `max_tokens` enforcement, and `budget.exceeded`, to the scheduler. Record before the next task start.
5. In conformance mode, do not invent a call or a cost.
6. Put no prompts, replies, secrets, or file contents on the event.

## Extension points

- The adapter behind the usage port, and which actor id it reports.
- `extensions` on the event. Ignore unknown keys. Do not put prompts or replies there.
- A call that is not for a task. `task_id` stays omitted, and the figures count only in the work order total.
- More than one currency on one work order. Totals stay split by currency. No conversion rate is defined.

## Related practices

- [P08](../playbook/P08-record-cost-and-enforce-budgets.md). Record the cost of each call. The playbook's support line also places the refusal of a call past the budget on this module, and it has no case yet. The scheduler guide owns the stop and `budget.exceeded`. This module owns the record the scheduler reads. Case: not yet covered.
