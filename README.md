# Startup Finance Skills: 17 agent skills for founders who need a true runway date, clean metrics, a cap table that adds up and a raise they can explain

**Startup Finance Skills is a free, open-source collection of 17 agent skills for founders who run the numbers of an early-stage company: runway and burn, cash forecasts, unit economics, budgets, fundraising documents, cap tables, SAFEs and term sheets. Each skill is a SKILL.md file that teaches an agent what to collect first, how to calculate step by step, the traps that make startup numbers wrong and what to check before anything reaches an investor or a board. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/startup-finance-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/startup-finance-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/startup-finance-skills/)**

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
| [board-finance-pack](skills/board-finance-pack/SKILL.md) | Prepares the finance section of a startup board meeting: budget versus actual with variance explanations, cash and runway, key metrics, forecast changes and the decisions the board is asked to make. |
| [burn-rate-breakdown](skills/burn-rate-breakdown/SKILL.md) | Calculates gross and net burn from bank exports or books, sorts spending into clear categories, separates one-off items from the run rate, and shows which costs drive the burn. |
| [cap-table-builder](skills/cap-table-builder/SKILL.md) | Builds or cleans up a startup capitalisation table from the company's legal documents, showing every holder, share class, option, SAFE and note on a basic and a fully diluted basis, and reconciles it to the share register. |
| [cash-forecast-13-week](skills/cash-forecast-13-week/SKILL.md) | Builds a rolling 13-week cash forecast by week, from opening bank balance, expected receipts by customer and payments by due date, then compares it with actuals each week. |
| [dilution-round-modeler](skills/dilution-round-modeler/SKILL.md) | Models a priced equity round step by step: pre-money and post-money valuation, price per share, new shares issued, the option pool increase and who it dilutes, SAFE conversion and the before-and-after cap table. |
| [due-diligence-data-room](skills/due-diligence-data-room/SKILL.md) | Plans and organises a fundraising data room: the folder structure, which documents go in at each stage, a gap list, naming rules, access control and a question log, so investor due diligence runs quickly. |
| [fundraising-amount-planner](skills/fundraising-amount-planner/SKILL.md) | Works out how much a startup should raise by tying the amount to milestones, the cost to reach them, a time buffer and the dilution the founders accept, then checks the plan against the current runway. |
| [investor-update-writer](skills/investor-update-writer/SKILL.md) | Drafts a monthly or quarterly investor update with the same key numbers every time, honest highlights and lowlights, cash and runway, and specific asks, from the founder's data and notes. |
| [operating-budget-builder](skills/operating-budget-builder/SKILL.md) | Builds a 12 to 18 month operating budget for an early-stage company from a headcount plan, fully loaded salary costs, revenue drivers and non-people spending, and links it to cash and runway. |
| [option-pool-sizing](skills/option-pool-sizing/SKILL.md) | Sizes an employee option pool from the actual hiring plan rather than a rule of thumb, drafts a grant framework by role level, and explains vesting, cliffs, exercise price and what an option grant is worth in plain words for employees. |
| [pitch-deck-financials](skills/pitch-deck-financials/SKILL.md) | Prepares the financial and traction slides of a startup pitch deck (traction chart, key metrics, revenue projection, the ask and use of funds) so every number is defined, sourced from the founder's data and consistent with the model behind it. |
| [runway-calculator](skills/runway-calculator/SKILL.md) | Works out how many months of cash a startup has left from real bank balances and a month-by-month burn, not one average, and finds the date cash hits the minimum the founder will accept. |
| [runway-extension-plan](skills/runway-extension-plan/SKILL.md) | Builds a plan to extend runway when cash is short: ranks every cost and revenue lever by cash saved, speed and harm, models the new runway date, and sets triggers for deeper action, without the agent cutting anything itself. |
| [saas-metrics-definitions](skills/saas-metrics-definitions/SKILL.md) | Sets clear, written definitions for subscription metrics (MRR, ARR, logo churn, revenue churn, net revenue retention, gross revenue retention, burn multiple) and calculates them from a customer list so the same number comes out every month. |
| [safe-conversion-calculator](skills/safe-conversion-calculator/SKILL.md) | Calculates how SAFEs and convertible notes turn into shares at a priced round, using the valuation cap, discount, interest and the exact capitalisation definition in each document, and shows the effect on founder ownership. |
| [term-sheet-explainer](skills/term-sheet-explainer/SKILL.md) | Explains a venture term sheet clause by clause in plain words (valuation, liquidation preference, participation, anti-dilution, board seats, protective provisions, vesting, pro rata), models what each one means in money at different exit values, and lists questions for the founder's lawyer. |
| [unit-economics-check](skills/unit-economics-check/SKILL.md) | Calculates customer acquisition cost, contribution margin, lifetime value and CAC payback from the founder's own data, with clear definitions, cohort checks and the common ways these numbers get inflated. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| When do we actually run out of money? | [runway-calculator](skills/runway-calculator/SKILL.md) |
| How much should we raise in this round, and when should we start? | [fundraising-amount-planner](skills/fundraising-amount-planner/SKILL.md) |
| We have three SAFEs. How much of the company have we already sold? | [safe-conversion-calculator](skills/safe-conversion-calculator/SKILL.md) |
| An investor sent a term sheet and I do not understand the liquidation preference. | [term-sheet-explainer](skills/term-sheet-explainer/SKILL.md) |
| Our CAC and LTV numbers look great, but I am not sure they are right. | [unit-economics-check](skills/unit-economics-check/SKILL.md) |
| We need to cut burn and do not know where to start. | [runway-extension-plan](skills/runway-extension-plan/SKILL.md) |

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

Take cash you can actually use (bank balance minus money you must hold or refund) and project it month by month with planned costs and contracted revenue, then find the month it drops below the minimum balance you want to keep. Dividing cash by last month's burn is a quick check, but it hides hires, annual bills and late payments.

### What is the difference between gross burn and net burn?

Gross burn is all the operating cash a company pays out in a month. Net burn is gross burn minus cash received from customers and other operating income. Fundraising proceeds and loans are financing, so they are not subtracted.

### What is the difference between pre-money and post-money valuation?

Pre-money is the value agreed for the company before the new investment; post-money is pre-money plus the new money. A new investor's ownership is their investment divided by the post-money valuation, as long as the option pool and any conversions are counted inside the pre-money.

### How does a SAFE convert into shares?

At a priced round, a SAFE usually converts at the lower of a price set by its valuation cap and a price set by its discount to the round price. The exact share count depends on whether the cap is pre-money or post-money and on how the document defines the company's capitalisation, so read the signed document.

### What does a 1x non-participating liquidation preference mean?

When the company is sold, the investor can take either the amount they invested or their percentage of the sale as if they held common shares, whichever is larger, but not both. Participating preferred takes its money back and then also shares in what is left.

### How big should an option pool be?

Size it from the hires you plan before the next round, with a grant range for each level and a reserve, rather than from a fixed percentage. A pool larger than the plan needs dilutes founders for hires that may never happen, especially when it is added inside the pre-money.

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
