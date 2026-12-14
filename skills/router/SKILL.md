---
name: Router
description: Route a task to the teams that own the paths it touches.
---

# Router

## Intent

Route each task to the skills of the teams that own the paths the task touches.

## Inputs

- Pointer at `blueprint/pointer.json`. Fields are defined in [docs/routing.md](../../docs/routing.md).
- The task's touched paths. Read them from the task scope `include` list on the work order. When the task is a separate file, that list is on `blueprint/work-orders/<work_order_id>/tasks/<task_id>.json`. When the task is embedded, it is on `plan.tasks` in `blueprint/work-orders/<work_order_id>/work-order.json`.
- The requester team, when a tie must be broken. Read `extensions.requester_team` on the work order when that key is present. It is an opaque team id. It is used only as a tie break.

## Outputs

- Routing record at `blueprint/work-orders/<work_order_id>/routing.json`. The shape is defined in [docs/routing.md](../../docs/routing.md). It is written on every stop, including a block.
- On a block, the work order `state` is `blocked`.

## Steps

1. Read the pointer file and the touched paths from the task scope.
2. For each touched path, match owner globs by the static-prefix rule in [docs/routing.md](../../docs/routing.md). The most specific static prefix wins. The requester team breaks a tie only between equally specific matches.
3. When a touched path matches no owner, assign `default_team` if the pointer has one.
4. When a touched path matches no owner and the pointer has no `default_team`, stop blocked. Do the same when equally specific owners tie and the requester team is missing or is not one of those owners. Do not guess an owner.
5. When one team owns every touched path, load that team's resolved skills. Resolve each skill id with the lookup order in [docs/skill-format.md](../../docs/skill-format.md#lookup-order).
6. When more than one team owns touched paths, load each team's resolved skills for that team's own paths. For each hard gate, keep the strictest setting among the teams that apply. A gate that any applying team requires is required. Gate ids are the ones listed in [docs/skill-format.md](../../docs/skill-format.md).
7. Write `routing.json` with the paths, the teams whose skills were loaded, the pointer `pack_version`, and the reason.

Steps are outcomes. They do not name a tool or a command. No step asks a person to act inline.

## Stop conditions

- Stop after `routing.json` is written and the owning teams' skills are loaded.
- Stop blocked when any touched path has no owner and the pointer has no `default_team`.
- Stop blocked when a tie between equally specific owners cannot be broken by the requester team.
- Do not copy skill folders. Do not merge. Do not mark a change request ready. Do not push to the default branch.

## On a block

- Set the work order `state` to `blocked`.
- Write `routing.json` with `teams` empty, the pointer `pack_version`, and a reason that names the path. On a tie, the reason also names the tied teams.
- Write a draft PR comment that names the path. On a tie, the comment names the tied teams.
- Do not ask a person to act inline. Do not guess an owner.
