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
