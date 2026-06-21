---
name: moneyta-drift-check
description: >-
  Check whether the user's portfolio has drifted from their saved target
  allocation, using the Moneyta MCP connector — per-asset-class target vs
  current, with severity. Use for "am I still on target", "allocation drift",
  "should I rebalance", or target-vs-actual questions. Read-only; not advice.
---

# Moneyta Allocation Drift Check

Compares the user's current allocation to their saved target via the
**Moneyta** connector. Read-only and scoped to the authenticated user.

## Steps
1. `get_portfolio_summary` to find the portfolio, then `get_drift(portfolio_id)`.
2. If `target_set` is false, tell the user to set a target allocation in
   Moneyta first (Portfolio → Targets) — drift can't be computed without one.
3. Report the overall `severity`, then the legs most off-target: for each,
   the target weight vs the current weight and its severity. The "tick" marks
   the target; the bar shows current.

## Style
- Describe the drift; do **not** tell the user to buy/sell specific amounts —
  that's investment advice, which this is not.
- Send the user to moneyta.co to actually rebalance and to see the full drift
  visualization.
- Report only what the tool returns.
