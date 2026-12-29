---
name: break-even-roas-calculator
description: "Works out break-even ROAS, break-even CPA (the most a dropshipping store can pay in ads per sale), target ROAS and profit per order from the sale price and landed cost, handling tax-inclusive prices, shipping charged, average order value and ad platform attribution. Use when someone asks \"what is my break-even ROAS\", \"break-even ROAS formula\", \"how much can I pay per sale\", \"max CPA\", \"is a ROAS of 2 profitable\", \"my ads show a good ROAS but I am not making money\", or wants to know if their ad results make a profit."
license: MIT
---

# Break-even ROAS and Max CPA Calculator for Dropshipping

Paid ads are the biggest cost for most dropshipping stores, and the number people watch, return on ad spend, means nothing until it is compared with the store's own break-even point. This skill finds that point from the store's numbers and explains what an ad report really says about profit.

## Inputs

- Average order value the customer pays, including any shipping charged, and how many units an average order holds.
- Whether shown prices include sales tax or VAT. If they do, the tax is not the store's money; remove it from revenue.
- Landed cost for that average order, from the landed-cost-calculator skill. It must include the problem allowance.
- Any fixed monthly costs the user wants covered (store plan, tools, their own time). These are handled separately below.
- The profit per order the user wants to aim for, if any.

## The formulas

```text
net revenue per order   = order value paid - sales tax or VAT included in it
contribution before ads = net revenue per order - landed cost per order
break-even CPA          = contribution before ads
break-even ROAS         = net revenue per order / contribution before ads
max CPA for a target    = contribution before ads - target profit per order
target ROAS             = net revenue per order / max CPA for a target
```

CPA here means ad spend per purchase. ROAS here is net revenue divided by ad spend. Ad platforms usually compute ROAS from the order value they record, which can include tax and shipping charged. Before comparing a platform ROAS with this break-even figure, convert it to the same revenue basis, or the store will look more profitable than it is. If contribution before ads is zero or negative, the product loses money on every order before a single ad runs. Stop there and fix the price or the costs.

## Worked example

Hypothetical: a store sells at 29.99, price shown without tax, free shipping, one unit per order. Landed cost 13.10.

```text
contribution before ads = 29.99 - 13.10 = 16.89
break-even CPA          = 16.89
break-even ROAS         = 29.99 / 16.89 = 1.78
target profit 5.00      -> max CPA 11.89
target ROAS             = 29.99 / 11.89 = 2.52
```

So a campaign reporting a ROAS of 2.0 is above break-even here but below the target. The same 2.0 would lose money on a product with a thinner margin. Always state ROAS next to the break-even figure for that product.

## Raising the average order

The same ad cost can carry more revenue if orders get bigger. Recalculate with real numbers for each idea:

- Bundles of two or three units, where shipping does not rise in step.
- A second, related product offered at checkout.
- Free shipping above a threshold slightly above the single unit price.

Each one changes landed cost too. Cost the bundle as its own order, do not multiply the single unit figures.

## Reading ad reports honestly

- **Attribution.** Ad platforms count purchases they believe their ads caused, using their own windows and models. Their totals often differ from the store's orders. Compare total ad spend across all channels with total net revenue from the store for the same period. That blended figure is the one that pays the bills.
- **Refunds and chargebacks** arrive after the ad report. When judging a past period, use the real refunds and chargebacks from that period and take the assumed problem allowance out of landed cost. Counting both the allowance and the real refunds charges the same loss twice; counting neither hides it.
- **Small samples.** A few days with a handful of purchases can show any ROAS. Judge on enough orders and days for the number to settle, and say so to the user.
- **Fixed costs.** Break-even per order ignores monthly costs. To cover them, monthly contribution after ads must exceed the fixed total. Show orders per month needed: fixed costs divided by profit per order after ads.

## What to report

Give the break-even CPA, break-even ROAS, the target ROAS if a target was set, the orders per month needed to cover fixed costs, and the assumptions behind each number. Point out the line most likely to be wrong, which is usually the problem allowance or the conversion rate. This is arithmetic on the user's numbers, not a forecast; ad results can come in far below break-even, and the user should test with money they can afford to lose.
