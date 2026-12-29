---
name: landed-cost-calculator
description: "Works out the full landed cost of one delivered dropshipping order: product price, supplier shipping, packaging and inserts, import duty and VAT or sales tax where the seller pays them, payment and platform fees, currency conversion, app costs per order, and an allowance for refunds, reships and chargebacks. Use when someone asks \"what does this product really cost me\", \"landed cost\", \"total cost per order\", \"dropshipping profit calculator\", \"how much are fees\", \"do I pay customs on dropshipping\", or wants a cost sheet before setting a price."
license: MIT
---

# Dropshipping Landed Cost Calculator per Order

The supplier price is only the first line of what an order costs. Shipping, fees, taxes, conversion and the orders that go wrong all come out of the same sale. This skill builds a cost per order line by line, from the user's own fee pages and invoices, so the margin math later starts from a true number.

## Rules for the numbers

- Never fill a fee, tax rate or duty from memory. Payment fees, platform fees, duty rates, tax rules and import value thresholds differ by country and provider and change over time. Ask the user to open their provider's fee page or a recent invoice and paste the figure.
- Work in one currency, the one the store is paid in. Note the exchange rate used and the date.
- Cost one typical order. If most customers buy two units, cost a two unit order as well.

## Cost lines

| Line | What it covers | Where the number comes from |
| --- | --- | --- |
| Product | Supplier unit price for the variant | Supplier quote or order history |
| Supplier shipping | Charge for the shipping method customers get | Supplier shipping table for the destination |
| Packaging and inserts | Custom box, card, branded tape | Supplier quote |
| Agent or service fee | Per order fee if a sourcing agent is used | Agent agreement |
| Import duty | Duty on the goods, if the seller pays it | Customs authority tariff lookup for the product code and origin |
| Import tax (VAT, GST, sales tax) | Tax collected at import or on the sale | Tax authority guidance; ask an accountant |
| Customs or carrier handling fee | Fee for clearing the parcel | Carrier's fee page |
| Payment fee | Percentage plus fixed amount per payment | Payment provider fee page |
| Currency conversion | Spread or fee for converting payouts or paying suppliers | Provider fee page, bank statement |
| Platform fee per order | Transaction fees charged by the store or marketplace | Plan page |
| Apps per order | Monthly app costs divided by expected monthly orders | App invoices |
| Problem allowance | Refunds, reships and chargebacks spread over all orders | The user's own history; see below |

Mark each line as known, estimated or unknown. An unknown line is a reason not to launch yet, not a zero.

## Who pays import charges

This decides a lot. If the store sells on terms where the customer pays duty and tax on delivery, the customer may refuse the parcel or ask for a refund, and that cost returns to the store. If the seller collects tax at checkout and pays it, it is a cost or a pass-through the store must handle correctly. Some countries require foreign sellers to register for tax collection, and some have lowered or removed the value below which small parcels enter free. Tell the user to check the current rules with the customs and tax authorities of every destination country, and to speak to an accountant before choosing.

## The problem allowance

Orders that go wrong are a real cost of every order. Estimate it as:

```text
allowance per order = (refund rate x average amount refunded)
                    + (reship rate x reship cost)
                    + (chargeback rate x (chargeback amount + chargeback fee))
```

Rates are shares of all orders, written as decimals (2% is 0.02). Ask the user whether their payment provider returns the original payment fee when an order is refunded; many keep it, and then it belongs in the refund cost. A reship costs a second product and shipping charge, not a second sale. Use the user's own past rates if they have them. A new store has no history, so ask the user to choose a cautious assumption and label it as an assumption.

## Worked example

Hypothetical numbers, in store currency, for one unit:

```text
product                     6.00
supplier shipping           4.50
insert card                 0.20
payment fee (say 3% + 0.30 on a 29.99 sale)   1.20
platform transaction fee    0.00  (none on this plan)
apps (60 per month / 300 orders)              0.20
problem allowance (assumed) 1.00
duty and import tax         paid by customer on these terms, see note
-----------------------------------------
landed cost per order      13.10
```

Check the sum: 6.00 + 4.50 + 0.20 + 1.20 + 0.00 + 0.20 + 1.00 = 13.10. The payment fee line is 3% of 29.99 (0.90) plus 0.30, so it changes whenever the price changes; recompute it at the final price. Note for the user: under customer-pays terms some parcels will be refused, so the allowance may need to be higher.

## Hand-off

Give the user the table with every line, its source, and whether it is known or assumed. Pass the total to the break-even-roas-calculator skill and the retail-price-setting skill. Suggest a recheck whenever a supplier, carrier, provider or plan changes, and at least every few months.
