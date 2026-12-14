# Neutrality check

The core, the skills, and the evals name no language, framework, package manager, vendor, cloud, repository host, tracker, CI product, coding-agent product, model provider, or existing product.

Vendor and product names are allowed only under `examples/` at the repository root. That folder is optional. The check exempts only that folder. A path is exempt when it starts with `examples/`.

Fixtures under `schemas/examples/` do not start with `examples/`. They stay in the search.

Open standards are not hits. These names may appear in the core: JSON, JSON Schema 2020-12, JSON Pointer, semver, RFC 3339, SHA-256, Markdown, CLI, and the license id Apache-2.0.

The policy for the folder is [Examples policy](examples-policy.md). The contribution rule is [CONTRIBUTING.md](../CONTRIBUTING.md).

## Categories

Search these categories. Do not write the terms for a category into the repository, the change request, or the result record.

- Languages
- Frameworks
- Package managers
- Vendors and clouds
- Repository hosts
- Trackers
- CI products
- Coding-agent products
- Model providers
- Existing-product terms

The words for a category stay with the reviewer who runs the search.

## Search pattern

From the repository root, search the text of every file whose relative path does not start with `examples/`.

The pattern is a recursive, case-insensitive, whole-word text search:

- Start at the repository root.
- Include every file.
- Exclude a path only when that path starts with `examples/`.
- Treat `schemas/examples/` as included. That prefix is `schemas/`, not `examples/`.
- Run one category at a time.

A hit is a match in a file that was included. No hit in a category is a pass for that category.

## How a reviewer records the result

Record the result on the change request. One row per category.

| Field | What to write |
| --- | --- |
| Date | The RFC 3339 date of the search. |
| Revision | The revision that was searched. |
| Category | The category name from the list above. |
| Result | `pass` when that category has no hit. `fail` when it has a hit. |
| Files | On a fail, the file paths only. Do not write the matched text. |

The check passes only when every category is `pass`. A fail names files and does not name the matched text.

This check is a review step. It is not an input a run must read. The folder stays optional.
