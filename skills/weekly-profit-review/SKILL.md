---
name: weekly-profit-review
description: "Runs a weekly profit and loss review for a dropshipping store from real records: payouts, refunds, chargebacks, supplier charges, ad spend across every channel, apps and fees, then true profit per order and per product, with a cash timing check for payout holds and supplier pre-payment. Use when someone asks \"am I actually making money\", \"my store shows sales but my bank is empty\", \"dropshipping profit and loss\", \"which products are profitable\", \"blended ROAS\", \"how to track dropshipping profit\", or wants a simple weekly money report."
license: MIT
---

# Dropshipping Weekly Profit and Loss Review

Store dashboards show sales. Ad dashboards show their own version of return. Neither shows profit. Many dropshippers find out months later that strong sales hid losses in refunds, chargebacks or ads. This skill builds a short weekly report from the records that actually move money, so the user sees profit per product while there is still time to act.

## Sources to pull each week

Use the same seven-day window for every source, in one currency, with the exchange rate noted.

- Store or marketplace: gross sales, discounts, shipping charged, taxes collected, refunds issued.
- Payment provider: fees, chargebacks and their fees, any reserve or held amount.
- Supplier or agent: every charge for orders, reships and samples.
- Every ad account and any influencer or content payments.
- Apps, subscriptions and tools, as a weekly share.
- Bank statement, to confirm what really came in and went out.

If a figure cannot be found, mark it missing and say how that weakens the result. Do not fill gaps with estimates without labelling them.

## The weekly sheet

```text
gross sales (excluding tax collected)
- discounts
+ shipping charged
- refunds
= net revenue

- supplier charges (product + shipping + reships)
+ supplier credits and refunds received
- payment fees
- chargebacks and chargeback fees
- other per order costs (packaging, agent fees)
= contribution before ads

- total ad spend, all channels
= contribution after ads

- fixed costs share (apps, plan, tools)
= profit for the week
```

Check how the store report defines gross sales before subtracting: if it is already after discounts, do not take discounts off again. Take refunds off without the tax part when gross sales exclude tax.

Also show: orders, net revenue per order, profit per order, and blended ROAS (net revenue divided by total ad spend). Compare blended ROAS with a break-even ROAS from the break-even-roas-calculator skill worked out without the problem allowance, because this sheet already takes off the real refunds and chargebacks.

## Matching orders to costs

Supplier charges and refunds do not always land in the same week as the sale. Two ways to handle it:

- **Cash view:** take each cost in the week it was paid. Simple, matches the bank, but lumpy.
- **Order view:** match each cost to the order it belongs to. Better for judging products, more work.

Pick one with the user and keep it. For product decisions, run the order view at least monthly.

## Per product view

For each product, show orders, net revenue, supplier cost, ad spend attributed to it, refunds and chargebacks, and contribution after ads. A store can be profitable overall while one product drains it. Ad spend that cannot be split by product should be shown as a separate line, not spread by guess.

## Cash timing check

Profit and cash differ. Check:

- Payment provider holds or reserves on new or fast growing accounts.
- Payout delays between sale and money in the bank.
- Supplier and ad charges paid before customer money arrives.
- Card limits on ad spend.

Show the user the gap: money out before money in. A store can grow into a cash shortage while every order is profitable.

## What to look for

- Refund or chargeback cost rising as a share of revenue.
- Supplier charge per order drifting up.
- Blended ROAS falling toward or below break-even.
- A product with good sales and negative contribution after ads.

Write three short lines at the end: what changed, the likely cause, and the one action to consider this week. These are observations from the user's numbers, not tax or accounting advice; for tax returns and bookkeeping, the user should work with an accountant who knows their country's rules.
