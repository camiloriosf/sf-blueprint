# P05 Checkpoint and resume without rerunning finished work

- Practice: Checkpoint finished work, and resume without rerunning that finished work.
- Why: A long run will stop. Running finished work again spends the budget a second time and can change a result that had already passed. The checkpoint is the record of what is already done, so resume starts at the next unfinished step.
- How to apply:
  1. Write a checkpoint when a unit of work finishes.
  2. Record which steps are finished and the result each one produced.
  3. On resume, load the latest checkpoint and skip every step it marks finished.
  4. Run only the work the checkpoint does not already mark finished.
- How the blueprint supports it: Module: scheduler. Contract: the scheduler contract (contracts version 0.1.0) resumes from the last checkpoint and does not rerun finished work. Case id: resume-without-rerun.
- Evidence: none linked yet; source to be added by HQ Copy. Source title: none. Publisher: none. Date: none. Link: none. What it shows: not established by a linked public study. Limits: community practice; no public study linked yet.
- Date added: 2026-12-12
- Last reviewed: 2026-12-12
