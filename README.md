# Dropshipping Skills: 18 agent skills for dropshipping stores, from product research and supplier vetting to landed cost, break-even ROAS, delivery times, returns and chargebacks

**Dropshipping Skills is a free, open-source collection of 18 agent skills for running a dropshipping store: product research, supplier vetting, landed cost and break-even ROAS, pricing, honest shipping times, customer service replies, returns, late orders and chargebacks. Each skill is a SKILL.md file that teaches an AI agent the order of work, the traps and the checks for one dropshipping task, using your own numbers instead of guesses. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/dropshipping-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/dropshipping-skills/actions/workflows/ci.yml) [![Skills: 18](https://img.shields.io/badge/skills-18-0c6b4e.svg)](#all-18-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/dropshipping-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills are for education and planning. They are not legal, tax or financial advice, and no method makes a store profitable. Product safety, consumer, import and tax rules differ by country and change; check official sources and talk to a qualified professional before selling. Ad tests can lose the whole budget.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/dropshipping-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/dropshipping-skills --skill product-research-scorecard
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/dropshipping-skills
/plugin install dropshipping-skills@dropshipping-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 18 skills

| Skill | What it does |
| --- | --- |
| [break-even-roas-calculator](skills/break-even-roas-calculator/SKILL.md) | Works out break-even ROAS, break-even CPA (the most a dropshipping store can pay in ads per sale), target ROAS and profit per order from the sale price and landed cost, handling tax-inclusive prices, shipping charged, average order value and ad platform attribution. |
| [chargeback-response](skills/chargeback-response/SKILL.md) | Prepares a response to a payment dispute or chargeback on a dropshipping order: reads the dispute reason and deadline, decides whether to accept or fight, gathers the evidence that matches item not received, not as described, unauthorised (fraud) or cancelled claims, and writes a short factual rebuttal for the user to submit. |
| [customer-reply-templates](skills/customer-reply-templates/SKILL.md) | Builds and uses customer service reply templates for a dropshipping store: where is my order, change or cancel, damaged or wrong item, not as described, sizing, refund status, discount requests and angry customers, with tone rules, what to look up before replying, response targets and when to escalate. |
| [landed-cost-calculator](skills/landed-cost-calculator/SKILL.md) | Works out the full landed cost of one delivered dropshipping order: product price, supplier shipping, packaging and inserts, import duty and VAT or sales tax where the seller pays them, payment and platform fees, currency conversion, app costs per order, and an allowance for refunds, reships and chargebacks. |
| [late-order-handling](skills/late-order-handling/SKILL.md) | Handles dropshipping orders that are late, stuck, lost or wrongly marked delivered: reads tracking statuses, decides when to wait, chase, reship or refund using rules set in advance, gets carrier and supplier claims opened, and drafts updates to the customer before they open a dispute. |
| [order-processing-routine](skills/order-processing-routine/SKILL.md) | Sets up a daily dropshipping order fulfillment routine: pulling new orders, screening for fraud signals and address problems, placing orders with the supplier, checking variants and amounts charged, adding tracking to the store, and logging exceptions, with a checklist and supplier cut-off times. |
| [product-compliance-check](skills/product-compliance-check/SKILL.md) | Screens a product before it is listed for the rules that most often get dropshippers into trouble: product safety marks, children's products and toys, electrical and lithium battery items, cosmetics and supplements, food contact, trademarks and copied designs, carrier restrictions and ad platform policies, for each country the user sells to, and points to the official source for each. |
| [product-page-writer](skills/product-page-writer/SKILL.md) | Writes an honest, clear product description and product page for a dropshipped item: headline, benefit led opening, real specs and measurements, what is in the box, delivery time stated plainly, returns summary, size help, FAQ and image guidance, while cutting claims the seller cannot back up. |
| [product-research-scorecard](skills/product-research-scorecard/SKILL.md) | Scores a dropshipping product idea on demand evidence, competition, margin room, shipping fit, return and damage risk, supplier depth and legal or ad platform restrictions, then gives a test, fix or drop verdict with reasons. |
| [product-test-plan](skills/product-test-plan/SKILL.md) | Writes a capped test plan for launching one dropshipping product with paid ads or organic content: a total budget the user can afford to lose, test length, what to measure at each funnel step, stop, fix and continue rules set in advance, and a results log. |
| [refund-and-return-policy](skills/refund-and-return-policy/SKILL.md) | Writes a refund and return policy and the matching internal process for a dropshipping store: change of mind returns, damaged and wrong items, where returns go when the supplier is overseas, who pays return shipping, refunds without return, timelines, and the consumer rights local law may give buyers regardless of the policy. |
| [retail-price-setting](skills/retail-price-setting/SKILL.md) | Sets a retail price for a dropshipped product from the cost floor up: landed cost, the margin needed to pay for ads, the price range buyers already see for similar items, free shipping versus charged shipping, bundles and quantity breaks, VAT-inclusive prices, and honest compare-at and discount prices. |
| [sample-order-inspection](skills/sample-order-inspection/SKILL.md) | Plans and runs a sample order inspection for a dropshipping product: what to order, how to time each stage of delivery, an unboxing checklist for packing, quality, function, labels and match to the listing, photos and video for the store, and a pass, fix or fail decision. |
| [shipping-time-estimate](skills/shipping-time-estimate/SKILL.md) | Builds an honest dropshipping delivery time from real tracking data: splits processing and transit time, counts business or calendar days the same way everywhere, finds the median and the 90th percentile per destination and shipping method, adds buffers for holidays and peak periods, and writes the delivery line for the product page and shipping policy. |
| [store-launch-checklist](skills/store-launch-checklist/SKILL.md) | Walks a new dropshipping store through a go-live check: business and tax registration questions to confirm locally, required policy and legal pages, contact details, checkout and payment tests, tax and shipping settings, order emails, a full test order from checkout to delivery, and trust signals that are true. |
| [supplier-message-writer](skills/supplier-message-writer/SKILL.md) | Drafts short, clear messages to dropshipping suppliers and sourcing agents: first inquiry and quote request, price and terms negotiation, custom packaging requests, late dispatch chasers, defect and wrong item complaints with evidence, and refund or replacement claims, written so a busy supplier reading in a second language answers fast. |
| [supplier-vetting-checklist](skills/supplier-vetting-checklist/SKILL.md) | Vets a dropshipping supplier or sourcing agent before any orders go through them: business identity, store history and recent reviews, a message test, real processing time, packaging and invoice options, payment terms, defect policy and a sample order, with red flags and a backup supplier plan. |
| [weekly-profit-review](skills/weekly-profit-review/SKILL.md) | Runs a weekly profit and loss review for a dropshipping store from real records: payouts, refunds, chargebacks, supplier charges, ad spend across every channel, apps and fees, then true profit per order and per product, with a cash timing check for payout holds and supplier pre-payment. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I found a product online. Is it worth testing or is it saturated? | [product-research-scorecard](skills/product-research-scorecard/SKILL.md) |
| Is this supplier legit, and how do I know they will ship on time? | [supplier-vetting-checklist](skills/supplier-vetting-checklist/SKILL.md) |
| My ads show a ROAS of 2. Am I making money or losing it? | [break-even-roas-calculator](skills/break-even-roas-calculator/SKILL.md) |
| What delivery time should I put on my product page? | [shipping-time-estimate](skills/shipping-time-estimate/SKILL.md) |
| Tracking says delivered but the customer says they never got it. | [late-order-handling](skills/late-order-handling/SKILL.md) |
| I got a chargeback. Should I fight it or accept it? | [chargeback-response](skills/chargeback-response/SKILL.md) |

## Who it is for

For new and small dropshipping store owners, and for anyone who wants an agent to check their numbers and their promises before customers do. You get skills that score a product on evidence, vet suppliers with a real sample, build a landed cost and a break-even ROAS, set a price with honest discounts, promise delivery times the data supports, run a daily order routine, and handle late parcels, returns and chargebacks. The skills never place orders, send messages, issue refunds or change ad budgets without your approval.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the product-research-scorecard skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### Is dropshipping legal?

Dropshipping as a business model is legal in many countries, but the store is usually treated as the seller, so it is responsible for product safety, honest advertising, consumer rights, tax and import rules in every market it sells to. Those rules differ by country, so check the official authorities and a local professional before you sell; the product-compliance-check and store-launch-checklist skills walk through the questions.

### How do I calculate break-even ROAS for dropshipping?

Break-even ROAS is net revenue per order divided by contribution before ads, where contribution is net revenue minus the full landed cost (product, shipping, fees and an allowance for refunds and chargebacks). For example, with a hypothetical 29.99 sale and 13.10 landed cost, contribution is 16.89 and break-even ROAS is 29.99 / 16.89 = 1.78.

### How do I find a winning dropshipping product?

No method can promise a winner. Score each idea on evidence you collect (demand over time, competition, margin after ads, shipping fit, return risk and legal limits), then run a small test with a loss cap you can afford and stop rules written before you spend.

### How do I find a reliable dropshipping supplier?

Shortlist two to four suppliers for the same product, read their recent negative reviews, test how they answer specific questions, and order a sample with the same shipping method your customers will get. Keep a second supplier that has also passed a sample.

### How long should dropshipping delivery take?

There is no single answer; it depends on the supplier's processing time, the shipping method and the destination. Measure your own delivered orders and show a range that about 9 out of 10 orders meet (the 90th percentile), not the supplier's fastest case.

### Do dropshippers have to accept returns?

In many countries online buyers have legal rights to cancel or to a remedy for faulty goods, and a store policy cannot remove them. The rules differ by country, so check the consumer authority's guidance for every market you sell to and cost your policy before publishing it.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/dropshipping-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
