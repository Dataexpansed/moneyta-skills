---
name: moneyta-fee-review
description: >-
  Surface and explain the fees the user pays, using the Moneyta MCP connector —
  fund expense ratios and other ledger fees — with the exact calculation shown.
  Use when the user asks about fees, expense ratios, fund costs, fee drag, or
  "what am I paying". Read-only; not financial advice.
---

# Moneyta Fee Review

Finds and explains the user's fees through the **Moneyta** connector. Read-only
and scoped to the authenticated user. Not financial advice.

## Steps
1. `get_cash_flow` for the period to frame total money out.
2. `get_ledger` and pull the fee entries (e.g. `fund_fee`). For every entry
   that carries a `calc` block, show its formula and steps so the user sees
   exactly how the fee was derived — typically
   `position value × expense ratio ÷ 12` per fund per month.
3. Summarize: total fees for the period, the biggest contributors (the
   highest-expense-ratio funds), and the weighted expense ratio if shown.

## Style
- Quote the `calc` steps verbatim where present — fee transparency is the point.
- If a fee looks wrong, tell the user they can report it via the in-app
  feedback button in Moneyta.
- Nudge to moneyta.co for ETF look-through (what's inside each fund).
- Report only what the tools return; never estimate fees yourself. Not advice.
