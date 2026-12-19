# WonHere UK Finance

Connect **Google Antigravity** to the free, zero-auth **WonHere** remote MCP server (`https://mcp.wonhere.uk/v1/mcp`) for verified 2026/27 UK personal finance calculators and historical NS&I Premium Bonds data, complete with an interactive SEP-1865 MCP App UI (`ui://wonhere/calculator.html`).

This repository contains only the lightweight public Antigravity plugin wrapper. No account sign-in, API key, or local runtime is required.

## Included Tools (8 Read-Only)

| Tool | What it computes |
| --- | --- |
| `calculate_uk_tax` | 2026/27 and 2025/26 rUK/Scotland Income Tax, Class 1/4 NI, Student Loan, £100k PA taper, £260k Pension AA taper, Section 24 landlord credit, HICBC, savings and dividend tax. |
| `calculate_uk_redundancy` | Statutory pay (£751/wk cap), £30,000 tax-free slice, PILON vs termination excess NI/SL, s.408 employer pension sacrifice, and 3-year Annual Allowance carry-forward. |
| `simulate_uk_fire` | Pre-57 ISA/LISA bridge, SIPP (NMPA), 2026/27 State Pension, Monte Carlo simulation, 1926-2025 crash backtest, and optional Die With Zero solver. |
| `calculate_uk_mortgage_overpayment` | Payoff date, interest saved, shrinking 10%/20% annual ERC-free caps, Side-Pot remortgage sweeps, and LTV band unlocks. |
| `compare_mortgage_fee_vs_rate` | Side-by-side fixed mortgage deals (£0 fee vs £999+ product fee, upfront vs added to loan), true net cost, cashback, equivalent £0-fee rate, and exact break-even loan size. |
| `compare_overpay_vs_invest` | Mortgage overpayment vs Pure GIA, Bed & ISA (£20k/£40k), S&S ISA, and SIPP with CRRA risk-adjusted indifference hurdle. |
| `lookup_premium_bonds_stats` | Live NS&I prize fund rate, realistic median return vs Cash ISA and taxed savings by UK tax band, and optional area stats. |
| `query_premium_bonds_data` | Published NS&I £1,000+ winner stats (`area`, `compare`, `leaderboard`, `jackpots`, `draw`, and `insights` modes). |

## Included Guided Prompts (7)

- `plan-uk-fire`
- `check-100k-tax-trap`
- `model-redundancy`
- `model-mortgage-overpayment`
- `compare-mortgage-deals`
- `compare-overpay-vs-invest`
- `explore-premium-bonds`

## Interactive MCP App UI

All 8 tools attach the self-contained SEP-1865 MCP App UI (`ui://wonhere/calculator.html`) so users can adjust inputs, recalculate, send updated scenarios back to chat, or jump to full interactive charts on `wonhere.uk`.

- [FIRE & Die With Zero Planner](https://wonhere.uk/mcp-screenshots/fire-planner.png)
- [£100k Tax Trap Calculator](https://wonhere.uk/mcp-screenshots/tax-trap-100k.png)
- [Overpay Mortgage vs Invest](https://wonhere.uk/mcp-screenshots/overpay-vs-invest.png)

## Privacy & Disclaimer

- **Zero auth, zero storage:** All tools are stateless, read-only calculations executed in memory. Financial inputs are never stored, logged, or linked to an account.
- **Support:** support@wonhere.uk
- **Documentation & privacy policy:** https://wonhere.uk/mcp/
- **Disclaimer:** Outputs are unofficial, illustrative estimates based on 2026/27 UK rules and public NS&I data. They are not regulated financial, pension, or tax advice. WonHere is not affiliated with NS&I or HMRC.

## License

MIT. See [LICENSE](LICENSE).
