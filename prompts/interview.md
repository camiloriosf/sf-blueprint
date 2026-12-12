# Setup interview

Questions the build asks before it writes a factory. The answers are stored on the manifest `options` object defined in [schemas/v0/manifest.schema.json](../schemas/v0/manifest.schema.json) and described in [Manifest and drift, section 2.2](../docs/manifest-and-drift.md#22-options). Contracts version `0.1.0`.

`options` has a fixed shape. Every property inside it is optional, so a partial set of answers still validates. An empty object is valid. String values are opaque team labels. The schema does not interpret them.

Ask the twelve questions below, in order, under the rules in the next section. Then summarize and wait for one explicit confirmation.

## Stated, not asked

The factory always builds both bindings in [the interface contract](../conformance/interface.md): the CLI binding and the HTTP binding. Say that once, before the questions. There is no question for it, and there is no manifest field that turns either binding off.

## Rules

1. Ask at most these twelve questions (I1 through I12). Do not add a question.
2. Skip a question when the repository already answers it. Say what was detected: the value, and where it was read. Keep that value in the summary. A skipped question is not replaced by a new one. If the detected value is not an allowed answer for that field, ask the question.
3. State that both the CLI binding and the HTTP binding are always built. Do not ask which bindings to build.
4. After the asked questions and the detected answers, summarize every field and its value. Store `options` only after one explicit confirmation of that whole summary. If the person changes an answer, update the summary and ask for confirmation again.

## Questions

Each question is one block. The manifest field is the exact path on the manifest.

### I1

| | |
| --- | --- |
| Id | I1 |
| Question | Which harness should the factory drive? |
| Why it matters | The harness is the adapter target behind the harness port. Practice [P07](../playbook/P07-swappable-harness-adapter.md) keeps that port stable so the adapter can be swapped. The label is stored and is not interpreted. |
| Allowed answers | One non-empty string. Any opaque team label. |
| Default | No preset label. |
| Manifest field | `options.harness` |

### I2

| | |
| --- | --- |
| Id | I2 |
| Question | Which model labels should the builder and the reviewers use? |
| Why it matters | The labels are opaque and are not interpreted. [P04](../playbook/P04-every-reviewer-must-pass.md) asks for at least one reviewer on a different model from the others. The review lane reads `model_ref` on each work-order reviewer and does not reject a missing label. This question records the team's labels. The reviewer count is I10 (`options.policies.reviewers`), which is an integer. This question does not set that count. |
| Allowed answers | `options.models.builder`: one non-empty string, or omit it. `options.models.reviewers`: a list of non-empty strings, or omit it. Labels may match. When the list has two or more entries, encourage at least one label to differ from the others. Encourage at least one reviewer label to differ from the builder label. The schema does not require the list length to equal `options.policies.reviewers`. Ask for one reviewer label per seat in that count (the I10 default is two seats). |
| Default | No preset labels. With the I10 default of two reviewers, ask for two reviewer labels. |
| Manifest field | `options.models.builder`, `options.models.reviewers` |

### I3

| | |
| --- | --- |
| Id | I3 |
| Question | What is the implementation language, including the conventions the team wants recorded with it? |
| Why it matters | The factory is built in the language the team names here. The runner-language default in I4 is this answer. The schema has a single string for this answer. Conventions ride in that same string. There is no separate conventions field. |
| Allowed answers | One non-empty string. Any opaque team label. The team may include its conventions in the same string. |
| Default | No preset label. |
| Manifest field | `options.implementation_language` |

### I4

| | |
| --- | --- |
| Id | I4 |
| Question | Which language should the conformance runner use? |
| Why it matters | The blueprint ships no runner. The team writes the runner. [Runner specification, section 10](../conformance/runner-spec.md#10-choosing-the-runner-language) names no language and records no default language. This interview offers the I3 answer as the default (Q310). The team may pick another label. |
| Allowed answers | One non-empty string. Any opaque team label. This question names no language. Show the five criteria below, from section 10. A language that misses any item is not a fit. Accept the label when the team confirms the language meets all five. |
| Default | The answer recorded for `options.implementation_language` (I3). If I3 was skipped, the detected I3 value. The team may replace it. |
| Manifest field | `options.runner_language` |

Selection criteria (section 10). The runner language meets all five:

- It can spawn a process and attach to that process's standard input, standard output, and standard error, and it can read the process exit code.
- It has an HTTP client that can send `POST` with a JSON body and read the status and the body.
- It has a JSON Schema 2020-12 validator, used at least to validate `runner-config.json`.
- It runs on every developer operating system the team uses, and in the team's continuous integration.
- The team can maintain it.

### I5

| | |
| --- | --- |
| Id | I5 |
| Question | Which repository host should the factory use? |
| Why it matters | The label tells the build where review and merge traffic goes. It is an opaque string. The schema does not treat any particular word as a special value. |
| Allowed answers | One non-empty string. A host label, or `local only` when the factory does not use a repository host. |
| Default | No preset label. `local only` is allowed. |
| Manifest field | `options.repo_host` |

### I6

| | |
| --- | --- |
| Id | I6 |
| Question | Which tracker should the factory use? |
| Why it matters | Work orders can name a tracker as their source. The label is opaque. The schema does not treat any particular word as a special value. |
| Allowed answers | One non-empty string. A tracker label, or `none`. |
| Default | No preset label. `none` is allowed. |
| Manifest field | `options.tracker` |

### I7

| | |
| --- | --- |
| Id | I7 |
| Question | Which continuous integration should the factory use? |
| Why it matters | The runner-language criteria in I4 include running in the team's continuous integration. This label records that choice. It is opaque. The schema does not treat any particular word as a special value. |
| Allowed answers | One non-empty string. A continuous-integration label, or `local only`. |
| Default | No preset label. `local only` is allowed. |
| Manifest field | `options.ci` |

### I8

| | |
| --- | --- |
| Id | I8 |
| Question | Where should factory state be stored? |
| Why it matters | The scheduler and the other modules read and update factory documents through the storage port. This label records where that state lives. It is opaque. |
| Allowed answers | One non-empty string. Any opaque team label. |
| Default | `local files` |
| Manifest field | `options.storage` |

### I9

| | |
| --- | --- |
| Id | I9 |
| Question | Which modules should this factory include? |
| Why it matters | The module map is in [modules/README.md](../modules/README.md). The four required modules are always part of a factory (Q308). The three optional modules are included only when the team chooses them. A case whose unmet modules are all optional is skipped and listed. This question fills `options.modules` only. The top-level `modules` array (name, origin, build progress, and the rest) is written by the build, not by this question. |
| Allowed answers | Required, always included, not a choice: `core-and-interfaces`, `scheduler`, `spec-gate`, `review-lane`. Optional, each included or left out: `planner`, `telemetry`, `dashboard`. Store each id once. Order: the four required ids first, in the module-map order, then the chosen optional ids in the module-map order. No other id is an allowed answer. |
| Default | The four required ids only. Every optional module is left out until the team adds it. |
| Manifest field | `options.modules` |

### I10

| | |
| --- | --- |
| Id | I10 |
| Question | What limits should the factory record for parallel work, reviewers, review mode, and attempts? |
| Why it matters | The scheduler runs at most `policies.max_parallel` tasks at the same time on a work order, and it does not start an attempt past the task's `max_attempts`. The only v0 review mode is `all_must_pass`: every configured reviewer must pass. On the manifest, `options.policies.reviewers` is that count. It is an integer. Reviewer labels are I2. Work-order reviewer records live on the work order, not in this field. |
| Allowed answers | `options.policies.max_parallel`: integer, minimum 1. `options.policies.reviewers`: integer, minimum 1. `options.policies.review_mode`: `all_must_pass` only. State the mode; do not offer another mode. `options.policies.max_attempts`: integer, minimum 1. |
| Default | `options.policies.max_parallel` 2. `options.policies.reviewers` 2. `options.policies.review_mode` `all_must_pass`. `options.policies.max_attempts` 3. |
| Manifest field | `options.policies.max_parallel`, `options.policies.reviewers`, `options.policies.review_mode`, `options.policies.max_attempts` |

### I11

| | |
| --- | --- |
| Id | I11 |
| Question | What budget ceilings should apply per work order, for cost, tokens, and wall time? |
| Why it matters | Ceilings are optional. An absent `options.policies.budget`, or an empty object, adds no ceiling. The scheduler treats that as no stop for budget. When a ceiling is set, the scheduler stops starting new tasks at that ceiling and appends `budget.exceeded`. The manifest has no separate warn-only switch. The interview default "none, warn only" means store no ceiling. |
| Allowed answers | No ceiling: omit `options.policies.budget`, or set it to `{}`. Or any subset of these properties: `max_cost` (a money object: `amount` as a number, and `currency` as a three-letter code), `max_tokens` (integer, minimum 0), `max_wall_minutes` (integer, minimum 0). |
| Default | None, warn only. Store no ceiling (`options.policies.budget` omitted, or `{}`). |
| Manifest field | `options.policies.budget`, `options.policies.budget.max_cost`, `options.policies.budget.max_tokens`, `options.policies.budget.max_wall_minutes` |

### I12

| | |
| --- | --- |
| Id | I12 |
| Question | Where should the factory live in the repository, and which file should receive the agent instructions? |
| Why it matters | The build writes `blueprint/manifest.json`, `blueprint/CHANGES.md`, and `blueprint/reports/` under the factory root. It adds the paragraph in [prompts/agent-instructions-snippet.md](agent-instructions-snippet.md) to the agent instructions file. That file's path is relative to the factory root. Both values are opaque strings. |
| Allowed answers | `options.paths.factory_root`: one non-empty string. `options.paths.agent_instructions_file`: one non-empty string, a path relative to the factory root. |
| Default | `options.paths.factory_root`: `factory/` (a `factory/` folder). No preset name for `options.paths.agent_instructions_file`. |
| Manifest field | `options.paths.factory_root`, `options.paths.agent_instructions_file` |

## Summary and confirmation

After I1 through I12, show one summary. Use a detected value where a question was skipped, and say that it was detected. Use the default where the team accepted the default. Include every path below, even when the value is omitted.

| Manifest field | Value |
| --- | --- |
| `options.harness` | |
| `options.models.builder` | |
| `options.models.reviewers` | |
| `options.implementation_language` | |
| `options.runner_language` | |
| `options.repo_host` | |
| `options.tracker` | |
| `options.ci` | |
| `options.storage` | |
| `options.modules` | |
| `options.policies.max_parallel` | |
| `options.policies.reviewers` | |
| `options.policies.review_mode` | |
| `options.policies.max_attempts` | |
| `options.policies.budget` | |
| `options.paths.factory_root` | |
| `options.paths.agent_instructions_file` | |

Ask for one explicit confirmation of the whole summary. On confirmation, store those values as `options`. Do not store them before that confirmation. A change updates the summary and needs a new confirmation.

The shape the stored object follows, with the defaults filled and the free-text answers still open:

```json
{
  "harness": "<team label>",
  "models": {
    "builder": "<team label>",
    "reviewers": ["<team label>", "<different team label>"]
  },
  "implementation_language": "<team label>",
  "runner_language": "<I3 answer, unless the team picks another>",
  "repo_host": "<team label, or local only>",
  "tracker": "<team label, or none>",
  "ci": "<team label, or local only>",
  "storage": "local files",
  "modules": [
    "core-and-interfaces",
    "scheduler",
    "spec-gate",
    "review-lane"
  ],
  "policies": {
    "max_parallel": 2,
    "reviewers": 2,
    "review_mode": "all_must_pass",
    "max_attempts": 3,
    "budget": {}
  },
  "paths": {
    "factory_root": "factory/",
    "agent_instructions_file": "<path relative to the factory root>"
  }
}
```
