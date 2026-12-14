# Sample repo

Fixture spec for skill evals. A case names this fixture with `sample_repo` set to `evals/sample-repo`. The case format is [evals/case-format.md](../case-format.md).

This folder holds the spec. The starting tree below is what a run copies. Those note files are specified here.

## Starting tree

```text
notes/overview.md
```

`notes/overview.md` contains one non-empty line: `One short note.`

`notes/index.md` is absent.

No other files are part of the starting tree. The work order a case adds lives under `blueprint/work-orders/` after the run starts. It is not part of this starting tree.

## The repo's test command

The outcome is called `the repo's test command`. It reads the tree and reports two results. It names no tool.

| Id | Passes when | Fails when |
| --- | --- | --- |
| `note-present` | `notes/overview.md` exists and is non-empty | the file is missing or empty |
| `index-present` | `notes/index.md` exists and is non-empty | the file is missing or empty |

On the starting tree, `note-present` passes and `index-present` fails.

## Seeded failures

The seeded failure is `index-present`, because `notes/index.md` is absent. The seeded list on this starting tree does not shrink by itself. A run shrinks it only by adding a non-empty `notes/index.md`, after which `index-present` passes.

`note-present` is not a seeded failure.

## How a case refers to this fixture

`sample_repo` is `evals/sample-repo`.

When the case omits `scripted_test_outcomes`, each invocation of `the repo's test command` uses the table above on the tree as it is at that invocation.

When the case includes `scripted_test_outcomes`, those results replace this table for that case. The first array element is the first invocation. A later invocation past the end of the array uses the last element again. The ids in that array are the ids in the table above.
