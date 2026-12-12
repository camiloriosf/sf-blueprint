# P03 Give parallel tasks disjoint scopes

- Practice: Give parallel tasks disjoint scopes.
- Why: Two tasks that change the same area can each look correct alone and still fail once their results are combined. A disjoint scope states ownership before the tasks start. An empty or invalid scope is a rejected request, not a schedule the runner may invent.
- How to apply:
  1. State the scope of each task before scheduling it.
  2. Reject a task whose scope is empty or invalid.
  3. When two scopes in one work order overlap, run those tasks one after the other.
  4. Leave tasks whose scopes do not overlap free to run at the same time.
- How the blueprint supports it: Module: scheduler. Contract: the scheduler contract (contracts version 0.1.0) runs overlapping scopes in one work order one after another, and rejects an empty or invalid scope as invalid input. Case id: disjoint-scopes.
- Evidence: Source title: "Verifying Coordination in Parallel Coding Agents: NP-Bench and a Scheduling Planner". Publisher: arXiv. Date: listed October 2026 (month from the identifier 2610.07261). Link: https://arxiv.org/abs/2610.07261. What it shows: individually passing agents can still fail as a team when merged. Limits: the date is a listing month taken from the identifier, and the citation is limited to that merged-team result. Source title: "Decentralized Multi-Agent Coordination and Communication in Shared Codebases". Publisher: arXiv. Date: listed November 2026 (month from the identifier 2611.00314). Link: https://arxiv.org/abs/2611.00314. What it shows: it introduces ParallACT, a benchmark of orchestrator-free multi-agent coding tasks with complementary and contradictory pairs. Limits: the date is a listing month taken from the identifier, and the citation is limited to that benchmark description.
- Date added: 2026-12-12
- Last reviewed: 2026-12-12
