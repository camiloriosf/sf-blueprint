# P08 Record cost per call and enforce budgets

- Practice: Record the cost of each call and enforce the budget.
- Why: Cost that is not recorded cannot be compared across runs. A budget that only warns still spends past the limit. Recording every call, and refusing a call that would pass the budget, makes the limit hold.
- How to apply:
  1. Set a budget on the run before the first call.
  2. Record the cost of each call against that budget.
  3. Refuse a call that would exceed the remaining budget.
  4. Keep the cost record with the run.
- How the blueprint supports it: Module: telemetry. Contract: the telemetry contract (contracts version 0.1.0) records cost per call and refuses a call that would exceed the run budget. Case id: none.
- Evidence: none linked yet; source to be added by HQ Copy. Source title: none. Publisher: none. Date: none. Link: none. What it shows: not established by a linked public study. Limits: community practice; no public study linked yet.
- Date added: 2026-12-12
- Last reviewed: 2026-12-12
