# P04 Require every reviewer to pass, with at least one reviewer on a different model

- Practice: Require every reviewer to pass, with at least one reviewer on a different model.
- Why: One passing review can share the same blind spot as the implementation. A reviewer on a different model is a different reader of the same change. The review is accepted only when every reviewer has passed.
- How to apply:
  1. Send the change to every required reviewer.
  2. Include at least one reviewer that uses a different model from the others.
  3. Treat a missing review as a failure.
  4. Accept the review only when every reviewer has passed.
- How the blueprint supports it: Module: review lane. Contract: the review-lane contract (contracts version 0.1.0) accepts a review only when every reviewer passes, including at least one reviewer on a different model. Case id: all-must-pass-review.
- Evidence: none linked yet; source to be added by HQ Copy. Source title: none. Publisher: none. Date: none. Link: none. What it shows: not established by a linked public study. Limits: community practice; no public study linked yet.
- Date added: 2026-12-12
- Last reviewed: 2026-12-12
