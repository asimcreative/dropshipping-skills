---
name: late-order-handling
description: "Handles dropshipping orders that are late, stuck, lost or wrongly marked delivered: reads tracking statuses, decides when to wait, chase, reship or refund using rules set in advance, gets carrier and supplier claims opened, and drafts updates to the customer before they open a dispute. Use when someone says \"tracking has not updated in days\", \"order stuck in customs\", \"package marked delivered but not received\", \"lost package\", \"should I reship or refund\", \"customer says order never arrived\", or has a growing list of late orders."
license: MIT
---

# Late, Stuck and Lost Dropshipping Orders

A late parcel costs little if the customer hears from the store first, and a lot if they hear nothing and file a payment dispute. This skill sorts late orders by what the tracking says, applies rules the user sets once, and drafts messages to the customer, the supplier and the carrier. The aim is to resolve each case before the customer feels ignored.

## Set the rules once

With the user, write down:

- The promised delivery window per country and method, from the shipping-time-estimate skill.
- How many days past that window before the store contacts the customer without being asked.
- How many days with no tracking movement count as "stalled".
- When the store offers a reship, a refund, or a choice.
- Who pays: what the supplier agreed to cover for lost or damaged parcels.

Write it as a table so the same case gets the same answer every time.

## Read the tracking

| Status | What it usually means | First action |
| --- | --- | --- |
| Label created, no scans | Supplier has not handed it over | Chase supplier today |
| In transit, no update for many days | Line haul between countries, or a backlog | Check destination carrier site with the same number |
| Arrived in destination, then nothing | Customs hold or local hand-off | Look for a local tracking number, check for duty demand |
| Customs hold or duty requested | Paperwork or unpaid charges | Tell the customer what is needed and who pays, per policy |
| Delivery attempted, held at pickup point | Customer missed it | Send pickup details and the deadline |
| Returned to sender | Address problem, refused, or unclaimed | Contact customer, decide reship or refund |
| Delivered, customer says no | Neighbour, mailbox, wrong address, or theft | See below |

Statuses differ by carrier. When unsure, ask the user to paste the full tracking history.

## Delivered but not received

1. Ask the customer, kindly, to check with neighbours, the building's mail room and other household members, and to wait one more business day.
2. Get the carrier's proof of delivery if they offer it: photo, GPS point, signature.
3. Compare the delivery address in tracking with the address on the order.
4. If the evidence is weak, open a claim with the carrier or supplier and decide reship or refund by the rules.

Never accuse the customer. Some parcels really are misdelivered or stolen.

## Messages

**To the customer, before they ask:**

```text
Hi [name], your order [number] is taking longer than our usual [range].
The latest tracking shows [status] on [date]. We are checking with the carrier.
We will update you by [date]. If it has not moved by then, we will [reship / refund / offer a choice].
```

**To the supplier:** use the supplier-message-writer skill. Include the order, the tracking history and the request.

**To the carrier:** follow the carrier's claim process and deadlines, which differ by carrier. Often only the sender (the supplier) can file. Ask the supplier to do it and keep the claim number.

## Reship or refund

- **Reship** keeps the sale when stock and time allow and the customer still wants the item. Cost it as a second landed cost.
- **Refund** ends the case when the customer has waited too long or prefers it. A refund before a dispute avoids the dispute fee.
- Offer the choice when both are fine for the store.
- If the customer has already opened a payment dispute, do not refund outside it before reading the provider's rules. A separate refund plus a lost dispute can pay the customer twice. Handle it through the chargeback-response skill.

Check whether the original parcel can still arrive. If it does after a reship, decide with the user whether to ask the customer to return it or let it go.

## Watch the pattern

Log every late order with supplier, method, country and cause. Several stalls from one supplier or route are a supplier problem, not bad luck. Feed it into the supplier-vetting-checklist switch rules.

Sending messages, refunding and reshipping all need the user's approval first. Draft and propose; let the user decide and act.
