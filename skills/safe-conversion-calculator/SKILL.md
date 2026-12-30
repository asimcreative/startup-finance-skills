---
name: safe-conversion-calculator
description: "Calculates how SAFEs and convertible notes turn into shares at a priced round, using the valuation cap, discount, interest and the exact capitalization definition in each signed document, and shows the effect on founder ownership. Use when a founder asks \"how does a SAFE convert\", \"post-money SAFE vs pre-money SAFE\", \"valuation cap and discount example\", \"SAFE dilution calculator\", \"how much of the company did our SAFEs buy\", or plans another SAFE before a round."
license: MIT
---

# SAFE Note Conversion Calculator

SAFEs and convertible notes let a startup raise money now and set the share price later. Because nothing converts until a priced round, founders often lose track of how much of the company they have already promised. This skill reads the terms of each instrument, calculates its conversion price and share count for a given round, and shows founders their ownership after all of them convert. The documents control: standard templates exist in several versions, and companies edit them, so every calculation starts from the text the founder actually signed.

## Read each document for these terms

Build a table with one row per instrument:

```text
holder | type | amount | cap | cap type | discount | interest | maturity | MFN | pro rata | date
```

- **Type.** SAFE or convertible note. Notes are debt: they carry interest and a maturity date. SAFEs normally have neither.
- **Cap type.** Whether the cap is pre-money or post-money. This changes the result a lot. The document title or the definitions section usually says; if not, ask the founder's lawyer.
- **Discount.** Check how it is written. Some documents state a discount (20% off the round price); others state a discount rate (80% of the round price). These mean the same thing but are easy to misread.
- **Capitalisation definition.** The section that says which shares count when computing the conversion price: options, the unallocated pool, the pool increase in the new round, other SAFEs and notes. Copy this definition into the working notes.
- **MFN.** A most favoured nation clause may let a holder take better terms from later instruments.

## Conversion price: take the better of the two

Most instruments convert at whichever price gives the holder more shares, meaning the lower price.

```text
cap price      = valuation cap / capitalisation (as the document defines it)
discount price = round price per share x (1 - discount)
conversion price = lower of cap price and discount price
shares         = amount converting / conversion price
amount converting = SAFE: purchase amount
                    note: principal + accrued interest (if the note says interest converts)
```

If an instrument has only a cap, or only a discount, use the one it has.

## Post-money cap: the ownership shortcut

For a post-money SAFE, the capitalisation used for the cap price usually includes all converting SAFEs and the existing pool, but not the new money in the round, and often not a pool increase made as part of that round. Check the definition in the signed document. That gives a useful shortcut, when the cap price is the one that applies:

```text
holder ownership just before the new money = amount / post-money cap
```

Several post-money SAFEs that all convert at their caps each take their own percentage, and together they dilute only the existing holders, not each other. A pre-money cap works differently: the SAFE holders dilute each other and the price depends on how many other SAFEs convert, so the shortcut does not apply.

## Worked example

Hypothetical. Founders hold 9,000,000 shares and the pool is 1,000,000, so existing capitalisation is 10,000,000. Two post-money SAFEs:

```text
SAFE A  200,000  post-money cap 4,000,000  discount 20%
SAFE B  300,000  post-money cap 6,000,000  no discount
```

Ownership on the cap, before the new money: A = 200,000 / 4,000,000 = 5%. B = 300,000 / 6,000,000 = 5%. Existing holders keep 90%. So capitalisation including SAFE shares is 10,000,000 / 0.90 = 11,111,111. Cap price for A = 4,000,000 / 11,111,111 = 0.360. Cap price for B = 6,000,000 / 11,111,111 = 0.540.

Now a priced round at 0.80 per share. A's discount price = 0.80 x 0.80 = 0.64, higher than its cap price 0.36, so A converts at 0.36 and gets 555,556 shares. B's cap price 0.54 is below 0.80, so B gets 555,556 shares. Both are about 5% of the 11,111,111 shares before the new money is added.

If the round price were 0.40 instead, A's discount price would be 0.32, which is lower than its cap price, so A would convert at 0.32 and get 625,000 shares. B's cap price 0.54 would be above the round price; B would convert at the round price of 0.40 (check the document, which normally says the holder gets the round price if it is lower than the cap price), giving 750,000 shares. Once any SAFE converts at a discount or round price instead of its cap, the shortcut above stops working: that SAFE holds a different percentage, and because a post-money SAFE usually counts the other converting SAFEs in its capitalization, the cap prices of the others move too. Recalculate the whole stack. In a real round the price per share is usually set from a pre-money valuation whose share count includes these converted shares, so the price and the SAFE share counts depend on each other. Solve them together as described in the dilution round modeler.

## Notes need two more checks

- Accrued interest: calculate from the issue date to the conversion date with the rate and method the note states (simple or compound).
- Maturity: if the note reaches its maturity date before a round, the document says what happens, which may be repayment, conversion at a set price, or an extension by agreement. Flag notes that are near maturity, as they can become a negotiation with the holder.

## Before raising another SAFE

Show the founder a "stack" view: all outstanding SAFEs and notes, the ownership each takes on the cap, and the founders' ownership after all of them convert, before any new round money. Then add the proposed new SAFE and show the change. This is the moment founders most often realise how much they have already sold.

## Limits of this calculation

Exact conversion depends on the closing documents of the priced round, how the round's lawyers apply each definition, rounding rules and any side letters. The result here is an estimate for planning and negotiation. Tax treatment of SAFEs and notes differs by country, and some countries have their own forms of these instruments. Tell the founder to confirm terms and numbers with their lawyer, and tax questions with a tax adviser.
