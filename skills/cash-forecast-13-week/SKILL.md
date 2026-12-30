---
name: cash-forecast-13-week
description: "Builds a rolling 13-week cash flow forecast by week, from the opening bank balance, receipts by customer based on how they really pay and payments by due date, then compares it with actuals every week. Use when cash is tight or a founder says \"13 week cash flow forecast\", \"weekly cash forecast template\", \"can we make payroll\", \"will we have enough cash next month\", \"short-term cash flow\", or a lender or board asks for a weekly cash view."
license: MIT
---

# 13-Week Cash Flow Forecast

A monthly runway model answers "how long do we have". A 13-week forecast answers "what is in the bank every Friday for the next quarter". It is the tool for tight months, because a company can be fine on a monthly average and still miss a payroll date in week 3. This skill builds the forecast in weeks, from real due dates, and keeps it honest by comparing it with what actually happened. The agent builds the sheet. It does not pay, delay or chase anything without the founder saying so.

## Why weekly and why 13

Thirteen weeks is one quarter. It is short enough that most receipts and payments can be named one by one, and long enough to see a crunch coming in time to act. Weekly buckets matter because the big outflows (payroll, rent, tax) land on specific days, and a month view averages them away.

## Information to gather

- Opening cash in every account on the forecast start date, from the bank.
- Open customer invoices: customer, amount, due date, and how late this customer usually pays.
- Expected new invoices over the 13 weeks, with payment terms.
- Payroll dates and amounts, including payroll taxes and pension or benefit payments that go out on different days.
- Supplier bills due, rent dates, loan payments, tax and sales tax or VAT dates. Tax dates and rules differ by country; ask the founder or their accountant for the actual calendar rather than assuming one.
- Card payment dates and any subscriptions billed in this period.
- The minimum cash balance the founder wants to keep.

## Layout

One column per week, ending on the same weekday. Rows grouped like this:

```text
opening cash
receipts
  customer A
  customer B
  other receipts
total receipts
payments
  payroll and payroll taxes
  rent
  suppliers (by name for the large ones)
  software and cards
  tax
  loan payments
total payments
net cash flow (receipts - payments)
closing cash  (opening + net)
minimum cash wanted
headroom      (closing - minimum)
```

Closing cash of one week is the opening cash of the next. Highlight any week where headroom is negative.

## Forecast receipts from behaviour, not terms

Invoice terms say when a customer should pay. History says when they do. For each large customer, look at the last few payments and note the typical delay. If a customer on 30-day terms usually pays in 45 days, forecast 45. For small customers, a single overall delay is fine. Never put an invoice in the forecast that has not been agreed with the customer.

## A worked week

Hypothetical numbers. Opening cash for week 4 is 82,000. Receipts expected: customer A 18,000 (due in week 3, usually a week late), others 4,000. Payments: payroll 46,000, payroll taxes 11,000, rent 7,000, suppliers 9,000, cards 3,000.

```text
opening      82,000
receipts     22,000
payments     76,000
net         -54,000
closing      28,000
minimum      40,000
headroom    -12,000
```

Week 4 is a problem even though the month as a whole may be fine. The forecast's job is to show this now, while there are still options.

## Options when a week goes negative

List them for the founder with their costs. Do not act on any of them without the founder's go-ahead, and never contact customers, suppliers or lenders on their behalf without approval.

- Ask a large customer to pay a specific invoice on time, or offer an early payment discount the founder chooses.
- Agree a later date with a supplier before the due date, not after missing it.
- Move a discretionary payment such as a marketing spend or a hardware purchase.
- Draw on an existing credit facility, if there is one and its terms allow it.
- Do not plan to delay payroll or taxes collected for the government. In many countries that carries penalties and can create personal liability for directors; the founder should take local advice before considering it.

## Keep it honest each week

Every week, before rolling forward:

1. Put the actual closing balance from the bank next to the forecast for the week just ended.
2. Explain each variance bigger than a level the founder picks: timing (it will still come) or permanent (it will not).
3. Drop the finished week, add a new week 13, and update the remaining weeks.

Track forecast accuracy over time. If receipts are always late against the forecast, the payment delay assumptions are too optimistic and should be lengthened.

## Handing it over

Deliver the sheet, the list of weeks with negative headroom, the assumptions for each large customer and payment, and the variance notes. If the forecast is going to a lender or a board, suggest the founder's accountant review the opening balances and tax dates first.
