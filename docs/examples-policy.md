# Examples policy

Vendor-specific setups live only in the optional `examples/` folder at the repository root. The folder is outside the core, the skills, and the evals.

The core is every path that does not start with `examples/`. Fixtures under `schemas/examples/` are core. They show contract shape. They are not vendor setups.

The folder is not required. A run that never reads it is complete. No file in the core, the skills, or the evals links to `examples/` as an input the run must have.

## What an example may show

An example may show one vendor's setup. A typical subject is how an agent runtime finds `blueprint/skills/`. Vendor discovery paths belong only in this folder.

Each example states two facts:

- The date it was checked, as an RFC 3339 date.
- The pack version it was checked against. That value is `pack_version`, semver core (`major.minor.patch`). It is the same pin as on the pointer and on the manifest. See [Routing](routing.md#pointer-file) and [Manifest and drift](manifest-and-drift.md).

One example shows one vendor. It is not a second copy of the skill pack.

## What an example is not

The evals do not run `examples/`. A case does not name this folder. Grading reads the files the case format lists, and this folder is not one of them.

Nothing in the core depends on an example being present or current. Skills do not read the folder. The contribution rule is in [CONTRIBUTING.md](../CONTRIBUTING.md). The check is in [Neutrality check](neutrality-check.md).

## Stale examples

When an example no longer matches the pack it names, mark that example stale. Do not change the core, the skills, or the evals so that the example becomes current.

The mark is a line in the example:

```text
Status: stale
```

Leave the check date and the `pack_version` the example was checked against. Bringing the example up to date, or leaving the stale mark in place, happens under `examples/`.

## Current contents

No examples exist yet. The only file in the folder is `examples/README.md`.
