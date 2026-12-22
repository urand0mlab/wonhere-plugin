---
name: uk-personal-finance
description: >-
  Run verified 2026/27 UK personal finance calculations and NS&I Premium
  Bonds dataset queries using the WonHere MCP tools. Use for UK Income Tax
  (England/Wales/NI and Scotland), £100k Personal Allowance taper, £260k Pension
  Annual Allowance taper, Section 24 landlord tax, High Income Child Benefit
  Charge, UK redundancy pay (£30k tax-free limit, PILON, s.408 pension
  sacrifice), UK FIRE and pre-57 ISA bridge / Die With Zero planning, UK
  mortgage overpayment caps, mortgage product fee vs interest rate
  comparisons, Overpay Mortgage vs Invest (CRRA hurdle across ISA, Bed & ISA,
  GIA, and SIPP), low-coupon UK Treasury gilts vs taxed savings and Cash ISAs,
  April 2027 pensions and Inheritance Tax (IHT) estate modelling, and NS&I
  Premium Bonds odds or historical UK draw/area winner statistics.
---

# WonHere UK Personal Finance

Use the bundled `wonhere` remote MCP tools (`https://mcp.wonhere.uk/v1/mcp`) whenever a user asks for UK tax, redundancy, pension, FIRE retirement, mortgage overpayment, mortgage fee vs rate, overpay-vs-invest, low-coupon gilt, April 2027 Inheritance Tax, or NS&I Premium Bonds calculations.

## Rules

1. **Never use mental arithmetic for UK tax, pension, gilt, or IHT rules.** Always call the matching read-only WonHere MCP tool:
   - `calculate_uk_tax`: Calculate 2026/27 or 2025/26 UK take-home pay, Income Tax, National Insurance (Class 1 & Class 4), Student Loans, the £100k Personal Allowance taper (60% rUK / 67.5% Scotland), £260k Pension Annual Allowance taper, Section 24 landlord credit, Child Benefit HICBC, savings tax (including April 2027 +4pp rates), and dividends.
   - `calculate_uk_redundancy`: Split UK redundancy packages between the £30,000 ITEPA s.403 tax-free termination slice, taxable excess (0% Employee NI), PILON, and holiday pay. Calculates statutory minimum redundancy pay (£751/wk 2026/27 cap), s.408 employer pension sacrifice to escape the £100k trap, and 3-year Pension Annual Allowance carry-forward.
   - `simulate_uk_fire`: Simulate UK early retirement across S&S ISA, LISA (penalty-free at 60), SIPP (NMPA 55/57/58), GIA, Cash, DB pensions, dated windfalls, and 2026/27 New State Pension (£241.30/wk). Tests the pre-57 ISA bridge, 1926-2025 historical crash cohorts, Monte Carlo survival (up to 250 runs on MCP; 1,000 in browser), and optional Die With Zero spending solver.
   - `calculate_uk_mortgage_overpayment`: Model UK mortgage overpayments with shrinking 10%/20% annual ERC-free allowances, Nationwide-style flat original-balance caps, partial calendar years, Side-Pot remortgage sweeps, LTV milestones, and tax-adjusted overpay vs Cash ISA/savings comparison.
   - `compare_mortgage_fee_vs_rate`: Compare two UK fixed mortgage deals side-by-side (for example £0 fee vs £999+ arrangement fee, paid upfront vs added to the loan) with true net cost over the fix, ending balance, cashback, optional opportunity cost on upfront cash, equivalent £0-fee rate, and exact break-even loan size.
   - `compare_overpay_vs_invest`: Compare overpaying a UK mortgage against investing across Pure GIA (with 2026/27 10.75%/35.75%/39.35% dividend tax and 18%/24% CGT), GIA + Bed & ISA (£20k individual / £40k couple), ISA-only, and SIPP with 3-year pension carry-forward, deterministic break-even return, and CRRA risk-adjusted indifference mortgage rate.
   - `calculate_uk_gilt_yield`: Calculate UK Treasury gilt Gross Redemption Yield, after-tax net yield (0% CGT pull-to-par under TCGA 1992 s.115), Accrued Income Scheme relief (>£5,000 nominal), and equivalent taxed savings AER under both 2026/27 (20%/40%/45%) and April 2027 (24%/44%/49%) savings tax rates.
   - `calculate_uk_iht_estate`: Calculate UK Inheritance Tax from 6 April 2027 as unused DC/SIPP pensions enter estates (Finance Act 2026). Models NRB (£325k/£650k), RNRB (£175k/£350k), the £2m RNRB taper cliff (effective 60% IHT zone), post-75 beneficiary Income Tax with ITEPA 2003 s.567B deduction relief (up to 67% combined), 7-year PET taper relief waterfall, IHTA Sch 1A charity 36% rate, and s.21 surplus-income gifting. Note: netToFamilyGbp measures net estate and pension proceeds excluding lifetime PET gifts and donee-paid PET tax (while totalIhtGbp and totalCombinedTaxGbp include PET tax).
   - `lookup_premium_bonds_stats`: Compare realistic median NS&I Premium Bonds luck against a Cash ISA and taxed savings using the live NS&I prize fund rate and odds, plus query WonHere's 67-month dataset of 1,000,000+ published £1,000+ prizes and UK area statistics.
   - `query_premium_bonds_data`: Query WonHere's structured 67-month NS&I dataset (1,004,734 published £1,000+ wins and 134 £1m jackpots across 123 mapped areas). Supports area profiles, multi-area comparisons, regional/overseas leaderboards, £1m jackpot filtering, monthly draw breakdowns, and holding/bond-value/time-to-win insights. Clarifies that NS&I publishes £1,000+ winners rather than total bond holders per area.
2. **Gather key missing inputs cleanly.** Follow each tool's intake guidance and state any defaults echoed in `assumptionsUsed`.
3. **Share the interactive WonHere link.** Include the returned `interactive_url` so the user can inspect full charts, year-by-year tables, and CSV exports on `wonhere.uk`.
4. **Stay FCA-safe and illustrative.** Keep the illustrative-only disclaimer visible ("Illustrative 2026/27 estimates only; not regulated financial or tax advice."). Never recommend specific commercial funds, tickers, or regulated financial products.
5. **Preserve Premium Bonds data scope.** Always note that NS&I publishes only £1,000+ winning entries and does not publish total bond holders per region.
