# Change sets

A change set is one goal that lands in more than one code repo. The parent record lives in the org skills repo. Each code repo has one child work order. The child runs under that repo's pointer file and skills.

Hard gates stay platform settings. This document does not build them.

## Files

| Path | Where | Document |
| --- | --- | --- |
| `change-sets/<change_set_id>/change-set.json` | Org skills repo | ChangeSet. |
| `change-sets/<change_set_id>/children/<id>.json` | Org skills repo | ChildWorkOrder. One file per child. |

`<change_set_id>` is the change set id. `<id>` is the child id.

The work order named by `work_order_id` lives in the code repo at `blueprint/work-orders/<work_order_id>/`, as in [docs/state-layout.md](state-layout.md). The pointer file is `blueprint/pointer.json`, as in [docs/routing.md](routing.md). Skill lookup is in [docs/skill-format.md](skill-format.md).

`schema_version` on each JSON document is `0.1.0`. Team-specific fields sit only under `extensions`. The files hold mock data in examples. They do not hold secrets.

## Field reference

Dialect: JSON Schema 2020-12 (`https://json-schema.org/draft/2020-12/schema`). `$id` values are `schemas/v0/change-set.schema.json` and `schemas/v0/child-work-order.schema.json`. `schema_version`, ids, and `extensions` reuse the shared definitions in [schemas/v0/common.schema.json](../schemas/v0/common.schema.json).

`additionalProperties` is false on each document. Unknown keys are rejected. Team-specific keys belong under `extensions`.

An id matches `^[A-Za-z0-9._:-]{1,128}$`. `repo`, `spec_ref`, and `pr_ref` are opaque strings, not ids. The schema does not interpret them.

`schema_version` is semver core (`major.minor.patch`). The pattern does not pin the constant. Change set documents and child documents carry `0.1.0`.

Each schema validates one document. It does not check that ids point at other files, that `depends_on` forms an order, or that state transitions are legal.

### ChangeSet

Schema: [schemas/v0/change-set.schema.json](../schemas/v0/change-set.schema.json).

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `schema_version` | string, semver core | yes | Contracts version. Change set documents carry `0.1.0`. The schema does not pin that constant. |
| `change_set_id` | id | yes | Change set id. The directory name under `change-sets/` is this id. |
| `goal` | string, 1 to 4000 characters | yes | What the change set is for. |
| `spec_ref` | string, non-empty | yes | Opaque reference to the spec. Not an id. |
| `acceptance` | array of string, non-empty | yes | Acceptance criteria in plain words. May be empty. |
| `interface_agreements` | array of string, non-empty | yes | How the producer change is safe for the consumer. May be empty. The schema does not check the wording. |
| `children` | array of id, unique | yes | Child work order refs. Each item is a child id. May be empty. Duplicate ids are rejected. |
| `extensions` | object, free shape | no | Team-specific fields. Readers ignore keys they do not know. |

A child work order ref is the child id. The parent does not embed the child document. Open `change-sets/<change_set_id>/children/<id>.json` for `repo`, `work_order_id`, `depends_on`, and `state`.

### ChildWorkOrder

