---
name: operating-budget-builder
description: "Builds a 12 to 18 month operating budget for an early-stage company from a headcount plan, fully loaded employee costs, revenue drivers and non-people spending, and links it to cash and runway with a cautious scenario. Use when a founder says \"help me build a startup budget\", \"hiring plan\", \"how many people can we afford\", \"annual plan for the board\", \"fully loaded cost of an employee\", \"budget template after fundraising\", or needs a plan after a raise."
license: MIT
---

# Startup Operating Budget and Hiring Plan

An early-stage budget is mostly a hiring plan with a few other lines around it. The goal is not a precise forecast. It is a plan the founder believes, which shows when cash runs low and which decisions change that. This skill builds the budget from the drivers up, so the founder can change a start date or a price and see the effect at once. The agent builds and explains the model; the founder owns every assumption.

## Interview the founder first

- What must the company achieve before cash runs low, or before the next raise? Write the milestones as numbers and dates (a revenue level, a product release, a number of customers).
- Who is on the team now, with salary, location and employment type.
- Which roles they want to hire, in what order, and why each one is needed for a milestone.
- How revenue is earned: price, number of customers, how fast new ones arrive, how many leave, payment terms.
- Known fixed costs: rent, software, insurance, accounting, legal.
- Cash in the bank and any money committed but not received.

## Build in this order

1. **Headcount table.** One row per person or planned hire: role, team, start month, base salary, and location.
2. **Fully loaded cost.** Add employer costs on top of salary: payroll taxes, pension or retirement contributions, health or other benefits, equipment, software seats and recruiting fees for new hires. Employer taxes and mandatory benefits vary a great deal by country and sometimes by region. Ask the founder or their payroll provider for the real percentages; do not use a figure from memory.
3. **Revenue build.** Customers at start, plus new, minus churned, times price. Use the company's recent actual numbers as the starting point for growth.
4. **Non-people costs.** Fixed costs by month, plus variable costs that scale with customers or revenue (hosting, payment fees, support tools).
5. **Cash view.** Convert to cash timing: annual bills in the month they are paid, customer receipts on their real payment terms, salary raises in the month they take effect.
6. **Summary.** Monthly revenue, total costs, net burn, closing cash and months of runway.

## Headcount table example

Hypothetical figures. A 30% load is used here only to show the arithmetic; the real load must come from the founder's payroll data.

```text
role             start  salary/yr  load  monthly_cost
founder CEO      now    90,000     30%   9,750
founder CTO      now    90,000     30%   9,750
engineer 1       now    100,000    30%   10,833
engineer 2       m3     100,000    30%   10,833
designer         m5     85,000     30%   9,208
account exec     m6     80,000     30%   8,667  (+ commission, see revenue tab)
```

Monthly cost = salary x (1 + load) / 12. Add a one-off recruiting fee in the hire month if the founder uses agencies, and a few months of ramp time before a salesperson brings full revenue.

## Make assumptions visible and changeable

- Keep every assumption in one inputs area: prices, growth rates, churn, load percentages, start dates, payment terms.
- Never type a number directly into a formula. Someone will change the input and the hidden number will stay.
- Add a scenario switch for at least two cases: plan and cautious. In the cautious case, revenue arrives later and hiring does not change, so the founder sees what happens if they hire on plan but sales slip.
- Show which three inputs move runway most. Usually these are hire timing, new customer growth and price.

## Sanity checks before sharing

- Does headcount cost as a share of total spending look like what the founder already sees in the bank? If not, the load percentage or a missing cost is likely wrong.
- Does month 1 match the latest actual month closely? If not, find the gap before projecting forward.
- Are revenue growth rates higher than anything the company has achieved? Mark these in the model as targets, not forecasts.
- Does every planned hire link to a milestone? Hires without one are the first place to look if the plan does not fit the cash.
- Does closing cash ever fall below the founder's chosen floor? Show the month if it does.

## Budget versus actual afterwards

Once the year starts, add an actual column next to each budget month and a variance column. Explain variances above a threshold the founder sets, and separate timing differences (a hire started a month late) from real changes (a role was dropped). Update the forecast for the remaining months; do not rewrite the original budget, because the board will want to compare against it.

## Output

The model file with an inputs area, headcount tab, revenue tab, monthly summary and scenario switch, plus a one-page note listing the key assumptions and the runway in each scenario. Remind the founder to check payroll costs and tax treatment with their accountant or payroll provider before treating the budget as final.
