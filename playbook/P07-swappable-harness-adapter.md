# P07 Treat the harness as a swappable adapter and measure it

- Practice: Treat the harness as a swappable adapter and measure it.
- Why: The same model can cost more, and succeed less, under a different harness. A harness that is hard-wired cannot be separated from the model it calls. A stable port plus a measurement turns a swap into a comparison.
- How to apply:
  1. Call the harness only through its port.
  2. Keep that port stable when the adapter behind it is replaced.
  3. Measure cost and success for the same work under each adapter.
  4. Keep the previous adapter replaceable after a swap.
- How the blueprint supports it: Module: core and interfaces (ports). Contract: the harness port (contracts version 0.1.0) is the only path from the factory to the harness, so the adapter can be swapped without changing callers. Case id: none.
- Evidence: Source title: "HarnessTax: How Much Does the Harness Matter for Coding Agents?". Publisher: arXiv. Date: listed December 2026 (month from the identifier 2612.05657). Link: https://arxiv.org/abs/2612.05657. What it shows: how the harness changes cost and success rate for a fixed model. Limits: the date is a listing month taken from the identifier; product names evaluated in the study are not repeated here; the citation is limited to that cost-and-success result.
- Date added: 2026-12-12
- Last reviewed: 2026-12-12
