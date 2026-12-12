# P10 Log every post-build change and update with drift detection

- Practice: Log every post-build change, and update with drift detection.
- Why: A factory drifts as soon as a team edits a module after the build. An update that ignores those edits can overwrite them. A change log plus a drift check shows which modules still match and which must be left as they are.
- How to apply:
  1. Append each post-build change to the changes log.
  2. Before an update, compare the module as it is with the manifest's record of that module.
  3. Update a customized module only when the update applies cleanly and that module's cases pass afterwards.
  4. Otherwise put that module back as it was, and list it as a module that could not be updated.
- How the blueprint supports it: Module: manifest and update prompt. Contract: the manifest and drift contract (contracts version 0.1.0) classifies drift per module from per-file SHA-256 hashes, and the update is kept only when it applies cleanly and the module's cases pass. Case id: none.
- Evidence: none linked yet; source to be added by HQ Copy. Source title: none. Publisher: none. Date: none. Link: none. What it shows: not established by a linked public study. Limits: community practice; no public study linked yet.
- Date added: 2026-12-12
- Last reviewed: 2026-12-12
