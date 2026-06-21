---
name: moneyta-wealth-review
description: >-
  Run a structured personal-finance review using the Moneyta MCP connector:
  net worth, portfolio health, allocation drift, fund fees, cash flow, and a
  year-end income/expense summary — each explained in plain English with the
  calculation shown. Use when the user asks Moneyta to review their finances,
  "how am I doing", their net worth, portfolio health, fees, drift, or a
  year-end / tax summary. Read-only; not financial advice.
---

# Moneyta Wealth Review

Guides a complete, plain-English review of the user's finances through the
**Moneyta** MCP connector. Every Moneyta tool is read-only and scoped to the
authenticated user. Nothing here is investment or tax advice.

## Before you start
- The **Moneyta** connector must be installed and signed in.
- The user needs a Moneyta account with data (portfolios and/or assets).
- Call `get_account` first. If it shows no active plan, tell the user the
  connector needs an active Moneyta subscription and point them to
  https://moneyta.co — don't keep retrying tools.

## Run the review
Call these in order; each renders an inline card where the host supports it.
1. **Net worth** — `get_net_worth`. The PIN-encrypted Vault is excluded, so
   remind the user to open Moneyta for the complete figure.
2. **Portfolio health** — `get_portfolio_summary` to find the main portfolio,
   then `get_latest_analysis` for it (free, cached). Prefer this over
   `run_analysis`, which recomputes and spends a credit — confirm first.
3. **Allocation drift** — `get_drift` (needs a target allocation set in
   Moneyta; if none, tell the user how to set one).
4. **Fees & activity** — `get_cash_flow` and `get_ledger`. When a ledger entry
   carries a `calc` block, show its formula and steps so the user sees exactly
   how a fee/number was derived.
5. **Year-end** — `get_annual_report` for the income/expense and tax-bucket
   summary.

## Style
- Let the inline cards carry the detail; keep your own text to a one-line
  takeaway per card plus an **"Open in Moneyta"** nudge.
- moneyta.co has the interactive correlation matrix, ETF look-through, charts,
  drift visualizations, and the encrypted Vault — none of which the connector
  exposes. Send the user there for anything visual or detailed.
- Never present results as investment advice. Only report what the tools
  return — never invent numbers.
- Confirm before calling metered tools (`run_analysis`, `evaluate_idea`,
  `explain_observation`).

## What it can't do
Read-mostly: it cannot edit holdings, add real estate/vehicles/valuables, open
the Vault, place trades, or change settings. For any of that, send the user to
moneyta.co and invite them to use the in-app feedback button.
