# Private Equity LBO & Investment Returns Modelling

A transparent leveraged buyout modelling project that explores acquisition financing, debt repayment, operating performance and sponsor returns.

> **Status:** Initial project scaffold. No target-company case or investment recommendation has been completed.

## Objectives
- Build an integrated LBO model with clearly separated inputs, calculations and outputs.
- Model sources and uses, capital structure, operating forecasts and debt schedules.
- Calculate sponsor equity returns, MOIC and IRR.
- Test operating, leverage, interest-rate and exit-multiple scenarios.
- Document assumptions and explain the key drivers of returns.

## Planned workflow
1. Define a hypothetical or appropriately sourced target and transaction date.
2. Build entry enterprise value, purchase equity value, fees and sources & uses.
3. Set debt tranches, interest rates, amortisation and cash-sweep rules.
4. Forecast revenue, EBITDA, cash taxes, capex and working capital.
5. Build cash flow available for debt repayment and closing debt balances.
6. Calculate exit enterprise value, net debt, sponsor proceeds, MOIC and IRR.
7. Run sensitivities and downside cases.

## Structure
- `model/`: model specifications and supporting calculations.
- `data/`: documented inputs; no confidential deal information.
- `notebooks/`: Python analysis and scenario work.
- `src/`: reusable model functions.
- `outputs/`: charts and illustrative reports.
- `docs/`: assumptions, methodology and model checks.
- `tests/`: formula and accounting identity tests.

## Setup
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Model integrity
Every assumption should be labelled and traceable. Distinguish illustrative inputs from reported company data. Check that sources equal uses, debt rolls forward correctly and cash/debt balances reconcile.

Educational modelling project only; not investment advice.
