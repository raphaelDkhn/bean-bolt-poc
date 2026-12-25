# Expected outputs

All messages were received on Sunday 2026-12-06.

## Example (not a sample message)
Customer: Corner Café
Received: Sunday 2026-12-06 08:30
Message: "3 kg Guatemala for Monday"
Expected order:

```json
{ "customer": "Corner Café", "delivery_date": "2026-12-07",
  "items": [ { "sku": "GUA-ANT-1K", "quantity": 3 } ],
  "needs_clarification": false, "questions": [], "notes": "" }
```

Why this is correct: 3 kg = three 1 kg bags, which meets the 3-bag minimum. Received before 14:00, so Monday, the next delivery day, is allowed.

## Case 1: clean
Sample ID: S1 (Café Lior, 09:12)
Message: "Hi Dana, for Tuesday please: 6 kg house espresso and 2 kg Colombia. Thanks!"
Expected order:

```json
{ "customer": "Café Lior", "delivery_date": "2026-12-08",
  "items": [ { "sku": "HOUSE-ESP-1K", "quantity": 6 },
             { "sku": "COL-HUI-1K", "quantity": 2 } ],
  "needs_clarification": false, "questions": [], "notes": "" }
```

Why this is correct: as in the example, kilos mean 1 kg bags; both coffees are in the catalog, 8 bags meets the minimum, and Tuesday is a delivery day after the earliest one (Monday).

## Case 2: ambiguous
Sample ID: S5 (Studio Brew, 13:15)
Message: "We need 10 x 250g Yirgacheffe and 5 x 1kg Brazil, delivery Friday."
Expected order:

```json
{ "customer": "Studio Brew", "delivery_date": null,
  "items": [ { "sku": "ETH-YIR-250", "quantity": 10 },
             { "sku": "BRA-CER-1K", "quantity": 5 } ],
  "needs_clarification": true,
  "questions": [ "We don't deliver on Fridays. Would Thursday 10 December or Sunday 13 December work for you?" ],
  "notes": "" }
```

Question to the customer: "We don't deliver on Fridays. Would Thursday 10 December or Sunday 13 December work for you?"
Why this is correct: the items are complete, but there is no Friday delivery, and moving the date without asking would be a guess.

## Case 3: out of catalog
Sample ID: S3 (Nook Bakery, 11:40)
Message: "Can we get 4 bags of the Kenyan you had last month + 3 espresso"
Expected order:

```json
{ "customer": "Nook Bakery", "delivery_date": null,
  "items": [],
  "needs_clarification": true,
  "questions": [
    "We don't sell a Kenyan coffee. Would you like something else from our catalog, or should we leave it out?",
    "Would you like the 3 House Espresso in 1 kg or 250 g bags?",
    "Which day would you like delivery? We deliver Sunday to Thursday."
  ],
  "notes": "" }
```

Question to the customer: the three questions above.
Why this is correct: no Kenyan coffee is in the catalog, so it is not substituted; House Espresso comes in two sizes and no size or delivery day was given, so nothing can be filled in yet.

Checking this in Session 2: SKUs, quantities, dates and `needs_clarification` must match exactly. Questions may be worded differently if they ask for the same thing.
