---
name: uk-personal-finance
description: >-
  Run verified 2026/27 and 2025/26 UK personal finance calculations and NS&I
  Premium Bonds dataset queries using the WonHere MCP tools. Use for UK
  Income Tax (England/Wales/NI and Scotland), £100k Personal Allowance taper,
  £260k Pension Annual Allowance taper, Section 24 landlord tax, High Income
  Child Benefit Charge, UK redundancy pay (£30k tax-free limit, PILON, s.408
  pension sacrifice), UK FIRE and pre-57 ISA bridge / Die With Zero planning,
  UK mortgage overpayment caps, UK mortgage product fee vs interest rate
  comparisons, Overpay Mortgage vs Invest (CRRA hurdle across
  ISA, Bed & ISA, GIA, and SIPP), and NS&I Premium Bonds odds or historical
  UK draw/area winner statistics.
---

# WonHere UK Personal Finance

Use the bundled `wonhere` remote MCP tools (`https://mcp.wonhere.uk/v1/mcp`) whenever a user asks for UK tax, redundancy, pension, FIRE retirement, mortgage overpayment, overpay-vs-invest, or NS&I Premium Bonds calculations.

## Rules

1. **Never use mental arithmetic for UK tax or pension rules.** Always call the matching read-only WonHere MCP tool:
   - `calculate_uk_tax`: 2026/27 and 2025/26 rUK/Scottish Income Tax, NI, Student Loan, £100k PA taper, £260k Pension AA taper, Section 24, HICBC, savings and dividend tax.
   - `calculate_uk_redundancy`: Statutory pay (£751/wk 2026/27 cap), PILON and holiday pay, £30,000 s.403 tax-free slice, s.408 pension sacrifice, and 3-year Annual Allowance carry-forward.
   - `simulate_uk_fire`: Pre-57 ISA/LISA bridge, SIPP (NMPA), 2026/27 State Pension, Monte Carlo percentiles, 1926-2025 historical crash backtest, and optional Die With Zero solver.
   - `calculate_uk_mortgage_overpayment`: Shrinking 10%/20% annual lender caps, Side-Pot remortgage sweeps, ERC costs, and LTV band unlocks.
   - `compare_mortgage_fee_vs_rate`: Side-by-side fixed mortgage deals (£0 fee vs £999+ product fee, upfront vs added to loan), true net cost, equivalent £0-fee rates, and exact break-even loan size.
   - `compare_overpay_vs_invest`: Mortgage overpayment vs Pure GIA, Bed & ISA (£20k/£40k), S&S ISA, and SIPP with CRRA risk-adjusted indifference mortgage rate.
   - `lookup_premium_bonds_stats`: Median realistic Premium Bonds return vs Cash ISA and taxed savings at live NS&I rates, plus optional area summary.
   - `query_premium_bonds_data`: Published NS&I £1,000+ winner statistics across UK areas, comparisons, leaderboards, £1m jackpots, monthly draws, and holding-tier insights.
2. **Gather key missing inputs cleanly.** Follow each tool's intake guidance and state any defaults echoed in `assumptionsUsed`.
3. **Share the interactive WonHere link.** Include the returned `interactive_url` so the user can inspect full charts, year-by-year tables, and CSV exports on `wonhere.uk`.
4. **Stay FCA-safe and illustrative.** Keep the illustrative-only disclaimer visible ("Illustrative 2026/27 estimates only; not regulated financial or tax advice."). Never recommend specific commercial funds, tickers, or regulated financial products.
5. **Preserve Premium Bonds data scope.** Always note that NS&I publishes only £1,000+ winning entries and does not publish total bond holders per region.
