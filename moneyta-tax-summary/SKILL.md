---
name: moneyta-tax-summary
description: >-
  Produce a year-end income & expense summary from the Moneyta MCP connector,
  grouped by category and tax bucket (1099-DIV, 1099-B, Schedule E). Use for
  "year-end summary", "tax summary", dividend income, realized gains, or
  expense totals for a given year. Read-only; NOT tax advice.
---

# Moneyta Year-End / Tax Summary

Builds a year-end summary from the **Moneyta** connector's ledger. Read-only
and scoped to the authenticated user.

## Steps
1. `get_annual_report` — defaults to the current year; pass a `year` for a
   prior year. If the requested year is empty, say so and offer the year that
   has data.
2. Present `income_total`, `expense_total`, and `net`, then the
   `by_category` breakdown and the `by_tax_bucket` rollup.
3. Translate tax buckets in plain English:
   - `1099-DIV` → dividend income
   - `1099-B` → realized capital gains
   - `schedule-e` → rental-property income/expense

## Style
- State clearly and up front: **informational only, NOT tax advice** — tell the
  user to confirm with a qualified tax professional.
- Point the user to moneyta.co to export the full ledger for their accountant
  (the connector summarizes; the app exports).
- Report only the figures the tool returns; never compute tax owed.
