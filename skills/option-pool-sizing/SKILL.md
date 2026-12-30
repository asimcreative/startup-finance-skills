---
name: option-pool-sizing
description: "Sizes an employee stock option pool from the real hiring plan instead of a rule of thumb, drafts a grant framework by role level, and explains vesting, cliffs, exercise price and what an option grant could be worth in plain words. Use when a founder asks \"how big should our option pool be\", \"how much equity to give an early employee\", \"how many options for an engineer\", \"explain vesting and cliff\", \"equity offer letter\", or an investor asks for a pool top-up."
license: MIT
---

# Employee Option Pool Sizing and Equity Grants

The option pool is the slice of the company set aside for future employees and advisers. Investors often ask for a larger pool before their money comes in, which dilutes the founders. A pool sized from the real hiring plan is easier to defend in that negotiation and avoids giving away more than needed. This skill sizes the pool from the plan, sets up a consistent way to decide grants, and helps the founder explain an offer to a candidate honestly. Equity plans are legal documents with tax effects that vary by country; the founder needs a lawyer to set up the plan and a tax adviser for the local rules.

## Size it from the hiring plan

1. Take the hires planned until the next fundraise, from the budget. Only those: the next round will usually refresh the pool again.
2. Group them into levels the founder recognises, for example: senior leader, senior individual contributor, mid-level, junior, adviser.
3. Agree a grant size per level, as a number of options or as a percent of fully diluted shares at today's count. Percentages are easier to discuss; share numbers are what gets granted.
4. Add a reserve for refresh grants to existing staff and for hires not yet in the plan. The founder picks the size.
5. Subtract the pool already unallocated.

```text
pool needed    = sum(planned hires x grant per level) + reserve
pool increase  = pool needed - current unallocated pool
pool % post-round = pool needed / post-round fully diluted shares
```

## Worked example

Hypothetical plan to the next round, on a base of 10,000,000 fully diluted shares. Grant sizes below are placeholders the founder would choose, not benchmarks.

```text
level                     hires  grant each   total
senior leader             1      150,000      150,000
senior engineer           3       60,000      180,000
mid-level                 4       25,000      100,000
junior                    3       10,000       30,000
advisers                  2       15,000       30,000
subtotal                                       490,000
reserve (founder choice)                       110,000
pool needed                                    600,000
current unallocated                            250,000
increase                                       350,000
```

If the investor asks for a pool of a fixed percent, compare their figure with this bottom-up number. The gap is the dilution the founders would give up for hires that are not planned. The dilution round modeler shows its effect on ownership.

## Grant framework

Write a one-page table the founder can apply the same way for every hire:

- Level, the grant range for that level, and who approves exceptions.
- Standard vesting: the schedule and cliff the company uses. A common pattern is four years with a one-year cliff, meaning nothing vests in the first year, then a block vests at the one-year mark and the rest vests monthly or quarterly. The founder chooses; the plan document sets it.
- What happens on leaving: how long a departing employee has to exercise vested options. This varies by plan and by country.
- Acceleration on a sale, if any.
- Refresh grants: when they are considered.

Every grant still needs board approval and a signed grant agreement under the plan. The agent drafts the framework and the offer explanation; it does not issue or promise grants.

## Explaining an option grant to an employee

Help the founder write a plain explanation. It should include:

- The number of options, the exercise price and the vesting schedule.
- The total fully diluted shares today, so the employee can see their percent, and a note that this percent will shrink with future rounds.
- What exercising means: paying the exercise price to buy the shares, and that this may cause tax depending on the country and the type of option.
- An illustration at a few hypothetical company sale values, with the exercise price taken off, and a clear statement that options can end up worth nothing.

Example wording: "You would hold options over 25,000 shares out of about 10,000,000 today, around 0.25%. Future fundraises will reduce that percent. If the company were sold one day for a hypothetical 50,000,000 with no preference payouts ahead of common and no further dilution, each share would be worth about 5.00 before tax, so the value after paying the exercise price of 0.30 would be 25,000 x 4.70 = 117,500. If the company is sold for less than investors' preferences, or fails, the options can be worth nothing."

Do not present projected values as likely. Show a low case alongside the others.

## Exercise price and valuation

In some countries, including the United States, tax rules tie the option exercise price to a formal valuation of the common shares, and getting this wrong can cause tax problems for employees. Other countries have their own schemes with their own conditions. Tell the founder to confirm with a tax adviser and their lawyer how the exercise price must be set before granting.

## Output

The pool sizing table, the grant framework, a draft offer explanation for a specific hire if asked, and a list of questions for the lawyer and tax adviser. Remind the founder that a grant is not real until approved and documented, and to avoid promising percentages in emails or offer letters without legal review.