Schema: [schemas/v0/child-work-order.schema.json](../schemas/v0/child-work-order.schema.json).

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `schema_version` | string, semver core | yes | Contracts version. Child documents carry `0.1.0`. The schema does not pin that constant. |
| `id` | id | yes | Child id. `children` on the parent and `depends_on` on other children use this id. The file name is this id. |
| `change_set_id` | id | yes | Parent change set id. The schema does not check that the parent file exists. |
| `repo` | string, non-empty | yes | Opaque repository reference. Not an id. |
| `work_order_id` | id | yes | Work order id in that code repo. The schema does not check that the work order file exists. |
| `depends_on` | array of id, unique | yes | Child ids this child waits for. May be empty. A producer lists none. |
| `state` | string enum | yes | One of `submitted`, `planned`, `running`, `interrupted`, `awaiting_merge`, `merged`, `blocked`, `failed`, `cancelled`. Same names as [WorkOrder state](contracts.md#31-workorder). |
| `pr_ref` | string, non-empty | no | Opaque reference to this child's change request. Not an id. Omit when there is none. |
| `blocked_reason` | string, non-empty | when `state` is `blocked` | Why the child is blocked. The schema requires it when `state` is `blocked`, using `if`/`then`. When `state` is any other value, the field may be omitted or present. |
| `extensions` | object, free shape | no | Team-specific fields. Readers ignore keys they do not know. |

`blocked_reason` on a child whose `state` is not `blocked` does not change the state. Readers treat `state` as the state.

The schema accepts any listed state on a single document. It does not store the previous state, so it does not enforce transitions. Where a transition is the same as a work order transition, [section 3.1 of the contracts](contracts.md#31-workorder) is the description. This document adds the entries into `blocked` in [section 3](#3-order) and [section 5](#5-unreachable-repository).

## 1. Parent change set

The parent file is `change-sets/<change_set_id>/change-set.json` in the org skills repo.

It carries the goal, the spec reference, the acceptance criteria, the interface agreements, and the children list. One change set has one parent. Children are not written into this file beyond their ids.

## 2. Child work order

One child is one code repo. The child file carries `change_set_id`, `repo`, `work_order_id`, `depends_on`, and `state`. `pr_ref` is present when a change request exists. `blocked_reason` is present when `state` is `blocked`.

The child id is `id`. It is not the work order id. Two repos may use work order ids that would collide if the work order id were the only name. The child id is unique inside the change set.

The work in the code repo runs under that repo's pointer file and the skills that pointer resolves. The work order folder, tasks, gate results, reviews, evidence, events, and run report stay in that repo, on the work branch.

The coordination record stays in the org skills repo so the graph can be read when a code repo cannot be reached.

## 3. Order

Order follows `depends_on`. A child waits for every child id in its `depends_on`. The producer lists no dependencies and goes first. The consumer lists the producer.

Before a consumer starts, the producer change is one of these, and the choice is written in `interface_agreements`:

- Backward compatible, so existing callers keep working.
- Behind a feature flag, so the new behavior stays off until the consumer turns it on.
- A versioned API, so existing callers keep the previous version.

The schema does not read the agreement text and does not check that an agreement is present before a consumer starts. An empty `interface_agreements` array still matches the schema. A consumer does not start until the agreement is recorded.

A child starts only when every child in `depends_on` has reached `merged`, or the producer's change is already on the branch the consumer builds against and the agreement says that branch is enough. The schema does not check either condition.

### Cycle rule

The schema cannot see a cycle. `depends_on` is an array of ids. A document with a cycle still matches the schema. This rule flags the graph.

Build the graph from the parent `children` list and each child's `depends_on`. Walk outward from each child. A cycle is a walk that returns to a child already on that walk. A child that lists its own id is a cycle of one.

When a walk repeats a child id, flag the cycle. Record the ids in walk order, including the repeated id. Do not assign an execution order. Do not start any child on the cycle. Set each of those children to `state` `blocked`. Set `blocked_reason` to the cycle and the ids in walk order. Do not guess which edge to drop.

An id in `depends_on` that is not in `children` is not a cycle. Do not invent a child for it. Set the child that names the missing id to `blocked`, with `blocked_reason` naming the missing id.

Invalid graph, inline. These two documents match the child schema. The rule flags them. They are not fixtures under `schemas/examples/invalid/`.

`change-sets/cs-cycle/children/child-a.json`:

```json
{
  "schema_version": "0.1.0",
  "id": "child-a",
  "change_set_id": "cs-cycle",
  "repo": "repo-a",
  "work_order_id": "wo-a",
  "depends_on": ["child-b"],
  "state": "submitted"
}
```

`change-sets/cs-cycle/children/child-b.json`:

```json
{
  "schema_version": "0.1.0",
  "id": "child-b",
  "change_set_id": "cs-cycle",
  "repo": "repo-b",
  "work_order_id": "wo-b",
  "depends_on": ["child-a"],
  "state": "submitted"
}
```

The parent `children` list is `["child-a", "child-b"]`. The walk from `child-a` is `child-b`, then `child-a`. `child-a` repeats. The flagged cycle is `child-a`, `child-b`, `child-a`.

After the rule, both children are `blocked`. The reason on each is `Dependency cycle: child-a, child-b, child-a. No order was assigned.` No change request is opened for either child. `pr_ref` stays omitted.

## 4. Change requests

Every change request for a child carries the change set id in its title or its body. It also names each sibling change request, using that sibling's `pr_ref` when the sibling has one.

`pr_ref` on the child is the opaque reference stored for that change request. The schema does not check that the title or the body contains the change set id, and it does not check that siblings are named. Those checks are part of reading the change request.

A child with no change request omits `pr_ref`. Do not invent a reference.

Agents open draft change requests only. A human merges.

## 5. Unreachable repository

When the code repo in `repo` cannot be reached, set that child to `state` `blocked` and set `blocked_reason` to the reason. Do not guess the contents of the repo. Do not invent a work order file, a task, a change request, or an evidence block in that repo.

The child file in the org skills repo is still written. `work_order_id` is the id assigned when the child was added to the change set. The code repo is left untouched.

Stored form of `change-sets/cs-library-app/children/child-app.json` on this path, when `repo-app` cannot be reached:

```json
{
  "schema_version": "0.1.0",
  "id": "child-app",
  "change_set_id": "cs-library-app",
  "repo": "repo-app",
  "work_order_id": "wo-app",
  "depends_on": ["child-library"],
  "state": "blocked",
  "blocked_reason": "The repository repo-app cannot be reached. No work order, change request, or evidence was written in that repo."
}
```

`pr_ref` is omitted. Nothing about `repo-app` is filled in from a guess.

## 6. Joint evidence

Evidence for the change set runs the repos together. The consumer is pointed at the producer's branch: the consumer build uses the producer change from that branch.

Record the end-to-end flow once. Store that recording at one path under the change set, `change-sets/<change_set_id>/end-to-end`. Do not record a second copy per repo.

Every child's evidence block references that same path. The evidence block is the [EvidenceBlock](evidence.md) in the code repo at `blueprint/work-orders/<work_order_id>/evidence/<task_id>.json`. On the task that covers the joint flow, set `visual.clip` to that path, and list the same path in `proof` for the criterion that checks the flow. The ladder level for that block is `video`, because the recording is the end-to-end flow.

The schema for a child does not embed the evidence block. The shared path is how the blocks point at one recording.

## 7. Change sets in flight

A UI skill that lists every change set in flight is planned. It is not defined in this document. The list is the change set directories in the org skills repo. A change set is in flight when `children` is empty, or when any child `state` is other than `merged`, `failed`, or `cancelled`.

## Worked example: shared library and app

The library is the producer. The app is the consumer. The library change is backward compatible.

Order:

1. `child-library` (`depends_on` empty) goes first.
2. `child-app` waits on `child-library`.

`change-sets/cs-library-app/change-set.json`:

```json
{
  "schema_version": "0.1.0",
  "change_set_id": "cs-library-app",
  "goal": "Publish a shared library change and use it from the app.",
  "spec_ref": "spec-library-app",
  "acceptance": [
    "The app uses the new library behavior.",
    "Existing library callers keep working."
  ],
  "interface_agreements": [
    "The library change is backward compatible."
  ],
  "children": ["child-library", "child-app"]
}
```

`change-sets/cs-library-app/children/child-library.json`:

```json
{
  "schema_version": "0.1.0",
  "id": "child-library",
  "change_set_id": "cs-library-app",
  "repo": "repo-library",
  "work_order_id": "wo-library",
  "depends_on": [],
  "state": "merged",
  "pr_ref": "change-request-library"
}
```

`change-sets/cs-library-app/children/child-app.json`:

```json
{
  "schema_version": "0.1.0",
  "id": "child-app",
  "change_set_id": "cs-library-app",
  "repo": "repo-app",
  "work_order_id": "wo-app",
  "depends_on": ["child-library"],
  "state": "running",
  "pr_ref": "change-request-app"
}
```

Change requests:

- The library change request title contains `cs-library-app`. Its body names the sibling `change-request-app`.
- The app change request title contains `cs-library-app`. Its body names the sibling `change-request-library`.

Joint evidence: the app build uses the library change from the branch `branch-library`. The end-to-end flow is recorded once at `change-sets/cs-library-app/end-to-end`. Both of these evidence blocks set `visual.clip` to that path and list it in the passing criterion's `proof`:

- `blueprint/work-orders/wo-library/evidence/task-1.json` in `repo-library`
- `blueprint/work-orders/wo-app/evidence/task-1.json` in `repo-app`

## Worked example: backend and frontend

The backend is the producer. The frontend is the consumer. The backend change is behind a feature flag, so the frontend keeps the old behavior until it turns the flag on.

Order:

1. `child-backend` (`depends_on` empty) goes first.
2. `child-frontend` waits on `child-backend`.

`change-sets/cs-backend-frontend/change-set.json`:

```json
{
  "schema_version": "0.1.0",
  "change_set_id": "cs-backend-frontend",
  "goal": "Add a backend behavior and show it in the frontend.",
  "spec_ref": "spec-backend-frontend",
  "acceptance": [
    "The frontend shows the new behavior when the feature flag is on.",
    "The frontend keeps the previous behavior when the feature flag is off."
  ],
  "interface_agreements": [
    "The backend change is behind a feature flag."
  ],
  "children": ["child-backend", "child-frontend"]
}
```

`change-sets/cs-backend-frontend/children/child-backend.json`:

```json
{
  "schema_version": "0.1.0",
  "id": "child-backend",
  "change_set_id": "cs-backend-frontend",
  "repo": "repo-backend",
  "work_order_id": "wo-backend",
  "depends_on": [],
  "state": "awaiting_merge",
  "pr_ref": "change-request-backend"
}
```

`change-sets/cs-backend-frontend/children/child-frontend.json`:

```json
{
  "schema_version": "0.1.0",
  "id": "child-frontend",
  "change_set_id": "cs-backend-frontend",
  "repo": "repo-frontend",
  "work_order_id": "wo-frontend",
  "depends_on": ["child-backend"],
  "state": "planned",
  "pr_ref": "change-request-frontend"
}
```

Change requests:

- The backend change request body contains `cs-backend-frontend` and names the sibling `change-request-frontend`.
- The frontend change request body contains `cs-backend-frontend` and names the sibling `change-request-backend`.

Joint evidence: the frontend build uses the backend change from the branch `branch-backend`. The end-to-end flow is recorded once at `change-sets/cs-backend-frontend/end-to-end`. Both evidence blocks reference that path in `visual.clip` and in the passing criterion's `proof`:

- `blueprint/work-orders/wo-backend/evidence/task-1.json` in `repo-backend`
- `blueprint/work-orders/wo-frontend/evidence/task-1.json` in `repo-frontend`

## Examples

Valid fixtures. The first of each pair is minimal. The second adds optional fields.

| File | What it shows |
| --- | --- |
| [change-set-1.json](../schemas/examples/valid/change-set-1.json) | Minimal ChangeSet. One child id. Empty acceptance and interface agreements. No `extensions`. |
| [change-set-2.json](../schemas/examples/valid/change-set-2.json) | Two child ids, acceptance, one interface agreement, and `extensions`. |
| [child-work-order-1.json](../schemas/examples/valid/child-work-order-1.json) | Minimal ChildWorkOrder. `depends_on` empty. `state` `submitted`. No `pr_ref`, no `blocked_reason`, no `extensions`. |
| [child-work-order-2.json](../schemas/examples/valid/child-work-order-2.json) | `depends_on` one child id. `state` `blocked` with `blocked_reason`. `pr_ref` and `extensions`. |

Invalid fixtures. Each breaks one rule. The sibling `.reason.txt` names that rule.

| File | Rule it breaks |
| --- | --- |
| [change-set-1.json](../schemas/examples/invalid/change-set-1.json) | Missing `change_set_id`. [reason](../schemas/examples/invalid/change-set-1.reason.txt) |
| [change-set-2.json](../schemas/examples/invalid/change-set-2.json) | Unknown top-level key `note`. [reason](../schemas/examples/invalid/change-set-2.reason.txt) |
| [child-work-order-1.json](../schemas/examples/invalid/child-work-order-1.json) | Missing `change_set_id`. [reason](../schemas/examples/invalid/child-work-order-1.reason.txt) |
| [child-work-order-2.json](../schemas/examples/invalid/child-work-order-2.json) | `state` `blocked` without `blocked_reason`. [reason](../schemas/examples/invalid/child-work-order-2.reason.txt) |

The dependency cycle is not a fixture under `schemas/examples/invalid/`. It is the inline graph in [the cycle rule](#cycle-rule).
