# State layout

All work-order state lives under `blueprint/work-orders/<work_order_id>/`. The files are committed on the work branch so a run can stop and resume from the same files.

The work-order skill stores the work order, the tasks, and the event log. The scheduling skill reads that folder, orders tasks, and writes `run-report.json`. Resume reads this folder and does not start a task whose `state` is `done`.

Field rules are in [docs/contracts.md](contracts.md). The run report shape is [schemas/v0/run-report.schema.json](../schemas/v0/run-report.schema.json).

## Files

| Path | Document |
| --- | --- |
| `work-order.json` | WorkOrder. |
| `tasks/<task_id>.json` | Task. One file per task when the task is stored as a file. |
| `gate-results/<task_id>-<attempt>.json` | GateResult. The file exists only when a gate result exists. |
| `reviews/<task_id>-<attempt>-<reviewer_id>.json` | Review. One file per stored review. |
| `evidence/<task_id>.json` | Evidence block. The directory is `evidence/`. The file name is the task id, as in [docs/evidence.md](evidence.md#where-the-json-lives). |
| `events.jsonl` | Event log. One Event document per line, in `seq` order. |
| `run-report.json` | RunReport for the latest run. Caps, actuals, and outcome. |

`<task_id>`, `<attempt>`, and `<reviewer_id>` are the ids and the attempt number joined by hyphens.

`schema_version` on each JSON document is `0.1.0`. Team-specific fields sit only under `extensions`. The files hold mock data in examples. They do not hold secrets.

Other skills write `spec.md` and `routing.json` into the same folder. Those files are not part of this set.

When `plan.mode` is `provided`, the work order schema also requires `plan.tasks` to hold the task documents. The task file and the matching `plan.tasks` item are the same document and are updated together. When `plan.mode` is `planner`, the task files are the stored tasks and `plan.tasks` may be omitted.

## Example

One work order, `wo-1`, with two tasks. `task-2` waits on `task-1`. The include prefix `src/billing` does not meet `docs`, and the tasks share no resource, so the scopes are disjoint under [contracts section 5](contracts.md#5-scope-overlap). `task-2` still runs after `task-1` because of `depends_on`. Both tasks are `done`. The work order is `awaiting_merge`. `plan.mode` is `planner`, so the tasks are files.

```text
blueprint/work-orders/wo-1/
  work-order.json
  tasks/task-1.json
  tasks/task-2.json
  gate-results/task-1-1.json
  gate-results/task-2-1.json
  reviews/task-1-1-reviewer-1.json
  reviews/task-2-1-reviewer-1.json
  evidence/task-1.json
  evidence/task-2.json
  events.jsonl
  run-report.json
```

`blueprint/work-orders/wo-1/work-order.json`:

```json
{
  "id": "wo-1",
  "schema_version": "0.1.0",
  "title": "Add a billing record and the report",
  "goal": "Record one billing entry, then show that entry in the report.",
  "source": {
    "kind": "manual"
  },
  "repo": {
    "ref": "repo-1",
    "base_revision": "rev-1"
  },
  "plan": {
    "mode": "planner"
  },
  "policies": {
    "max_parallel": 2,
    "review": {
      "mode": "all_must_pass",
      "reviewers": [
        {
          "id": "reviewer-1",
          "kind": "human"
        }
      ]
    }
  },
  "known_failures": [],
  "state": "awaiting_merge",
  "created_at": "2026-12-13T15:00:00Z",
  "updated_at": "2026-12-13T16:00:00Z"
}
```

`blueprint/work-orders/wo-1/tasks/task-1.json`:

```json
{
  "id": "task-1",
  "schema_version": "0.1.0",
  "work_order_id": "wo-1",
  "title": "Write the billing record",
  "instructions": "Add the record in the billing area.",
  "scope": {
    "schema_version": "0.1.0",
    "include": ["src/billing/**"],
    "mode": "exclusive_write"
  },
  "depends_on": [],
  "state": "done",
  "attempt": 1,
  "max_attempts": 3,
  "gate_result_id": "gate-1",
  "review_ids": ["review-1"],
  "started_at": "2026-12-13T15:03:00Z",
  "finished_at": "2026-12-13T15:20:00Z"
}
```

`blueprint/work-orders/wo-1/tasks/task-2.json`:

```json
{
  "id": "task-2",
  "schema_version": "0.1.0",
  "work_order_id": "wo-1",
  "title": "Show the record in the report",
  "instructions": "Update the report so the new billing record appears.",
  "scope": {
    "schema_version": "0.1.0",
    "include": ["docs/**"],
    "mode": "exclusive_write"
  },
  "depends_on": ["task-1"],
  "state": "done",
  "attempt": 1,
  "max_attempts": 3,
  "gate_result_id": "gate-2",
  "review_ids": ["review-2"],
  "started_at": "2026-12-13T15:21:00Z",
  "finished_at": "2026-12-13T15:40:00Z"
}
```

`blueprint/work-orders/wo-1/gate-results/task-1-1.json`:

```json
{
  "id": "gate-1",
  "schema_version": "0.1.0",
  "task_id": "task-1",
  "attempt": 1,
  "status": "pass",
  "checks": [
    {
      "test_id": "test-record",
      "result": "pass"
    }
  ],
  "new_failures": [],
  "known_failures_still_failing": [],
  "known_failures_retired": [],
  "decided_at": "2026-12-13T15:15:00Z"
}
```

`blueprint/work-orders/wo-1/gate-results/task-2-1.json`:

```json
{
  "id": "gate-2",
  "schema_version": "0.1.0",
  "task_id": "task-2",
  "attempt": 1,
  "status": "pass",
  "checks": [
    {
      "test_id": "test-report",
      "result": "pass"
    }
  ],
  "new_failures": [],
  "known_failures_still_failing": [],
  "known_failures_retired": [],
  "decided_at": "2026-12-13T15:35:00Z"
}
```

`blueprint/work-orders/wo-1/reviews/task-1-1-reviewer-1.json`:

```json
{
  "id": "review-1",
  "schema_version": "0.1.0",
  "task_id": "task-1",
  "attempt": 1,
  "reviewer": {
    "id": "reviewer-1",
    "kind": "human"
  },
  "verdict": "pass",
  "findings": [],
  "created_at": "2026-12-13T15:18:00Z"
}
```

`blueprint/work-orders/wo-1/reviews/task-2-1-reviewer-1.json`:

```json
{
  "id": "review-2",
  "schema_version": "0.1.0",
  "task_id": "task-2",
  "attempt": 1,
  "reviewer": {
    "id": "reviewer-1",
    "kind": "human"
  },
  "verdict": "pass",
  "findings": [],
  "created_at": "2026-12-13T15:38:00Z"
}
```

`blueprint/work-orders/wo-1/evidence/task-1.json`:

```json
{
  "schema_version": "0.1.0",
  "work_order_id": "wo-1",
  "task_id": "task-1",
  "summary": "The billing record is stored.",
  "criteria": [],
  "tests": {
    "passed": 1,
    "failed": 0,
    "new_failures": [],
    "known_failures_still_failing": []
  },
  "risks": [],
  "not_verified": [],
  "ladder": {
    "level": "text",
    "why_not_higher": "This mock stops at text."
  }
}
```

`blueprint/work-orders/wo-1/evidence/task-2.json`:

```json
{
  "schema_version": "0.1.0",
  "work_order_id": "wo-1",
  "task_id": "task-2",
  "summary": "The report shows the billing record.",
  "criteria": [],
  "tests": {
    "passed": 1,
    "failed": 0,
    "new_failures": [],
    "known_failures_still_failing": []
  },
  "risks": [],
  "not_verified": [],
  "ladder": {
    "level": "text",
    "why_not_higher": "This mock stops at text."
  }
}
```

`blueprint/work-orders/wo-1/events.jsonl` (one Event per line):

```json
{"seq":1,"id":"event-1","schema_version":"0.1.0","work_order_id":"wo-1","type":"work_order.submitted","at":"2026-12-13T15:00:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{}}
{"seq":2,"id":"event-2","schema_version":"0.1.0","work_order_id":"wo-1","type":"work_order.planned","at":"2026-12-13T15:01:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{"task_ids":["task-1","task-2"]}}
{"seq":3,"id":"event-3","schema_version":"0.1.0","work_order_id":"wo-1","type":"run.started","at":"2026-12-13T15:02:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{}}
{"seq":4,"id":"event-4","schema_version":"0.1.0","work_order_id":"wo-1","task_id":"task-1","type":"task.started","at":"2026-12-13T15:03:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{}}
{"seq":5,"id":"event-5","schema_version":"0.1.0","work_order_id":"wo-1","task_id":"task-1","type":"task.finished","at":"2026-12-13T15:20:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{"state":"done"}}
{"seq":6,"id":"event-6","schema_version":"0.1.0","work_order_id":"wo-1","task_id":"task-2","type":"task.started","at":"2026-12-13T15:21:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{}}
{"seq":7,"id":"event-7","schema_version":"0.1.0","work_order_id":"wo-1","task_id":"task-2","type":"task.finished","at":"2026-12-13T15:40:00Z","actor":{"kind":"agent","id":"agent-1"},"data":{"state":"done"}}
```

The log above shows the scheduling events for the two tasks. Gate and review events use this same file and the types in [contracts section 4.3](contracts.md#43-events).

`blueprint/work-orders/wo-1/run-report.json`:

```json
{
  "schema_version": "0.1.0",
  "work_order_id": "wo-1",
  "caps": {
    "max_wall_minutes": 60,
    "max_tokens": 100000,
    "max_cost": {
      "amount": 10,
      "currency": "USD"
    }
  },
  "actuals": {
    "wall_minutes": 38,
    "tokens": 1800,
    "cost": {
      "amount": 0.05,
      "currency": "USD"
    }
  },
  "outcome": "completed"
}
```

The caps are the three values from the manifest `options.policies.budget`. This work order document has no `policies.budget`.
