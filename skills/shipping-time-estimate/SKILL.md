---
name: shipping-time-estimate
description: "Builds an honest dropshipping delivery time from real tracking data: splits processing and transit time, counts business or calendar days the same way everywhere, finds the median and the 90th percentile per destination and shipping method, adds buffers for holidays and peak periods, and writes the delivery line for the product page and shipping policy. Use when someone asks \"what shipping time should I show\", \"how long does dropshipping take to deliver\", \"customers say shipping is too slow\", \"estimated delivery date\", or wants to write a shipping policy."
license: MIT
---

# Dropshipping Shipping Time Estimate from Tracking Data

The delivery time a store shows is a promise. Most complaints, refund requests and disputes in dropshipping start when that promise was a guess or a supplier's best case. This skill builds the number from the store's own delivered orders, uses a figure that most orders beat rather than the average, and writes it in words customers cannot misread.

## Collect the data

For each delivered order, ideally the last 30 or more per destination country and shipping method, get:

- Order date and time.
- Date the supplier handed the parcel to the carrier (first real carrier scan, not label created).
- Delivery date.
- Destination country and region, and the shipping method.

A new store has only sample orders. Use them, but label the estimate as early and recheck when real orders arrive. Supplier claims are a starting point, not data.

## Split the time

```text
processing days = first carrier scan - order date
transit days    = delivery date - first carrier scan
total days      = delivery date - order date
```

Processing is where the supplier is in control and where improvement is often easiest. Transit depends on the carrier and customs. Track both, because the fix for each is different.

Choose business days or calendar days and use the same one everywhere: the data, the product page, the policy and support replies. Mixing them causes "you said 10 days" arguments.

## Use a high percentile, not the average

The average hides the slow orders, and slow orders create the complaints. Sort total days from fastest to slowest and read:

- **Median:** the typical order.
- **90th percentile:** the day by which 9 out of 10 orders arrived.
- **Slowest:** to see how bad the tail is.

Hypothetical example, 20 delivered orders, total business days, sorted: 7, 8, 8, 9, 9, 9, 10, 10, 10, 11, 11, 11, 12, 12, 13, 13, 14, 15, 17, 22. With 20 values the median is the average of the 10th and 11th, both 11, so 11. For the 90th percentile take 0.9 x 20 = 18 and read the 18th value: 15. A promise of "7 to 15 business days" was met by 18 of 20 orders. A promise of "7 to 11" would have been broken for 8 of them.

Do this per country and per shipping method. One store wide number is usually wrong for some customers. With fewer than about 20 delivered orders for a route, the 90th percentile is close to the slowest order you have seen; say the estimate is rough.

## Adjust for known slow periods

Ask the user to add buffer days when:

- The supplier's country has long public holidays or factory closures. Ask the supplier for their closure dates each year.
- The destination has a peak shopping season with carrier backlogs.
- Customs in a destination is known to the user, from their own data, to hold parcels.
- The supplier's processing time has been rising in recent weeks.

Show the adjusted promise on the site during those periods, and put a dated notice on the shipping page.

## Write the promise

Product page, near the price:

```text
Delivery to [country]: usually [median] business days, up to [90th percentile] business days from order.
```

Shipping policy page should state: processing time, transit time by country and method, which days count, how tracking is sent, what happens if a parcel is late or lost, and who pays import charges.

Some countries have consumer rules about stating delivery times, notifying buyers of delays and offering cancellation. For example, the United States has a federal rule on mail and internet order shipping. Ask the user where they sell and tell them to read the current official guidance for each market.

## Keep it current

Recompute every month, or sooner after changing supplier or method. If the 90th percentile moves up, update the site before customers notice. If the agent can edit the site or policy, it shows the new text to the user and changes it only after they agree.
