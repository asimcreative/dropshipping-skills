---
name: order-processing-routine
description: "Sets up a daily dropshipping order fulfillment routine: pulling new orders, screening for fraud signals and address problems, placing orders with the supplier, checking variants and amounts charged, adding tracking to the store, and logging exceptions, with a checklist and supplier cut-off times. Use when someone asks \"how do I fulfill dropshipping orders\", \"daily order workflow\", \"orders keep going to the wrong address\", \"how to spot fraud orders\", \"tracking not syncing to my store\", or is growing from a few orders a day to many."
license: MIT
---

# Dropshipping Order Fulfillment Daily Routine

Each order passes through the store, the supplier and the carrier, and each hand-off can drop it. Most dropshipping customer problems trace back to a small mistake at fulfilment: a wrong variant, a missing apartment number, a fraud order sent anyway, or tracking never added. This skill writes a fixed daily routine with checks at each hand-off, so orders move the same way every day whether there are five or five hundred.

## Map the current flow first

Ask the user how orders move now:

- Where orders arrive (store platform, marketplace, both).
- How they reach the supplier: manual entry, an automation app, an agent's sheet.
- How tracking comes back and gets into the store.
- Who does each step and at what time of day.
- The supplier's daily cut-off for same day processing, in the user's time zone.

Write the flow as a list of steps with an owner for each. Gaps show up quickly.

## The daily routine

Run once or twice a day at fixed times, before the supplier's cut-off.

1. **Pull new orders.** Note the count.
2. **Fraud screen.** Hold orders that show several of: billing and shipping countries far apart, many orders from one card or email with different names, very large quantities, mismatched name and email, a payment provider risk warning, freight forwarder addresses on high value orders. A hold is a pause to check, not an accusation. Contact the buyer or cancel and refund only with the user's OK.
3. **Address check.** Missing house or unit numbers, postal codes that do not match the city, non Latin characters the supplier cannot read, PO boxes where the carrier does not deliver. Email the buyer to confirm, using a template the user has approved, and hold the order until they reply.
4. **Variant and quantity check.** Compare what the customer paid for with what will be ordered from the supplier. Mapping errors in automation apps are common after a product edit.
5. **Place supplier orders.** Use the agreed shipping method. Add any notes (no invoice, insert card).
6. **Check the money.** Supplier charge per order against the expected landed cost. A jump signals a price or shipping change to check today.
7. **Log.** Order number, supplier order number, date placed, amount paid.

## Tracking hand-off

Once a day, check orders placed more than the normal processing time ago:

- Tracking received and added to the store, with the customer notified. If the store sends tracking emails automatically, confirm they actually went out.
- Tracking number works on the carrier's site.
- Orders with no tracking after the normal processing time go on the exceptions list.

## Exceptions list

Keep one list, reviewed daily. Each line: order number, problem, date found, next action, owner, due date. Typical entries: out of stock at supplier, address not confirmed, no tracking, tracking not moving, customer asked to change or cancel.

Cancellations before the supplier ships are cheap; after, they are not. Ask the supplier to cancel as soon as a customer asks, then refund the customer once the supplier confirms. The late-order-handling skill covers parcels that stall in transit.

## Weekly checks

- Average processing time per supplier against the agreed time.
- Share of orders on the exceptions list.
- Orders charged by the supplier but not in the store, or the reverse. Reconcile both sides.

## Automation with care

Automation apps save time but copy mistakes at scale. After any product, variant or price edit in the store or at the supplier, place one test order through the full flow. If the agent has access to the store or supplier accounts, it never places, cancels or refunds orders without the user approving that action.
