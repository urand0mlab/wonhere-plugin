# WonHere UK Finance

Connect **Google Antigravity** to the free, zero-auth **WonHere** remote MCP server (`https://mcp.wonhere.uk/v1/mcp`) for verified 2026/27 UK personal finance calculators and historical NS&I Premium Bonds data, complete with an interactive SEP-1865 MCP App UI (`ui://wonhere/calculator.html`).

This repository contains only the lightweight public Antigravity plugin wrapper. No account sign-in, API key, or local runtime is required.

## Included Tools (10 Read-Only)

| Tool | What it computes |
| --- | --- |
| `calculate_uk_tax` | Calculate 2026/27 or 2025/26 UK take-home pay, Income Tax, National Insurance (Class 1 & Class 4), Student Loans, the £100k Personal Allowance taper (60% rUK / 67.5% Scotland), £260k Pension Annual Allowance taper, Section 24 landlord credit, Child Benefit HICBC, savings tax (including April 2027 +4pp rates), and dividends. |
| `calculate_uk_redundancy` | Split UK redundancy packages between the £30,000 ITEPA s.403 tax-free termination slice, taxable excess (0% Employee NI), PILON, and holiday pay. Calculates statutory minimum redundancy pay (£751/wk 2026/27 cap), s.408 employer pension sacrifice to escape the £100k trap, and 3-year Pension Annual Allowance carry-forward. |
| `simulate_uk_fire` | Simulate UK early retirement across S&S ISA, LISA (penalty-free at 60), SIPP (NMPA 55/57/58), GIA, Cash, DB pensions, dated windfalls, and 2026/27 New State Pension (£241.30/wk). Tests the pre-57 ISA bridge, 1926-2025 historical crash cohorts, Monte Carlo survival (up to 250 runs on MCP; 1,000 in browser), and optional Die With Zero spending solver. |
| `calculate_uk_mortgage_overpayment` | Model UK mortgage overpayments with shrinking 10%/20% annual ERC-free allowances, Nationwide-style flat original-balance caps, partial calendar years, Side-Pot remortgage sweeps, LTV milestones, and tax-adjusted overpay vs Cash ISA/savings comparison. |
| `compare_mortgage_fee_vs_rate` | Compare two UK fixed mortgage deals side-by-side (for example £0 fee vs £999+ arrangement fee, paid upfront vs added to the loan) with true net cost over the fix, ending balance, cashback, optional opportunity cost on upfront cash, equivalent £0-fee rate, and exact break-even loan size. |
| `compare_overpay_vs_invest` | Compare overpaying a UK mortgage against investing across Pure GIA (with 2026/27 10.75%/35.75%/39.35% dividend tax and 18%/24% CGT), GIA + Bed & ISA (£20k individual / £40k couple), ISA-only, and SIPP with 3-year pension carry-forward, deterministic break-even return, and CRRA risk-adjusted indifference mortgage rate. |
| `calculate_uk_gilt_yield` | Calculate UK Treasury gilt Gross Redemption Yield, after-tax net yield (0% CGT pull-to-par under TCGA 1992 s.115), Accrued Income Scheme relief (>£5,000 nominal), and equivalent taxed savings AER under both 2026/27 (20%/40%/45%) and April 2027 (24%/44%/49%) savings tax rates. |
| `calculate_uk_iht_estate` | Calculate UK Inheritance Tax from 6 April 2027 as unused DC/SIPP pensions enter estates (Finance Act 2026). Models NRB (£325k/£650k), RNRB (£175k/£350k), the £2m RNRB taper cliff (effective 60% IHT zone), post-75 beneficiary Income Tax with ITEPA 2003 s.567B deduction relief (up to 67% combined), 7-year PET taper relief waterfall, IHTA Sch 1A charity 36% rate, and s.21 surplus-income gifting. Note: netToFamilyGbp measures net estate and pension proceeds excluding lifetime PET gifts and donee-paid PET tax (while totalIhtGbp and totalCombinedTaxGbp include PET tax). |
| `lookup_premium_bonds_stats` | Compare realistic median NS&I Premium Bonds luck against a Cash ISA and taxed savings using the live NS&I prize fund rate and odds, plus query WonHere's 67-month dataset of 1,000,000+ published £1,000+ prizes and UK area statistics. |
| `query_premium_bonds_data` | Query WonHere's structured 67-month NS&I dataset (1,004,734 published £1,000+ wins and 134 £1m jackpots across 123 mapped areas). Supports area profiles, multi-area comparisons, regional/overseas leaderboards, £1m jackpot filtering, monthly draw breakdowns, and holding/bond-value/time-to-win insights. Clarifies that NS&I publishes £1,000+ winners rather than total bond holders per area. |

## Included Guided Prompts (9)

- `plan-uk-fire`
- `check-100k-tax-trap`
- `model-redundancy`
- `model-mortgage-overpayment`
- `compare-overpay-vs-invest`
- `compare-mortgage-deals`
- `compare-gilt-vs-savings`
- `explore-premium-bonds`
- `model-uk-iht-estate`

## Interactive MCP App UI

All 10 tools attach the self-contained SEP-1865 MCP App UI (`ui://wonhere/calculator.html`) so users can adjust inputs, recalculate, send updated scenarios back to chat, or jump to full interactive charts on `wonhere.uk`.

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
