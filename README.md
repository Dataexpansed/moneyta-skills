# Moneyta Skills

Agent Skills that help Claude use the **Moneyta** MCP connector well. Each
folder is one skill (`SKILL.md` with `name` + `description` frontmatter).

These skills **require the Moneyta MCP connector** to be installed and signed
in (https://moneyta.co). Every Moneyta tool is **read-only** and scoped to the
authenticated user — nothing here is investment or tax advice, and each skill
nudges the user to moneyta.co for the full interactive experience and the
PIN-encrypted Vault (which the connector never exposes).

| Skill | What it does |
|-------|--------------|
| [`moneyta-wealth-review`](moneyta-wealth-review/SKILL.md) | Full personal-finance review: net worth, portfolio health, allocation drift, fees, cash flow, and a year-end summary — each explained with the calculation shown. |
| [`moneyta-fee-review`](moneyta-fee-review/SKILL.md) | Surfaces and explains fees (fund expense ratios + ledger fees) with the exact `position value × expense ratio ÷ 12` calculation. |
| [`moneyta-tax-summary`](moneyta-tax-summary/SKILL.md) | Year-end income & expense summary grouped by category and tax bucket (1099-DIV, 1099-B, Schedule E). |
| [`moneyta-drift-check`](moneyta-drift-check/SKILL.md) | Target-vs-current allocation drift per asset class, with severity. |

Built by [DataExpansed LLC](https://moneyta.co) for the Moneyta MCP connector.

## License

Licensed under the [Apache License 2.0](LICENSE) — © 2026 DataExpansed LLC.
The license covers the skill text only. **"Moneyta" is a trademark of
DataExpansed LLC**; it does not grant rights to the Moneyta name, logo, or
service. See [NOTICE](NOTICE).
