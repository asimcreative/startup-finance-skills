---
name: unit-economics-check
description: "Calculates customer acquisition cost, contribution margin, lifetime value and CAC payback from the founder's own data, with written definitions, a cohort check and the common ways these numbers get inflated. Use when someone asks \"what is our CAC\", \"how to calculate LTV\", \"LTV to CAC ratio\", \"CAC payback period\", \"do we make money per customer\", \"are our unit economics good\", or prepares unit economics for investors."
license: MIT
---

# Unit Economics Check (CAC, LTV and Payback)

Unit economics asks one question: does each new customer bring in more money than it cost to win and serve them, and how long does that take? The numbers are simple to compute and easy to flatter. This skill computes them from the founder's real data, states every definition, and points out where the result is weaker than it looks. It is analysis for the founder's own decisions, not a promise of future results.

## First, define the unit

Agree what "one unit" is before calculating anything. It can be a customer account, a paying user, an order or a location. Mixed businesses may need more than one unit. Then agree the time window, usually the last three to six months of new customers, and keep both fixed for the whole analysis.

## The core formulas

```text
CAC (blended)    = all sales and marketing spend in the period / new customers in the period
CAC (paid)       = paid acquisition spend / customers from paid channels
gross margin %   = (revenue - cost of revenue) / revenue
contribution per customer per month = monthly revenue per customer x gross margin %
                                      - other variable costs per customer
CAC payback (months) = CAC / contribution per customer per month
monthly churn    = customers lost in month / customers at start of month
LTV (simple)     = contribution per customer per month / monthly churn
LTV : CAC        = LTV / CAC
```

Sales and marketing spend means all of it: salaries of salespeople and marketers, commissions, tools, agencies, events and ads. Leaving out salaries is the most common way CAC gets understated.

## Worked example

Hypothetical inputs. Last quarter: sales and marketing spend 90,000, including 50,000 of team salaries. New customers 60. Average revenue per customer 250 a month. Gross margin 80%. No other variable cost. Monthly churn 3%.

```text
CAC                  = 90,000 / 60          = 1,500
contribution/month   = 250 x 0.80           = 200
CAC payback          = 1,500 / 200          = 7.5 months
LTV (simple)         = 200 / 0.03           = 6,667
LTV : CAC            = 6,667 / 1,500        = 4.4
```

If the founder had left out salaries, CAC would be 40,000 / 60 = 667 and payback 3.3 months. Show both numbers when the founder has been quoting the smaller one, so they see which version investors will ask for.

## Why simple LTV can mislead

- It assumes churn stays the same forever. A 3% monthly churn implies an average life of about 33 months. A company that is two years old has not seen a customer live that long, so the LTV is a projection, not a fact. Say this whenever the implied life is longer than the company's history.
- Low churn on a small, early sample is noisy. A few customers more or less changes it a lot.
- Many teams cap LTV at a fixed number of years, such as three or five, to avoid extreme values. Ask the founder which cap, if any, they want and state it.
- Revenue expansion (customers upgrading) raises LTV, and discounts lower it. Use what customers actually pay.

A widely quoted rule of thumb says LTV should be around three times CAC or more. Treat that as a convention, not a law, and do not present any benchmark band as current unless the founder gives a source they trust. Also check which LTV the ratio uses: one built on revenue instead of contribution, or with no cap on customer life, can make the ratio look several times better than it is. Payback in months is usually the more useful number for a cash-limited startup, because it says how long cash is tied up before each customer pays back.

## Cohort check

Blended averages hide trends. Group customers by the month they joined and track, for each cohort, how many are still paying and how much revenue they bring each month after joining.

```text
cohort   month0  month1  month2  month3
Jan      100%    92%     88%     85%
Feb      100%    90%     84%
Mar      100%    86%
```

If newer cohorts lose customers faster, the blended churn will get worse over time, and today's LTV is too high. If newer cohorts are better, say that too.

## Traps to name in the review

- Counting customers on free trials or heavy discounts as paying.
- Using gross margin that leaves out hosting, payment fees or support staff that grow with customers.
- Blending channels: one cheap organic channel can hide a paid channel that loses money on every customer.
- Using the period's spend against customers who mostly came from earlier spend. For long sales cycles, lag the spend by the typical cycle length.
- Ignoring that CAC usually rises as a company spends more on a channel. The next 60 customers may cost more than the last 60.

## Report format

Give each metric with its formula and inputs, the cohort table, a short list of the weakest assumptions, and two or three questions the data cannot answer yet. Keep the tone factual. If these numbers will go in a fundraising deck, tell the founder to keep the definitions slide ready, because investors will ask how each figure was built.
