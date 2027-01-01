# Startup Finance Skills: 17 agent skills for founders who need runway, burn rate, cash flow forecasts, unit economics, cap tables, SAFEs and term sheets

**Startup Finance Skills is a free, open-source collection of 17 agent skills for founders who run the numbers of an early-stage company: a runway calculator, burn rate, a 13-week cash flow forecast, SaaS metrics, CAC and LTV, an operating budget, cap tables, SAFE conversion, dilution, term sheets, investor updates and board packs. Each skill is a SKILL.md file that teaches an agent what to collect first, how to calculate step by step with worked examples, the traps that make startup numbers wrong and what to check before anything reaches an investor or a board. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/startup-finance-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/startup-finance-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/startup-finance-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills are for education and planning. They are not financial, legal, tax or investment advice. Rules on equity, employment, tax and securities differ by country and change over time; check official sources and confirm important decisions with a qualified lawyer, accountant or tax adviser.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/startup-finance-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/startup-finance-skills --skill runway-calculator
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/startup-finance-skills
/plugin install startup-finance-skills@startup-finance-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [board-finance-pack](skills/board-finance-pack/SKILL.md) | Prepares the finance section of a startup board meeting: a summary page, budget versus actual with variance explanations, cash and runway, key metrics, a forecast update and one page per decision the board must approve. |
| [burn-rate-breakdown](skills/burn-rate-breakdown/SKILL.md) | Calculates gross burn, net burn and run-rate burn from bank exports or the books, sorts spending into a few clear categories, separates one-off items and shows which costs really drive the burn. |
| [cap-table-builder](skills/cap-table-builder/SKILL.md) | Builds or cleans up a startup capitalization table from the signed legal documents: every holder, share class, option grant, SAFE, note and warrant on a basic and a fully diluted basis, with an event log and a check against the share register. |
| [cash-forecast-13-week](skills/cash-forecast-13-week/SKILL.md) | Builds a rolling 13-week cash flow forecast by week, from the opening bank balance, receipts by customer based on how they really pay and payments by due date, then compares it with actuals every week. |
| [dilution-round-modeler](skills/dilution-round-modeler/SKILL.md) | Models a priced equity round step by step: pre-money and post-money valuation, price per share, new shares, the option pool increase and who pays for it, SAFE conversion and the before-and-after cap table. |
| [due-diligence-data-room](skills/due-diligence-data-room/SKILL.md) | Plans and organizes a fundraising data room: numbered folders, which documents go in at each stage, a gap list, file naming rules, access control and a question log, so investor due diligence runs quickly. |
| [fundraising-amount-planner](skills/fundraising-amount-planner/SKILL.md) | Works out how much a startup should raise by tying the amount to milestones, the month-by-month cost to reach them, a time buffer and the time the next raise takes, then checks dilution and the latest date to start raising. |
| [investor-update-writer](skills/investor-update-writer/SKILL.md) | Drafts a monthly or quarterly investor update email with the same key numbers every time, honest highlights and lowlights, cash and runway, and specific asks, from the founder's data and notes. |
| [operating-budget-builder](skills/operating-budget-builder/SKILL.md) | Builds a 12 to 18 month operating budget for an early-stage company from a headcount plan, fully loaded employee costs, revenue drivers and non-people spending, and links it to cash and runway with a cautious scenario. |
| [option-pool-sizing](skills/option-pool-sizing/SKILL.md) | Sizes an employee stock option pool from the real hiring plan instead of a rule of thumb, drafts a grant framework by role level, and explains vesting, cliffs, exercise price and what an option grant could be worth in plain words. |
| [pitch-deck-financials](skills/pitch-deck-financials/SKILL.md) | Prepares the financial and traction slides of a startup pitch deck (traction chart, key metrics, revenue projection, the ask and use of funds) so every number is defined, sourced from the founder's data and consistent with the model behind it. |
| [runway-calculator](skills/runway-calculator/SKILL.md) | Works out how many months of cash a startup has left from real bank balances and a month-by-month cash plan, not one average, and finds the month cash falls below the minimum the founder will accept. |
| [runway-extension-plan](skills/runway-extension-plan/SKILL.md) | Builds a plan to extend runway when cash is short: ranks every cost and revenue lever by cash saved, speed and harm, models the new runway date with one-off costs included, and sets triggers for deeper action. |
| [saas-metrics-definitions](skills/saas-metrics-definitions/SKILL.md) | Writes clear definitions for subscription metrics (MRR, ARR, logo churn, revenue churn, net revenue retention, gross revenue retention, burn multiple) and calculates them from a customer-level list, so the same number comes out every month. |
| [safe-conversion-calculator](skills/safe-conversion-calculator/SKILL.md) | Calculates how SAFEs and convertible notes turn into shares at a priced round, using the valuation cap, discount, interest and the exact capitalization definition in each signed document, and shows the effect on founder ownership. |
| [term-sheet-explainer](skills/term-sheet-explainer/SKILL.md) | Explains a venture capital term sheet clause by clause in plain words (valuation, liquidation preference, participation, anti-dilution, board seats, protective provisions, vesting, pro rata), models the payout at different exit values and lists questions for the founder's lawyer. |
| [unit-economics-check](skills/unit-economics-check/SKILL.md) | Calculates customer acquisition cost, contribution margin, lifetime value and CAC payback from the founder's own data, with written definitions, a cohort check and the common ways these numbers get inflated. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| When do we actually run out of money? | [runway-calculator](skills/runway-calculator/SKILL.md) |
| Can we make payroll in the next few weeks? | [cash-forecast-13-week](skills/cash-forecast-13-week/SKILL.md) |
| How much should we raise in this round, and when should we start? | [fundraising-amount-planner](skills/fundraising-amount-planner/SKILL.md) |
| We have three SAFEs. How much of the company have we already sold? | [safe-conversion-calculator](skills/safe-conversion-calculator/SKILL.md) |
| An investor sent a term sheet and I do not understand the liquidation preference. | [term-sheet-explainer](skills/term-sheet-explainer/SKILL.md) |
| Our CAC and LTV numbers look great, but I am not sure they are right. | [unit-economics-check](skills/unit-economics-check/SKILL.md) |

