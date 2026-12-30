---
name: dilution-round-modeler
description: "Models a priced equity round step by step: pre-money and post-money valuation, price per share, new shares, the option pool increase and who pays for it, SAFE conversion and the before-and-after cap table. Use when a founder asks \"how much dilution will this round cause\", \"how to calculate dilution\", \"pre-money vs post-money valuation\", \"price per share formula\", \"option pool shuffle\", \"how much will I own after the seed round\", or compares term sheets by ownership."
license: MIT
---

# Funding Round Dilution Calculator

Every priced round answers the same arithmetic: how many new shares are created, at what price, and what share of the company each holder has afterwards. The confusing parts are where the option pool increase sits and how earlier SAFEs or notes convert, because both change the founders' ownership more than the headline valuation suggests. This skill walks through the model in a fixed order and shows the before-and-after table. It is a planning tool; the binding numbers come from the signed documents and the lawyers' closing cap table.

## Inputs

- The current fully diluted cap table, with share counts (see the cap table builder).
- Pre-money valuation offered, and whether it is defined to include the new option pool, any SAFE or note conversion, or both. The term sheet should say; if it is unclear, the founder should ask the investor or their lawyer.
- New money: the total investment and how much from each investor.
- The target option pool after the round, as a percent of post-money fully diluted shares.
- All SAFEs and notes with their terms.

## Core arithmetic

```text
post-money valuation = pre-money valuation + new money
price per share      = pre-money valuation / pre-money fully diluted shares
                       (this share count includes the pool increase and converting
                        SAFEs or notes whenever the term sheet puts them in the pre-money)
new investor shares  = new money / price per share
investor ownership   = new money / post-money valuation
```

The last line is a quick check: when the pool and conversions are inside the pre-money, new investors own exactly new money divided by post-money.

## The option pool shuffle

Investors often ask for the pool to be topped up before the round, inside the pre-money. That means the new pool shares count in the pre-money share total, which lowers the price per share. The cost of the new pool then falls on existing holders, not on the new investors.

Solve it like this, for a pool that must be a target percent of post-money shares:

```text
let S  = existing fully diluted shares (including the existing unallocated pool)
let P  = existing unallocated pool shares
let t  = target pool % of post-money
let f  = new investor ownership % = new money / post-money
post-money shares     T = S + pool_increase + investor_shares
target pool shares    = t x T
pool_increase         = t x T - P
investor_shares       = f x T
so T = (S - P) + t x T + f x T   which gives   T = (S - P) / (1 - t - f)
```

## Worked example

Hypothetical round, no SAFEs. Existing fully diluted shares 10,000,000, of which 400,000 is unallocated pool. Pre-money 8,000,000. New money 2,000,000, so post-money 10,000,000 and the investor gets 20%. The investor wants a 10% unallocated pool after the round, inside the pre-money.

```text
S - P            = 9,600,000
1 - t - f        = 1 - 0.10 - 0.20 = 0.70
T (post shares)  = 9,600,000 / 0.70  = 13,714,286
pool after       = 10% x T           = 1,371,429   (increase 971,429)
investor shares  = 20% x T           = 2,742,857
price per share  = 2,000,000 / 2,742,857 = 0.7292
check pre-money  = (T - investor shares) x price = 10,971,429 x 0.7292 = about 8,000,000
```

The founders' 8,000,000 common shares were 80% before the round. After it, they are 8,000,000 / 13,714,286 = 58.3%. If the same pool increase were added after the money (post-money), the founders would keep more. Show both versions so the founder sees what the pool term costs them, and let them raise it in negotiation if they choose.

Round the share counts to whole shares and recheck. Rounding usually moves the price per share in the fourth decimal; the lawyers' closing documents set the final rounding rules.

## SAFEs and notes in the same round

SAFEs and notes usually convert at this round, at a price set by their cap or discount. Convert them before calculating the final table. If the term sheet puts their conversion inside the pre-money, their new shares also dilute existing holders only. Use the SAFE conversion calculator for each instrument, then include the resulting shares in the pre-money share count and solve again. When conversion and the pool depend on each other, solve in a loop until the share counts stop changing, or set the equations up together in the spreadsheet.

## Before and after table

```text
holder          shares before  % before   shares after  % after
founders        8,000,000      80.0%      8,000,000     58.3%
employees       1,600,000      16.0%      1,600,000     11.7%
pool            400,000         4.0%      1,371,429     10.0%
new investor    0               0.0%      2,742,857     20.0%
total           10,000,000     100%       13,714,286    100%
```

In this example, "employees" is granted options. Check that columns add to 100% and that the investor's percent equals new money divided by post-money.

## Comparing offers

When the founder has more than one term sheet, compare the founders' fully diluted ownership after the round, not the headline valuation. A higher pre-money with a larger pool inside it can leave founders with less than a lower pre-money with a smaller pool. Also list the non-price terms (liquidation preference, board seats, protective provisions) next to each, since they matter as much as ownership. The term sheet explainer covers those.

## What to deliver

The before-and-after table, the price per share, the pool calculation, the ownership of each group, and a note of every assumption about what sits inside the pre-money. Tell the founder this is an estimate for decisions, and that their lawyer and the investor's lawyer will produce the closing cap table.
