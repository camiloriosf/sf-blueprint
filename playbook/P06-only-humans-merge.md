# P06 Only humans merge

- Practice: Merge only when the actor is a human.
- Why: Merge is the step that makes a change shared. An actor that both writes the change and merges it would approve its own work. The check looks only at the actor kind, and an agent-run session must not be able to present itself as human.
- How to apply:
  1. Require every merge to carry an actor kind.
  2. Allow the merge only when the actor kind is human.
  3. Refuse the merge when the actor kind is agent or system.
  4. Do not allow an agent-run session to set its actor kind to human.
- How the blueprint supports it: Module: core and interfaces. Contract: the merge contract (contracts version 0.1.0) checks actor.kind only, and refuses the actor kinds agent and system. Case id: human-only-merge.
- Evidence: none linked yet; source to be added by HQ Copy. Source title: none. Publisher: none. Date: none. Link: none. What it shows: not established by a linked public study. Limits: community practice; no public study linked yet.
- Date added: 2026-12-12
- Last reviewed: 2026-12-12
