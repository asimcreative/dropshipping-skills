---
name: product-test-plan
description: "Writes a capped test plan for launching one dropshipping product with paid ads or organic content: a total budget the user can afford to lose, test length, what to measure at each funnel step, stop, fix and continue rules set in advance, and a results log. Use when someone asks \"how much should I spend testing a product\", \"when do I kill a product\", \"how long should I run a test ad\", \"my ads get clicks but no sales\", \"add to carts but no purchases\", or \"is this product a winner or not\"."
license: MIT
---

# Dropshipping Product Testing Plan and Ad Budget

Testing products is where most dropshipping money is lost, usually because the rules for stopping were never written down. Each day a losing test runs on hope costs real money. This skill writes the plan before the first ad: a hard budget, the signals to watch, and the decision for each outcome, so the user judges results against rules made with a cool head.

## Before writing the plan

Confirm these are done; if not, send the user to the skill that covers it.

- The product passed the product-research-scorecard and the product-compliance-check.
- A sample was inspected with the sample-order-inspection skill.
- Break-even CPA and ROAS are known from the break-even-roas-calculator.
- The product page is finished and honest about delivery times.
- Tracking of visits, add to cart, checkout started and purchases works. Ask the user to place a real test order to confirm it.

## Set the budget

Ask the user for the total amount they can lose on this product without harm to rent, debts or savings. That is the test cap. Never suggest borrowing for ad spend. Explain that a test can lose the full cap.

Split the cap across the steps below and write the split down. A common shape is a first step that buys enough traffic to judge the page, then a second step only if the first passes.

## Measure each step of the funnel

A test that "did not work" needs a reason, or the next one repeats the mistake. Log daily:

| Step | Measure | What a weak number points to |
| --- | --- | --- |
| Ad | Impressions, cost per click, click-through rate | Weak creative, wrong audience, or the hook |
| Landing | Visits, time on page, scroll | Slow page, mismatch between ad and page |
| Interest | Add to cart rate | Price, offer, or product appeal |
| Checkout | Checkout started to purchase | Shipping cost or time revealed late, trust, payment options |
| Sale | Purchases, cost per purchase, ROAS | The whole chain |

The agent must not quote "good" benchmark rates as facts. They vary by product, price, country and platform. Compare the user's numbers with their own past tests where possible, and with break-even CPA always.

## Decision rules, written in advance

Fill in the numbers with the user before spending:

```text
Step 1 spend:            [amount]
Stop if:                 spend reaches [amount] with 0 purchases
                         OR add to cart rate below [user's floor] after [N] visits
Fix and retest once if:  clicks are cheap but add to cart is low (page or offer problem)
                         OR add to cart is fine but checkout drops (shipping or trust problem)
Move to step 2 if:       cost per purchase at or below break-even CPA over [N] purchases
Step 2 spend:            [amount]
Scale only if:           cost per purchase stays below target CPA over [N] more purchases
Hard cap for product:    [total amount], never raised during the test
```

Allow at most one fix and retest per product. Endless tweaking is how a cap gets broken.

## Running the test

- Change one thing at a time so the result can be read.
- Do not judge on the first hours. Ad delivery settles over a few days.
- Check results once a day at the same time and log them.
- Watch refund requests and "where is my order" messages from the first buyers. A product that sells but creates complaints is not working.

## Closing the test

Write a short result: spend, purchases, cost per purchase against break-even, the funnel step that failed or held, and the decision. Keep the log; the next test should start from what this one taught. Remind the user that a passed test is not a promise that the product will keep selling, since costs and competition change.

Launching, pausing or raising ad spend is the user's decision and action. If the agent has access to ad accounts, it must ask before changing a budget or a campaign.
