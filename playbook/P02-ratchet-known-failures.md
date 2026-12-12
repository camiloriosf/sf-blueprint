# P02 Ratchet known failures: allowed failures can only shrink

- Practice: Ratchet known failures so the list of allowed failures can only shrink.
- Why: An allowed failure lets work continue while a known gap remains. If that failure later passes and stays on the list, a new break can hide inside the old allowance. Retiring it at the moment it passes makes the next break a new failure.
- How to apply:
  1. Record each allowed failure on the work order before the gate runs.
  2. When a known failure passes, remove it from that list in the same run.
  3. Record that the known failure was retired.
  4. Treat a later failure of that check as a new failure, with no return of the old allowance.
- How the blueprint supports it: Module: spec gate. Contract: the known-failure contract (contracts version 0.1.0) removes a known failure from the work order when it starts passing, and records the retirement. Case id: known-failure-ratchet.
- Evidence: none linked yet; source to be added by HQ Copy. Source title: none. Publisher: none. Date: none. Link: none. What it shows: not established by a linked public study. Limits: community practice; no public study linked yet.
- Date added: 2026-12-12
- Last reviewed: 2026-12-12
