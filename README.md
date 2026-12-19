# Larkspur Pantry

Made by the TRP2 delivery harness. Desk: **fallback** (a guarded generic desk: a model proposes, code checks every action).

`mold.yaml` is what discovery learned (JSON, valid YAML); each rule cites the question or policy page it came from, and each default says why.

## Rules

- **r1** (policy:changes, q:topic-declan-1): Customers may skip, pause or change their box up to 48 hours before the scheduled delivery, but the effective deadline is the packing cutoff for that delivery day (Sunday 18:00 for Tuesday deliveries, Tuesday 18:00 for Thursday deliveries, Thursday 18:00 for Saturday deliveries).
- **r2** (policy:changes, q:edge-Missing or damaged i): Missing or damaged items are refunded to the customer's card at the meal's price if the request is made within 7 days of delivery.
- **r3** (q:edge-Missing or damaged i): Spoiled items are compensated with store credit for the meal price, but only if the customer provides a photo; without a photo the agent must request one and no money moves yet.
- **r4** (policy:allergens): Customers must list allergens in their account; meals containing listed allergens are never packed for them.
- **r5** (q:edge-You can skip, pause ): The majority of tickets are skips, pauses and address changes; a smaller portion are complaints.
