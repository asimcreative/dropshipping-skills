---
name: retail-price-setting
description: "Sets a retail price for a dropshipped product from the cost floor up: landed cost, the margin needed to pay for ads, the price range buyers already see for similar items, free shipping versus charged shipping, bundles and quantity breaks, VAT-inclusive prices, and honest compare-at and discount prices. Use when someone asks \"how much should I sell this for\", \"how to price dropshipping products\", \"what markup should I use\", \"free shipping or charge for it\", \"should I use a compare at price\", or \"my price feels too high\"."
license: MIT
---

# How to Price a Dropshipping Product

Dropshippers often price at a fixed multiple of the supplier price because someone online said so. That ignores shipping, fees, ad cost and what buyers already pay elsewhere. This skill sets a price between a floor the store cannot go below and a ceiling the market will not pay above, then checks that discounts and "was" prices are honest.

## Find the floor

The floor is the lowest price that leaves the margin the store needs.

```text
floor price = (landed cost per order + max ad cost per order + target profit per order)
              / (1 - percentage fees on the sale)
```

Landed cost comes from the landed-cost-calculator skill, but take the percentage payment fee out of it first, because that fee is handled by the divisor. Max ad cost per order is the user's best estimate of what a purchase will cost in ads. A new store has no data, so ask for a cautious assumption and label it. If the user has no idea, show the floor at two or three ad costs so they see how much it moves.

Hypothetical example: landed cost 13.10, of which 0.90 is the 3% part of the payment fee, so 12.20 without it. Assume ads cost 10.00 per purchase and the target profit is 4.00. Floor = (12.20 + 10.00 + 4.00) / 0.97 = 27.01. At an assumed ad cost of 14.00 the floor becomes 31.13. The ad cost assumption moves the floor more than any other line.

Where shown prices include VAT or GST, the floor above is the price before tax. The shown price is the floor times (1 + the tax rate), and because the payment fee is charged on the full amount the customer pays, recompute the fee at that shown price and check the floor still holds. Ask the user for their tax rate from the tax authority or their accountant; do not assume one.

## Find the ceiling

Ask the user to collect what buyers really see:

- The same or a near identical item on marketplaces and other stores, with delivery cost and delivery time noted.
- Branded or better made alternatives and their prices.
- Reviews that mention price ("worth it", "overpriced").

Buyers who can find the same item for much less with faster delivery will not pay much more. A store can charge above the cheapest offer when it gives something real: faster or local delivery, a bundle, better photos and information, a guarantee, original content. Be honest with the user about whether their offer has that.

## Choose a price

- If the floor is above the ceiling, the product does not work as it is. Look at bundles, a cheaper supplier, a lighter shipping method, or drop it.
- If there is room, start near the top of what the offer can justify. It is easier to run a promotion later than to raise a price on returning visitors.
- Round to a price that fits the category and the market's habits. Ask the user what is normal where they sell.

## Shipping: charged or included

Run both versions through the margin math.

- **Included (free shipping):** simpler checkout, higher product price. Works when competitors also include it.
- **Charged:** lower headline price, but the extra cost at checkout causes some buyers to leave.
- **Free above a threshold:** set the threshold a little above the single unit price so a second unit or add-on earns it.

## Bundles and quantity breaks

Price two and three unit bundles so the store's contribution per order rises even after the discount. Cost each bundle with its real shipping weight. Show the per unit price to the buyer clearly.

## Discounts and reference prices

Many places have laws against fake or inflated "was" prices, countdown timers that reset, and claims of limited stock that are not true. A "compare at" price copied from the supplier's or another store's listing is not the store's own former price. The details differ by country. Tell the user:

- A crossed-out reference price should be a price the item was really sold at for a meaningful period, or a clearly labelled real comparison, according to their local rules.
- Do not show fake scarcity or urgency.
- Check the consumer protection authority's guidance for every market they sell to.

## Output

Give the floor (with the assumptions), the market range found, the recommended price and why, the shipping choice, any bundle prices, and the margin math at that price. Changing live prices is the user's job; if the agent has store access, it must ask before editing anything.
