---
name: runway-calculator
description: "Works out how many months of cash a startup has left from real bank balances and a month-by-month cash plan, not one average, and finds the month cash falls below the minimum the founder will accept. Use when a founder asks \"how much runway do we have\", \"how to calculate runway\", \"when do we run out of money\", \"months of cash left\", \"are we default alive\", or wants to see runway before a hire, a price change or a fundraise."
license: MIT
---

# Startup Runway Calculator

Runway is the number of months until the company's cash falls below the level it needs to keep operating. Founders often get it wrong in two ways: they divide cash by last month's burn, which hides growth in costs, or they count money that is promised but not in the bank. This skill builds runway month by month from cash that is actually available, and states the date in plain words. The agent calculates and explains. It does not move money or change any account.

## What to collect before any arithmetic

- Cash in every bank and payment account today, by currency. Ask for statement balances, not the accounting software figure, unless the books are reconciled to this month.
- Money that is restricted or not really yours: customer deposits you must refund, a loan covenant minimum balance, tax collected for the government, payroll already approved but not yet paid.
- The last three to six months of actual cash out and cash in, by month. Bank exports are fine.
- Known changes ahead: hires with start dates, rent changes, annual software renewals, a loan repayment, a tax payment, a contract that ends.
- Revenue the founder expects, split into contracted (signed, with payment dates) and hoped for.
- The cash floor: the lowest balance the founder is willing to reach. Many founders pick a floor that covers payroll and a few weeks of bills, plus the time a fundraise or wind-down takes. Let the founder choose it.

If any of these are missing, say which result is affected instead of guessing.

## Two runway numbers, always

Give both. The gap between them is the most useful thing in the answer.

```text
available_cash   = bank cash - restricted cash
simple_runway    = available_cash / average net burn of the last 3 months

month-by-month:
  closing_cash(m)   = opening_cash(m) + cash_in(m) - cash_out(m)
  opening_cash(m+1) = closing_cash(m)
  runway_end        = first month where closing_cash < cash_floor
```

The simple number is what people quote. The month-by-month number is the one to plan with, because it includes the hire starting in month 3, the annual renewal in month 7 and the revenue that is contracted but not yet paid.

## Base case and a cautious case

Run the month-by-month view twice.

1. **Base case.** Contracted revenue only, collected on the real payment terms (a customer on 60-day terms pays two months after invoicing). All planned costs on their planned dates.
2. **Cautious case.** The founder picks the stress: collections slip by a month, the biggest customer leaves, a planned raise closes three months later than hoped. Hoped-for revenue stays at zero in both cases unless the founder asks to add a third, optimistic case, and that case is labelled as such.

Never put the proceeds of a fundraise in the base case until the money is in the bank. A signed term sheet is not cash.

## Worked example

The figures are invented to show the method.

Available cash is 600,000 after setting aside 40,000 of customer prepayments that are refundable. Net burn for the last three months was 45,000, 50,000 and 55,000, so the simple runway is 600,000 / 50,000 = 12 months. Note that burn is already rising: the latest month alone gives 600,000 / 55,000 = about 10.9 months.

Now month by month. Two engineers start in month 2 at a combined fully loaded cost of 22,000 a month. An annual software bill of 30,000 falls in month 6. Contracted revenue adds 5,000 a month from month 4. Starting burn is 55,000.

```text
month  cash_out  cash_in  closing_cash
1      55,000    0        545,000
2      77,000    0        468,000
3      77,000    0        391,000
4      77,000    5,000    319,000
5      77,000    5,000    247,000
6      107,000   5,000    145,000
7      77,000    5,000    73,000
8      77,000    5,000    1,000
```

With a floor of 150,000, closing cash first falls below it at the end of month 6 (145,000), not month 12. With no floor at all, cash is almost gone at the end of month 8 (1,000 left). That is the date to tell the founder. Show the table, then say it in a sentence: "At current plans, cash drops below your 150,000 floor in month 6, about half the simple estimate."

## Default alive or default dead

A company is "default alive" if, at its current costs and revenue growth, it reaches profitability before cash runs out, without raising more. To test it, extend the month-by-month table with the founder's own revenue growth rate, and see whether monthly cash in passes monthly cash out before cash hits the floor. Use the growth the company has actually shown over recent months, not a target. If the answer depends on growth the company has never achieved, say so plainly.

## Traps to check every time

- Counting accounts receivable as cash. Overdue invoices from struggling customers may never arrive.
- Forgetting payments that are not monthly: annual subscriptions, insurance, audit fees, tax instalments, bonuses.
- Mixing currencies at an old exchange rate. If costs are in one currency and cash in another, ask which rate to use and show how runway moves if the rate shifts.
- Leaving out the time a raise takes. If a fundraise is the plan, the founder needs to start it while there are still enough months left to finish it, and the length of that process varies widely. Ask the founder how long they expect, and plan to start earlier than that.
- Treating a credit line as runway. A bank can reduce or withdraw a facility; read the agreement and show runway with and without it.
- Using accounting profit instead of cash. Depreciation, accruals and deferred revenue change profit but not the bank balance.

## How to present the result

Lead with the month-by-month runway end date and the cash floor it uses. Then the simple runway for comparison, the base and cautious tables, and the two or three items that move the date most. Finish with the questions the founder should answer next, such as which planned costs could move and when fundraising has to start. If the founder will share the number with investors or a board, suggest they have their accountant check the opening balances first.
