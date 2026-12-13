# Modules

Guides for the modules a factory is built from. The build prompt follows these guides. A person can read them the same way. Contracts version `0.1.0`.

Where a rule already lives in a contract, this folder names that rule and does not redefine it.

- [Contracts](../docs/contracts.md) for WorkOrder, Task, Scope, GateResult, Review, and Event.
- [Interface contract](../conformance/interface.md) for the twelve operations, the error envelope, human-only merge, and conformance mode.
- [Conformance cases](../conformance/cases/README.md) for the case ids these guides cite.
- [Playbook](../playbook/README.md) for practices P01 to P10.

## Module map

Seven modules. The id is the manifest module name. The first four are required. The last three are optional. A factory that does not build an optional module lists that case as skipped when the case names it.

`depends on` is the smallest set of modules whose stored documents and ports this module uses. It is not the same list as a case's `requires_modules`. The build order below is stricter: every required module is built before any optional module.

| Module id | Guide | Required or optional | Depends on |
| --- | --- | --- | --- |
| `core-and-interfaces` | [core-and-interfaces.md](core-and-interfaces.md) | required | none |
| `scheduler` | [scheduler.md](scheduler.md) | required | `core-and-interfaces` |
| `spec-gate` | [spec-gate.md](spec-gate.md) | required | `core-and-interfaces`, `scheduler` |
| `review-lane` | [review-lane.md](review-lane.md) | required | `core-and-interfaces` |
| `planner` | [planner.md](planner.md) | optional | `core-and-interfaces` |
| `telemetry` | [telemetry.md](telemetry.md) | optional | `core-and-interfaces` |
| `dashboard` | [dashboard.md](dashboard.md) | optional | `core-and-interfaces` |

The guides for `review-lane`, `planner`, `telemetry`, and `dashboard` are part of the map and are not in this change.

Case `requires_modules` is the runner's list, and it can be shorter than `depends on`:

| Case id | `requires_modules` |
| --- | --- |
| `known-failure-ratchet` | `core-and-interfaces`, `spec-gate` |
| `disjoint-scopes` | `core-and-interfaces`, `scheduler` |
| `all-must-pass-review` | `core-and-interfaces`, `review-lane` |
| `resume-without-rerun` | `core-and-interfaces`, `scheduler` |
| `human-only-merge` | `core-and-interfaces`, `scheduler` |

`human-only-merge` names `scheduler` because the work order has to reach `awaiting_merge` through a run. `merge.request` itself is backed by `core-and-interfaces`, in the table below.

## Required and optional

Required modules: `core-and-interfaces`, `scheduler`, `spec-gate`, `review-lane`.

Optional modules: `planner`, `telemetry`, `dashboard`.

That split is the confirmed module set (Q308).

A case that names a required module which is not built fails on both bindings. A case whose unmet modules are all optional is skipped on both bindings and listed. The rule is in the [case format](../conformance/case-format.md#2-case-fields).

## Build order

Build in this order. Do not start a module before the modules it depends on store their documents.

1. `core-and-interfaces`
2. `scheduler`
3. `spec-gate`
4. `review-lane`
5. `planner`
6. `telemetry`
7. `dashboard`

The four required modules come before the three optional modules. Skipping an optional module does not change the order of the ones that are built.

## Guide template

Every module guide uses these eleven headings, in this order, and no other heading at that level.

1. Purpose. What the module is for.
2. Responsibilities. What it owns, and what it leaves to other modules.
3. Contracts read and written. Documents and fields from the contracts, by name.
4. Ports. Interfaces only. The adapter behind a port is a team choice.
5. Required behaviours. Numbered MUST rules. Each rule ends with a case id from [conformance/cases/](../conformance/cases/) or with `not yet covered`.
6. Operations backed. Operations from the catalogue, or an explicit statement that the module backs none.
7. Events emitted. Event types from the contracts, including which ones this module does not emit.
8. Failure modes. How a failure is visible: error codes, states, and events.
9. Build checklist. What the build prompt implements, in order.
10. Extension points. Team choices the contract leaves open. Team fields sit under `extensions`.
11. Related practices. Playbook ids.

## Operations backed

One module backs each operation. No operation is shared. Direct events of a call are appended by the module that backs that call, as the [interface catalogue](../conformance/interface.md#2-operations) states. `spec-gate`, `review-lane`, `planner`, `telemetry`, and `dashboard` back no operation. The spec gate and the review lane run during a run, after `work_order.run` has returned.

| Operation | Backed by |
| --- | --- |
| `info` | `core-and-interfaces` |
| `work_order.submit` | `core-and-interfaces` |
| `work_order.get` | `core-and-interfaces` |
| `work_order.run` | `scheduler` |
| `work_order.stop` | `scheduler` |
| `work_order.resume` | `scheduler` |
| `task.list` | `core-and-interfaces` |
| `task.get` | `core-and-interfaces` |
| `events.list` | `core-and-interfaces` |
| `merge.request` | `core-and-interfaces` |
| `conformance.load_script` | `core-and-interfaces` |
| `conformance.reset` | `core-and-interfaces` |

Events the run appends as work proceeds, which are not direct events of a call:

| Event type | Appended by |
| --- | --- |
| `task.started` | `scheduler` |
| `task.finished` | `scheduler` |
| `gate.decided` | `spec-gate` |
| `known_failure.retired` | `spec-gate` |
| `review.recorded` | `review-lane` |
| `budget.exceeded` | `scheduler` |
| `cost.recorded` | `telemetry` |

`cost.recorded` carries its figures on `cost`. This change does not move that event onto the scheduler. The scheduler reads stored `cost` when it enforces a budget ceiling, and it appends `budget.exceeded` itself.
