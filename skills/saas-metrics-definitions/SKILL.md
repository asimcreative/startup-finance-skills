---
name: saas-metrics-definitions
description: "Writes clear definitions for subscription metrics (MRR, ARR, logo churn, revenue churn, net revenue retention, gross revenue retention, burn multiple) and calculates them from a customer-level list, so the same number comes out every month. Use when a founder asks \"how do I calculate MRR\", \"ARR vs revenue\", \"churn rate formula\", \"what is net revenue retention\", \"NRR vs GRR\", \"MRR bridge\", or when two reports show different numbers for the same metric."
license: MIT
---

# SaaS Metrics Definitions (MRR, ARR, Churn, NRR)

Subscription metrics only help if everyone means the same thing by them. Teams often count trials, one-off fees or annual prepayments in different ways, then wonder why the dashboard, the investor update and the accountant disagree. This skill writes a short metrics glossary for the company, then calculates each metric from a customer-level list using that glossary. Once the founder agrees the definitions, they stay fixed, and any later change is noted with its date.

## Start from a customer-level table

Ask for one row per customer per month, with the recurring amount billed or contracted for that month, normalised to a monthly figure. From this one table every metric below can be calculated and re-checked.

```text
customer_id  month    mrr
c001         2026-01  500
c001         2026-02  500
c002         2026-01  1,200
c002         2026-02  0
c003         2026-02  300
```

Normalise annual contracts by dividing by 12. Leave out one-off fees (setup, services, hardware) and usage overages unless the founder decides to count a stable minimum commitment. Write that decision down.

## The glossary

```text
MRR            sum of monthly recurring revenue from paying customers at month end
ARR            MRR x 12 (a run rate, not revenue earned in a year)
new MRR        MRR from customers who were not paying last month
expansion MRR  increases from customers who paid last month
contraction    decreases from customers who still pay
churned MRR    MRR from customers who paid last month and pay nothing now
net new MRR    new + expansion - contraction - churned
logo churn %   customers lost in month / customers at start of month
gross revenue retention (GRR)  (start MRR - contraction - churned) / start MRR
net revenue retention (NRR)    (start MRR + expansion - contraction - churned) / start MRR
```

GRR can never be above 100%. NRR can, when existing customers grow more than others leave. For NRR and GRR, measure only customers who were paying at the start; new customers never count in them.

Many companies report NRR over twelve months: take the customers paying a year ago and compare their MRR today with their MRR then. Say which window you use.

## Worked example

Hypothetical month. Start MRR 40,000 from 100 customers. During the month: 6 new customers add 3,000, upgrades add 2,000, downgrades remove 800, 4 customers leave with 1,200 of MRR.

```text
end MRR      = 40,000 + 3,000 + 2,000 - 800 - 1,200 = 43,000
net new MRR  = 3,000
logo churn   = 4 / 100 = 4.0%
GRR (month)  = (40,000 - 800 - 1,200) / 40,000 = 95.0%
NRR (month)  = (40,000 + 2,000 - 800 - 1,200) / 40,000 = 100.0%
ARR          = 43,000 x 12 = 516,000
```

## Efficiency metrics, defined carefully

- **Burn multiple** = net burn in a period / net new ARR in the same period. It says how much cash was spent to add each unit of recurring revenue. Lower is better. It is meaningless when net new ARR is zero or negative; report that case in words.
- **CAC payback** is covered in detail by the unit economics review; keep its definition consistent with that work.
- **Rule of 40** adds revenue growth percent and profit margin percent. Mention it only if the founder's investors use it, and state which growth period and which margin you used.

Investors and benchmark reports use bands for these metrics, and the bands change with the market. Do not quote thresholds from memory. If the founder wants a comparison, ask for the source they trust and cite it.

## Where numbers usually diverge

- ARR reported as total annual contract value, including services. Keep ARR to recurring revenue.
- Customers who have stopped paying but have not been marked as churned. Decide the rule: churned at contract end, at cancellation notice, or after a set number of days unpaid.
- Discounts: use the amount actually billed, not the list price.
- Pauses and free months: count as zero MRR in that month, and decide whether a return is new or reactivation MRR.
- Currency: convert at one stated rate per month, and note that rate changes move MRR without any customer change.
- Accounting revenue differs from MRR because revenue is recognised over time and includes non-recurring items. Do not reconcile them line by line; explain the difference.

## Deliverables

A one-page glossary with each definition and the date it was agreed, a month-by-month table of the metrics, the MRR bridge (start, new, expansion, contraction, churn, end) for each month, and notes on any month where a definition changed. Ask the founder to approve the glossary before the numbers are shared with anyone outside the company.
