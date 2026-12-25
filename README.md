# Portfolio rebalancing planner

## Visual analysis

![Scenario analysis](scenario-chart.svg)

Fictional 100,000 portfolio moving from 60/40 to 55/45. Costs and taxes excluded.

[Calculation code](analysis.py)


Calculate allocation drift in a fictional fully invested portfolio.

## Run
Run python3 analysis.py. Edit the holdings and target weights to explore another allocation.

## Method
Target value equals total value times target weight. The difference from current value is the illustrative adjustment. With 60,000 equity and 40,000 bonds and a 55/45 target, the differences are -5,000 and +5,000.

## Limits
The model excludes taxes, costs and constraints. It does not execute transactions.

## Research interpretation

**Working view.** A target-weight gap identifies the size of a hypothetical adjustment but does not establish that a trade is worthwhile.

**Evidence and calculation.** For a fictional 100,000 portfolio, moving from 60/40 to 55/45 implies -5,000 equity and +5,000 bonds before costs.

**Counterargument.** Taxes, transaction costs and cash flows can make immediate rebalancing inefficient.

**Decision and monitoring.** Review a tolerance band and net costs before considering an adjustment; the script executes no trades.
