---
name: cap-table-builder
description: "Builds or cleans up a startup capitalization table from the signed legal documents: every holder, share class, option grant, SAFE, note and warrant on a basic and a fully diluted basis, with an event log and a check against the share register. Use when a founder asks \"how do I make a cap table\", \"cap table template\", \"who owns what percentage\", \"fully diluted vs basic ownership\", \"fix our cap table\", or needs an accurate cap table before a fundraise, an option grant or due diligence."
license: MIT
---

# Startup Cap Table Builder

A cap table lists who owns the company and who has the right to own part of it later. It is the document investors check most carefully, because an error here changes what they are buying. This skill builds the table from signed documents, not from memory, and makes the gap between "issued today" and "fully diluted" clear. The agent builds the spreadsheet and points out inconsistencies. The legal record is whatever the company's signed documents and official register say, and the company's lawyer is the one to fix it when they disagree.

## Documents to work from

Ask the founder for each of these, and build only from what is provided:

- Incorporation documents and the share register or stock ledger.
- Every share issue: founder shares, angel or investor share purchases, with dates, number of shares, class and price.
- Founder vesting or restricted share agreements.
- The option or equity incentive plan, the total pool approved, and every grant: holder, number, exercise price, grant date, vesting schedule, exercised, cancelled.
- Every SAFE, convertible note and warrant, with amount, valuation cap, discount, interest and type.
- Board and shareholder approvals for each of the above.

If a grant or issue was promised but not approved and signed, list it separately as "promised, not documented". Do not include it as if it were real. These items are a common diligence problem and should go to the lawyer.

## Table layout

One row per holder per security. Columns:

```text
holder | security | class | issue date | shares or options | price | vesting | status
```

Then a summary by holder and by class:

```text
holder          common    preferred  options   basic %   fully diluted %
founder A       4,000,000                      44.4%     40.0%
founder B       4,000,000                      44.4%     40.0%
angel investor             1,000,000            11.1%     10.0%
employees (granted)                  600,000              6.0%
pool (unallocated)                   400,000              4.0%
total           8,000,000  1,000,000 1,000,000 100.0%    100.0%
```

These numbers are illustrative. Basic ownership uses only issued shares (9,000,000 here, so each founder has 4,000,000 / 9,000,000 = 44.4%). Fully diluted adds all granted options and the unallocated pool (10,000,000 here, so each founder has 40.0%). Rounded percentages may not add to exactly 100.0%; check the share counts, not the percentages.

## Fully diluted: say what is in it

"Fully diluted" is not used the same way by everyone. State which of these are included:

- Issued shares of every class (always).
- Options granted, vested and unvested.
- The unallocated option pool. Investors usually include it.
- Warrants.
- SAFEs and convertible notes. These have no share count until they convert. Show them in a separate section with their terms, and show an "as converted" view only with a stated assumption for the conversion price. The SAFE conversion calculator covers this step.

Write the definition at the top of the sheet.

## Reconcile before trusting it

- Total shares in the table equal the total in the share register and match what is permitted under the company's charter documents.
- Every option grant has a board approval and a grant agreement.
- Options outstanding (granted, not yet exercised, cancelled or expired) plus options exercised plus options still available equal the total pool the board and shareholders approved. Cancelled and expired options go back into "available" only if the plan says so.
- Founder vesting in the table matches the signed vesting agreements.
- Share prices match the signed purchase agreements.

List every mismatch with the documents that disagree. Do not resolve a mismatch by picking the number that looks right.

## Keeping it current

Add an event log tab: each issue, grant, exercise, transfer, cancellation and conversion with its date, document reference and approval. The summary should be calculated from the log, so the table can be rebuilt for any date. This matters during a round, when investors may ask for the cap table as of a specific date or before and after the closing.

## Errors that come up in diligence

- Shares or options promised by email to early staff or advisers but never formally granted.
- Pools that were increased without a recorded approval.
- Departed employees whose unvested options were not cancelled in the records.
- SAFEs missing from the table because they "are not shares yet".
- Using a percentage instead of a share count when an agreement promises equity. Agreements should name a number of shares or options; percentages change with every round.
- A spreadsheet that has been edited by several people with no change log.

## Hand-off

Deliver the cap table with the definition of fully diluted, the event log, the reconciliation results and the list of items for the lawyer. Explain that cap table software or a law firm usually holds the official version, and that any change to ownership needs proper approvals and signed documents, which the agent cannot create on the founder's behalf. Taxes on equity also depend on the country and the holder; for tax questions the founder or holder should ask a qualified tax adviser.
