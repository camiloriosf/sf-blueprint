# Skills

Index of the skill pack. One row per skill. A skill is a folder `skills/<skill_id>/` with `SKILL.md` and `skill.json`. The format, the metadata fields and the layering rules are in [docs/skill-format.md](../docs/skill-format.md).

There is no dashboard skill, and a later static page skill is planned for viewing state.

Copy [skills/_template/](_template/) when adding a skill. The template is not a row in this index. A later change flips a row from `planned` to `available` when that skill's folder lands.

| id | required or optional | intent | status |
| --- | --- | --- | --- |
| `router` | required | Choose which skill handles a piece of work. | available |
| `spec-writing` | required | Write the spec and its acceptance checks before implementation. | available |
| `spec-gate` | required | Gate work on the spec and keep known failures from growing. | available |
| `work-orders` | required | Keep work-order state in repo files on the work branch. | available |
| `scheduling` | required | Order work so overlapping scopes run one after another. | available |
| `review-lane` | required | Record reviews and require every reviewer to pass. | available |
| `fix-loop` | required | Retry a failed task within the attempt cap. | available |
| `evidence-readiness-audit` | required | Check whether an agent can produce real evidence alone, report each evidence type, and propose the fixes as one draft PR. | available |
| `evidence-capture` | required | Record the strongest evidence a change allows and fill the evidence block on the draft PR. | available |
| `update` | required | Find drift, preserve a customization including a team override, and pin the resolved skill set into the code repo on a draft PR. | available |
| `planner` | optional | Propose a task plan for a work order. | available |
| `telemetry` | optional | Record usage for each call or step and total it into the run report. | available |
| `ablation-replay` | optional | Replay past merged work orders with guidance skills removed and recommend keep, trim, or remove for each skill and model. | available |
| `ui-static-page` | optional | Write a static page that opens from disk, with no network requests and no external assets. | planned |
