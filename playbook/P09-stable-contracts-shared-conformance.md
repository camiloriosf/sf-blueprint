# P09 Keep contracts stable and prove behaviour with shared conformance cases

- Practice: Keep contracts stable and prove behaviour with shared conformance cases.
- Why: A contract that changes shape without a version break silently breaks every module that uses it. Shared cases are the proof that two interfaces do the same thing. A case fails when the normalized results differ, even if each result matches the written expectation on its own.
- How to apply:
  1. Publish contracts under one contracts version, and record which contracts a release changes.
  2. Put team-specific fields only in an extensions object, and reject unknown fields elsewhere.
  3. Run each shared conformance case through every required interface and compare the normalized results.
  4. Treat a major contract change as a conflict unless the migration notes give a mechanical step.
- How the blueprint supports it: Module: contracts and conformance runner. Contract: contracts version 0.1.0, with one operation shared by the CLI and the HTTP API, and a parity check that fails the case when the normalized results differ. Case id: none.
- Evidence: none linked yet; source to be added by HQ Copy. Source title: none. Publisher: none. Date: none. Link: none. What it shows: not established by a linked public study. Limits: community practice; no public study linked yet.
- Date added: 2026-12-12
- Last reviewed: 2026-12-12
