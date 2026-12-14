# Prompts

Prompts a team gives to an agent to install and tailor the skill pack, and the paragraph that agent copies into the installed repository.

The install prompt is [install.md](install.md). The questions it asks are in [interview.md](interview.md). The paragraph it adds at the end is in [agent-instructions-snippet.md](agent-instructions-snippet.md). The update prompt is [update.md](update.md).

[master-build.md](master-build.md) is superseded by [install.md](install.md). It awaits removal by the maintainer.

## How a human starts

Give the agent [install.md](install.md) and the skill pack, and point it at the repository to install into. The agent reads `prompts/`, `skills/`, `schemas/`, `evals/`, and `docs/`. It works on a new branch and opens a draft change request.

You answer the interview when you are present. When you are not, the interview uses the defaults in [interview.md](interview.md) or ends blocked. You review the draft and merge it yourself.

## What it will ask

The interview asks at most the thirteen questions listed in [interview.md](interview.md). It skips a question the repository already answers. It stores `options` after one explicit confirmation when a person supplied or changed an answer. When no person answered and nothing is blocked, it stores the defaults without waiting.

## How to resume

Run [install.md](install.md) again. The agent reads `blueprint/manifest.json` and continues at the first unfinished step named there. It asks interview questions only for answers that are missing.

Three short walks (fresh org repo, add a team, adopt an existing review step) are at the end of [install.md](install.md). Each one ends at a defined next step.

## What it never does

- It does not merge.
- It does not mark a change request ready.
- It does not push to the default branch.
- It does not delete existing files.
- It does not print or store secrets.
- It does not ask a person outside the interview.
- It does not add a manifest field the schema does not define.

## Prompt files

| File | What it is |
| --- | --- |
| [install.md](install.md) | The install-and-tailor prompt. Guardrails first, then the install phases, adopt mode, resume, and the three dry-run walks. |
| [interview.md](interview.md) | The setup interview. The questions and the fields they fill. |
| [agent-instructions-snippet.md](agent-instructions-snippet.md) | The paragraph the install copies into the agent instructions file. It points at `blueprint/skills/` and `blueprint/CHANGES.md`. |
| [update.md](update.md) | The update prompt. |
| [master-build.md](master-build.md) | Superseded by install.md. Awaiting removal by the maintainer. |
