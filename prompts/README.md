# Prompts

Prompts a team gives to a coding agent, and the paragraph that agent copies into the factory.

The master prompt is [master-build.md](master-build.md). The questions it asks are in [interview.md](interview.md). The paragraph it adds at the end is in [agent-instructions-snippet.md](agent-instructions-snippet.md). The update prompt is [update.md](update.md). A later change adds that file. This README names it so that change does not edit this file.

## How a human starts

Give the agent [master-build.md](master-build.md) and the blueprint, and point it at the repository where the factory should be built. The agent reads `prompts/`, `modules/`, `schemas/`, `conformance/`, and `docs/`. It works on a new branch.

You answer the interview. You confirm the summary with an explicit yes before it writes the manifest or builds a module. You pick keep, rebuild, or skip if it finds an existing factory. You review the branch and merge it yourself when the agent asks.

## What it will ask

The interview asks at most the twelve questions I1 through I12 in [interview.md](interview.md): harness, model labels, implementation language, runner language, repository host, tracker, continuous integration, storage, modules, limits, budget ceilings, and paths. It skips a question the repository already answers. It states that both the CLI binding and the HTTP binding are always built, and it does not ask you to turn either one off. It stores `options` only after one explicit yes.

In adopt mode it also asks, once per module, whether to keep and wrap the existing part, rebuild it, or skip it. Skip is only a finished choice for an optional module. It asks again before it deletes or rewrites existing code.

## How to resume

Run [master-build.md](master-build.md) again. The agent reads `blueprint/manifest.json` under the factory root and continues at the first module whose `build_progress` is `planned`, `building`, or `built`. It does not rebuild a module that is `passing` or `skipped`. It asks interview questions only for answers that are missing. Each module is a checkpoint: after a module is `passing`, the agent may stop, and the same prompt resumes from the manifest.

Three short walks (fresh, resume after module 2, adopt with one existing review bot) are at the end of [master-build.md](master-build.md). Each one ends at a defined next step.

## What it never does

- It does not merge.
- It does not push to the default branch.
- It does not delete or rewrite existing code unless you confirmed that in the session.
- It does not print or store secrets.
- It does not turn off the CLI binding or the HTTP binding.
- It does not pick the runner language. That label is your answer in the interview, and both bindings must pass.
- It does not keep fixing a module after 5 failed attempts. It stops, records the failing case ids, and reports.
- It does not add a manifest field the schema does not define.

## Prompt files

| File | What it is |
| --- | --- |
| [master-build.md](master-build.md) | The build prompt. Guardrails, then Phases 0 to 5, adopt mode, and the three dry-run walks. |
| [interview.md](interview.md) | The setup interview. Questions I1 through I12 and the manifest fields they fill. |
| [agent-instructions-snippet.md](agent-instructions-snippet.md) | The paragraph the build copies into the factory's agent instructions file. |
| [update.md](update.md) | The update prompt. A later change adds this file. |
