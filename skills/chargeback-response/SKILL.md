---
name: chargeback-response
description: "Prepares a response to a payment dispute or chargeback on a dropshipping order: reads the dispute reason and deadline, decides whether to accept or fight, gathers the evidence that matches item not received, not as described, unauthorised (fraud) or cancelled claims, and writes a short factual rebuttal for the user to submit. Use when someone says \"I got a chargeback\", \"how to win a chargeback\", \"customer filed a dispute with their bank\", \"item not received dispute\", \"fraud chargeback\", \"should I accept this chargeback\", or wants fewer disputes."
license: MIT
---

# Dropshipping Chargeback and Payment Dispute Response

A chargeback takes the sale money back, often adds a fee, and too many of them can get a payment account restricted or closed. Dropshipping attracts disputes because delivery is slow and the seller holds little proof of their own. This skill sorts a dispute by reason, builds the evidence pack the card network or payment provider expects for that reason, and is honest when the store should accept the loss.

## First, the basics of this dispute

Ask the user to open the dispute in their payment provider and copy:

- The reason or reason code the provider shows.
- The response deadline. Deadlines are set by the provider and card networks and can be short. Missing it usually means losing.
- The amount and any fee.
- Whether it is an inquiry (a question before a chargeback) or a full chargeback.

Then gather the order record, customer messages, tracking history, and the policies that were live when the customer bought. Ask whether the store has already refunded this order; a refund plus a lost dispute pays the customer twice.

## Accept or fight

Accept, and learn from it, when:

- The store cannot show delivery to the customer's address for an item not received claim.
- The item really was not as described, or the customer was promised a refund that was never sent.
- The order was fraudulent and shipped anyway.

Fight when the store has evidence that answers the exact reason. Arguing about things the reason does not cover wastes the response. Tell the user that the dispute fee is often kept by the provider even when the store wins, so a small order with weak evidence may not be worth the time. Ask the provider's rules before refunding an order that is already in dispute; some providers block it, and a separate refund can pay the customer twice.

## Evidence by reason

| Reason | Strongest evidence |
| --- | --- |
| Item not received | Tracking showing delivery to the order address, carrier proof of delivery, the delivery window shown at checkout, messages where the store kept the buyer informed |
| Not as described or defective | Product page as it was at purchase, specs, customer's own photos if any, offer of return or replacement made, return policy shown at checkout |
| Unauthorised or fraud | Proof the cardholder made or knew of the purchase. Delivery tracking alone rarely answers a fraud claim, because a fraudster can receive the parcel too. Matching billing and shipping details, address verification and security code results from the provider, past orders by the same customer, customer messages that confirm the order |
| Cancelled or refund not processed | Cancellation request date against supplier dispatch date, the policy shown at checkout, proof of any refund already sent |
| Duplicate | Two distinct orders with separate items, or proof one charge was already refunded |

Use screenshots with dates. Keep files small and labelled, and follow the provider's upload rules.

## Write the response

Keep it short and factual. Reviewers read many of these.

```text
Order [number], placed [date], [amount], for [item], shipped to [address on order].
Dispute reason: [reason].
1. [Fact that answers the reason], see attachment A.
2. [Second fact], see attachment B.
3. [Customer contact history or policy], see attachment C.
We ask that the dispute be resolved in our favour.
```

No insults, no guessing about the customer's motives, no evidence that is not about this order.

## After the dispute

Log every dispute with the reason, product, supplier, country and outcome. Then look for the cause:

- Many "not received": delivery promise too short, tracking not shared, or a weak shipping route. See shipping-time-estimate and late-order-handling.
- Many "not as described": product page or supplier quality. See product-page-writer and sample-order-inspection.
- Many "unauthorised": the fraud screen in order-processing-routine needs tightening.
- Clear store name on card statements helps buyers recognise the charge; ask the user to check how the business name appears.

Provider and card network thresholds for dispute rates, and the programs that apply above them, are set by those companies and can change. Tell the user to read their provider's own documents.

## Submitting

Submitting a dispute response or accepting a chargeback is the user's decision. The agent prepares the evidence list and the text and waits for the user to submit or approve.
