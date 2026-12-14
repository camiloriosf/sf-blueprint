# Schemas

JSON Schema 2020-12 documents for contracts version 0.1.0. One contracts version covers every document. Each document carries `schema_version`. v0 documents carry `0.1.0`. The schema pattern is semver core (`major.minor.patch`, no pre-release and no build suffix) and does not pin that constant. Nothing has been released, so new schemas stay on 0.1.0.

`common.schema.json` is not a document type. Document schemas reference its definitions by relative URI.

| File | Description |
| --- | --- |
| [v0/case.schema.json](v0/case.schema.json) | One conformance case. One JSON file holds one case. Nothing in the file is code. |
| [v0/common.schema.json](v0/common.schema.json) | Shared shapes for the v0 contracts. Not a document type. |
| [v0/conformance-result.schema.json](v0/conformance-result.schema.json) | The runner's report for one suite run. |
| [v0/conformance-script.schema.json](v0/conformance-script.schema.json) | The script object passed to conformance.load_script. |
| [v0/event.schema.json](v0/event.schema.json) | One fact in a work order's log. |
| [v0/gate-result.schema.json](v0/gate-result.schema.json) | The gate decision for one task attempt. |
| [v0/manifest.schema.json](v0/manifest.schema.json) | Factory manifest: versions, options, modules, build progress, the last conformance result, and the drift baseline. |
| [v0/review.schema.json](v0/review.schema.json) | One reviewer's verdict on one task attempt. |
| [v0/runner-config.schema.json](v0/runner-config.schema.json) | Configuration for the conformance runner. |
| [v0/scope.schema.json](v0/scope.schema.json) | Paths and shared resources a task may write. |
| [v0/skill.schema.json](v0/skill.schema.json) | Metadata sidecar for one skill folder. Field rules are in [docs/skill-format.md](../docs/skill-format.md). |
| [v0/task.schema.json](v0/task.schema.json) | One unit of work inside a work order. |
| [v0/update-report.schema.json](v0/update-report.schema.json) | Report of one blueprint update on a factory branch. |
| [v0/work-order.schema.json](v0/work-order.schema.json) | A unit of factory work. |

Examples that match a schema live in [examples/valid/](examples/valid/). Examples that fail live in [examples/invalid/](examples/invalid/). Each invalid example has a sibling `.reason.txt` that names the single rule it breaks.
