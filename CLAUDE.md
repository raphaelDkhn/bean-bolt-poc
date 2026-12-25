# Bean & Bolt order intake POC

## Customer
Bean & Bolt Roasters (fictional) sells roasted coffee wholesale to about 40 cafés, bakeries and offices. Dana, who runs operations, uses this tool instead of re-typing about 35 free-text orders a day into a spreadsheet.

## What this app does
In: a customer name and one order message, as written. Out: a structured order that Dana checks and approves, or questions for her to send back.
Out of scope: payments, invoices, stock levels, sending anything to customers.
Session 1: static page (index.html), no order processing yet. Plain HTML, CSS and JavaScript, no build step.

## Data
- Catalog: catalog.json (`sku` = unique product + bag size, `name`, `roast`, `bag` = bag size, `price` = ILS per bag)
- Sample messages: sample-orders.json (`received_at` = local time the message arrived)
- Standing orders: Office Hub = 4 × ETH-YIR-1K + 2 × HOUSE-ESP-1K. Green Desk = 3 × COL-HUI-1K.
- Order format:
  `{ "customer": "", "delivery_date": "YYYY-MM-DD", "items": [{ "sku": "", "quantity": 0 }], "needs_clarification": false, "questions": [], "notes": "" }`

## Rules (always apply, no judgment needed)
- Items must be in catalog.json, by SKU. Quantities are whole bags. Minimum order: 3 bags in total.
- Delivery days are Sunday to Thursday. Never Friday or Saturday.
- Received before 14:00: earliest delivery is the next delivery day. At 14:00 or later: the delivery day after that. (Sunday 13:59 → Monday. Sunday 14:00 → Tuesday.)
- Anything missing or unclear: `needs_clarification` = true, with one question per problem. Keep the items that are clear, leave out the ones that are not. Unknown date = null.

## Judgment calls (when to decide, when to ask)
Decide:
- "The usual" = the customer's standing order. Apply changes to it: "double the Ethiopian" doubles only that line.
- "6 kg house espresso" = 6 × 1 kg bags. "Colombia" = COL-HUI-1K, unless they say decaf.
- "As early as you can" = the earliest date the rules allow.
- "Add X to Tuesday's order" = return only X, and say in `notes` that Dana must merge it. The minimum applies to the merged order.

Ask:
- Count without a size, for a coffee sold in two sizes ("3 espresso"): "Would you like 1 kg or 250 g bags?"
- Not in the catalog: "We don't sell [item]. Would you like something else from our catalog, or should we leave it out?"
- No delivery day: "Which day would you like delivery? We deliver Sunday to Thursday."
- Day not possible: offer the nearest delivery days before and after it.
- "The usual" from a customer with no standing order: "Which coffees, bag sizes and quantities would you like?"

## Never
- Never guess a bag size, substitute a product, or invent a SKU, price or date.
- Never send anything to a customer or to the roasting team. Dana approves everything.
- Never put an API key in the page or in this repository.

## Example
Message (Corner Café, received Sunday 2026-12-06 08:30): "3 kg Guatemala for Monday"
Order: `{ "customer": "Corner Café", "delivery_date": "2026-12-07", "items": [{ "sku": "GUA-ANT-1K", "quantity": 3 }], "needs_clarification": false, "questions": [], "notes": "" }`
