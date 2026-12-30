---
name: fundraising-amount-planner
description: "Works out how much a startup should raise by tying the amount to milestones, the month-by-month cost to reach them, a time buffer and the time the next raise takes, then checks dilution and the latest date to start raising. Use when a founder asks \"how much should we raise\", \"how much money do we need for seed\", \"how many months of runway should a round give\", \"use of funds\", \"when should we start fundraising\", or is preparing the ask for a seed or Series A round."
license: MIT
---

# Fundraising Amount Planner (How Much to Raise)

"How much should we raise?" has a better answer than a round number. The amount should pay for reaching specific milestones that make the company worth more at the next step, plus a buffer for things taking longer than planned. Too little, and the company is fundraising again before it has progress to show. Too much, and the founders give away more of the company than they needed to. This skill builds the ask from the plan. It does not judge whether investors will agree, and it is not investment or legal advice.

## Questions to settle before any number

- What happens next if the round works? Name the milestone that would justify the following round or profitability: a revenue level, a product launch, a regulatory approval, a set of signed customers. Ask the founder what investors at the next stage in their market usually expect to see; if they do not know, suggest they ask founders who raised recently and investors they trust.
- What does it take to get there? Which hires, how much marketing, what product work, and in what order.
- How long has it taken the company to hit past milestones compared with the plan? Use that history to set the buffer.
- How long does the founder expect this raise to take, from first meeting to money in the bank? Rounds often take longer than founders expect.
- What level of dilution is the founder willing to accept in this round? Their lawyer and existing investors may have views as well.

## The calculation

```text
months_to_milestone = from the plan
buffer_months       = extra months for delay (founder's choice, based on history)
months_to_fund      = months_to_milestone + buffer_months + months for the next raise
cash_needed         = sum of monthly net burn over months_to_fund
                      (from the budget, with burn growing as the team grows)
raise_amount        = cash_needed - cash already in the bank at close
                      + cash floor the founder wants at the end
```

Use the monthly burn from the budget model, not today's burn times the number of months. Burn usually grows after a raise as hiring starts, so a flat number understates the need.

## Worked example

All numbers are invented. The milestone is a recurring revenue level the founder believes the next round needs, reached in 18 months according to the plan. Past milestones took about 20% longer than planned, which on an 18-month plan is about 3.6 months, so the founder rounds up to a 4-month buffer. The founder expects the next raise to need 4 months. Months to fund: 18 + 4 + 4 = 26.

The budget shows net burn rising steadily from 60,000 to 140,000 a month over that period. With a straight-line rise the average month is (60,000 + 140,000) / 2 = 100,000, so the total is 100,000 x 26 = 2,600,000. In a real model, sum the 26 monthly figures from the budget instead of averaging. Cash in the bank at close is expected to be 300,000. The founder wants to end with a floor of 200,000.

```text
cash_needed   2,600,000
minus cash      300,000
plus floor      200,000
raise         2,500,000
```

Then test it. At a pre-money valuation the founder thinks is realistic, what share of the company does 2,500,000 buy? The dilution round modeler shows this. If the dilution is more than the founder accepts, the choices are a smaller milestone, a slower plan, or a smaller raise now with a clear plan for the next step. Lay these out; the founder decides.

## Timing the start of the raise

Work backwards from the runway date:

```text
latest start = month cash hits the floor - expected raise duration - safety margin
```

If the latest start date is today or already passed, tell the founder directly and suggest they also look at the runway extension plan, so the company is not forced to accept any terms because cash is running out.

## A range, not a single number

Present a minimum (reaches the milestone with no buffer), a target (milestone plus buffer) and an upper level (target plus an extra initiative the founder names). For each, show months of runway, the milestone it funds and the approximate dilution. This lets the founder answer the investor question "what would you do with more?" with a plan rather than a guess.

## Use of funds

Split the target amount into a few categories that match the budget: product and engineering, sales and marketing, operations and general costs, and buffer. Show percentages and the hires or projects behind each. Keep it consistent with the budget model, because investors may ask to see the model behind it.

## Pitfalls

- Choosing the amount from what other companies raised. Their burn and milestones are different.
- Leaving out the time to raise the next round. Money must last until the next round closes, not until it starts.
- Assuming the round closes on a set date. Plan with the founder's realistic date, and show what happens if it slips.
- Forgetting fundraising costs: legal fees for both the company and, often, the lead investor, which the term sheet may ask the company to pay, and the founder's time away from the business. Put the legal estimate the founder's lawyer gives into cash_needed.
- Treating the valuation as fixed before talking to investors. Use a range.

## What the founder receives

The months-to-fund calculation, the raise range with dilution for each, a use-of-funds table, the latest start date for the raise and a list of assumptions to test. Suggest the founder review the plan with their lawyer and an experienced adviser before using it in investor conversations.
