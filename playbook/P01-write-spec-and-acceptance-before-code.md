# P01 Write the spec and acceptance before code; gate on it

- Practice: Write the spec and acceptance before code, and gate implementation on them.
- Why: Implementation that starts before the spec exists has no stable target. Acceptance checks written first are what a later result can be judged against. A gate makes that order a condition of starting, rather than a hope.
- How to apply:
  1. Write the spec and its acceptance checks before implementation starts.
  2. Submit the spec and the checks to the gate that blocks implementation.
  3. Start implementation only after the gate accepts them.
  4. When the goal changes, update the spec and pass the gate again before further implementation.
- How the blueprint supports it: Module: spec gate. Contract: the spec-gate contract (contracts version 0.1.0) refuses implementation until the spec and its acceptance checks are present. Case id: no case yet.
- Evidence: pending; primary source to be supplied by HQ Copy (non-blocking follow-up). Source title: none verified. Publisher: none verified. Date: none verified. Link: none. What it shows: the outline cites public reports on a large spec-driven storefront renderer rewrite with agents in late 2026, and no report is attached. Limits: no primary source verified yet.
- Date added: 2026-12-12
- Last reviewed: 2026-12-12