## Who it is for

For founders, early finance hires and operators at startups who do not yet have a full finance team, and for advisers who help them. You get skills that build runway month by month from real bank data, define metrics once so every report agrees, size a raise from milestones, model dilution and SAFE conversion before signing, keep a cap table that matches the legal record, and write investor updates and board packs people can act on. The agent calculates, drafts and explains; it never moves money, sends documents or signs anything for you.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the runway-calculator skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### How do you calculate startup runway?

Take cash you can actually use (bank balance minus money you must hold or refund) and project it month by month with planned costs and contracted revenue, then find the month it drops below the minimum balance you want to keep. Dividing cash by average monthly net burn is a quick check, but it hides new hires, annual bills and late payments.

### What is the difference between gross burn and net burn?

Gross burn is all the operating cash a company pays out in a month. Net burn is gross burn minus cash received from customers and other operating income. Money from fundraising and loans is financing, so it is not subtracted.

### What is the difference between pre-money and post-money valuation?

Pre-money is the value agreed for the company before the new investment; post-money is pre-money plus the new money. A new investor owns their investment divided by the post-money valuation, as long as the option pool increase and any SAFE conversions are counted inside the pre-money.

### How does a SAFE convert into shares?

At a priced round, a SAFE usually converts at whichever price gives the holder more shares: the price set by its valuation cap or the round price less its discount. The share count depends on whether the cap is pre-money or post-money and on how the signed document defines the company capitalization, so always work from the document itself.

### What does a 1x non-participating liquidation preference mean?

When the company is sold, the investor takes either the amount they invested or their percentage of the sale as if they held common shares, whichever is larger, but not both. Participating preferred takes its money back and then also shares in what is left.

### What is a 13-week cash flow forecast?

It is a week-by-week view of the bank balance for the next quarter, built from named customer receipts and payments on their real due dates. It shows a cash shortfall in a specific week, such as a payroll date, that a monthly runway model averages away.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/startup-finance-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
