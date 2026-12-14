# Conformance runner specification

How an optional CLI-only eval runner drives an agent command-line tool through eval cases and decides pass, fail, or skip. The runner is optional. It is not a factory runtime. The pack does not ship a runner. A team that wants one writes it in a language it chooses. Selection criteria are in [section 9](#9-choosing-the-runner-language).

Every case can also be run by following the case file by hand or by any agent. The runner only automates that.

The case format defines the case file and the grade. This document says how the runner uses them. It does not define case fields. The case format is [case-format.md](case-format.md).

`interface.md` is retired. It is kept only until a maintainer removes it. This runner does not follow it.

Configuration is [schemas/v0/runner-config.schema.json](../schemas/v0/runner-config.schema.json). The suite result is [schemas/v0/conformance-result.schema.json](../schemas/v0/conformance-result.schema.json).

## 1. Purpose and scope

The runner copies a sample repo into a scratch folder, writes the case's work order into the state folder, runs the configured agent command headless with the pack's skills and the per-case caps, then grades the resulting repo files against the case.

Cases run one at a time. v0 does not run cases in parallel.

The runner reads and writes repo files. It does not open a network connection. It does not publish a service. It does not merge.

## 2. Behavior

1. The runner copies the sample repo into a scratch folder, writes the case's work order into the state folder, runs the configured agent command headless with the pack's skills and the per-case caps, then grades the resulting repo files against the case. The procedure is [section 4](#4-run-steps).
2. Secrets for the agent come only from the environment. The runner never writes them.
3. The runner is optional. Every case can also be run by following the case file by hand or by any agent. The runner only automates that run.
4. The exit code is `0` when every case that ran passed, `1` on failure, and `2` on a configuration error. The table is in [section 6](#6-exit-codes).

## 3. Configuration

The runner reads `runner-config.json` from its working directory. Relative paths resolve from that directory. Absolute paths are used as written. The runner does not interpret a shell string. Argument arrays are passed as the program and its arguments.

| Field | Required | Meaning |
| --- | --- | --- |
| `agent.command` | yes | Array of one or more non-empty strings. The first string is the program. The rest are fixed arguments. The runner runs this prefix headless. |
| `sample_repo` | yes | Sample repo the runner copies. Relative to the working directory, or absolute. Forward slashes. No backslash. |
| `cases_dir` | yes | Directory of case files. Relative to the working directory, or absolute. Forward slashes. No backslash. |
| `caps.per_case` | yes | Ceilings for one case: `max_wall_minutes`, `max_tokens`, and `max_cost`. |
| `caps.run` | yes | The same three ceilings for the whole run. |
| `extensions` | no | Team fields. The shape is free. Readers ignore keys they do not know. |

`max_wall_minutes` and `max_tokens` are integers greater than or equal to 0. `max_cost` is the shared money shape: `amount` and `currency`. `currency` is a three-letter code. All three ceilings are required on `per_case` and on `run`.

A file that fails the schema, a missing `runner-config.json`, or a path the runner cannot resolve is a configuration error. The runner exits 2. It does not run cases.

Example configuration. It validates against the schema:

```json
{
  "agent": {
    "command": ["agent", "run"]
  },
  "sample_repo": "sample",
  "cases_dir": "conformance/cases",
  "caps": {
    "per_case": {
      "max_wall_minutes": 30,
      "max_tokens": 20000,
      "max_cost": {
        "amount": 2,
        "currency": "USD"
      }
    },
    "run": {
      "max_wall_minutes": 90,
      "max_tokens": 100000,
      "max_cost": {
        "amount": 10,
        "currency": "USD"
      }
    }
  }
}
```

With that prefix, the runner starts the program `agent` with the argument `run`. The working directory of that process is the scratch folder for the case.

## 4. Run steps

1. Load `runner-config.json` and validate it against the schema. Failure here exits 2.
2. Read `blueprint_version` from `blueprint/manifest.json` inside `sample_repo`. The value must be a JSON string. If the file is missing, is not a JSON object, or has no string `blueprint_version`, the runner exits 2.
3. List case files under `cases_dir` by the case format's rule. The path relative to `cases_dir` contains no `/` and ends with `.json`. Sort those paths ascending by Unicode code point. Any other name is ignored.
4. Validate each case file against the case schema. A file that is not one JSON object, that fails that schema, or that repeats an `id`, is a configuration error. The runner exits 2 and does not run cases.
5. Run the listed cases in that order, one at a time.
6. Before starting a case, if a whole-run cap is already exceeded, do not start that case or any later case. Record each of those cases as `fail` with a reason.
7. For a case the case format marks as skipped, record `skip` and the reason, and do not make a scratch copy. A skip does not fail the run. The runner does not start the agent for a skipped case.
8. For each other case, do these steps in order:
   1. Copy `sample_repo` into a new scratch folder. The sample repo is left unchanged. Each case gets its own scratch folder.
   2. Write the case's work order into `blueprint/work-orders/<work_order_id>/work-order.json` inside the scratch folder. The case format identifies that work order and its id. This document does not add a case field. The runner creates missing parent folders. It writes UTF-8 JSON and one trailing newline. It does not write secrets.
   3. Run `agent.command` headless. The process working directory is the scratch folder, so the agent follows the pack's skills in that copy. The per-case caps are in force. The runner starts the process from the command array and does not use a shell. It does not answer prompts. Standard input is empty. The runner waits for the process to exit.
   4. Grade the resulting repo files in the scratch folder against the case. The case format defines the checks.
   5. Record one result row: status, cost, and wall time.
9. Write the suite result and exit with the code in [section 6](#6-exit-codes).

If the program in `agent.command` cannot be started, the runner exits 2, writes no suite result, and does not continue.

The agent process exit code is not the case verdict. The verdict is the grade of the repo files, together with the cap check in [section 5](#5-caps-and-secrets).

## 5. Caps and secrets

Secrets for the agent come only from the environment the runner already has. The runner does not add secret values to that environment. It never writes secrets into the scratch folder, the state folder, the sample repo, or the suite result.

The runner measures wall time itself, in minutes.

- For a case, wall time starts when the agent process starts and stops when that process exits.
- For the run, wall time starts when step 1 of [section 4](#4-run-steps) begins and stops when the runner writes the suite result.

Token and money figures come from the usage the agent recorded. The runner looks for a `cost` object, in the shared cost shape, in `blueprint/work-orders/<work_order_id>/run-report.json` inside the scratch copy. The shared cost shape may include `tokens_in`, `tokens_out`, and `amount`. The runner does not invent token or money figures. It copies what that file records. Wall time does not come from that file.

Cap checks:

- Tokens are `tokens_in` plus `tokens_out`. A missing figure counts as unknown.
- Money is `cost.amount`. The runner compares `amount` only when `currency` equals the cap's `max_cost.currency`. It does not convert currencies. A different currency is a failed check.
- A case that ran with an unknown token total or an unknown money amount fails that case. The runner cannot show the cap held.
- A case fails when its wall time, token total, or money amount is greater than the matching `caps.per_case` ceiling.
- The run fails when its wall time is greater than `caps.run.max_wall_minutes`, or when the sum of recorded case token totals is greater than `caps.run.max_tokens`, or when the sum of recorded case money amounts is greater than `caps.run.max_cost.amount` for that same currency.
- A per-case failure does not by itself stop later cases. A whole-run failure stops later cases, as [section 4](#4-run-steps) describes.

A ceiling of zero allows only a zero usage of that kind.

The case passes only when the grade holds and the per-case cap checks hold. Otherwise the case fails. Skips are not cap-checked.

## 6. Exit codes

| Runner exit | When |
| --- | --- |
| 0 | Every case that ran passed. Skips may be listed. Zero cases is exit 0. |
| 1 | At least one case failed, or a whole-run cap failed, and configuration did not fail. |
| 2 | Configuration failed. This includes a configuration file the runner cannot use, a sample repo or manifest the runner cannot read, a case file that does not validate, a repeated case id, and an agent program the runner cannot start. |

When more than one row applies, the runner uses the first matching row in this order: 2 if configuration failed, else 1 if any case failed or a whole-run cap failed, else 0.

The runner does not use any other exit code. Skips do not by themselves make the exit 1.

On exit 2, the runner writes no suite result. On exit 0 or exit 1, it writes the suite result.

## 7. Result report

The result schema fixes the file. This section says what the runner records.

One suite run writes one result. `schema_version` is `0.1.0`. `blueprint_version` is the string read in [section 4](#4-run-steps). `runner.name` and `runner.version` are the runner's own labels. `started_at` and `finished_at` are RFC 3339 timestamps with a timezone offset. `wall_minutes` and `cost` are the whole-run figures from [section 5](#5-caps-and-secrets).

`cases` has one entry per case, not one entry per anything else. Each entry has:

- `id`, the case id;
- `status`, one of `pass`, `fail`, or `skip`;
- `reason` when `status` is `skip`, and when the runner records why a case failed;
- `wall_minutes` and `cost` when `status` is `pass` or `fail`. A skip omits both;
- `failed_step`, `expected`, and `actual` only when the case format names a step that failed. Omitted otherwise.

`summary.passed`, `summary.failed`, and `summary.skipped` count cases. A pass adds 1 to `passed`, a fail adds 1 to `failed`, and a skip adds 1 to `skipped`. The three counts add up to the number of case entries.

`cost` uses the shared cost shape. An empty object is allowed by that shape. On a case that ran, an empty cost still fails the cap check in [section 5](#5-caps-and-secrets), and `status` is `fail`.

Zero cases writes `cases` as an empty array, summary counts of zero, `wall_minutes` of 0, and `cost` of `{}`. The exit code is 0.

## 8. Worked example

One case. Configuration and the sample manifest are valid. The case is not a skip. No other case is in the run. The sample repo's `blueprint_version` is `0.1.0`.

The case format for this walk identifies a work order whose `id` is `wo-1`. The runner copies `sample` into a scratch folder and writes `blueprint/work-orders/wo-1/work-order.json` there. It starts `agent` with argument `run` in that folder. The process exits. The grade holds. The runner's clock for the case is 12 minutes. The run report's `cost` is 1000 tokens in, 400 tokens out, and 0.4 USD.

Per-case ceilings are 30 minutes, 20000 tokens, and 2 USD. The case is inside each ceiling. The run has the same figures and is inside the run ceilings. The suite result is:

```json
{
  "schema_version": "0.1.0",
  "blueprint_version": "0.1.0",
  "runner": {
    "name": "team-default",
    "version": "0.1.0"
  },
  "started_at": "2026-12-13T15:00:00Z",
  "finished_at": "2026-12-13T15:12:00Z",
  "wall_minutes": 12,
  "cost": {
    "tokens_in": 1000,
    "tokens_out": 400,
    "amount": {
      "amount": 0.4,
      "currency": "USD"
    }
  },
  "cases": [
    {
      "id": "sample-case",
      "status": "pass",
      "wall_minutes": 12,
      "cost": {
        "tokens_in": 1000,
        "tokens_out": 400,
        "amount": {
          "amount": 0.4,
          "currency": "USD"
        }
      }
    }
  ],
  "summary": {
    "passed": 1,
    "failed": 0,
    "skipped": 0
  }
}
```

That document validates against the result schema. The runner exit code is 0.

The same run with a grade that does not hold records `status` `fail` for `sample-case`, `summary.failed` 1, and exit code 1. A missing `runner-config.json` exits 2 and writes no suite result.

## 9. Choosing the runner language

The team chooses the language. This specification names none. It records no default language.

The language meets all four of the following:

- It can spawn a process and attach to that process's standard input, standard output, and standard error, and it can read the process exit code.
- It has a JSON Schema 2020-12 validator, used at least to validate `runner-config.json`.
- It runs on every operating system the team uses for agents, including unattended runs.
- The team can maintain it.

A language that misses any item is not a fit. The team records the choice outside this pack. The pack does not record a default language.
