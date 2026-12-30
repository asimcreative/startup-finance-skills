---
name: burn-rate-breakdown
description: "Calculates gross burn, net burn and run-rate burn from bank exports or the books, sorts spending into a few clear categories, separates one-off items and shows which costs really drive the burn. Use when a founder asks \"what is our burn rate\", \"how to calculate burn rate\", \"gross burn vs net burn\", \"monthly burn rate formula\", \"where is the money going\", \"why did burn jump this month\", or needs one defensible burn number for a board, an investor or a runway plan."
license: MIT
---

# Startup Burn Rate Breakdown (Gross and Net Burn)

Burn rate is how fast a company spends its cash. Investors and boards ask for it constantly, and founders give different numbers depending on which month they look at and what they count. This skill produces one defensible number with its definition written next to it, and a breakdown that shows what the money is spent on. The agent reads the data the founder provides and never edits the books or the bank records.

## Definitions to state up front

```text
gross burn = total cash paid out in the month (all operating spending)
net burn   = cash paid out - cash received from customers and other operating income
run-rate burn = net burn with one-off items removed
```

Write the definition you used next to every figure. A board that sees "burn 80k" one month and "burn 65k" the next will assume something changed, when perhaps only the definition did.

Decide with the founder, and write down, how these are treated:

- Fundraising proceeds and loan drawdowns: never cash in for burn. They are financing, not operations.
- Loan repayments and interest: usually shown on a separate line below net burn, so operating burn stays comparable.
- Capital purchases such as laptops or equipment: include in gross burn but flag them, because they are lumpy.
- Tax refunds or grants: show separately; they are real cash but do not repeat on a schedule.

## Building the breakdown from a bank export

1. Get at least three months of transactions from every account, including card accounts and payment processors.
2. Remove transfers between the company's own accounts. They show as money out of one account and money in to another, and counting them doubles the burn.
3. Tag each outflow with one category. Keep the list short so the founder can read it in a minute:

```text
people        salaries, payroll taxes, benefits, contractors
office        rent, utilities, coworking
software      subscriptions and cloud hosting
sales and marketing  ads, events, sales tools, agencies
cost of revenue  payment fees, hosting tied to customers, support tools
professional  legal, accounting, recruiting fees
other         travel, insurance, bank fees, everything else
```

4. Mark one-off items: a legal bill for the fundraise, a recruiting fee, an annual renewal paid in one go. Keep them in gross burn for that month, but remove them for run-rate burn.
5. Put the months side by side so changes are visible.

Ask before guessing a category for any large or unclear payment. A wrong tag on a big item distorts the whole picture.

## Worked example

Hypothetical figures for one month.

```text
category            amount
people              62,000
office               6,000
software             9,000
sales and marketing 11,000
cost of revenue      4,000
professional        12,000   (includes 9,000 one-off legal fee)
other                3,000
gross burn         107,000
customer receipts   30,000
net burn            77,000
run-rate net burn   68,000   (77,000 - 9,000 one-off)
```

People costs are 58% of gross burn (62,000 / 107,000). When people are the largest cost, as they often are in a young software company, it means the burn moves mainly with hiring decisions. Saying this out loud helps the founder see that cutting subscriptions alone will not change runway much.

## Explaining a jump in burn

When burn rises sharply in one month, work through these in order before concluding that spending has grown:

- Timing: was a bill from last month paid this month, or were two payroll runs in one calendar month?
- Annual or quarterly payments that land in one month.
- A drop in receipts rather than a rise in spending. Net burn rises when a customer pays late, even if costs are flat.
- Currency moves on costs paid in another currency.
- New hires, with their start dates.

Report the reason with the amount, for example "Net burn rose by 15,000: 9,000 is a one-off legal fee, 6,000 is a customer payment that arrived in the following month."

## Accounting books versus the bank

If the founder sends a profit and loss report instead of bank data, the numbers will differ from cash burn. Accruals, prepaid costs, deferred revenue and non-cash items like depreciation and stock-based compensation all move profit without moving cash. Prefer bank data for burn. If only the profit and loss is available, say so, label the result as an estimate, and list the items that most likely make it differ from cash.

## What to hand back

- Gross, net and run-rate burn for each month, with the definition.
- The category table and each category's share of gross burn.
- One-off items listed with amounts.
- A short note on the trend and its cause.
- A list of payments you could not categorise, for the founder to confirm.

Before the number goes to a board or investors, suggest the founder or their bookkeeper check it against the reconciled books for the same months.
