---
name: term-sheet-explainer
description: "Explains a venture capital term sheet clause by clause in plain words (valuation, liquidation preference, participation, anti-dilution, board seats, protective provisions, vesting, pro rata), models the payout at different exit values and lists questions for the founder's lawyer. Use when a founder says \"explain this term sheet\", \"what does 1x non-participating mean\", \"liquidation preference example\", \"weighted average anti-dilution\", \"is this term sheet fair\", or is comparing offers."
license: MIT
---

# Venture Term Sheet Explainer

A term sheet sets the economics and the control of a round before the long legal documents are written. Most of it is standard, a few clauses decide who gets paid what when the company is sold, and a few decide who controls key decisions. This skill reads the founder's term sheet, explains each clause in plain words, shows the money effect with an exit table, and prepares questions for their lawyer. It does not tell the founder to sign or reject, and it is not legal advice. Only a qualified lawyer in the company's jurisdiction can advise on the documents.

## Ask before reading

- Which country and company type the documents are for. Terms and default rules differ by jurisdiction.
- The current cap table and any earlier preferred shares, since existing investors' rights interact with the new ones.
- What the founder cares about most: ownership, control, speed, a particular investor.
- Whether there are other term sheets to compare.

## Read in this order

**1. Economics.** Amount, pre-money valuation and what it includes (pool, conversions), price per share, option pool size. Run the dilution round modeler to get founders' ownership after the round.

**2. Liquidation preference.** What preferred holders receive before common holders when the company is sold or wound up.

- *Multiple*: 1x means they first get back what they invested; higher multiples mean more.
- *Non-participating*: the holder takes either its preference or its share as if converted to common, whichever is more.
- *Participating*: the holder takes its preference and then also shares in what is left. Sometimes there is a cap on the total.
- *Seniority*: whether new preferred is paid before earlier preferred (senior), or alongside it (pari passu).

**3. Anti-dilution.** What happens to the investor's conversion price if a later round is priced lower. Broad-based weighted average adjusts by a formula that takes the size of the new round into account; full ratchet resets the price to the new lower price and is much harsher on founders. Read which one and how the share base is defined. A common form of the weighted average formula, shown here to explain the idea (the term sheet and charter wording control):

```text
new conversion price = old price x (A + B) / (A + C)
A = shares counted as outstanding before the new issue (broad-based counts options and the pool too)
B = shares the new money would buy at the old price
C = shares actually issued in the new round
```

Hypothetical: old price 1.00, A = 10,000,000, a down round raises 1,000,000 at 0.50. B = 1,000,000 / 1.00 = 1,000,000 and C = 1,000,000 / 0.50 = 2,000,000, so the new conversion price is 1.00 x 11,000,000 / 12,000,000 = about 0.917. Under full ratchet it would drop to 0.50. A narrow-based version uses a smaller A, which gives a lower price and more extra shares to the investor. Also check what is excluded from triggering it, such as option grants under the approved pool.

**4. Control.** Board composition and who appoints each seat; protective provisions (actions that need investor approval, such as new share classes, sale of the company, taking on debt); drag-along rights.

**5. Founder terms.** Re-vesting of founder shares, acceleration on a sale, non-compete or exclusivity. Note that enforceability of non-competes varies by place.

**6. Other rights.** Pro rata rights in later rounds, information rights, redemption rights, dividends, no-shop period, expenses the company pays for the investor's lawyers, and which terms are binding before closing (usually confidentiality and no-shop).

## Exit waterfall example

Hypothetical. An investor put in 3,000,000 for 25% as converted, with 1x preference. Founders and others hold 75% as common. No other preferred.

```text
exit value         non-participating         participating (no cap)
                   investor   common         investor   common
2,000,000          2,000,000  0              2,000,000  0
6,000,000          3,000,000  3,000,000      3,750,000  2,250,000
12,000,000         3,000,000  9,000,000      5,250,000  6,750,000
40,000,000         10,000,000 30,000,000     12,250,000 27,750,000
```

How the rows work: non-participating at 12,000,000, converting gives 25% = 3,000,000, equal to the preference, so the investor takes 3,000,000. At 40,000,000 converting gives 10,000,000, more than the preference, so it converts. Participating at 12,000,000: 3,000,000 preference, then 25% of the remaining 9,000,000 = 2,250,000, total 5,250,000.

Build this table for the founder's actual terms and a range of exit values that they consider realistic, including low ones. Low exits are where preferences matter most.

## Questions to prepare for the lawyer

Write a short list keyed to clauses, for example:

- Is the pool increase inside the pre-money, and how large does it need to be for our hiring plan?
- Is the preference 1x non-participating, and how does it rank against earlier investors?
- Which anti-dilution method applies, and what is excluded from it?
- Which actions need investor consent, and is the list limited to major changes?
- What happens to founder vesting and acceleration on a sale?
- Which terms are binding now, and how long is the no-shop?

Phrase them as questions. The agent should not suggest that a term is "standard" or "market" unless the founder provides a reliable current source, because what is common changes over time and by region.

## Comparing two term sheets

Put them side by side clause by clause, then show founders' ownership after the round and the exit table for each. A higher valuation with harsher preference or anti-dilution terms can pay founders less in many realistic outcomes. Present the facts and leave the choice to the founder.

## Ground rules

Never send, sign or reply to anything on the founder's behalf. Do not contact the investor. Keep the term sheet confidential and do not paste its text into any outside service without the founder's permission, as many term sheets include a confidentiality clause. Close every review by recommending the founder go through the term sheet with their own lawyer before signing.
