# Corporate Credit Intelligence & Rating Framework: Ramco Cements

An institutional-style credit analysis workbook built entirely in Microsoft Excel,
using The Ramco Cements Ltd (NSE: RAMCOCEM) as a case study.

## What it does
- Analyses FY22-FY26 financials: profitability, leverage, coverage, liquidity,
  cash flow, returns and working-capital ratios
- Builds a 5-year integrated projection (income statement, balance sheet, cash
  flow) that balances by construction
- Models the debt schedule: roll-forward, maturity profile, secured/unsecured
  split, DSCR, interest cover and debt/EBITDA for every projected year
- Scores five risk dimensions (business, financial, liquidity, governance,
  industry) with configurable weights and documented justifications
- Maps the composite score to an indicative rating (AAA to D) with an outlook
- Runs Base / Optimistic / Stress scenarios and first-order sensitivities

## Structure
17 sheets, ~4,800 formulas, named ranges, input validation, conditional
formatting and 42 built-in integrity checks. Colour code: blue/blue fill =
source data, blue/yellow = assumptions, black = calculations, green = links.

## How to use
1. Open `Ramco_Cements_Credit_Rating_Model.xlsx` in Excel and recalculate.
2. Change the active scenario on the **Scenario Analysis** sheet (cell C5).
3. Edit yellow cells on **Assumptions** and **Scenario Analysis** to test views.
4. Check the **Checks** sheet reads "ALL CHECKS PASSED".

## Data and limitations
- Financials: S&P Global Market Intelligence data via StockAnalysis.com,
  tie-out checked to the provider's totals (not the as-reported statutory format).
- Analyst assumptions (flagged yellow): projection drivers, maturity ladder
  beyond FY27, secured/unsecured split, qualitative scores, scoring bands.
- Data runs to FY26; H1 FY27 results are not incorporated.
- Scoring thresholds are illustrative and not back-tested.

## Disclaimer
Independent, indicative analysis for educational purposes. It is **not** a
credit rating, does not replicate the methodology of CRISIL, ICRA, Moody's or
any other agency, and is not investment advice.
