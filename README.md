# Factory Blueprint

Factory Blueprint (`sf-blueprint`) is a public, vendor-neutral skill pack plus evals. Agents follow plain skill files locally or headless. Hard gates are platform settings: documented, never built. Agents open draft PRs and a human merges.

Status: v0 in progress, nothing released yet.

| Folder | Purpose |
| --- | --- |
| prompts/ | Prompts used to build a factory, run the interview, update a factory and instruct an agent. |
| modules/ | Guides for the factory modules. |
| schemas/ | Contract schemas. |
| conformance/ | Interface, runner specification, case format and cases. |
| playbook/ | Practice index and practice files. |
| docs/ | Contracts, manifest and drift, and architecture. |
| skills/ | The skill pack. One folder per skill. |
| evals/ | Skill evals. Added by a later change. Until then, conformance/ holds the case material. |

License: Apache-2.0 ([LICENSE](LICENSE)).

How to propose a change: [CONTRIBUTING.md](CONTRIBUTING.md). Versions, contract changes and migration notes: [CHANGELOG.md](CHANGELOG.md). Run modes, triggers, and platform gates: [docs/run-modes.md](docs/run-modes.md).
