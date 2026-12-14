---
name: Spec writing
description: Write the work order spec and its acceptance criteria before implementation.
---

# Spec writing

## Intent

Write the spec and its acceptance checks before implementation. The practice is [P01](../../playbook/P01-write-spec-and-acceptance-before-code.md).

## Inputs

- Work order at `blueprint/work-orders/<work_order_id>/work-order.json`. Fields are defined in [docs/contracts.md](../../docs/contracts.md#22-workorder).
- Tasks for that work order. When a task is a separate file, read `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`. When a task is embedded, read `plan.tasks` on the work order. Task fields are defined in [docs/contracts.md](../../docs/contracts.md#23-task).

## Outputs

- Spec file at `blueprint/work-orders/<work_order_id>/spec.md`. This file is not a contract document. It holds the goal, the acceptance criteria, the interface agreements, and the initial `known_failures` list.
- The work order, when its `goal` changes. Do not add an id to `known_failures` after the work order is submitted.

## Steps

1. Read the work order and its tasks.
2. Write `spec.md` with these sections, in this order.
   - Goal. Use the work order's `goal`. The text is 1 to 4000 characters. When the goal changes, update the work order `goal` and this section together. Further implementation waits until the spec gate accepts the updated spec.
   - Acceptance criteria. Write one or more criteria before implementation starts. Each criterion has an id and text. The id is the id an evidence block cites on a criterion. It is an id as defined in [docs/contracts.md](../../docs/contracts.md). The text states an outcome a check can decide as pass or fail. See [docs/evidence.md](../../docs/evidence.md#criterion).
   - Interface agreements. The heading is required. Under it, write plain statements of the interfaces the work keeps: what goes in, what comes out, and which repo paths hold them. Zero statements means there is no interface agreement.
   - Known failures. The heading is required. Under it, list the work order's current `known_failures` ids, one per item. Zero items means the list is empty. An empty list is still present. Each id is an id as defined in the contracts.
3. After the work order is submitted, `known_failures` only shrinks. Copy the stored list into the spec. Do not add an id. Do not remove an id. A passing known failure is retired by the spec gate, not by this skill. A new failure is not added to the list.
4. Stop when the spec file is written. Do not start implementation. Do not run the gate. Implementation starts only after the spec gate accepts this spec.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline.

## Stop conditions

- Stop after `spec.md` is written and, when the goal changed, the work order `goal` matches the spec.
- Stop blocked when the work order file is missing or is not a work order document.
- Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- When the work order file exists, set its `state` to `blocked`.
- Write a draft PR comment that states the reason.
- Do not ask a person to act inline. Do not invent a work order. Do not invent test ids.
